# XFCE для Anbernic RG353V (dArkOS / ArkOS)

Самодостаточний інсталятор робочого столу XFCE для **Anbernic RG353V**
(Debian 13, aarch64). Додає **скрипт запуску в папці Ports**, тому стіл можна
запустити просто з EmulationStation.

Інші мови: [English](README.md), [Русский](README.ru.md).
Опис для GitHub: [GITHUB_DESCRIPTION.md](GITHUB_DESCRIPTION.md).

## Вміст

- `install.sh` — єдиний потрібний файл. Усі конфіги, скрипти, лэйаути, іконки та
  ярлики робочого столу вбудовані в нього (base64).
- `screenshots/` — скріншоти отриманого робочого столу.

## Встановлення

Скопіюйте інсталятор на консоль і запустіть:

```bash
scp install.sh ark@172.20.10.2:~/
ssh ark@172.20.10.2
bash install.sh
```

Скрипт сам перезапускається через `sudo` і встановлює відсутні пакети через
`apt` (першого разу потрібен інтернет).

Що він робить:

1. Перевіряє наявність `xfce4`, `xfce4-terminal`, `xorg`, `xinit`,
   `dbus-run-session`, `python3`, `qjoypad`, `onboard`, `pulseaudio`,
   `pavucontrol`, `netsurf-gtk`.
2. Створює резервні копії (`*.bak.<дата>`) усіх файлів, які змінює. Копії на
   робочому столі приховані, щоб не показуватися як іконки.
3. Записує коректний `/etc/X11/xorg.conf.d/20-modesetting.conf`. У вихідному
   конфізі були команди оболонки замість конфігурації Xorg, через що сервер
   падав із `no screens found`.
4. Встановлює:
   - `/usr/local/bin/xfce-desktop-session.sh` — скрипт сесії XFCE;
   - `/etc/systemd/system/xfce-desktop.service` — юніт, щоб сесія не гинула
     разом із групою процесів EmulationStation;
   - **`/roms/ports/XFCE.sh` — скрипт запуску в Ports**;
   - `/roms/ports/images/XFCE-image.png` — іконку;
   - запис `XFCE Desktop` у `/roms/ports/gamelist.xml` (інші записи зберігаються);
   - лэйаут QJoyPad `~/.qjoypad3/XFCE.lyt`;
   - ярлики на робочому столі `Terminal.desktop`, `Keyboard.desktop`,
     `Volume.desktop`, `Browser.desktop`;
   - `~/.config/pulse/client.conf` з `autospawn = no`.
5. Виконує `systemctl daemon-reload`.

## Скрипт запуску в Ports

Після встановлення присутній такий скрипт:

```bash
/roms/ports/XFCE.sh
```

Він зареєстрований у `/roms/ports/gamelist.xml` як **XFCE Desktop**, тому
з'являється в **EmulationStation → Ports**. Скрипт лише запускає systemd-юніт
`xfce-desktop.service` і виходить; сама сесія працює поза групою процесів
EmulationStation.

## Використання

Відкрийте **EmulationStation → Ports → XFCE Desktop**.

EmulationStation потрібно зупинити, бо він утримує DRM-master
(`/dev/dri/card0`). Після виходу з XFCE (меню → **Log Out**) скрипт зупиняє
QJoyPad і PulseAudio, завершує Xorg і знову запускає EmulationStation.

Роздільна здатність — 640x480 (режим вбудованого DSI-дисплея).

## Керування геймпадом (QJoyPad 4.3)

Обидва стики керують курсором, але з різною швидкістю:

| Ввід | Дія в XFCE |
| --- | --- |
| Лівий стик | курсор, **швидко** (`maxSpeed 12`) |
| Правий стик | курсор, **повільно** (`maxSpeed 3`) |
| L2 / A | **права** кнопка миші |
| R2 / B | **ліва** кнопка миші |
| D-pad | стрілки клавіатури |
| Start / Back | Enter / Esc |
| X / Y | Space / Esc |
| L1 / R1 | Ctrl / Shift |

Кнопки миші навмисно поміняні місцями: L2/A — правий клік, R2/B — лівий.
Швидкість стиків задається параметром `maxSpeed` у `~/.qjoypad3/XFCE.lyt`
(більше число → швидше). Після змін перезапустіть XFCE.

Ярлики на робочому столі: **Terminal** (`xfce4-terminal`),
**On-Screen Keyboard** (`onboard`), **Volume Control** (`pavucontrol`) та
**Web Browser** (`netsurf`). QJoyPad показує невелику плаваючу іконку — через
неї можна змінити лэйаут або вийти.

## Перевірка та видалення

```bash
bash install.sh check      # показати OK / Missing для кожного елемента
bash install.sh uninstall  # видалити порт і відновити конфіг Xorg
```

Повторний запуск `bash install.sh` безпечний: запис у gamelist оновлюється, а не
дублюється, старі файли зберігаються як `*.bak.<дата>`.

## Логи

- `~/.local/share/xfce-desktop.log` — запуск/зупинка сесії
- `~/.local/share/Xorg.0.log` — лог X-сервера
- `~/.local/share/qjoypad.log` — лог QJoyPad

## Примітки

- Одночасно має працювати лише одна сесія робочого столу.
- Плаваюча іконка QJoyPad є навмисною: у стандартній панелі XFCE немає системного
  трею, тому використовується `--notray`.
- Шляхи можна перевизначити для інших прошивок:

```bash
TARGET_USER=ark PORTS_DIR=/roms/ports bash install.sh
```
