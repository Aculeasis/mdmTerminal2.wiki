## Настройка окружения
- Установите последнюю версию [python 3](https://www.python.org/downloads/windows/) и [Git](https://git-scm.com/download/win) из официальных источников.
- Обновите обновите основные пакеты и установите зависимости из [pip-requirements.txt](https://github.com/Aculeasis/mdmTerminal2/blob/master/Requirements/pip-requirements.txt):
  ``` bash
  python3 -m pip install --upgrade pip setuptools wheel
  ```
  Т.к. некоторые пакеты требующие сборки не являются обязательными и могут не собраться, желательно выполнять установку последовательно игнорируя ошибки:
  ``` bash
  python3 -m pip install SpeechRecognition==3.8.1
  python3 -m pip install gtts_token==1.1.3
  python3 -m pip install gTTS==2.0.3
  и так далее...
  ```
- Установите [VLC](https://videolan.org/vlc/). `vlc.exe` должен быть доступен по следующим путям, иначе терминал не сможет воспроизводить аудио: `C:\Program Files\VideoLAN\VLC\vlc.exe` или `C:\Program Files (x86)\VideoLAN\VLC\vlc.exe`.

## Установка и запуск
- Клонируйте репозиторий: `git clone https://github.com/Aculeasis/mdmTerminal2`.
- Snowboy не поддерживает Windows, если вы хотите активировать терминал голосом установите [Porcupine](porcupine).

Запустите терминал:
``` bash
python3 -u mdmTerminal2\src\main.py
```

## Особенности
- Не изменяйте `[settings] software_player`
- Обновление средствами терминала работать не будет.
- Получение\изменение громкости системы не поддерживается.