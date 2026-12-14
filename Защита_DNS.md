# DNS over HTTPS и DNSSEC

## Разные угрозы

| Механизм | Что защищает | Чего не даёт |
|---|---|---|
| DoH / DoT | Канал client ↔ выбранный resolver от пассивного чтения | Не скрывает вопрос от resolver и не доказывает authenticity данных |
| DNSSEC | Origin authentication и integrity подписанных DNS-данных | Не шифрует query name и не проверяет репутацию сайта |

Их можно и часто нужно рассматривать вместе.

## DoH: DNS внутри HTTP

RFC 8484 представляет DNS question в HTTP exchange:

- POST помещает binary DNS wire message в body;
- GET передаёт base64url-encoded message в параметре `dns`;
- endpoint path задаётся конфигурацией, универсального пути нет.

Base64url — не encryption. HTTPS защищает соединение, но endpoint, TLS-terminating intermediary или локальный инструмент может записать URL. POST убирает вопрос из URL, но получатель всё равно видит body.

### Слои ошибок

- Неверный endpoint или proxy answer может дать HTTP 404 — это не NXDOMAIN.
- HTTP 415 может указывать на unsupported request format.
- HTTP 200 лишь переносит DNS message; внутри всё ещё может быть NXDOMAIN или resolver failure.
- Сначала нужны адрес DoH endpoint и trusted TLS; до их успеха DNS-ответа может не быть.

## DNSSEC: цепочка доверия

- **DNSKEY** публикует открытый ключ зоны.
- **RRSIG** подписывает resource-record set и содержит validity interval.
- **DS** в parent zone связывает delegation с ключом child zone.
- **NSEC/NSEC3** поддерживают authenticated denial of existence.

Validator идёт от trust anchor через DS/DNSKEY к ответу. Нельзя доверять DNSKEY только потому, что он присутствует в сообщении.

Состояния: **secure**, **insecure** (доказано отсутствие подписи), **bogus** (ожидаемая проверка сломана) и **indeterminate**. Unsigned zone и broken signed zone — разные ситуации; последняя может дать SERVFAIL.

AD flag зависит от доверия validating resolver. Подпись данных не означает, что каждый клиент сам провёл validation.

## Выбор конфигурации

Документировать следует resolver каждого важного приложения, место validation, политику provider и fallback. Silent fallback на unencrypted service может нарушить privacy requirement; полный запрет fallback может прервать доступ.

## Источники

- [DoH](../_raw/protocols/dns-over-https.en.txt) · [DNSSEC](../_raw/protocols/dnssec.en.txt) · [сравнение защит](../_raw/guides/dns-privacy-vs-dnssec.en.txt)
- [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484) · [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033)
