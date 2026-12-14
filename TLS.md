# TLS 1.3

## Задача

Transport Layer Security устанавливает ключи после handshake и защищает прикладные records между endpoints. Результат зависит от согласованных параметров и правильной проверки идентичности peer.

## Handshake

Клиент отправляет ClientHello с supported versions, cipher suites, extensions и key shares. Сервер выбирает параметры и key share, передаёт authentication information и завершает handshake. Точные flights зависят от опций и resumption.

TLS 1.3 использует отдельные derived secrets для handshake и application traffic. После handshake application data передаётся в encrypted records; дамп показывает размеры и timing, но не protected request.

## Certificate — только вместе с validation

Клиент проверяет:

- chain против trust store;
- запрошенное server name;
- validity;
- алгоритмы и policy.

Certificate в захвате не доказывает принятие клиентом. Trusted authority также не делает содержимое сайта безопасным. Ошибки trust chain, name mismatch, expiration и unsupported algorithm следует отличать от сбоя приложения после handshake.

## ALPN и границы

ALPN выбирает application protocol. TLS защищает HTTP, почту и другие протоколы. HTTPS — HTTP over TLS; HTTP/3 использует TLS integration в QUIC.

При TLS termination на reverse proxy существуют две trust boundaries: client ↔ proxy и proxy ↔ upstream. Их нельзя описывать как один end-to-end канал.

## Связи

[HTTPS](../04_Веб_и_приложения/HTTPS.md) · [TCP](../03_Транспортный_уровень/TCP.md) · [QUIC](../03_Транспортный_уровень/QUIC.md) · [SSH](SSH.md) — отдельная архитектура, не «TLS для shell».

## Источники

- [Сырой текст: TLS](../_raw/protocols/tls.en.txt)
- [Русский HTTPS TLS handshake](../_raw/interactive/https/step-04.ru.txt)
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
