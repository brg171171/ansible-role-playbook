# ansible-role-playbook
# Ansible: ClickHouse, Vector и LightHouse

Playbook разворачивает три сервиса на отдельных ВМ Debian 12 в Yandex Cloud. Vector читает учебный лог и отправляет записи в таблицу `logs.events` в ClickHouse. Nginx на узле LightHouse отдаёт интерфейс на порту 8080 и проксирует запросы к ClickHouse через `/clickhouse/`.

## Роли

| Узел inventory | Роль | Версия |
|---|---|---|
| ch01 | [ClickHouse, сторонняя роль](https://github.com/AlexeySetevoi/ansible-clickhouse/tree/1.13) | 1.13 |
| vec01 | [Vector](https://github.com/brg171171/vector-role/tree/1.0.2) | 1.0.2 |
| lh01 | [LightHouse](https://github.com/brg171171/lighthouse-role/tree/1.0.1) | 1.0.1 |

Точки входа: `site.yml` запускает все три play, `clickhouse.yml` содержит play для ClickHouse. Версии ролей закреплены в `requirements.yml`, состав групп описан в `prod.yml`, общие параметры находятся в `group_vars/all.yml`.

## Подготовка стенда

На управляющей машине нужны Ansible, Git, SSH-клиент и, для проверки стиля, ansible-lint. Для загрузки ролей по SSH-ссылкам из requirements.yml нужен настроенный доступ к GitHub. На ВМ используется пользователь `yc-user` с доступом по ключу и sudo без пароля.

Подставьте адреса своего стенда в той же оболочке, где будете запускать Ansible:

```bash
export CH_HOST='<публичный IPv4 ClickHouse>'
export VECTOR_HOST='<публичный IPv4 Vector>'
export CH_PRIVATE_IP='<внутренний IPv4 ClickHouse>'
export VECTOR_PRIVATE_IP='<внутренний IPv4 Vector>'
export LH_PRIVATE_IP='<внутренний IPv4 LightHouse>'
```

Для ch01 и vec01 разрешите TCP/22 от внешнего IP управляющей машины. Для lh01 inventory использует внутренний адрес и ProxyJump через ch01: разрешите входящий TCP/22 от внутреннего IP ch01 (/32). Оставьте это правило на время всех прогонов. Копировать закрытый ключ на ch01 не нужно. Разрешите Vector и LightHouse обращаться к TCP/8123 на внутреннем адресе ClickHouse. Для встроенной проверки страницы LightHouse открывать TCP/8080 в интернет не требуется.

## Запуск

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
ansible -i prod.yml all -m ansible.builtin.ping
ansible-playbook -i prod.yml site.yml --syntax-check
ansible-lint --nocolor --exclude roles/clickhouse/ -- site.yml clickhouse.yml
ansible-playbook -i prod.yml site.yml --diff
# Повторный запуск для проверки идемпотентности:
ansible-playbook -i prod.yml site.yml --diff
```

Из lint исключён только каталог скачанной сторонней роли ClickHouse. Собственный play для ClickHouse и обе собственные роли входят в проверку.

## Результаты проверки в Yandex Cloud

Службы ClickHouse и Vector вернули `active`. Таблица `logs.events` существует; запрос на ch01 нашёл одно тестовое событие `ansible-lab-ready`. На lh01 прошли проверки страницы LightHouse и запроса `SELECT 1` через Nginx. После переустановки закреплённых версий ролей полный повторный запуск завершился без изменений:

```text
ch01  : ok=28  changed=0  unreachable=0  failed=0  skipped=11  rescued=0  ignored=0
lh01  : ok=13  changed=0  unreachable=0  failed=0  skipped=0   rescued=0  ignored=0
vec01 : ok=9   changed=0  unreachable=0  failed=0  skipped=0   rescued=0  ignored=0
```

