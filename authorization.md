Для выполнения команд, за некоторым исключением, терминал требует авторизации. Она гарантирует что у нему подключился не кто угодно, а тот кто знает `[smarthome] token`.

На попытку выполнить команду без авторизации, терминал пришлет сообщение об ошибки с кодом относящимся к команде `authorization`. Например: 
```
send -> {"method": "ping", "params": ["1551338760.8188732"], "id": "pong"}
recv <- {"error": {"code": 4210, "message": "forbidden: authorization is necessary"}, "id": "pong"}
send -> {"method": "list_models", "id": 27}
recv <- {"error": {"code": 4210, "message": "forbidden: authorization is necessary"}, "id": 27}
```

## Исключения
Выполнение данных команд не требует авторизации (пока): `authorization`, `hi`, `voice`, `play`, `pause`, `tts`, `ask`, `settings`, `volume`, `volume_q`, `music_volume`, `music_volume_q`, `rec`, `remote_log`.

## Авторизация
- `{"method": "authorization", "params": ["<hash>"], "id": "any"}`.
    
    Где `<hash>` - результат хеширования `[smarthome] token` sha3 512 в формате hexdigest.

    Если `[smarthome] token` не задан, то терминал не будет проверять хеш и выполнение `authorization` будет всегда успешным. А при исходящем подключении использует хеш полученный случайным образом.

В ответ терминал пришлет результат выполнения команды или ошибку, если хеши не совпали:
- **Успех**: `{"result": "authorized", "id": "any"}`.
- **Неудача**: `{"error": {"code": 4211, "message": "forbidden: wrong hash"}, "id": "any"}`.

Если вы не планируете проверять ответ терминала и хотите выполнить всего одну команду, то допустимо передать ее сразу за авторизацией и закрыть соединение.

**Важно**: При установке исходящего соединения терминал будет ожидать результат и проверять `id` и `result`. Он не начнет передачу команд до получения положительного результата.

Пример получения хеша на Python3:
``` python
import hashlib

token = 'secret token'
hash_ = hashlib.sha3_512(token.encode()).hexdigest()
```