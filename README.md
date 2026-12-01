## ДЗ "Работа с roles" Борис Горелик

Playbook разворачивает три сервиса на отдельных ВМ Debian 12 в Yandex Cloud. Vector читает учебный лог и отправляет записи в таблицу `logs.events` в ClickHouse. Nginx на узле LightHouse отдаёт интерфейс на порту 8080 и проксирует запросы к ClickHouse через `/clickhouse/`.

### Роли

| Узел inventory | Роль | Версия |
|---|---|---|
| ch01 | [ClickHouse, сторонняя роль](https://github.com/AlexeySetevoi/ansible-clickhouse/tree/1.13) | 1.13 |
| vec01 | [Vector](https://github.com/brg171171/vector-role/tree/1.0.2) | 1.0.2 |
| lh01 | [LightHouse](https://github.com/brg171171/lighthouse-role/tree/1.0.1) | 1.0.1 |

Точки входа: `site.yml` запускает все три play, `clickhouse.yml` содержит play для ClickHouse. Версии ролей закреплены в `requirements.yml`, состав групп описан в `prod.yml`, общие параметры находятся в `group_vars/all.yml`.


### Результаты проверки в Yandex Cloud

Службы ClickHouse и Vector вернули `active`. Таблица `logs.events` существует; запрос на ch01 нашёл одно тестовое событие `ansible-lab-ready`. На lh01 прошли проверки страницы LightHouse и запроса через Nginx. После переустановки закреплённых версий ролей полный повторный запуск завершился без изменений:

![](./Снимок2_0.png)
![](./Снимок2_1.png)
![](./Снимок2_2.png)
![](./Снимок2_3.png)
![](./Снимок2_4.png)
![](./Снимок2_5.png)
