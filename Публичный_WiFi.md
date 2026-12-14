# Публичный Wi-Fi: от подключения до интернета

## Сквозная цепочка

```mermaid
flowchart LR
    A[Wi-Fi association] --> B[DHCP / RA\nадрес, шлюз, DNS]
    B --> C[Captive-Portal option\nDHCPv4 114 / DHCPv6 / RA]
    C --> D[HTTPS GET к Captive Portal API]
    D --> E{captive?}
    E -->|true| F[User portal\nправила, login, оплата]
    F --> G[Enforcement меняет policy]
    G --> H[Повторный API query]
    H --> I{captive = false?}
    I -->|да| J[Обычный IP / DNS / HTTPS]
    E -->|false| J
```

## 1. Wireless link

Association и WPA3 authentication создают канал к access point. Они не назначают IP и не открывают внешние destinations.

## 2. Provisioning

DHCPv4, DHCPv6 и/или Router Advertisement передают конфигурацию. RFC 8910 позволяет включить Captive Portal API URI; в DHCPv4 это option 114. Это API endpoint, не обязательно страница входа.

## 3. Status API

Клиент выполняет HTTPS GET и запрашивает `application/captive+json`. Обязательное boolean-поле:

- `captive: true` — общие условия доступа ещё не выполнены;
- `captive: false` — API сообщает, что клиент больше не captive.

Optional fields могут указать user-portal URL и session limits. TLS identity API должна проверяться; без авторизованного endpoint access или keys сетевой дамп не покажет JSON.

## 4. User action и enforcement

Правила площадки — принятие условий, credentials или оплата — не стандартизируются API. После действия portal service должен инициировать изменение enforcement policy. Повторный query подтверждает `captive: false`.

Если страница сообщает success, а трафик заблокирован, сравнивают identity/address сессии в API и enforcement, IPv4/IPv6 provisioning, lease и кеш.

## Legacy probes

Старые клиенты и порталы используют известный HTTP endpoint или изменённый DNS/HTTP response для выявления captivity. Перехват HTTPS проблематичен из-за certificate чужого узла. CAPPORT проектируется, чтобы не подделывать unrelated DNS/HTTP responses. Видимый redirect говорит только об этом request path, а не обо всей архитектуре устройства.

## RADIUS не равен Captive Portal

RADIUS может участвовать в backend access control, но portal page, status API и RADIUS exchange — разные компоненты. Их коррелируют через logs или shared session identifier.

## Источники

- [Captive Portal guide](../_raw/protocols/captive-portal.en.txt)
- [Login flow](../_raw/guides/captive-portal-sign-in.en.txt)
- [RADIUS](../_raw/protocols/radius.en.txt)
