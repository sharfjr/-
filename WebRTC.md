# WebRTC

## Задача

WebRTC поддерживает real-time audio, video и data exchange. Signaling, connectivity checks и media transport связаны, но являются отдельными частями сеанса.

## 1. Signaling

Peers обмениваются session descriptions и connectivity information через signaling channel. WebRTC не стандартизирует конкретный application signaling service: сайт или приложение выбирает способ доставки offer, answer и candidate updates.

SDP описывает media sections и параметры, но не доказывает создание сетевого пути.

## 2. ICE, STUN и TURN

- **ICE** собирает local и server-reflexive candidates и проверяет candidate pairs.
- **STUN** помогает узлу узнать, как он виден с позиции сервера.
- **TURN** ретранслирует трафик, если direct path недоступен или политика требует relay.

Успешный WebRTC-сеанс не обязательно является direct peer-to-peer. NAT, firewall, policy и доступность TURN определяют выбранный путь.

## 3. Media и data security

Media использует механизмы вроде DTLS-SRTP, data channels — SCTP over DTLS в стандартизованном стеке. Путь может включать UDP или relay; сетевой дамп обычно не раскрывает содержимое разговора.

## Если нет звука или видео

Проверять по отдельности:

1. завершение signaling;
2. обмен ICE candidates;
3. выбранную candidate pair;
4. reachability relay;
5. media counters.

## Источник

- [Сырой текст: WebRTC](../_raw/protocols/webrtc.en.txt)
- [RFC 8825](https://www.rfc-editor.org/rfc/rfc8825), [RFC 8831](https://www.rfc-editor.org/rfc/rfc8831)
