# TCP

## Задача

Transmission Control Protocol создаёт упорядоченный байтовый поток с подтверждениями, повторной передачей, flow control и congestion control. Соединение начинается с синхронизации состояния и sequence numbers.

## Трёхстороннее рукопожатие

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, Seq=x
    S-->>C: SYN + ACK, Seq=y, Ack=x+1
    C->>S: ACK, Ack=y+1
    Note over C,S: ESTABLISHED
```

SYN занимает одну позицию sequence space, даже не неся прикладных байтов. Поэтому подтверждение — initial sequence number + 1. Классическая схема описывает успешный active open; потери, retransmissions, simultaneous open и точка захвата могут изменить видимый набор пакетов.

## Sequence и acknowledgment

- Sequence number обозначает **позицию байта**, а не постоянный номер пакета.
- Если сегмент несёт данные, его sequence относится к первому байту payload.
- ACK кумулятивен и обычно называет следующий ожидаемый байт **противоположного направления**.
- ACK 501 означает, что байты до 501, но не включая её, получены по порядку.
- SYN и FIN занимают sequence space.
- 32-битная арифметика sequence numbers работает modulo 2³²; анализаторы часто показывают развёрнутые значения.

## Options и receive window

В SYN могут быть MSS, window scaling, timestamps и SACK-permitted. Их следует сравнивать в обоих направлениях: предложение одной стороны не означает принятие другой.

Advertised receive window — flow-control сигнал получателя. Это не доступная bandwidth канала и не congestion window отправителя. Options могут отсутствовать или изменяться middleboxes без немедленного вывода о неисправности.

## Что происходит после handshake

TCP ESTABLISHED разрешает обмен байтами, но приложение может ещё вести собственные переговоры:

```text
TCP handshake → TLS handshake → HTTP request/response
```

Для HTTP/3 этой последовательности нет: QUIC работает поверх UDP и совмещает transport/TLS setup.

**TCP ACK подтверждает получение байтов TCP-реализацией, а не parsing, сохранение или выполнение операции приложением.**

## Ошибки открытия и закрытия

- Повтор SYN: клиент не увидел пригодного ответа до retransmission timer. Возможны потеря, фильтрация, unreachable host или потерянный ответ.
- RST может означать отсутствие listener у достижимого узла, но firewall способен изменить или подавить видимый результат.
- RST не равен graceful close через FIN и acknowledgments.
- Успешный handshake не предсказывает последующую проверку сертификата, авторизацию или обработку запроса.

## Чек-лист дампа

1. Сгруппировать пакеты по двум адресам и портам, разделить направления.
2. Сопоставить SYN x, SYN-ACK y/x+1 и ACK y+1.
3. Сравнить options и receive windows.
4. Считать байты payload, а не границы пакетов; сопоставить cumulative ACK.
5. Найти повторы sequence ranges — возможные retransmissions.
6. Определить первое сообщение приложения.
7. Учесть asymmetric routing, offload, firewall и место захвата.

## Источники

- [Сырой текст: TCP](../_raw/protocols/tcp.en.txt)
- [Русский шаг HTTP: TCP connection](../_raw/interactive/http/step-03.ru.txt)
- [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293), [RFC 7323](https://www.rfc-editor.org/rfc/rfc7323)
