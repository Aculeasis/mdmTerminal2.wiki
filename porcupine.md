## [Porcupine](https://github.com/Picovoice/Porcupine)
Детектор ключевых слов, который может быть использован как альтернатива [Snowboy](https://github.com/Kitt-AI/snowboy). Porcupine не поставляется с терминалом и должен быть установлен самостоятельно.

#### Преимущества
- Поддерживает [Windows](windows) и i386 системы.
- Дает меньше ложных активаций и лучше распознает ключевые слова (со слов авторов).
- Потребляет меньше ресурсов (со слов авторов).
- Позволяет с помощью [Porcupine Optimizer](https://github.com/Picovoice/Porcupine/tree/master/tools/optimizer) создавать любые универсальные модели (только для x86).

#### Недостатки
- Не поддерживает создание персональных моделей.
- Платформозависимые модели.
- Не поддерживает Orange pi aarch64.
- Работоспособность под Orange pi не тестировалась.
- Не предоставляет VAD.

## Установка.
Если вы изначально планируете использовать Porcupine, то можно не устанавливать Snowboy и игнорировать его ошибки во время установки.

Для переключения со Snowboy на Porcupine, нужно создать директорию `mdmTerminal2/src/porcupine/` и поместить туда 2 файла необходимые для его работы:
- `libpv_porcupine.{so|dll|dylib}` из [Porcupine/lib/](https://github.com/Picovoice/Porcupine/tree/master/lib) соответствующий ос и архитектуре платформы.
- `porcupine_params.pv` из [Porcupine/lib/common/](https://github.com/Picovoice/Porcupine/tree/master/lib/common).

  Для использования менее ресурсоемких и точных моделей `Tiny` нужно взять и переименовать `porcupine_tiny_params.pv` (не рекомендуется).

При запуске терминал автоматически переключится на Porcupine о чем сообщит в логе:
```log
2019-03-18 02:44:19,864 INFO CFG: Change detector to Porcupine
```
Для возврата на Snowboy достаточно удалить любой из этих файлов или `mdmTerminal2/src/porcupine/` целиком.

## Модели
Готовые модели можно взять из [Porcupine/resources/keyword_files/](https://github.com/Picovoice/Porcupine/tree/master/resources/keyword_files). Модели нужно выбирать в зависимости от платформы.

Если вы выбрали `porcupine_tiny_params.pv`, то нужно использовать модели `_tiny.ppn` и наоборот. `Tiny` и `Standart` не совместимы между собой.
Модели `Standart` под некоторые платформы можно создать с помощью [Porcupine Optimizer](https://github.com/Picovoice/Porcupine/tree/master/tools/optimizer).

Также, для работы в `chrome_mode` нужно самостоятельно добавить фразы соответствующие модели в `settings.ini`, например:
``` ini
[models]
alexa_windows.ppn = Alexa|Алекса
bumblebee_windows.ppn = Бамблби|bumblebee
```
## Особенности
- Нужно делать небольшую паузу между ключевым словом и фразой в `chrome_mode`.
- VAD snowboy недоступен, вместо него будет использован energy.
- Настройки `[settings] audio_gain` и `[noise_suppression] snowboy_apply_frontend` не имеют эффекта.
- Компиляция моделей будет отключена.