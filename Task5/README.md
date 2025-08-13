Типы: Client, Document, Relative.

Запросы:

client(id: ID!): Client — базовый.

clients(ids: [ID!]!): [Client]! — батч, чтобы не делать N запросов.

clientDocuments(clientId: ID!, first, after): DocumentConnection!

clientRelatives(clientId: ID!, first, after): RelativeConnection!

У клиента — вложенные поля documents(...) и relatives(...), чтобы выбирать ровно нужные данные в одном запросе.

Добален Relay-стиль пагинации (Connection, Edge, PageInfo) и счётчик totalCount.

Скалярные типы Date и DateTime (под ISO-8601) для дат документов.