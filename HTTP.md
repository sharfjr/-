# HTTP

## Задача

Hypertext Transfer Protocol задаёт семантику запросов и ответов при обмене веб-ресурсами. Метод, request target, поля и статус описывают прикладной обмен; конкретный транспорт зависит от версии HTTP.

## Запрос

HTTP request содержит method, request target, fields и иногда content.

- **GET** обычно запрашивает representation.
- **POST** обычно передаёт содержимое для обработки.
- Другие методы выражают иную семантику.

Метод сам по себе не гарантирует поведение: сервер должен реализовать соответствующий application contract.

Headers несут metadata о содержимом, negotiation, caching, authentication и connection context. Request line или pseudo-fields нужно читать вместе с authority и path: правильные DNS и TCP ещё не доказывают попадание на нужный virtual host.

## Ответ и кеш

Status code сообщает результат на HTTP-уровне:

- 2xx не гарантирует успешное завершение бизнес-операции;
- 4xx и 5xx описывают client-side и server-side HTTP outcomes;
- body и application contract дают остальной смысл;
- 404 — HTTP-статус отсутствующего representation, не DNS NXDOMAIN.

Caching зависит от method, status, cache directives, validators и freshness. Cached response может быть выдан без нового обращения к origin. При stale content сначала исследуют cache headers и intermediaries.

## Одна семантика — разные транспорты

| Версия | Framing / транспорт |
|---|---|
| HTTP/1.1 | Текстовый start line и headers, connection rules |
| HTTP/2 | Binary frames и multiplexed streams, обычно TCP + TLS |
| HTTP/3 | HTTP semantics поверх QUIC streams |

Без TLS decryption захват может показать TCP/QUIC connection, но не содержимое запроса.

## Связи

[DNS](../02_Сетевой_уровень/DNS.md) → [TCP](../03_Транспортный_уровень/TCP.md) → [TLS](../05_Доступ_и_безопасность/TLS.md) → HTTP; альтернатива: [QUIC](../03_Транспортный_уровень/QUIC.md) → HTTP/3. См. [сквозной packet flow](../06_Сценарии/HTTPS_packet_flow.md).

## Источники

- [Сырой текст: HTTP](../_raw/protocols/http.en.txt)
- [Русские шаги HTTP](../_raw/interactive/http/)
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110), [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112)
