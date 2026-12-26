# 389ds

## Установка 389ds AlmaLinux 9.9
```
sudo dnf install dnf-plugins-core
sudo dnf copr enable @389ds/389-directory-server
sudo dnf install cockpit cockpit-389-ds 389-ds-base openldap-clients
sudo hostnamectl set-hostname ldap01.company.internal
```
vim /tmp/instance.inf
```
[general]
config_version = 2
full_machine_name = ldap01.company.internal
strict_host_checking = False

[slapd]
instance_name = ldap01
root_dn = cn=Directory Manager
root_password = Test_123_Test
port = 389
secure_port = 636
self_sign_cert = True

[backend-userroot]
sample_entries = no
suffix = dc=company,dc=internal
create_suffix_entry = True

Запретить бинд по 389 только 636
require_secure_binds = True
```
sudo vim /etc/openldap/ldap.conf
```
BASE    dc=company,dc=internal
URI     ldap://ldap01.company.internal
```
sudo ldapsearch -x

## Отключаем анонимный доступ
```
ldapsearch -x -b "" -s base "(objectClass=*)" namingContexts supportedSASLMechanisms
dsconf ldap01 config get nsslapd-allow-anonymous-access nsslapd-allow-unauthenticated-binds
dsconf ldap01 config replace nsslapd-allow-anonymous-access=rootdse
dsctl ldap01 restart
sudo ldapsearch -x
ldapsearch -x -b "" -s base "(objectClass=*)" namingContexts supportedSASLMechanisms
```
• on — анонимный доступ полностью разрешён (значение по умолчанию во многих конфигурациях). Неавторизованные клиенты могут выполнять поиск и чтение дерева каталогов в рамках настроенных правил контроля доступа (ACI). \
• off — анонимный доступ полностью запрещён. Любой запрос, включая чтение корня каталога (Root DSE), требует предварительной аутентификации (bind). Без логина и пароля сервер вернёт ошибку (Inappropriate authentication или Confidentiality required). \
• rootdse — анонимным пользователям разрешено читать только запись Root DSE (базовую информацию о сервере: поддерживаемые версии LDAP, механизмы SASL, список суффиксов/namingContexts). Поиск по самому дереву каталогов (пользователи, группы и т. д.) для них закрыт.

## Создаём необходимые OU
```
ldapadd -x -D "cn=Directory Manager" -W -f ldif/ou/people.ldif
ldapadd -x -D "cn=Directory Manager" -W -f ldif/ou/groups.ldif
```

## Создаём пользователя
```
ldapadd -x -D "cn=Directory Manager" -W -f ldif/users/ivanov_vv-minimal.ldif
```

## MemberOf Plugin (плагин автоматического заполнения членства в группах)
```
dsconf ldap01 plugin memberof status
dsconf ldap01 plugin memberof enable
dsctl ldap01 restart
```
Добавление первой группы
```
ldapadd -x -D "cn=Directory Manager" -W -f ldif/groups/agents.ldif
```

## Referential Integrity Plugin (плагин поддержания целостности ссылок в каталоге)
```
dsconf ldap01 plugin referential-integrity status
dsconf ldap01 plugin referential-integrity enable
dsctl ldap01 restart
```

## Парольная политика
```
dsconf ldap01 pwpolicy get
```
• **nsslapd-pwpolicy-local: off** — разрешает создавать отдельные парольные политики для конкретных OU (через dsconf ldap01 localpwp). Очень полезно включить, чтобы для обычных людей (ou=People) действовали строгие правила и истечение срока, а для сервисных учёток (ou=Services) пароль не протухал и не блокировался. \
• **passwordisglobalpolicy: off** — критичный параметр для будущего кластера с репликами! Если off, счётчики неудачных попыток входа и время блокировки хранятся локально на каждом сервере. Если on, атрибуты блокировки реплицируются между мастером и репликами. \
• **passwordexp: off** — главный рубильник устаревания паролей. \
• **passwordchecksyntax: off** — главный рубильник проверки сложности. \
• **passwordlockout: off** — главный рубильник блокировки (защиты от подбора паролей). \
• **passwordstoragescheme: PBKDF2-SHA512** — все новые пароли в атрибуте userPassword автоматически солятся и хешируются этим алгоритмом. \
• **passwordchange: on** — пользователям разрешено менять свой собственный пароль. \
• **passwordmustchange: off** — если включить (on), пользователь будет обязан сменить пароль при первом входе после того, как его создал или сбросил администратор. \
• **nsslapd-allow-hashed-passwords: off** — сервер не позволяет записать уже готовый хеш в userPassword (например, {SSHA}... или {CRYPT}...), принимая только открытый пароль для самостоятельного хеширования.

## Атрибут для Публичного ключа SSH
### Либо стандартная схема 389ds
В новых версиях 389ds схема от Red Hat / Fedora уже включает нужный атрибут из коробки. \
• Объектный класс: nsAccount (вспомогательный AUXILIARY) \
• Атрибут: nsSshPublicKey (многозначный, можно добавить несколько ключей)
### Либо вручную добавить класс + атрибут
Создайте атрибут sshPublicKey
```
dsconf ldap01 schema attributetypes add \
  --oid="1.3.6.1.4.1.24552.500.1.1.1.13" \
  --desc="OpenSSH Public key" \
  --equality="octetStringMatch" \
  --syntax="1.3.6.1.4.1.1466.115.121.1.40" \
  sshPublicKey
```
Создайте вспомогательный объектный класс ldapPublicKey
```
dsconf ldap01 schema objectclasses add \
  --oid="1.3.6.1.4.1.24552.500.1.1.2.0" \
  --desc="OpenSSH LPK objectclass" \
  --kind="AUXILIARY" \
  --may="sshPublicKey" \
  ldapPublicKey
```


## Текущая схема
### Вывод из ldapsearch
Два двоеточия (::) в формате LDIF означают, что значение атрибута закодировано в Base64. \
Одно двоеточие (:) ставится для обычного текста в кодировке ASCII.

### Пользователь из LDAP
#### Используемые атрибуты
| Атрибут | Объектный класс | Стандартное назначение (RFC) | Как используется у нас | Пример значения |
| :--- | :--- | :--- | :--- | :--- |
| `dn` | *(Идентификатор)* | Уникальный путь к записи в дереве каталога (Distinguished Name). | Используется по назначению | `uid=mtest,ou=People,dc=example,dc=com` |
| `uid` | `inetOrgPerson` / `posixAccount` | Уникальный идентификатор пользователя (логин). | Используется по назначению (вход в Linux, почту, Битрикс24, helpdesk) | `mtest` |
| `userPassword` | `person` | Хеш пароля пользователя. | Используется по назначению | `{PBKDF2_SHA256}AAAgA...` |
| `cn` | `person` | Полное имя объекта (Common Name). | Используется по назначению (ФИО) | `Тестов Максим Иванович` |
| `sn` | `person` | Фамилия (Surname). | Используется по назначению | `Тестов` |
| `givenName` | `inetOrgPerson` | Имя пользователя. | Используется по назначению | `Максим` |
| `initials` | `inetOrgPerson` | Инициалы имени/отчества. | **Не по назначению:** хранит полное отчество | `Иванович` |
| `title` | `organizationalPerson` | Должность сотрудника. | Используется по назначению | `Системный администратор` |
| `o` | `inetOrgPerson` | Название организации или компании. | Используется по назначению (офис / юрлицо) | `ООО Ромашка` |
| `ou` | `organizationalPerson` | Организационное подразделение (отдел). | Используется по назначению (ЦФО / отдел) | `ЦФО-01` |
| `employeeNumber` | `inetOrgPerson` | Табельный номер сотрудника. | Используется по назначению (ID для связки с Битрикс24) | `1042` |
| `telephoneNumber` | `person` | Номер телефона. | Используется по назначению (внутренний номер) | `1234` |
| `mail` | `inetOrgPerson` | Адрес электронной почты. | Используется по назначению | `mtest@example.com` |
| `mailQuota` | `mailRecipient` | Лимит размера почтового ящика. | Используется по назначению (объем ящика) | `5368709120` |
| `registeredAddress` | `organizationalPerson` | Юридический или почтовый адрес организации (улица, город). | **Не по назначению:** адрес или домен почтового сервера | `example.com` |
| `uidNumber` | `posixAccount` | Числовой ID пользователя (UID) в UNIX/Linux. | Используется по назначению | `5000` |
| `gidNumber` | `posixAccount` | Числовой ID основной группы (GID) в UNIX/Linux. | Используется по назначению | `5000` |
| `homeDirectory` | `posixAccount` | Путь к домашнему каталогу в UNIX/Linux. | Используется по назначению | `/home/mtest` |
| `loginShell` | `posixAccount` | Командная оболочка при входе в систему. | Используется по назначению | `/bin/bash` |
| `gecos` | `posixAccount` | Комментарий о пользователе для системных утилит UNIX (латиница). | Используется по назначению (рекомендуется писать латиницей) | `Maksim Testov` |
| `memberOf` | `inetUser` *(операционный)* | Список групп, в которые входит пользователь (заполняется сервером). | Используется по назначению (права в Битрикс24, helpdesk, офисе) | `cn=my-office,ou=Groups,dc=example,dc=com` |

#### Используемые объектные классы (`objectClass`)
| Класс (`objectClass`) | Тип класса | Стандартный в 389ds? | Включен по умолчанию? | Обязательные поля (`MUST`) | Используемые у нас атрибуты (`MAY` / `MUST`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `top` | `ABSTRACT` | Да (базовый по RFC) | Да (в `00core.ldif`) | `objectClass` | `objectClass` *(базовый корень для всех записей)* |
| `person` | `STRUCTURAL` | Да (базовый по RFC) | Да (в `00core.ldif`) | `sn`, `cn` | `cn`, `sn`, `userPassword`, `telephoneNumber` |
| `organizationalPerson` | `STRUCTURAL` | Да (наследник `person`) | Да (в `00core.ldif`) | *(наследует `sn`, `cn`)* | `title`, `ou`, `registeredAddress` |
| `inetOrgPerson` | `STRUCTURAL` | Да (основной для людей) | Да (в `05inetorgperson.ldif`) | *(наследует `sn`, `cn`)* | `uid`, `givenName`, `initials`, `o`, `employeeNumber`, `mail` |
| `posixAccount` | `AUXILIARY` | Да (RFC 2307) | Да (в `05rfc2307.ldif`) | `cn`, `uid`, `uidNumber`, `gidNumber`, `homeDirectory` | `uid`, `uidNumber`, `gidNumber`, `homeDirectory`, `loginShell`, `gecos` |
| `shadowAccount` | `AUXILIARY` | Да (RFC 2307) | Да (в `05rfc2307.ldif`) | `uid` | *(в текущей карточке доп. атрибуты не заданы, но класс разрешает `shadowExpire`, `shadowLastChange` и др. для политик паролей Linux)* |
| `mailRecipient` | `AUXILIARY` | Да (встроен в схему 389ds) | Да (в `50ns-mail.ldif`) | *(нет)* | `mailQuota` *(также разрешает `mailAlternateAddress`, `mailHost` и др.)* |
| `inetUser` | `AUXILIARY` | Да (встроен в схему 389ds) | Да (в `06inetuser.ldif`) | *(нет)* | `memberOf` *(операционный атрибут, но сам плагин MemberOf нужно включить в настройках)* |
| ~~`account`~~ *(удалить)* | `STRUCTURAL` | Да (RFC 1274) | Да (в `05rfc1274.ldif`) | `uid` | **Конфликтует с `inetOrgPerson`** (два структурных класса в одной записи запрещены). Исключить при миграции. |


#### На что обратить внимание
* **Конфликт независимых структурных веток (`objectClass`):**
  По стандарту LDAP (RFC 4512) в одной записи допускается несколько структурных (`STRUCTURAL`) классов, **только если они образуют одну прямую цепочку наследования** (в нашем случае это `top` $\rightarrow$ `person` $\rightarrow$ `organizationalPerson` $\rightarrow$ `inetOrgPerson`, где `inetOrgPerson` — конечный класс). Смешивать структурные классы из **разных** веток наследования запрещено: класс `account` наследуется напрямую от `top` и не связан с `inetOrgPerson`, поэтому современный 389ds при проверке схемы выдаст ошибку `Object class violation`.
  > **Решение:** Исключить класс `account` при создании новых пользователей. Все необходимые атрибуты уже покрываются основной веткой `inetOrgPerson` и вспомогательными (`AUXILIARY`) классами `posixAccount`, `shadowAccount`, `mailRecipient` и `inetUser`.

* **Только латиница в поле `gecos`:**
  Атрибут `gecos` (из класса `posixAccount`) по стандарту RFC 2307 имеет тип *IA5 String* (строго ASCII) и используется системными утилитами Linux (`passwd`, `finger`, PAM-модули). Кириллица в этом поле может вызывать сбои в работе старых Linux-демонов.
  > **Решение:** Заполнять `gecos` исключительно транслитом (например, `Testov Maksim`), а кириллическое ФИО хранить в `cn` и `displayName`.

* **Автоматическое управление `memberOf`:**
  Атрибут `memberOf` является **операционным** — его **не нужно** задавать вручную при создании или редактировании карточки пользователя.
  > **Решение:** Запись добавляется только в нужную группу внутри `ou=Groups`, после чего плагин *MemberOf Plugin* на стороне 389ds автоматически прописывает и удаляет `memberOf` в профиле пользователя.

* **Нестандартное использование стандартных атрибутов:**
  Чтобы не расширять схему кастомными OID, два стандартных поля переназначены под задачи инфраструктуры:
  * `initials` — хранит **полное отчество** сотрудника (вместо инициалов).
  * `registeredAddress` — хранит **домен/адрес почтового сервера** (вместо юридического адреса).
  > **Важно:** При подключении новых сервисов к LDAP необходимо явно указывать этот маппинг в настройках интеграции.

#### Советы
* **Почтовые алиасы через `mailRecipient` и `mailAlternateAddress`:**
  Для хранения дополнительных почтовых адресов (алиасов) внутри карточки пользователя используется встроенный в 389ds вспомогательный (`AUXILIARY`) класс `mailRecipient` и его многозначный атрибут `mailAlternateAddress`. Поскольку класс является вспомогательным, он подключается к основной структурной ветке `inetOrgPerson` без конфликтов схемы, а сам атрибут позволяет указать неограниченное количество альтернативных адресов для одной учётной записи (при этом основной ящик хранится в `mail`).
  > **Решение:** Добавить `objectClass: mailRecipient` в шаблон пользователя и передавать каждый личный алиас отдельной строкой `mailAlternateAddress`. Для быстрого поиска почтовыми серверами (фильтр `(|(mail=%s)(mailAlternateAddress=%s))`) необходимо включить индекс равенства (`eq`) на `mailAlternateAddress` и плагин уникальности (*Attribute Uniqueness*), чтобы исключить дублирование адресов между разными сотрудниками.

**Пример оформления в LDIF:**

```ldif
dn: uid=ivanov_vv,ou=People,dc=external,dc=com
objectClass: top
objectClass: person
objectClass: organizationalPerson
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
objectClass: mailRecipient
objectClass: inetUser
uid: ivanov_vv
cn: Иванов Владимир Владимирович
sn: Иванов
givenName: Владимир
initials: Владимирович
displayName: Иванов Владимир Владимирович
gecos: Ivanov Vladimir
mail: ivanov_vv@example.com
mailAlternateAddress: v.ivanov@example.com
mailAlternateAddress: ivanov@example.com
mailAlternateAddress: sales-lead@example.com
registeredAddress: example.com
```
* **Деактивация учётных записей через операционный атрибут `nsAccountLock`:**
  Для блокировки аутентификации (`LDAP Bind`) без удаления карточки пользователя в 389 Directory Server используется встроенный **операционный (`OPERATIONAL`)** атрибут `nsAccountLock` (определён в системной схеме `01core389.ldif`). Поскольку атрибут является операционным, он доступен для любой записи «из коробки» и **не требует добавления дополнительных объектных классов (`objectClass`)**. При установке значения `nsAccountLock: true` сервер немедленно отклоняет попытки входа пользователя с кодом `LDAP_UNWILLING_TO_PERFORM` (53) и корректно реплицирует это состояние на все реплики.
  > **Решение:** Для блокировки сотрудника устанавливать `nsAccountLock: true` (через `dsidm ... account lock` или `ldapmodify`), а для разблокировки — полностью удалять этот атрибут. Чтобы заблокированные пользователи также исключались из поиска почтовыми серверами (приём входящей почты) и системами синхронизации вроде Битрикс24, в их поисковые LDAP-фильтры необходимо добавить условие `(!(nsAccountLock=true))` и включить индекс равенства (`eq`) для `nsAccountLock`.



## Реплики
Плагин memberOf на репликах: В 389ds атрибуты memberOf не реплицируются по умолчанию (они исключены из репликации, чтобы избежать циклов). На каждой контейнерной реплике плагин memberOf должен быть включен локально (dsconf ... plugin memberof enable), чтобы реплики сами пересчитывали членство в группах при получении изменений с мастера.


## NT хэш
Для хранения NT-хэша (используется в PacketFence/FreeRADIUS для MSCHAPv2) в стандартном наборе схем 389 Directory Server уже есть готовый файл 60samba.ldif с атрибутом sambaNTPassword и вспомогательным объектным классом sambaSamAccount.

1. Как подключить схему прямо сейчас

В современных версиях 389ds (AlmaLinux / RHEL) шаблоны дополнительных схем лежат в /usr/share/dirsrv/schema/, а активные схемы конкретного инстанса — в /etc/dirsrv/slapd-ldap01/schema/.
1. Проверьте наличие файла шаблона и скопируйте его в каталог схемы вашего инстанса:bash
cp /usr/share/dirsrv/schema/60samba.ldif /etc/dirsrv/slapd-ldap01/schema/
Use code with caution.
(Убедитесь, что владелец файла — пользователь, от которого работает сервис, обычно dirsrv:dirsrv: chown dirsrv:dirsrv /etc/dirsrv/slapd-ldap01/schema/60samba.ldif.)
2. Перезапустите инстанс, чтобы 389ds подхватил новую схему:bash
dsctl ldap01 restart
Use code with caution.
3. Проверьте через dsconf, что класс и атрибут появились в схеме:bash
dsconf ldap01 schema objectclasses query sambaSamAccount
Use code with caution.

2. Обязательные поля (MUST)

Класс sambaSamAccount является вспомогательным (AUXILIARY), поэтому он просто добавляется в список objectClass существующего пользователя (inetOrgPerson / posixAccount).
По определению схемы Samba 3.0 у класса sambaSamAccount всего два обязательных поля (MUST):
• uid — логин пользователя (у вас он уже есть в учётной записи).
• sambaSID — уникальный идентификатор безопасности (SID) пользователя в формате S-1-5-21-<домен>-<RID>. Если Samba-домена у вас нет и поле нужно только для PacketFence, можно сгенерировать любой валидный префикс домена и подставлять уникальный RID (например, на основе uidNumber: S-1-5-21-1000000000-2000000000-3000000000-1001).
Все остальные атрибуты класса являются необязательными (MAY), включая нужный вам:
• sambaNTPassword — 32-символьная hex-строка в верхнем регистре (MD4 от пароля в кодировке UTF-16LE).

3. Пример LDIF для добавления к пользователю

ldif
dn: uid=ivanov_mm,ou=People,dc=company,dc=internal
changetype: modify
add: objectClass
objectClass: sambaSamAccount
-
add: sambaSID
sambaSID: S-1-5-21-1234567890-1234567890-1234567890-1001
-
add: sambaNTPassword
sambaNTPassword: 8846F7EAEE8FB117AD06BDD830B7586C
Use code with caution.
Важно: 389 Directory Server по умолчанию не вычисляет sambaNTPassword автоматически при смене обычного userPassword. Если пользователи меняют пароли сами, вам понадобится внешний инструмент (например, Self Service Password) или скрипт при заведении/сбросе пароля, который будет обновлять оба атрибута одновременно. Также не забудьте настроить в 389ds ACI, чтобы читать sambaNTPassword могла только сервисная учётная запись PacketFence (и не могли обычные пользователи или анонимы).



## Dockerfile
### Minimal
```
ARG ALMA_VERSION=10-minimal
FROM almalinux:${ALMA_VERSION}

ARG DS_VERSION=3.3.*

# Обновляем базовые пакеты и ставим 389-ds-base (ветка 3.3.*) со всеми зависимостями, без документации
RUN microdnf -y update && \
    microdnf -y install --nodocs "389-ds-base-${DS_VERSION}" && \
    microdnf clean all && \
    rm -rf /var/cache/yum /var/cache/dnf /var/log/* && \
    rpm -q 389-ds-base

# Каталог постоянного хранения
RUN mkdir -p /data/config /data/db /data/bak /data/ldif /data/logs /data/run /data/tls/ca \
    && rm -rf /etc/dirsrv/slapd-localhost \
    && ln -s /data/config /etc/dirsrv/slapd-localhost \
    && chown -R dirsrv:dirsrv /data

# Непривилегированные порты внутри контейнера (LDAP и LDAPS)
EXPOSE 3389 3636

# Базовые параметры рантайма
ENV DS_STARTUP_TIMEOUT=60

VOLUME ["/data"]

# Проверка готовности инстанса
HEALTHCHECK --start-period=5m --timeout=5s --interval=5s --retries=3 \
    CMD /usr/libexec/dirsrv/dscontainer -H

ENTRYPOINT ["/bin/bash", "-c", "unset DS_DM_PASSWORD DS_DM_PASSWORD_FILE && exec /usr/libexec/dirsrv/dscontainer -r"]
```
### Standard
```
ARG ALMA_VERSION=10
FROM almalinux:${ALMA_VERSION}

ARG DS_VERSION=3.3.*

# Обновляем систему и ставим 389-ds-base (ветка 3.3.*) со всеми зависимостями, без документации
RUN dnf -y update && \
    dnf -y install --nodocs "389-ds-base-${DS_VERSION}" && \
    dnf clean all && \
    rm -rf /var/cache/dnf /var/log/* && \
    rpm -q 389-ds-base

# Каталог постоянного хранения
RUN mkdir -p /data/config /data/db /data/bak /data/ldif /data/logs /data/run /data/tls/ca \
    && rm -rf /etc/dirsrv/slapd-localhost \
    && ln -s /data/config /etc/dirsrv/slapd-localhost \
    && chown -R dirsrv:dirsrv /data

# Непривилегированные порты внутри контейнера (LDAP и LDAPS)
EXPOSE 3389 3636

# Базовые параметры рантайма
ENV DS_STARTUP_TIMEOUT=60

VOLUME ["/data"]

# Проверка готовности инстанса
HEALTHCHECK --start-period=5m --timeout=5s --interval=5s --retries=3 \
    CMD /usr/libexec/dirsrv/dscontainer -H

ENTRYPOINT ["/bin/bash", "-c", "unset DS_DM_PASSWORD DS_DM_PASSWORD_FILE && exec /usr/libexec/dirsrv/dscontainer -r"]
```

### docker build
```
docker build --no-cache -f Dockerfile.minimal -t almalinux10-389ds:3.3-minimal .
docker build --no-cache -f Dockerfile.standard -t almalinux10-389ds:3.3-standard .
docker images almalinux10-389ds
```
### Сравнение
| IMAGE | ID | DISK USAGE | CONTENT SIZE | EXTRA |
| :--- | :--- | :--- | :--- | :--- |
| `almalinux10-389ds:3.3-minimal` | `5693a796c953` | 553MB | 141MB | |
| `almalinux10-389ds:3.3-standard` | `3e4ec72cf108` | 680MB | 174MB | |
```
docker build \
  --build-arg HTTP_PROXY="http://proxy_ip:port" \
  --build-arg HTTPS_PROXY="http://proxy_ip:port" \
  --build-arg http_proxy="http://proxy_ip:port" \
  --build-arg https_proxy="http://proxy_ip:port" \
  --build-arg NO_PROXY="localhost,127.0.0.1" \
  -t my-389ds:latest .
```

## Docker-compose
```
services:
  389ds:
    image: almalinux10-389ds:3.3-minimal
    container_name: 389ds-master-node
    hostname: ldap01.company.internal
    restart: unless-stopped
    ports:
      - "389:3389"
      - "636:3636"
    environment:
      DS_STARTUP_TIMEOUT: "60"
    volumes:
      # Именованный Docker volume для базы LMDB, конфигов (dse.ldif) и логов
      - 389ds_data:/data
      # Именованный Docker volume на будущее для внешних TLS-сертификатов
      - 389ds_certs:/certs:ro
      - ./ldif:/ldif:ro

volumes:
  389ds_data:
  389ds_certs:
```

```
docker compose up -d && docker logs -f 389ds-node
docker exec -it 389ds-node dsctl localhost healthcheck
```

```
1 Issue found!  Generating report ...


[1] DS Lint Error: DSTHPLE0001
--------------------------------------------------------------------------------
Severity: Medium
Check: tunables:transparent_huge_pages
Affects:
 -- Possible Performance Impact

Details:
-----------
Transparent Huge Pages are enabled. This can lead to an unexpected memory
consumption, especially when using large caches.


Resolution:
-----------
Disable Transparent Huge Pages.
System-wide at boot:
Add "transparent_hugepage=never" to the list of kernel boot parameters.

System-wide at runtime:
# echo "never" > /sys/kernel/mm/transparent_hugepage/enabled
# echo "never" > /sys/kernel/mm/transparent_hugepage/defrag

Per instance (for the versions of 389 Directory Server that support it):
Edit dirsrv unit file:
# systemctl edit dirsrv@instance_name

And uncomment the following lines:
[Service]
Environment=THP_DISABLE=1



===== End Of Report (1 Issue found) =====
```

```
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag
```

## Удалить pwd Directory Manager
docker stop 389ds-node

vim /var/lib/docker/volumes/389ds-project_389ds_data/_data/config/dse.ldif
```
nsslapd-rootpw:
```
docker exec -it 389ds-node dsconf localhost config get nsslapd-rootpw
```
nsslapd-rootpw:
```

## Статус безопасности сборки 389 Directory Server (3.3.0-7.el10_3)

В контейнере используется пропатченный пакет 389-ds-base-3.3.0-7.el10_3.x86_64 (базовая сборка B2026.348 от 14.12.2026 с бэкпортом патчей безопасности от 16.12.2026 по бюллетеню Red Hat RHSA-2026:116552).

Закрытые уязвимости

• CVE-2026-137554 (CVSS 9.8): обход авторизации в cn=dynamiccertificates (модификация trust store без аутентификации). Исправлена в релизе -7.
• CVE-2026-115422 (CVSS 9.8): утечка защищённых атрибутов через метаданные VLV до проверки прав. Закрыта в патче от 01.12.2026.
• CVE-2026-18663: ошибка double-free до аутентификации в механизме Session Tracking. Исправлена в релизе -7.

Проверка версии в контейнере
```
$ docker exec 389ds-node ns-slapd -v
389 Project
389-Directory/3.3.0 B2026.348.0000
```
```
$ docker exec 389ds-node rpm -q 389-ds-base
389-ds-base-3.3.0-7.el10_3.x86_64
```

```
docker exec 389ds-node rpm -q --changelog 389-ds-base | head -n 80
* Mon Dec 14 2026 Viktor Ashirov <vashirov@redhat.com> - 3.3.0-7
- Bump version to 3.3.0-7
- Resolves: RHEL-307206 - server crashes when the Retro Changelog plugin is
  re-enabled [rhel-10.3.z]
- Resolves: RHEL-319744 - EMBARGOED CVE-2026-137554 389-ds-base: 389-ds-
  base: dynamic-certificate backend allows unauthenticated modification of
  the NSS certificate trust store [rhel-10.3.z]
- Resolves: RHEL-324365 - CVE-2026-18663 389-ds-base: 389-ds-base: pre-
  authentication double-free in get_ldapmessage_controls_ext() via critical
  Session Tracking control [rhel-10.3]

* Wed Nov 18 2026 Viktor Ashirov <vashirov@redhat.com> - 3.3.0-6
- Bump version to 3.3.0-6
- Resolves: RHEL-255656 - CVE-2026-86345 389-ds-base: 389-ds-base: StartTLS
  plaintext-buffer retention allows on-path attacker to forge an LDAP
  client's authentication result [rhel-10.3.z]
- Resolves: RHEL-255673 - CVE-2026-86344 389-ds-base: 389-ds-base:
  unauthenticated worker-thread-pool exhaustion via completed-operation-
  then-incomplete-PDU connection requeue [rhel-10.3.z]
- Resolves: RHEL-267292 - dsEntryDN is being updated when nsslapd-return-
  original-entrydn is set to off [rhel-10.3.z]
- Resolves: RHEL-291688 - CVE-2026-115422 389-ds-base: 389-ds-base: VLV
  response metadata exposes protected LDAP attribute values [rhel-10.3.z]
- Resolves: RHEL-294262 - CVE-2026-118474 389-ds-base: 389-ds-base: Simple
  Paged Results control estimate discloses access-controlled and out-of-
  scope entry counts [rhel-10.3.z]
- Resolves: RHEL-294277 - CVE-2026-118472 389-ds-base: 389-ds-base: VLV
  byValue request with incompatible sort ordering rule triggers NULL
  pointer dereference [rhel-10.3.z]
- Resolves: RHEL-294308 - CVE-2026-118469 389-ds-base: 389-ds-base: VLV
  byIndex request with negative beforeCount triggers integer underflow and
  oversized memory allocation [rhel-10.3.z]
- Resolves: RHEL-296873 - CVE-2026-119584 389-ds-base: 389-ds-base: memory
  leaks in get_substring_filter() substring-filter parsing lead to
  unauthenticated remote denial of service [rhel-10.3.z]
- Resolves: RHEL-301449 - 389-ds-base: plugin loader scans entire cn=config
  subtree while check_plugin_path only validates cn=plugins,cn=config
```

