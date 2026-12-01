# LightHouse для ClickHouse

Роль для Debian 12 с systemd устанавливает Nginx и статику LightHouse из закреплённого архива с проверкой SHA-256. Nginx слушает только loopback и передаёт запросы с /clickhouse/ на HTTP-интерфейс ClickHouse. Требуются sudo, доступ к пакетам Debian и архиву (или проверенный архив в кэше), а при реальном запуске также работающий ClickHouse.

## Подключение

Установите роль под именем lighthouse через requirements.yml. В playbook используйте:

```yaml
- name: Serve LightHouse
  hosts: lighthouse
  become: true
  gather_facts: false
  tags: [lighthouse]
  vars:
    lighthouse_clickhouse_host: "{{ clickhouse_endpoint_host }}"
    lighthouse_clickhouse_port: "{{ clickhouse_endpoint_port }}"
  roles:
    - role: lighthouse
```

## Параметры

- `lighthouse_clickhouse_host`: обязательный адрес ClickHouse, доступный с хоста Nginx.
- `lighthouse_clickhouse_port`: порт HTTP-интерфейса ClickHouse, по умолчанию 8123.
- `lighthouse_port`: порт Nginx на 127.0.0.1, по умолчанию 8080.
- `lighthouse_revision`, `lighthouse_sha256`: версия статики и контрольная сумма архива; менять вместе.

Роль предназначена для выделенной учебной ВМ и отключает стандартный сайт Debian. При обычном запуске проверяются заголовок страницы и результат SELECT 1 через прокси; при --check сетевые проверки сервиса пропускаются.
