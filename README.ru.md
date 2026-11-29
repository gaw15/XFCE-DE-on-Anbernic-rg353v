# XFCE для Anbernic RG353V (dArkOS / ArkOS)

Самодостаточный установщик рабочего стола XFCE с ярлыком в разделе **Ports**
EmulationStation. Проверено на dArkOS (Debian 13, aarch64) на RG353V.

English description for GitHub: [GITHUB_DESCRIPTION.md](GITHUB_DESCRIPTION.md)

## Состав

- `install.sh` — один файл, внутри него все нужные конфиги и скрипты (base64), внешние файлы не нужны.

## Установка

Скопируйте `install.sh` на консоль и запустите:

```bash
scp install.sh ark@172.20.10.2:~/
ssh ark@172.20.10.2
bash install.sh
```

Скрипт сам перезапустится через `sudo` (при необходимости спросит пароль).

Что он делает:

1. Проверяет наличие `xfce4`, `xfce4-terminal`, `xorg`, `xinit`,
   `dbus-run-session`, `python3`, `qjoypad`, `onboard`, `pulseaudio`,
   `pavucontrol`, `netsurf-gtk`. Если чего-то нет — ставит пакеты через `apt`
   (нужен интернет).
2. Делает резервные копии (`*.bak.<дата>`) всех трогаемых файлов.
3. Пишет корректный `/etc/X11/xorg.conf.d/20-modesetting.conf`
   (в исходном конфиге на устройстве лежал текст команд вместо конфига Xorg —
   из-за этого сервер падал с `no screens found`).
4. Устанавливает:
   - `/usr/local/bin/xfce-desktop-session.sh` — сессия XFCE;
   - `/etc/systemd/system/xfce-desktop.service` — юнит, чтобы сессия не зависела
     от группы процессов EmulationStation;
   - `/roms/ports/XFCE.sh` — ярлык в Ports;
   - `/roms/ports/images/XFCE-image.png` — иконка;
   - запись `XFCE Desktop` в `/roms/ports/gamelist.xml` (без потери старых записей);
   - лэйаут `~/.qjoypad3/XFCE.lyt` для QJoyPad;
   - ярлыки на рабочем столе `Terminal.desktop`, `Keyboard.desktop`,
     `Volume.desktop`, `Browser.desktop` (терминал, экранная клавиатура Onboard,
     микшер pavucontrol, браузер NetSurf);
   - `~/.config/pulse/client.conf` с `autospawn = no`, чтобы PulseAudio не
     поднимался сам после выхода из сессии.
5. Выполняет `systemctl daemon-reload`.

## Использование

**EmulationStation → Ports → XFCE Desktop**

 EmulationStation нужно остановить: он удерживает DRM-master `/dev/dri/card0`,
поэтому Xorg не может запуститься, пока ES работает. После выхода из XFCE
(меню → **Log Out**) скрипт сам перезапускает EmulationStation.

Разрешение экрана — 640x480 (то, что отдаёт драйвер встроенного DSI-дисплея).

## Проверка и удаление

```bash
bash install.sh check      # что установлено / что Missing
bash install.sh uninstall  # удалить порт и восстановить конфиг из бэкапа
```

Повторный `bash install.sh` безопасен: запись в gamelist обновится, а не
дублируется; старые файлы сохранятся в `*.bak.<дата>`.

## Логи и диагностика

- `~/.local/share/xfce-desktop.log` — запуск/останов сессии
- `~/.local/share/Xorg.0.log` — лог X-сервера
- `~/.local/share/qjoypad.log` — лог QJoyPad

Проверить вручную:

```bash
systemctl status xfce-desktop.service
systemctl status emulationstation.service
```

## Управление в рабочем столе (QJoyPad)

Вместо `gptokeyb` используется **QJoyPad 4.3** с лэйаутом
`~/.qjoypad3/XFCE.lyt`. Оба стика двигают курсор, но с разной скоростью:

| Ввод | Действие в XFCE |
| --- | --- |
| Левый стик | курсор, **быстро** (`maxSpeed 12`) |
| Правый стик | курсор, **медленно** (`maxSpeed 3`) |
| L2 / A | **правый** клик мыши |
| R2 / B | **левый** клик мыши |
| D-pad | стрелки клавиатуры |
| Start / Back | Enter / Esc |
| X / Y | Space / Esc |
| L1 / R1 | Ctrl / Shift |

Клики поменяны местами по вашей просьбе: L2 и A — правый клик, R2 и B — левый.
Скорость каждого стика правится в `~/.qjoypad3/XFCE.lyt` параметром `maxSpeed`
(больше число → быстрее). После правки перезапустите XFCE.

При запуске сессии поднимается PulseAudio, а на рабочем столе появляются
ярлыки **Terminal** (`xfce4-terminal`), **On-Screen Keyboard** (`onboard`),
**Volume Control** (`pavucontrol`) и **Web Browser** (`netsurf`). QJoyPad показывает плавающую иконку — через
неё можно сменить лэйаут или выйти.

## Ограничения

- Установщик рассчитан на стандартные пути dArkOS. Для других прошивок
  можно переопределить переменные:

```bash
TARGET_USER=ark PORTS_DIR=/roms/ports bash install.sh
```
