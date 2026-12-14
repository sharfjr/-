# HTTPS packet flow: от URL до ответа

## Сквозная модель

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant D as DNS resolver
    participant S as Web server
    U->>B: открыть https://www.example.com
    B->>D: A / AAAA www.example.com
    D-->>B: IP-адрес
    B->>S: TCP SYN → 443
    S-->>B: SYN-ACK
    B->>S: ACK
    B->>S: TLS ClientHello + key shares + SNI/ALPN
    S-->>B: ServerHello, параметры, certificate, зашифрованное handshake
    B->>S: Finished / protected handshake
    B->>S: TLS Application Data — HTTP request
    S-->>B: TLS Application Data — HTTP response
    B->>U: отображение representation
```

Каждая стрелка решает отдельную задачу. Ошибка на одной стадии не должна автоматически приписываться другой.

## Этап 1. Действие и DNS

Браузер отделяет scheme, hostname и path. Пакеты направляются по IP-адресам, поэтому при отсутствии пригодного кеша требуется DNS.

В учебной схеме:

- client — `192.168.1.10`;
- resolver — `8.8.8.8`;
- web server — `203.0.113.10`;
- A question — `www.example.com`.

Ответ DNS не подтверждает доступность сервера. Полный recursive path с root/TLD/authoritative см. в [DNS](../02_Сетевой_уровень/DNS.md).

## Этап 2. TCP

Для HTTPS over TCP client открывает соединение к порту 443:

```text
SYN → SYN-ACK → ACK
```

Sequence/ACK синхронизируют byte streams. После этого ещё нет защищённого HTTP: TLS handshake только начинается.

## Этап 3. TLS

ClientHello в сохранённом шаге содержит `SNI=www.example.com`. Стороны согласуют параметры и ключи, сервер предъявляет certificate, клиент выполняет validation. Затем HTTP передаётся как TLS Application Data.

Наблюдатель видит endpoints, timing и record sizes, но не protected HTTP body без авторизованных ключей или endpoint access.

## Этап 4. HTTP и rendering

Метод, target, headers, status и representation остаются HTTP semantics. Browser разбирает HTML и может запросить дополнительные ресурсы. Persistent connection позволяет повторно использовать канал без нового полного открытия для каждого ресурса.

## Пример packet flow исходной HTTP-модели

Это версия **без TLS**, сохранённая непосредственно со снимка alpha-страницы. Она удобна тем, что показывает и request, и response. Времена и размеры иллюстративны.

| № | Время | Источник | Назначение | Протокол | Info | Размер |
|---:|---|---|---|---|---|---:|
| 1 | 0.000s | 192.168.1.10 | 8.8.8.8 | DNS | Standard query A www.example.com | 75 B |
| 2 | 0.012s | 8.8.8.8 | 192.168.1.10 | DNS | Standard query response A 203.0.113.10 | 91 B |
| 3 | 0.024s | 192.168.1.10 | 203.0.113.10 | TCP | 52344 → 80 [SYN] Seq=0 | 66 B |
| 4 | 0.041s | 203.0.113.10 | 192.168.1.10 | TCP | 80 → 52344 [SYN, ACK] Seq=0 Ack=1 | 66 B |
| 5 | 0.058s | 192.168.1.10 | 203.0.113.10 | TCP | 52344 → 80 [ACK] Seq=1 Ack=1 | 60 B |
| 6 | 0.058s | 192.168.1.10 | 203.0.113.10 | HTTP | GET / HTTP/1.1 | 484 B |
| 7 | 0.076s | 203.0.113.10 | 192.168.1.10 | HTTP | HTTP/1.1 200 OK (text/html), 9 segments | 12.8 KB |

В актуальной симуляции на официальном домене размеры HTTP request/response могут быть другими: это разные редакции учебной модели, а не противоречие протокола.

## Сохранённый HTTPS flow до запроса

| № | Протокол | Событие |
|---:|---|---|
| 1–2 | DNS | Query и response для `www.example.com` |
| 3–5 | TCP | SYN, SYN-ACK, ACK с destination port 443 |
| 6 | TLS 1.3 | ClientHello, SNI, 2 сегмента |
| 7 | TLS 1.3 | ServerHello + encrypted handshake, 3 сегмента |
| 8 | TLS 1.3 | Change Cipher Spec, encrypted Finished |
| 9 | TLS 1.3 | Application Data — HTTP request |

Последний rendering step актуального HTTPS-урока был закрыт Pro-overlay. Ответ выше показан как протокольная связь на основе открытого HTTPS-справочника, а не как выдуманная строка недоступной таблицы.

## Где искать сбой

| Последнее успешное событие | Следующая область проверки |
|---|---|
| Нет DNS response | Resolver, transport, record, policy |
| DNS есть, нет SYN-ACK | Route, firewall, listener, потерянный response |
| TCP ESTABLISHED | TLS parameters, certificate, SNI/ALPN |
| TLS handshake завершён | HTTP status/headers, proxy, application |
| HTTP 200 получен | Body, application contract, browser rendering |

## Источники

- [Alpha HTTP raw snapshot](../_raw/pages/legacy-alpha-http.en.md)
- [HTTPS step 4](../_raw/interactive/https/step-04.ru.txt) и [step 5](../_raw/interactive/https/step-05.ru.txt)
- [HTTPS guide](../_raw/protocols/https.en.txt) · [HTTP guide](../_raw/protocols/http.en.txt)
