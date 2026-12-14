# TCP против QUIC

| Свойство | TCP | QUIC |
|---|---|---|
| Носитель | IP | UDP |
| Модель данных | Один упорядоченный byte stream в каждом направлении | Несколько независимо упорядоченных streams |
| Начало | SYN → SYN-ACK → ACK | QUIC transport setup с интегрированным TLS 1.3 |
| Шифрование | Добавляется отдельно, например TLS | Встроено в транспортную архитектуру |
| Loss recovery | ACK, retransmission, congestion control | ACK, loss detection, congestion control на уровне QUIC |
| Межпотоковая блокировка | Пропущенные байты задерживают последующие в одном TCP stream | Потеря одного stream не обязана блокировать другой |
| Смена сети | Endpoint tuple меняется — обычно новое соединение | Connection IDs + path validation могут поддержать migration |
| Типичный HTTP | HTTP/1.1, HTTP/2 | HTTP/3 |

## Почему UDP не означает «ненадёжный QUIC»

UDP не предоставляет recovery, но QUIC добавляет собственные acknowledgments, loss detection и congestion control. Сравнивать нужно поведение транспорта целиком, а не только внешний UDP header.

## HTTP/2 и HTTP/3

HTTP/2 multiplexing работает поверх одного TCP connection. Потерянный TCP segment способен задержать последующие байты соединения, даже если они относятся к другому HTTP/2 stream. В HTTP/3 transport ordering организован по QUIC streams. Семантика 404, методов и ресурсов при этом не меняется.

## Как сравнивать честно

- Не считать только число пакетов: coalescing, MTU, ACK patterns и encryption меняют наблюдаемые размеры.
- Учитывать resumed/new connection, acceptance ранних данных и replay-риск 0-RTT.
- Для TCP смотреть SYN, options, byte ranges и cumulative ACK.
- Для QUIC — UDP endpoints, connection IDs, handshake state и packet timing; детали frames требуют endpoint telemetry или авторизованных keys.
- Сравнивать время первого полезного ответа приложения, а не утверждать, что один протокол всегда быстрее.

## Источник

- [Сырой текст сравнения](../_raw/guides/quic-vs-tcp.en.txt)
