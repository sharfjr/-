# Modbus

## Задача

Modbus задаёт request/response messages для промышленных устройств. Modbus TCP переносит их через TCP с дополнительным **MBAP header**.

## Function code и данные

Request идентифицирует unit, function и function-specific data: starting address, quantity или write value. Server возвращает нормальный response или exception response.

Модель данных различает:

- coils и discrete inputs — битовые значения;
- input registers и holding registers — 16-битные значения.

Engineering meaning, scaling, units и диапазоны задаёт документация устройства. Human label вроде 40001 может соответствовать zero-based protocol address, но соглашение нужно сверять с vendor manual. Для широких значений порядок байтов/регистров также может быть vendor-specific.

## MBAP в Modbus TCP

```text
Transaction ID | Protocol ID | Length | Unit ID | Function code + data
```

- Transaction ID связывает запрос и ответ.
- Protocol ID для Modbus равен нулю.
- Length помогает восстановить границу сообщения.
- Unit ID может выбирать downstream serial unit через gateway.

TCP несёт байтовый поток, а не Modbus message boundaries. Сначала reassemble TCP stream, затем читать MBAP length; один TCP segment не обязан равняться одному Modbus message.

## Учебный пример чтения

```text
00 2A  00 00  00 06  01  03  00 64  00 02
| TID | PID | Length | UID | FC | Start | Qty |
```

Это illustrative read двух holding registers с protocol address 100 у unit 1, function 03. Exception к функции 03 имеет function 83 в hexadecimal и отдельный exception code.

## Безопасность и эксплуатация

- Protocol response не доказывает физическое выполнение действия.
- Classic Modbus/TCP не добавляет user authentication и confidentiality.
- Нужны segmentation, access controls и осторожность с write functions.
- Modbus Security — другой deployment с TLS и X.509; ему назначен system port 802, обычный Modbus TCP ассоциируется с 502.
- Не отправлять test writes на production controller.

## Источник

- [Сырой текст: Modbus](../_raw/protocols/modbus.en.txt)
- [Modbus Specifications](https://www.modbus.org/specs.php)
