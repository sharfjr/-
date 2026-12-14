# WebSocket

## Задача

WebSocket начинается с HTTP opening handshake, затем создаёт постоянный двунаправленный frame channel. Это не повторяющийся HTTP polling.

## Opening handshake

Клиент отправляет HTTP request с Upgrade и Connection headers и WebSocket key. Сервер, принимающий переход, возвращает switching-protocols response с вычисленным accept value. Без корректного ответа opening handshake не завершён.

Request может содержать Origin, subprotocols и extensions. Reverse proxy должен сохранять upgrade behavior: иначе клиент получит обычный HTTP response даже при поддержке WebSocket на origin.

## Frames

После upgrade стороны обмениваются frames с opcode, payload length и control bits:

- text и binary — данные;
- continuation — продолжение fragmented message;
- Ping/Pong — liveness;
- Close — начало shutdown.

Client-to-server frames маскируются по требованиям протокола. Одно сообщение может занимать несколько frames, поэтому отдельный frame не всегда является законченным прикладным сообщением.

## `ws`, `wss` и диагностика

`ws` не добавляет TLS, `wss` защищает соединение через TLS. При обрыве real-time session исследуют upgrade status, proxy timeouts, Ping/Pong и Close frames.

## Связи

[HTTP](HTTP.md) · [HTTPS](HTTPS.md) · [Reverse Proxy](Прокси.md) · [TCP](../03_Транспортный_уровень/TCP.md)

## Источник

- [Сырой текст: WebSocket](../_raw/protocols/websocket.en.txt)
- [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)
