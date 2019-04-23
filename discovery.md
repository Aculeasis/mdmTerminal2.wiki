Терминал поддерживает автоматическое обнаружение через **SSDP** (multicast). Это позволяет автоматически находить терминалы в локальной сети не зная их IP.

## Обнаружение
- multicast группа: `239.255.255.250`. Как вариант можно использовать **broadcast** (не рекомендуется).
- port: `1900`

Пример коммуникации:
```
-> M-SEARCH * HTTP/1.1\r\nHost:239.255.255.250:1900\r\nST:mdmt2\r\nMan:"ssdp:discover"\r\nMX:1\r\n\r\n
<- HTTP/1.1 200 OK\r\n'CACHE-CONTROL:max-age=1800\r\nURI:mdmt2\r\nST:mdmt2\r\nEXT:\r\nServer:{server}\r\nAL:{location}\r\n\r\n
```
Отличить терминалы можно по полю `URI:mdmt2`, дополнительная информация:
 - **{server}**: Содержит версию и аптайм терминала, например `Server:mdmTerminal2 version 0.11.2; uptime 500 seconds`.
 - **{location}**: Содержит IP (из конфига) и порт терминала (всегда `7999`), `AL:192.168.1.200:7999`.

## Примеры
- [Python 3](https://github.com/Aculeasis/mdmTerminal2/blob/master/scripts/terminals_discovery.py)