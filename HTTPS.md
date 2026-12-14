# HTTPS

## Задача

HTTPS переносит HTTP через защищённый канал TLS. При корректной проверке certificate и hostname клиент получает конфиденциальность, целостность и аутентификацию сервера на участке между TLS endpoints.

## Последовательность

1. Разрешить имя через [DNS](../02_Сетевой_уровень/DNS.md).
2. Установить [TCP](../03_Транспортный_уровень/TCP.md) к серверу.
3. Выполнить [TLS](../05_Доступ_и_безопасность/TLS.md) handshake.
4. Проверить сертификат по trust store, имени, сроку и политике.
5. Передавать HTTP messages в protected records.

Само появление certificate в дампе не доказывает, что клиент принял его: validation выполняется на клиенте.

## ALPN

Application-Layer Protocol Negotiation позволяет клиенту предложить идентификаторы вроде HTTP/1.1 или h2, а серверу выбрать протокол. Поэтому два успешных HTTPS-подключения могут использовать разные версии HTTP.

HTTP/3 использует QUIC с собственной TLS integration, а не обычную цепочку HTTP → TLS → TCP.

## Что остаётся видимым

Наблюдатель может видеть endpoints, timing, размеры и часть handshake metadata, но не protected HTTP body без авторизованного decryption material. После TLS terminating proxy граница видимости меняется.

## Чего HTTPS не обещает

- истинность содержимого страницы;
- безвредность загруженного файла;
- правильность авторизации сервера;
- невидимость выбранного сервера для сети;
- успешность приложения после handshake.

Если TLS успешен, а запрос не работает, исследование переходит к HTTP status, headers, routing и application behavior.

## Источники

- [Сырой текст: HTTPS](../_raw/protocols/https.en.txt)
- [Русские шаги HTTPS](../_raw/interactive/https/)
- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
