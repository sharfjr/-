# UDP

## Задача

User Datagram Protocol переносит независимые датаграммы между приложениями. Он добавляет порты и checksum, но оставляет доставку, порядок и восстановление приложению или вышележащему протоколу.

## Заголовок

UDP header содержит:

- source port;
- destination port;
- length — заголовок и payload;
- checksum.

В отличие от TCP byte stream, UDP сохраняет границу каждой датаграммы для принимающего приложения. Правила checksum различаются для IPv4 и IPv6; ошибочная length или checksum может привести к отбрасыванию до передачи приложению.

## Чего нет в базовом UDP

- handshake;
- acknowledgments;
- retransmissions;
- ordering;
- congestion control.

Датаграмма может потеряться, продублироваться или прийти не по порядку. Ответ прикладного протокола не превращает UDP в connection-oriented transport.

## Порты — только подсказка

Familiar destination port помогает предположить приложение, но не доказывает его: сервис можно перенести, NAT может переписать порт, один порт способен нести разные протоколы в разных контекстах.

## Кто использует модель UDP

- [DNS](../02_Сетевой_уровень/DNS.md) — вопросы и ответы, возможен и TCP.
- [NTP](../02_Сетевой_уровень/NTP.md) — timestamps.
- [WebRTC](../04_Веб_и_приложения/WebRTC.md) — возможные media/data paths.
- [QUIC](QUIC.md) — добавляет надёжность, streams, security и congestion control поверх UDP.
- [WireGuard](../05_Доступ_и_безопасность/VPN.md) — зашифрованные IP-пакеты.

## Источник

- [Сырой текст: UDP](../_raw/protocols/udp.en.txt)
- [RFC 768](https://www.rfc-editor.org/rfc/rfc768)
