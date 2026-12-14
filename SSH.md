# SSH

## Задача

Secure Shell защищает remote terminal, exec, subsystems и forwarding через encrypted transport. Key exchange, server identity и user authentication — разные проверки.

## Этапы

1. Стороны обмениваются identification strings.
2. Согласуют algorithms для key exchange, encryption, integrity и compression.
3. Key exchange создаёт session keys и предъявляет server host key.
4. Клиент проверяет, тот ли это сервер.
5. Пользователь проходит authentication, например public key или password.
6. Внутри protected connection открываются logical channels.

Неизвестный или изменившийся host key нужно сверять с доверенным источником оператора, а не принимать автоматически. Успешный encrypted transport не доказывает, что host key был принят осознанно.

## Два вопроса идентичности

- **Server host authentication:** к какому серверу подключился клиент?
- **User authentication:** имеет ли этот пользователь право войти?

После шифрования сетевой дамп ограничен; отличие rejected key, account restriction и authorization rule обычно требует server logs.

## Channels

Одно SSH-соединение multiplexing'ом несёт shell, exec, port forwarding и другие subsystems. Один TCP connection не равен одной terminal session. Forwarding защищает трафик между заданными endpoints, но правила и конечные точки остаются частью безопасности.

## Источник

- [Сырой текст: SSH](../_raw/protocols/ssh.en.txt)
- [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251)
