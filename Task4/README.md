![](./img/1.png)

### osago-aggregator
Имеет собственное хранилище: Postgres

API между core-app и osago-aggregator:
Асинхронное. Core-app собирает у себя локальную базу данных по ОСАГО.

В Core-app придется добавить 2 ручки для работы с ОСАГО.

Использовал бы все паттерны: Rate Limiting, Circuit Breaker, Retry, Timeout. Как при работе с osago-aggregator. Так же и внутри core-app и osago-aggregatro при асинхроном взаимодействии бы использовал Transactional Inbox/Outbox чтобы не потерять данные.
В схеме не смог отобразить иконками, так как на сайте diagrams.net не подгружаются иконки паттернов(в отличии от первых 2 паков иконок яндекса)

![](./img/2.png)