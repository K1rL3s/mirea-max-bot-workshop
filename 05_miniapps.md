## Мини-аппы

**На слайд:** `content/screenshots/tg/06-1-webapp.png` (подтверждение запуска) → `content/screenshots/tg/06-2-webapp.png` (панель с вкладками) ↔ `content/screenshots/ios/06-webapp.png` → `content/screenshots/web/06-webapp.png`.

Самое главное отличие - в одну строку: **в ТГ бот открывает любой URL прямо из кода** (`WebAppInfo(url=...)`), **в Максе кнопка `open_app` открывает только тот мини-апп, что зарегистрирован у бота** на бизнес-платформе - в код передаётся юзернейм бота, а не ссылка. Из этого растёт почти всё остальное.


### ТГ

Telegram mini apps глубже встроены в клиент: их можно запускать из кнопки бота, из меню (menu button), из inline-режима, из attachment menu и через deep link (`startapp`), использовать с темой интерфейса, полноэкранным режимом, шарингом и обменом данными обратно в бот.

Плюсы:
- Много точек запуска: inline-кнопка, reply-кнопка, menu button, attachment menu, прямая ссылка `t.me/bot/app?startapp=...`
- У одного бота может быть **несколько именованных мини-аппов** (`t.me/bot/app1`, `t.me/bot/app2`), каждый со своим URL
- ➕ **`sendData()`** - мини-апп может отправить данные **прямо в бота** (прилетает `web_app_data`), без своего бэкенда
- ➕ **`MainButton` и `SecondaryButton`** - нативные кнопки внизу окна, к которым приучены все пользователи ТГ
- ➕ Нативные попапы: `showAlert`, `showConfirm`, `showPopup`
- ➕ `CloudStorage` - хранилище на серверах ТГ, синхронное между устройствами юзера
- Плюс: `BackButton`, тема клиента, `viewport`/expand, haptic feedback, QR-сканер, чтение буфера, `switchInlineQuery`, управление свайпами
- Перед запуском клиент показывает диалог-подтверждение («To launch this web app…»)

Минусы:
- ➖ На десктопе мини-апп открывается панелью с вкладками - и в нашем демо `initDataUnsafe.user` приехал **пустым** (ID, имя, username, язык - прочерки), хотя `platform` и `version` заполнены. То есть «проверь на всех клиентах» - это и про ТГ тоже.


### Макс

Мини-приложения тоже встраивают web-интерфейс и работают через свой мост - MAX Bridge (`https://st.max.ru/js/max-web-app.js`, глобальный объект `window.WebApp`).

Плюсы:
- MAX Bridge отдаёт данные пользователя: `id`, имя, фамилию, `username`, язык, платформу, версию клиента, тему и тип чата (`DIALOG`/…), плюс `start_param`
- ➕ **Диплинки есть**: `https://max.ru/<botName>?startapp=<payload>` → payload приезжает в `initDataUnsafe.start_param`. Payload - до 128 символов (в ТГ - 64)
- ➕ Можно запросить у юзера номер телефона прямо из мини-аппа (`requestContact()`)
- ➕➕ **Есть то, чего нет в ТГ:** `ScreenCapture.enableScreenCapture()/disableScreenCapture()` - **запрет скриншотов**, `requestScreenMaxBrightness()/restoreScreenBrightness()` - вывернуть яркость (удобно для показа QR), `NfcManager` - эмуляция NFC-меток, `BiometricManager` - биометрия
- Есть `BackButton`, `HapticFeedback`, `DeviceStorage`, `SecureStorage`, `openCodeReader()` (QR), `shareContent()` / `shareMaxContent()`, `downloadFile()`, `openLink()` / `openMaxLink()`, `expand()`, `close()`, подтверждение закрытия

Минусы:
- ➖➖ **Нет `sendData()`** - мини-апп не может отправить данные напрямую в бота. Любой обмен идёт только через свой бэкенд. Это главное архитектурное различие: в ТГ можно сделать мини-апп вообще без сервера, в Максе - нельзя
- ➖ **Нет `MainButton`** - только `BackButton`. Главную кнопку рисуешь сам в вёрстке
- ➖ Нет нативных попапов (`alert` / `confirm` / `popup`)
- ➖ Нет `CloudStorage` - есть только локальные `DeviceStorage` / `SecureStorage`, между устройствами ничего не синхронизируется
- ➖ Мини-апп у бота **один**, и его URL фиксирован при регистрации: маршрутизацию «сразу на нужный экран» приходится делать самому на фронте, разбирая `start_param`
- ➖ У обычного пользователя нет `username`, так что в мини-аппе это поле часто пустое - идентифицировать юзера надёжнее по `id`
- ➖ Сильная зависимость от версии клиента: на `ios/06-webapp.png` версия `26.17.3`, на `web/06-webapp.png` - `26.6.24`. Часть методов на старом клиенте просто не существует

> Вывод: набор возможностей у MAX Bridge не «беднее», а **другой**. По железу (NFC, яркость, запрет скриншотов, биометрия) Макс местами даже впереди. Но отсутствие `sendData` и `MainButton` меняет архитектуру: мини-апп в Максе - это всегда полноценный фронтенд со своим бэкендом, а не «кнопка, которая вернула значение в бота».


### Полезные материалы

- [Макс - мини-аппы](https://dev.max.ru/help/miniapps)
- [Макс - подключение мини-аппа](https://dev.max.ru/docs/webapps/introduction)
- [Макс - MAX Bridge (список методов)](https://dev.max.ru/docs/webapps/bridge)
- [ТГ - Mini Apps](https://core.telegram.org/bots/webapps)
