# add-astralinux-to-AD
Описание процесса добавления astralinux в домен Active Directory
##### Ввод в домен AstraLinux
Наш сервер - astra.domen.ru

Контроллер домена - dc.domen.ru

Админская УЗ - domain_admin или domain_admin@domen.ru или DOMEN\domain_admin

###### Установка необходимых пакетов

**🧩 1. Установите нужные пакеты**

В Astra Linux 1.7 (Debian 10 / Buster-база) поставьте утилиты для работы с AD:

Сначала добавим репозитории в файл `/etc/apt/sources.list`
```
deb cdrom:[OS Astra Linux 1.7.0 1.7_x86-64 DVD ]/ 1.7_x86-64 contrib main non-free
deb https://deb.debian.org/debian/               buster         main contrib non-free
deb https://security.debian.org/debian-security/ buster/updates main contrib non-free
deb https://download.astralinux.ru/astra/stable/1.7_x86-64/repository/ 1.7_x86-64 main contrib non-free
# Основной репозиторий
deb https://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-main/     1.7_x86-64 main contrib non-free

# Оперативные обновления основного репозитория
deb https://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-update/   1.7_x86-64 main contrib non-free

# Базовый репозиторий
deb https://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-base/     1.7_x86-64 main contrib non-free

# Расширенный репозиторий
deb https://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-extended/ 1.7_x86-64 main contrib non-free

# Расширенный репозиторий (компонент astra-ce)
deb https://dl.astralinux.ru/astra/stable/1.7_x86-64/repository-extended/ 1.7_x86-64 astra-ce

```
Затем настроим прокси для консоли
```
export HTTP_PROXY="http://myproxy.server.com:8080"
export HTTPS_PROXY="http://myproxy.server.com:8080"

```
Или откройте файл `/etc/environment` с помощью `vi` (или вашего любимого редактора). Этот файл хранит переменные системы, инициализируемые при загрузке.
Добавьте следующие строки, изменяя их соответствующим образом. Вы должны продублировать их как в верхнем, так и в нижнем регистре, потому что (к сожалению) некоторые программы ищут только один из этих вариантов.
```
http_proxy="<http://myproxy.server.com:8080/>"
https_proxy="<http://myproxy.server.com:8080/>"
ftp_proxy="<http://myproxy.server.com:8080/>"
no_proxy="localhost,127.0.0.1,localaddress,.localdomain.com"
HTTP_PROXY="<http://myproxy.server.com:8080/>"
HTTPS_PROXY="<http://myproxy.server.com:8080/>"
FTP_PROXY="<http://myproxy.server.com:8080/>"
NO_PROXY="localhost,127.0.0.1,localaddress,.localdomain.com"
```
и для apt. `apt-get`, `aptitude` и т.д. не будут учитывать переменные среды при использовании с `sudo` в обычном режиме. Поэтому настройте их отдельно; создайте файл под названием `95proxies` в директории `/etc/apt/apt.conf.d/` и включите в него следующее:

```
Acquire::http::proxy "http://myproxy.server.com:8080/";
Acquire::ftp::proxy "ftp://myproxy.server.com:8080/";
Acquire::https::proxy "https://myproxy.server.com:8080/";

```

Наконец, выйдите из системы и перезагрузитесь, чтобы убедиться, что изменения вступили в силу.

Затем ставим необходимые пакеты.
```
sudo apt update 
sudo apt install realmd sssd sssd-tools samba-common samba-common-bin samba-libs krb5-user adcli packagekit
```

Во время установки `krb5-user` появится запрос "Default Kerberos realm" — укажите **ВАШ ДОМЕН** (например, `DOMEN.RU`, БОЛЬШИМИ буквами).

---

**⚙️ 2. Проверьте доступность контроллера домена**

Проверьте, что контроллер AD виден по DNS:

`host -t SRV _ldap._tcp.domen.ru`

Если ответ пуст — настройте DNS, чтобы Astra видела домен.

---

**🔐 3. Найдите домен и проверьте возможность подключения**

`realm discover domen.ru`

Если видите ответ с параметрами `realm-name`, `domain-name`, `configured: no` — всё нормально.

**Теперь введем комп в домен**

Отлично — сделаем всё аккуратно и последовательно «с нуля». Я опишу **каждый шаг**, какие команды выполнить на **Windows (AD)** и что сделать на **Astra Linux**, а также какие **проверки** провести после каждого шага. Предпочтительный подход — создать **учётку компьютера** (не обычного пользователя), потому что это естественно для `host/` SPN и для автоматической регистрации машины в AD.

---

###### План (коротко)

1. Создать объект в AD — **компьютерную учётку** (у нее будет имя с `$` в конце).
    
2. Прописать/проверить SPN (если нужно).
    
3. Сгенерировать keytab на Windows с `ktpass`.
    
4. Проверить SPN и KVNO в AD.
    
5. Передать keytab на Astra Linux и выставить права.
    
6. Проверить keytab на Linux (`klist -k`, `kinit -k`, `kvno`).
    
7. Выполнить `adcli join` (или `realm join`) с использованием keytab / тикета.
    
8. Настроить SSSD/PAM/NSS, перезапустить `sssd` и проверить логины.
    
9. Тесты и отладка.
    

Теперь по шагам — с командами и ожидаемыми проверками.

---

###### Шаг 0 — предварительная подготовка (важно)

- Время на всех машинах должно быть синхронизировано (NTP). Kerberos чувствителен к разнице времени (обычно ±5 минут).
    
- DNS должен правильно резолвить имена контроллеров и имя будущего хоста.  
    На Linux:
    ```
    getent hosts dc.domen.ru # fqdn контроллера домена
    getent hosts astra.domen.ru   # если уже есть запись нашего сервера Astra Linux
    ```
- На Windows ты должен иметь учётку с правами создавать/модифицировать компьютерные объекты (Domain Admin или делегированные права). Будем использовать `domain_admin` как админ для join.
    

---

###### 1) Создание учётки в AD — **компьютерная учётка**

**В AD Users and Computers (dsa.msc)** или через PowerShell.

**Через GUI**

- Открой `Active Directory Users and Computers`.
    
- Найди OU, куда хочешь поместить машину (пример: `OU=Linux Servers,OU=AllComputers,...`).
    
- Правый клик → New → Computer.
    
- В поле `Computer name` введи: `astra` (без `$`, GUI сам создаст объект `astra$`).
    
- Нажми Create.
    

**Через PowerShell (пример):**

Открой PowerShell от администратора:

```
New-ADComputer -Name "astra" -SamAccountName "astra$" -Path "OU=Linux Servers,OU=AllComputers,DC=domen,DC=ru"
```

**Проверка:** учётка появилась

```
Get-ADComputer -Identity astra | Format-List Name,SamAccountName,DistinguishedName
```

Ожидаемый вывод: `Name: astra`, `SamAccountName: astra$`, `DistinguishedName: ...OU=Linux Servers...`

> **Примечание:** используем **компьютерную учётку** (`astra$`). Это корректно и предпочтительно для `host/` principal.

---

###### 2) (Опционально) Установим нужные SPN

Если ты хочешь, чтобы principal был `host/astra.domen.ru@DOMEN.RU`, то Windows обычно сам создаёт `HOST` SPN для объектa компьютера. Но проверим и при необходимости добавим.

###### Просмотр SPN:

`setspn -L astra$`

###### Если нужно добавить:

```
setspn -A host/astra.domen.ru domen$ 
# (опционально) добавить HTTP SPN: 
setspn -A HTTP/astra.domen.ru domen$
```

**Проверка:** `setspn -L astra$` должен показать `host/astra.domen.ru` в списке.

---

###### 3) Сгенерировать keytab на Windows с `ktpass`

На Windows (от имени администратора) выполни команду `ktpass`. Я дам рекомендуемую, безопасную форму — она перезапишет пароль учётки компьютера в AD, поэтому будь внимателен (если объект только что создан — нормально).

###### Пример команды (вставляй в PowerShell / cmd от администратора):

```
ktpass /princ host/astra.domen.ru@DOMEN.RU /mapuser "DOMEN\astra$" /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL /out C:\temp\astra.keytab /pass *
```

Пояснения:

- `/princ` — principal Kerberos (service/host@REALM). Должно **точно** совпадать с тем, что ты будешь использовать на Linux.
    
- `/mapuser` — учётка в AD (здесь `astra$`).
    
- `/crypto` — алгоритм; если домен поддерживает AES256 — используем его. При проблемах попробуй `RC4-HMAC-NT` или `AES128-SHA1`.
    
- `/ptype` — тип principal.
    
- `/out` — куда сохранить keytab.
    
- `/pass *` — интерактивно введёшь пароль (это задаст/перезапишет пароль учётки компьютера в AD). Можно вместо `*` указать пароль прямо (не рекомендуется).
    

**Проверка на Windows:**

1. `setspn -L astra$` — SPN должен быть там.
    
2. `Get-ADComputer astra -Properties msDS-KeyVersionNumber` — покажет `msDS-KeyVersionNumber` (KVNO), запомни число.
    
3. Проверить keytab на Windows (если установлен MIT tools) — иначе перенесём на Linux и проверим там.
    

---

###### 4) Передача keytab на Astra Linux

Перенеси файл `C:\temp\astra.keytab` на Linux. Способы:

- scp из Linux:
    
    `scp Administrator@windows-host:C:\temp\astra.keytab /tmp/astra.keytab`
    
    (или используй WinSCP / smb / copy)
    
- или на Windows включи SMB шаринг и скопируй.
    

На Linux (из папки с файлом):

```
sudo mv astra.keytab /etc/sssd/astra.keytab 
sudo chown root:root /etc/sssd/astra.keytab 
sudo chmod 600 /etc/sssd/astra.keytab
```

**Проверка на Linux:**

```
sudo klist -k /etc/sssd/astra.keytab 
# ожидаемый вывод: KVNO N host/astra.domen.ru@DOMEN.RU
```

---

###### 5) Сверка KVNO (важно)

После генерации keytab на Windows значение `msDS-KeyVersionNumber` у объекта `astra$` в AD должно совпадать с KVNO в keytab. Проверяем:

###### На Windows:

`Get-ADComputer astra -Properties msDS-KeyVersionNumber | Select-Object Name,msDS-KeyVersionNumber`

Запомним значение, например `3`.

###### На Linux:

`sudo klist -k /etc/sssd/astra.keytab # KVNO должно быть таким же, например 3`

Если KVNO **не совпадает**, то keytab не будет работать — нужно либо пересоздать keytab на Windows (чтобы KVNO сменился и соответствовал), либо синхронизировать.

---

###### 6) Проверка keytab: `kinit -k` и `kvno`

На Linux сделаем:

1. Удалим старые кеши:

`sudo kdestroy`

2. Попробуем получить билет из keytab (root):

`sudo kinit -k -t /etc/sssd/astra.keytab host/astra.domen.ru@DOMEN.RU -V`

Ожидаемый результат: `Authenticated to Kerberos v5` (или в `-V` подробный успех). Если видим `Pre-authentication failed` — значит mismatch/kvno/неправильный пароль/шифр.

3. Если `kinit` успешен, проверим:
    

`sudo klist sudo kvno host/astra.domen.ru`

`kvno` вернёт номер версии ключа, если всё ок.

---

###### 7) Ввод хоста в домен — `adcli join`

`realmd` в astralinux не принимает `--keytab`, 

используем `adcli`. У тебя есть рабочий ticket (root) либо у тебя есть админская учётка `domain_admin`.

###### Если у тебя есть Kerberos-тикет для `domain_admin`:

Сначала:

```
sudo kinit domain_admin@DOMEN.RU 
sudo klist  # убедиться, что тикет в /tmp/krb5cc_0 или подобном
```

Команда `adcli join`, указывая конкретный контроллер, OU и host-keytab:

```
sudo adcli join domen.ru \
  --domain-realm=DOMEN.RU \
  --domain-controller=dc.domen.ru \
  --host-fqdn=astra.domen.ru \
  --host-keytab=/etc/sssd/astra.keytab \
  --domain-ou="OU=Linux Servers,OU=AllComputers,DC=domen,DC=ru" \
  --login-ccache=/tmp/krb5cc_0 \
  --login-user=domain_admin \
  --show-details --verbose
```

Пояснения:

- `--host-keytab` — куда adcli поместит/попробует keytab (в нашем случае мы уже положили туда и указали).
    
- `--login-ccache` — используем кеш с уже полученным тикетом (если ты сделал `kinit`).
    
- `--domain-controller` — указали `dc.domen.ru` явно.
    
- `--login-user` — административная учётка (в форме без домена; adcli сам определит realm).
    

###### Если предпочитаешь ввод с паролем (без `kinit`):

```
sudo adcli join domen.ru \
  --domain-realm=DOMEN.RU \
  --domain-controller=dc.domen.ru \
  --host-fqdn=astra.domen.ru \
  --host-keytab=/etc/sssd/astra.keytab \
  --domain-ou="OU=Linux Servers,OU=AllComputers,DC=domen,DC=ru" \
  --login-user=domain_admin \
  --prompt-password \
  --verbose
```

Вас попросят ввести пароль `domain_admin`.

**Проверка успешного join:**

- `adcli` выведет детализацию;
    
- На контроллере/AD должно появиться `astra$` в нужном OU (проверь через ADUC или PowerShell).
    
- `getent passwd domain_admin` на Linux — начнёт видеть AD-пользователей после запуска sssd.
    

---

###### 8) Настройка SSSD и PAM (на Linux)

Если ты используешь `/etc/sssd/conf.d/domen.conf`, дополни/уточни в нём путь к keytab:

`/etc/sssd/conf.d/domen.conf`:

```
[sssd] 
services = nss, pam 
domains = domen.ru 
config_file_version = 2  
[domain/domen.ru] 
id_provider = ad 
auth_provider = ad 
chpass_provider = ad 
access_provider = permit 
ad_domain = domen.ru 
krb5_realm = DOMEN.RU 
krb5_keytab = /etc/sssd/astra.keytab 
ad_server = dc.domen.ru 
enumerate = True 
cache_credentials = True 
fallback_homedir = /home/%u 
default_shell = /bin/bash 
use_fully_qualified_names = False
```
```
access_provider = permit # если мы даем возможность логиниться любым доменным пользователям.

access_provider = simple
simple_allow_users = domain_admin, some_domain_user # если мы даем возможность логиниться отдельным доменным пользователям.
```

Права:

```
sudo chmod 600 /etc/sssd/conf.d/domen.conf 
sudo chown root:root /etc/sssd/conf.d/domen.conf
```

Перезапуск:

```
sudo systemctl restart sssd 
sudo systemctl status sssd 
sudo sss_cache -E
```

Проверки:

`getent passwd domain_admin id domain_admin`

---

###### 9) Включить автоматическое создание домашней директории (опционально)

`sudo apt install libpam-mkhomedir`

Добавить в `/etc/pam.d/common-session`:

`session required pam_mkhomedir.so skel=/etc/skel/ umask=0077`

---

###### Отладка (если что-то пойдёт не так)

- `kinit -k -t /etc/sssd/astra.keytab host/astra.domen.ru@DOMEN.RU -V` — что выводит?
    
    - `Authenticated` → OK.
        
    - `Pre-authentication failed` → mismatch KVNO/ключ/шифр.
        
- Сверить KVNO:
    
    - На Windows:
        
        `Get-ADComputer astra -Properties msDS-KeyVersionNumber`
        
    - На Linux: `klist -k /etc/sssd/astra.keytab` — KVNO должен совпадать.
        
- Если KVNO не совпадает — перегенерируй keytab на Windows (см. шаг 3).
    
- Проверить SPN: `setspn -L astra$` (Windows).
    
- Логи SSSD:
    
    `sudo journalctl -u sssd -b sudo tail -n 200 /var/log/sssd/sssd_*.log`
    

---

###### Итог — краткая пошаговая команда последовательность (резюме)

**На Windows (PowerShell от Admin)**

1. Создать компьютер:
    

`New-ADComputer -Name "astra" -SamAccountName "astra$" -Path "OU=Linux Servers,OU=AllComputers,..."`

2. (опционально) Добавить SPN:
    

`setspn -A host/astra.domen.ru astra$`

3. Сгенерировать keytab:
    

`ktpass /princ host/astra.domen.ru@DOMEN.RU /mapuser "DOMEN\astra$" /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL /out C:\temp\astra.keytab /pass *`

4. Посмотреть KVNO:
    

`Get-ADComputer astra -Properties msDS-KeyVersionNumber`

**На Linux (Astra)**

5. Скопировать keytab:
    

```
sudo mv astra.keytab /etc/sssd/astra.keytab 
sudo chown root:root /etc/sssd/astra.keytab 
sudo chmod 600 /etc/sssd/astra.keytab
```

6. Проверить keytab:
    

```
sudo klist -k /etc/sssd/astra.keytab 
sudo kinit -k -t /etc/sssd/astra.keytab host/astra.domen.ru@DOMEN.RU -V
```

7. Получить админ-тикет (если нужно):
    

`sudo kinit domain_admin@DOMEN.RU`

8. Выполнить join:
    

```
sudo adcli join domen.ru --domain-realm=DOMEN.RU --domain-controller=dc.domen.ru --host-fqdn=astra.domen.ru --host-keytab=/etc/sssd/astra.keytab --domain-ou="OU=Linux Servers,OU=AllComputers,DC=domen,DC=ru" --login-ccache=/tmp/krb5cc_0 --login-user=domain_admin --verbose
```

9. Настроить SSSD (`/etc/sssd/conf.d/domen.conf`), перезапустить `sssd`, проверить `getent passwd` и `id`.
    

---

##### Проверка членства в домене. 
Отлично 👍 — если `adcli join` прошёл без ошибок, то компьютер _формально уже в домене_.  
Теперь нужно **проверить членство** и **протестировать вход доменным пользователем**.  
Вот полная проверка по шагам 👇

---

###### 🧩 Шаг 1. Проверить членство в домене

`sudo realm list`

Ты должен увидеть блок вроде:

`domen.ru   type: kerberos   realm-name: DOMEN.RU   domain-name: domen.ru   configured: kerberos-member   ...`

Если он есть — компьютер привязан к домену.

---

###### 🧩 Шаг 2. Проверить работу Kerberos

`sudo klist`

Должен быть активный тикет:

`Default principal: host/astra.domen.ru@DOMEN.RU`

Если тикета нет — обнови:

`sudo kinit -k -t /etc/sssd/astra.keytab host/astra.domen.ru@DOMEN.RU`

---

###### 🧩 Шаг 3. Проверить, что SSSD корректно работает

`sudo systemctl status sssd`

Если он в состоянии _active (running)_ — хорошо.  
Если нет — выполни:

```
sudo systemctl restart sssd 
sudo sssctl domain-list
sudo sssctl domain-status domen.ru
```

---

###### 🧩 Шаг 4. Проверить, что видны пользователи из AD

`getent passwd 'имя_пользователя_из_AD'`

Если в выводе есть строка вроде:

`domen.ru\имя_пользователя:*:123456:123456:User Name:/home/имя_пользователя:/bin/bash`

— значит, связь с доменом работает, учетная запись видна.

---

###### 🧩 Шаг 5. Проверить вход под доменным пользователем

1. Добавь PAM в режим входа через SSSD (если еще не настроено):
    
    `sudo pam-auth-update`
    
    Отметь галочками пункты:
    
    - **SSSD**
        
    - **Unix authentication**
        
2. Теперь можно попробовать переключиться на доменного пользователя:
    
    `su - 'имя_пользователя_из_AD'`
    
    Или войти через SSH:
    
    `ssh имя_пользователя_из_AD@domen.ru@localhost`
    

---

###### 🧩 Шаг 6. Проверить кеш пользователей SSSD (опционально)

`sudo sss_cache -E sudo sssctl user-show имя_пользователя_из_AD`

---

Если всё это проходит — машина **успешно введена в домен** и принимает вход доменных пользователей.

##### Если вход по su или ssh не работает
Если видишь пользователей через `getent passwd`, но **вход через `su` не работает** — это почти всегда связано с **PAM/SSSD аутентификацией**, а не с видимостью пользователей. Давай разберёмся по шагам.

---

###### 1️⃣ Проверка SSSD и Kerberos

Сейчас тикеты Kerberos для доменных пользователей **не созданы**. `su - имя_пользователя` будет работать только если PAM настроен и может выполнить Kerberos-аутентификацию.

Проверим:

```
sudo systemctl status sssd 
sudo tail -n 50 /var/log/sssd/sssd_domen.ru.log
```

Особенно смотри ошибки **"failed to authenticate user"** или **"pre-authentication failed"**.

---

###### 2️⃣ Настройка PAM для SSSD

Ты запускал `sudo pam-auth-update`, но нужно убедиться, что **SSSD и Kerberos включены**.

`sudo pam-auth-update`

- Выбираем:
    
    - **Unix authentication**
        
    - **SSSD**
        
- Сохраняем изменения.
    

Можно проверить файлы PAM вручную:

```
cat /etc/pam.d/common-auth 
cat /etc/pam.d/common-session
```

Там должны быть строки вроде:

```
auth    [success=1 default=ignore]      pam_sss.so use_first_pass #common-auth

session required pam_mkhomedir.so skel=/etc/skel/ umask=0077 #common-session
```

---

###### 3️⃣ Автоматическое создание домашней директории

Если домашняя директория ещё не создана — вход не получится.  
Добавь в `/etc/pam.d/common-session`:

`session required pam_mkhomedir.so skel=/etc/skel/ umask=0077`

Или через `pam-auth-update` — включи **"Create home directory on login"**.

---

###### 4️⃣ Принцип логина доменного пользователя

В Linux с SSSD:

1. Пользователь виден (`getent passwd имя_пользователя`).
    
2. PAM вызывает SSSD для аутентификации.
    
3. SSSD использует Kerberos или NTLM.
    
4. Если аутентификация успешна, PAM разрешает вход и, при включенном pam_mkhomedir, создается домашняя директория.
    

⚠️ Если Kerberos недоступен или тикет не валиден — вход не пройдет.

---

###### 5️⃣ Проверка вручную через `kinit`

Можно проверить, что доменный пользователь проходит Kerberos-аутентификацию:

`kinit domain_admin@DOMEN.RU`

Если пароль верный — тикет создается. После этого `su - domain_admin` должен заработать **без ошибок аутентификации**.

---

###### 6️⃣ Проверка логов SSSD

Если вход не проходит:

```
sudo tail -f /var/log/sssd/sssd_domen.ru.log 
sudo tail -f /var/log/auth.log
```

Будут видны ошибки вроде `Cannot contact KDC` или `Password incorrect`.

---

💡 Важный момент: **su напрямую на доменного пользователя иногда не работает**, если нет Kerberos-кэша. Поэтому лучше пробовать:

`ssh domain_admin@localhost`

или реальный графический/консольный вход.

##### Если ошибки несовпадения версии kvno

```
sudo tail -f /var/log/sssd/sssd_domen.ru.log 
sudo tail -f /var/log/auth.log
```

**Если есть ошибка несовпадения версии KVNO.**
Ошибка, которую SSSD пишет:

`Cannot find key for host/astra.domen.ru@DOMEN.RU kvno 4 in keytab`

и

`Failed to read keytab [FILE:/etc/krb5.keytab]: No suitable principal found in keytab`

означает, что **KVNO (номер версии ключа) в keytab не совпадает с актуальной версией на контроллере домена**.

То есть, твой keytab для `host/astra.domen.ru@DOMEN.RU` устарел — KDC на контроллере выдал новый ключ при создании/переустановке компьютерного аккаунта. SSSD пытается использовать старый KVNO = 3, а KDC требует KVNO = 4.

---

### 🔹 Как это исправить

1. **Перегенерировать keytab** на контроллере или через `ktpass` на Windows:
    

Пример команды на Windows (администратор домена):

`ktpass /out C:\temp\astra.keytab /princ host/astra.domen.ru@DOMEN.RU /mapuser astra$ /crypto AES256-SHA1 /ptype KRB5_NT_PRINCIPAL /pass * /kvno 0`

- `/kvno 0` — позволяет взять актуальный KVNO автоматически.
    
- `/mapuser astra$` — маппинг на компьютерную учетку.
    
- `/princ host/astra.domen.ru@DOMEN.RU` — SPN.
    
или без /kvno 0. тогда создастся новая версия kvno.

2. **Скопировать новый keytab** на Linux:
    

```
sudo mv astra.keytab /etc/sssd/astra.keytab 
sudo chown root:sssd /etc/sssd/astra.keytab 
sudo chmod 600 /etc/sssd/astra.keytab
```

3. **Очистить старые кэши SSSD и Kerberos**:
    

```
sudo sss_cache -E 
sudo rm -f /tmp/krb5cc_*
```

4. **Перезапустить SSSD**:
    

```
sudo systemctl restart sssd 
sudo systemctl status sssd
```

5. **Проверить Kerberos для хоста**:
    

```
sudo kinit -k -t /etc/sssd/astra.keytab host/astra.domen.ru@DOMEN.RU 
sudo klist
```

Если KVNO совпадает — ошибок больше не будет, SSSD сможет использовать ключ для аутентификации доменных пользователей.

---

💡 **Важно:**

- Каждый раз, когда **пересоздается компьютерный аккаунт в AD** или меняется пароль, KVNO меняется. Нужно **регулярно обновлять keytab**.
    
- SSSD использует **ключ хоста**, а не учетку администратора, для аутентификации доменных пользователей.
