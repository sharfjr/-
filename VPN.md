# WireGuard и IPsec

## Общая задача и разные модели

Оба механизма защищают IP-трафик через недоверенную сеть, но управление peer identity, policy и состоянием различается.

| Свойство | WireGuard | IPsec |
|---|---|---|
| Идентичность | Configured peer public keys | Аутентификация IKEv2, identities/certificates по deployment |
| Политика | AllowedIPs + OS routing | SPD selectors + directional SAs |
| Носитель | UDP | ESP/AH; IKEv2; NAT-T через UDP |
| Состояние | Handshake → fresh session keys | IKE SA + Child SAs и rekey |
| Внутренний трафик | Encrypted IP packets | Original IP payload или packet, по mode |

## WireGuard

Interface имеет private/public keys, peer настраивается с public key другой стороны. Endpoint — текущее сетевое место, а не identity. Authenticated packets с нового source могут обновить endpoint и поддержать roaming.

### AllowedIPs

Для outgoing prefixes выбирают peer; для incoming ограничивают принимаемые inner source addresses. Существуют две проверки:

1. OS route должен направить пакет в WireGuard interface.
2. AllowedIPs должен выбрать peer и разрешить source.

Handshake доказывает authenticated exchange, но не маршрут inner packet, remote acceptance или application success. Split tunnel может включать только private subnet; full tunnel для обоих семейств обычно включает `0.0.0.0/0` и `::/0`.

Внешний дамп показывает outer IP, UDP ports, timing, sizes и тип handshake/transport packet, но не inner DNS или HTTP. PersistentKeepalive полезен для конкретной NAT-задачи, а не обязателен каждому peer.

## IPsec

### Policy и SA

SPD выбирает protect, bypass или discard по addresses, protocol, ports и порядку правил. SA — направленное состояние с SPI, algorithms, keys, sequence и lifetime. Для обратного направления нужна соответствующая SA.

### Modes

- **Transport:** защищает payload после original IP header, сохраняя outer routing header.
- **Tunnel:** вкладывает original IP packet в новый outer IP packet; удобен gateway-to-network.

### ESP, AH и IKEv2

ESP может обеспечивать confidentiality, integrity и origin authentication; AH не шифрует payload. Native ESP — IP protocol 50, AH — 51. Видимый ESP не раскрывает приложение.

IKEv2 аутентифицирует peers и согласует IKE SA и Child SAs. Успешный IKE не доказывает установку правильных selectors или прохождение ESP.

NAT traversal по RFC 3948 оборачивает ESP в UDP, часто UDP 4500. UDP/4500 — подсказка о формате, а не обычное UDP-приложение.

## Диагностика

Разделять peer reachability, negotiation, policy/routes, data plane и обратный путь. Всегда указывать, где снят дамп: before encapsulation, между gateways или after decapsulation.

## Источники

- [WireGuard](../_raw/protocols/wireguard.en.txt) · [IPsec](../_raw/protocols/ipsec.en.txt)
- [WireGuard Protocol](https://www.wireguard.com/protocol/) · [RFC 4301](https://www.rfc-editor.org/rfc/rfc4301) · [RFC 7296](https://www.rfc-editor.org/rfc/rfc7296) · [RFC 3948](https://www.rfc-editor.org/rfc/rfc3948)
