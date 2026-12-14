# QUIC

## Задача

QUIC — защищённый транспорт в UDP-датаграммах. Он объединяет transport setup с TLS 1.3 и предоставляет несколько независимо упорядоченных streams в одном соединении.

UDP здесь только носитель. Сам QUIC определяет connection IDs, streams, acknowledgments, loss detection и congestion control.

## Установление соединения

TLS 1.3 handshake messages устанавливают ключи и аутентифицируют peer; QUIC параллельно согласует transport parameters. Поэтому перед HTTP/3 **не должно быть TCP SYN**.

Реализация QUIC в user space позволяет развивать транспорт без изменения kernel TCP. Точный timing зависит от handshake state и resumption.

## Streams и head-of-line blocking

- Байты внутри каждого stream упорядочены.
- Потеря в одном stream не обязана задерживать доставку в независимом stream.
- Streams разделяют connection-level congestion control и пропускную способность пути.

QUIC уменьшает один вид cross-stream blocking по сравнению с единым TCP byte stream, но не устраняет перегрузку, задержку сервера или зависимость приложения от медленного stream.

## Migration и 0-RTT

Connection IDs позволяют узнать соединение после изменения адреса или порта. Новый путь проверяется по правилам QUIC; migration зависит от политики и реализации.

0-RTT возможен при подходящем resumed connection. Early data может быть replayed, поэтому его нельзя автоматически использовать для операций, небезопасных при повторном выполнении.

## HTTP/3 и дамп

HTTP/3 отображает HTTP semantics на QUIC streams. Методы, статусы и resource semantics остаются HTTP. Сетевой наблюдатель видит UDP endpoints и часть QUIC metadata, но большая часть содержимого защищена; HTTP status нельзя надёжно «прочитать» из случайного encrypted datagram.

## Источники

- [Сырой текст: QUIC](../_raw/protocols/quic.en.txt)
- [Сравнение QUIC и TCP](../_raw/guides/quic-vs-tcp.en.txt)
- [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000), [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001), [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114)
