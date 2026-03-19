### Ansible OpenLDAP-сервер

Для первичной установки и настройки 

### Структура

- `ansible/inventory.yml` - инвентарный файл
- `ansible/ansible.cfg` - настройки Ansible
- `ansible/site.yml` - основной playbook
- `ansible/roles/openldap` - роль установки и настройки OpenLDAP
- `ansible/collections/reauiremetns.yml` - коллекции для работы playbook

### Требования

- Установленный `ansible` 
- Коллекция `community.general` (используется модуль `ldap_entry`)

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

- Целевая ОС - Ubuntu LTS 

### Что делает плейбук

- Устанавливает пакеты `slapd` и `ldap-utils`.
- Настраивает `slapd` через `debconf` (домен, организация, пароль admin)
- Гарантирует, что служба `slapd` включена и запущена
- Создаёт базовые OU:
  - `ou=people,{{ ldap_base_dn }}`
  - `ou=groups,{{ ldap_base_dn }}`
- Создаёт указанных пользователей (`ldap_users`) и группы (`ldap_groups`) в LDAP

### Переменные

Базовые значения/структура переменных находятся в:

- `ansible/roles/openldap/defaults/main.yml`
- `ansible/roles/openldap/vars/main.yml`

Боевые значения для группы `ldap_servers` задаются в:

- `ansible/group_vars/ldap_servers/main.yml` - нечувствительные переменные
- `ansible/group_vars/ldap_servers/vault.yml` - чувствительные переменные (должен быть зашифрован `ansible-vault`)

Пример содержимого `ansible/group_vars/ldap_servers/main.yml`:

```yaml
ldap_domain: "example.com"
ldap_organization: "Example Org"

# Алиасы на vault-переменные из vault.yml
ldap_admin_password: "{{ ldap_admin_password_vault }}"
ldap_user_password_hashes: "{{ ldap_user_password_hashes_vault }}"

ldap_users:
  - uid: "user1"
    cn: "User One"
    sn: "One"
    password_hash: "{{ ldap_user_password_hashes.user1 }}"
    uid_number: 10001
    gid_number: 10001
  - uid: "user2"
    cn: "User Two"
    sn: "Two"
    password_hash: "{{ ldap_user_password_hashes.user2 }}"
    uid_number: 10002
    gid_number: 10002

ldap_groups:
  - cn: "admins"
    gid_number: 20001
    members:
      - "user1"
  - cn: "developers"
    gid_number: 20002
    members:
      - "user2"
```

Файл `ansible/group_vars/ldap_servers/vault.yml` должен быть зашифрован `ansible-vault` и содержать:

```yaml
ldap_admin_password_vault: "<vault-secret>"   # admin password для debconf

ldap_user_password_hashes_vault:
  user1: "<{SSHA}...>"                   # password_hash для uid=user1
  user2: "<{SSHA}...>"                   # password_hash для uid=user2

```

Чтобы получить `password_hash` используйте:

```bash
slappasswd -s '<PASSWORD>' -h '{SSHA}'
```

### Запуск

Перейдите в директорию `ansible`:

```bash
cd ansible
```

Перед запуском подготовьте `ansible-vault`:

```bash
export ANSIBLE_VAULT_PASSWORD_FILE="./.vault_pass"
```

Файл `./.vault_pass` - это текстовый файл, который содержит **пароль vault одной строкой**. Ansible использует его через `--vault-password-file` чтобы расшифровать `ansible/group_vars/ldap_servers/vault.yml`

Пример подготовки:

```bash
vi .vault_pass # придумать пароль
chmod 600 .vault_pass
```

Файл `./.vault_pass` должен быть **локальным** и не коммититься в репозиторий 

1. Заполните значения в `group_vars/ldap_servers/vault.yml` (`ldap_admin_password_vault` и `ldap_user_password_hashes_vault`).
2. Зашифруйте файл:

```bash
ansible-vault encrypt group_vars/ldap_servers/vault.yml --vault-password-file "$ANSIBLE_VAULT_PASSWORD_FILE"
```

Проверка, что всё отработает корректно (dry run):

```bash
ansible-playbook site.yml --check --diff --vault-password-file "$ANSIBLE_VAULT_PASSWORD_FILE"
```

Запуск плейбука:

```bash
ansible-playbook site.yml --ask-become-pass --vault-password-file "$ANSIBLE_VAULT_PASSWORD_FILE"
```

### Проверка результата

После развёртывания (на целевой машине):

```bash
ldapsearch -x -H ldap://127.0.0.1 -D "cn=admin,dc=example,dc=com" -W -b "dc=example,dc=com"
```

Проверьте наличие:

- OU `people` и `groups`
- Пользователей `user1` и `user2`
- Групп `admins` и `developers` с соответствующими членами

### Результат

```bash
ilyamak04@ilyamak04-machine:~/Desktop/pr/my/test-uno-soft/ansible$ ldapsearch -x -H ldap://127.0.0.1 -D "cn=admin,dc=example,dc=com" -W -b "dc=example,dc=com"
Enter LDAP Password: 
# extended LDIF
#
# LDAPv3
# base <dc=example,dc=com> with scope subtree
# filter: (objectclass=*)
# requesting: ALL
#

# example.com
dn: dc=example,dc=com
objectClass: top
objectClass: dcObject
objectClass: organization
o: nodomain
dc: example

# people, example.com
dn: ou=people,dc=example,dc=com
ou: people
objectClass: top
objectClass: organizationalUnit

# groups, example.com
dn: ou=groups,dc=example,dc=com
ou: groups
objectClass: top
objectClass: organizationalUnit

# admins, groups, example.com
dn: cn=admins,ou=groups,dc=example,dc=com
cn: admins
gidNumber: 20001
memberUid: user1
objectClass: top
objectClass: posixGroup

# developers, groups, example.com
dn: cn=developers,ou=groups,dc=example,dc=com
cn: developers
gidNumber: 20002
memberUid: user2
objectClass: top
objectClass: posixGroup

# user1, people, example.com
dn: uid=user1,ou=people,dc=example,dc=com
cn: User One
sn: One
uid: user1
uidNumber: 10001
gidNumber: 10001
homeDirectory: /home/user1
loginShell: /bin/bash
userPassword:: e1NTSEF9QXk1M1JhL2dUR2dOSVhiei9aeUNKanh5anNSV1pxOWs=
objectClass: top
objectClass: inetOrgPerson
objectClass: posixAccount

# user2, people, example.com
dn: uid=user2,ou=people,dc=example,dc=com
cn: User Two
sn: Two
uid: user2
uidNumber: 10002
gidNumber: 10002
homeDirectory: /home/user2
loginShell: /bin/bash
userPassword:: e1NTSEF9WG1DMWVWYVZlYUFFYWYrVWlZbUZrSG9sT3AvaWgzdzE=
objectClass: top
objectClass: inetOrgPerson
objectClass: posixAccount

# search result
search: 2
result: 0 Success

# numResponses: 8
# numEntries: 7
```