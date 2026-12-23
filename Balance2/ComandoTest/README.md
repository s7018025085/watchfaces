# ComandoTest

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Часы с циферблатом и QR-кодом для установки](ComandoTest-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](ComandoTest-watch.png) | ![Ночной](ComandoTest-night.png) | ![AOD](ComandoTest-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](ComandoTest-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-12-23T18:50:33.273Z
- **Установочный пакет:** [ComandoTest.zpk](https://raw.githubusercontent.com/s7018025085/watchfaces/main/Balance2/ComandoTest/ComandoTest.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/s7018025085/watchfaces/main/Balance2/ComandoTest/ComandoTest.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `ComandoTest.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `ComandoTest-watch.png` — дневной, основной циферблат в полном качестве
- `ComandoTest-night.png` — ночной циферблат в полном качестве
- `ComandoTest-aod.png` — превью AOD в полном качестве
- `ComandoTest-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `ComandoTest-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `ComandoTest-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `ComandoTest.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
