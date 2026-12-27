<div align="center">

# NOVERA Launcher

**Нативный Windows-лаунчер · Чистая графика без мыла, телеметрия в реальном времени и автозащита сохранений**

[![Release](https://img.shields.io/github/v/release/riven-fx/NOVERA?style=for-the-badge&color=12CC97&labelColor=053930)](https://github.com/riven-fx/NOVERA/releases/latest)
[![Platform](https://img.shields.io/badge/Windows_10%2F11-x64-07443B?style=for-the-badge&logo=windows&logoColor=47F2C2)](https://github.com/riven-fx/NOVERA/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/riven-fx/NOVERA/total?style=for-the-badge&color=12CC97&labelColor=053930)](https://github.com/riven-fx/NOVERA/releases/latest)
[![Author](https://img.shields.io/badge/by-riven-053930?style=for-the-badge&logo=github&logoColor=47F2C2)](https://github.com/riven-fx)

**[Скачать v1.0.0 (Windows x64)](https://github.com/riven-fx/NOVERA/releases/latest)** · **[Обсуждения и профили](https://github.com/riven-fx/NOVERA/discussions)** · **[Сообщить о баге](https://github.com/riven-fx/NOVERA/issues)**

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/novera-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/novera-light.png">
  <img alt="NOVERA Launcher" src="docs/assets/novera-light.png" width="100%">
</picture>

</div>

---

## Скачать (`v1.0.0` · Windows 10 / 11 x64)

Перейдите на страницу **[Releases](https://github.com/riven-fx/NOVERA/releases/latest)** и выберите удобный формат:

| Файл | Назначение |
|---|---|
| **[`NOVERA-Setup-v1.0.0.exe`](https://github.com/riven-fx/NOVERA/releases/latest/download/NOVERA-Setup-v1.0.0.exe)** | **Рекомендуется.** Фирменный установщик без UAC: ярлыки, деинсталлятор (сохранения не трогает) и автозагрузка 10/10 проверенных рантаймов |
| **[`NOVERA-v1.0.0-win-x64.zip`](https://github.com/riven-fx/NOVERA/releases/latest/download/NOVERA-v1.0.0-win-x64.zip)** | Портативная версия — распаковать в любую папку и запустить `NOVERA.exe` |
| **[`NOVERA.exe`](https://github.com/riven-fx/NOVERA/releases/latest/download/NOVERA.exe)** | Автономный исполняемый файл для встроенного автообновления лаунчера |
| **[`SHA256SUMS.txt`](https://github.com/riven-fx/NOVERA/releases/latest/download/SHA256SUMS.txt)** | Контрольные суммы SHA-256 для проверки подлинности всех файлов релиза |

> Отдельный `.NET Runtime` устанавливать **не нужно** — всё уже встроено в `NOVERA.exe` (`self-contained`).

---

## Что внутри NOVERA

- **5 готовых пресетов графики** — `Макс. FPS (4 ГБ · 30+)`, `Производительность`, `Баланс`, `Качество (Ультра RT)` и `Свой вариант` с мгновенным переключением и живой моделью VRAM / FPS.
- **Чёткая картинка без мыла и мерцаний** — шейдеры `NOVERA Clean-RT` / `Raster-GI`, исправленные дальние LOD и по-категорийный контроль текстур.
- **Генерация кадров во всех профилях** — AMD FSR 3.1 FG 2x, DLSS INT8 2x / 3x / 4x, Intel XeSS FG 2x и MFG-Unlocker.
- **Внутриигровые оверлеи:**
  - `F9` — оверлей производительности (Капсула → Компакт → Полный HUD с 1% / 0.1% low, графиком кадра, GPU/CPU/VRAM).
  - `F10` — быстрые настройки прямо в игре с обратной синхронизацией обратно в лаунчер.
- **Автозащита сохранений** — автоматические ZIP-бэкапы каждые 3 минуты, при выходе и при аварийных вылетах + страховочный снимок перед восстановлением.
- **RAM Saver 2.0** — выгружает WebView2-интерфейс в системный трей на время игры (возвращает ~250 МБ ОЗУ системе), оставляя автобэкапы активными.
- **Импорт и экспорт профилей** — обмен настройками через `.json` и короткие Share-коды `NOVERA1:...`.
- **Две темы оформления** — «Дневная мята» и «Ночная бирюза» + встроенное тихое автообновление с проверкой SHA-256.

---

## Интерфейс и установщик

<details>
<summary><b>Показать светлую и тёмную темы лаунчера</b></summary>
<br/>

| Дневная мята | Ночная бирюза |
|---|---|
| ![NOVERA Light](docs/assets/novera-light.png) | ![NOVERA Dark](docs/assets/novera-dark.png) |

</details>

<div align="center">
  <img src="docs/assets/novera-setup.png" alt="NOVERA Setup Installer" width="760">
</div>

---

## Быстрый старт

1. Скачайте и запустите **`NOVERA-Setup-v1.0.0.exe`** (или распакуйте портативный **`NOVERA-v1.0.0-win-x64.zip`**).
2. Оставьте включённым тумблер **«Докачать официальные рантаймы»** — скрипт `scripts\get-runtimes.ps1` скачает проверенные по SHA-256 и цифровым подписям DLL напрямую от Microsoft, NVIDIA, AMD и Intel. В портативной версии это делается в 1 клик в разделе **Система → Компоненты**.
3. В мастере первого запуска укажите папку с игрой и выберите профиль под свою видеокарту.

---

## Проверка целостности (SHA-256)

```powershell
Get-FileHash .\NOVERA-Setup-v1.0.0.exe -Algorithm SHA256
```

Сравните полученное значение с соответствующей строкой в [`SHA256SUMS.txt`](https://github.com/riven-fx/NOVERA/releases/latest/download/SHA256SUMS.txt).

---

## Поддержать проект / Support NOVERA

NOVERA полностью бесплатен и без рекламы. Если лаунчер помог поднять FPS и сэкономил время — можно поддержать дальнейшую разработку (в планах Linux-версия и новые оптимизации):

| Сеть / Монеты | Публичный адрес |
|---|---|
| **TON** (`TON` / `USDT`) | `UQDSBI_-o4evTb1XojJlrgv71DwFobbsiQHRG8dEv6788L1N` |
| **Solana** (`SOL` / `USDC`) | `4wKs5FUodiP8vmuPe8TXP1itfoFtjvcTZDq3NJyUxBRt` |

---

## Обратная связь

- Поделиться своим профилем (`NOVERA1:...`) или предложить идею → **[Discussions](https://github.com/riven-fx/NOVERA/discussions)**
- Нашли баг → **[Issues](https://github.com/riven-fx/NOVERA/issues)**
- Автор: **[riven](https://github.com/riven-fx)**
