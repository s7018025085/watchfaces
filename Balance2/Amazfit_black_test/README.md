# Amazfit black test

Циферблат для Amazfit Balance 2 (Zepp OS), создан в редакторе AmazFace.

![Анимация циферблата](Amazfit_black_test-watch.gif)

![Часы с циферблатом и QR-кодом для установки](Amazfit_black_test-watch-qr.png)

## Превью циферблата

| Дневной · основной | Ночной | AOD |
| :--: | :--: | :--: |
| ![Дневной · основной](Amazfit_black_test-watch.png) | ![Ночной](Amazfit_black_test-night.png) | ![AOD](Amazfit_black_test-aod.png) |

## Зоны нажатия

Номера на циферблате соответствуют списку справа: там указано, что открывается по нажатию.

![Зоны нажатия](Amazfit_black_test-tap-zones.png)

- **Версия:** 1.0.0
- **Опубликовано:** 2026-11-28T18:26:48.746Z
- **Установочный пакет:** [Amazfit_black_test.zpk](https://raw.githubusercontent.com/s7018025085/watchfaces/main/Balance2/Amazfit_black_test/Amazfit_black_test.zpk)
- **Ссылка для QR (zpkd1://):** `zpkd1://raw.githubusercontent.com/s7018025085/watchfaces/main/Balance2/Amazfit_black_test/Amazfit_black_test.zpk`

## Установка

1. Включите режим разработчика в Zepp App: Профиль → Настройки → О программе → семь раз нажмите на значок Zepp.
2. Профиль → ваши часы → «Режим разработчика» → «Сканировать» (часы должны быть подключены).
3. Отсканируйте QR-код циферблата. Ссылка на пакет постоянная: при обновлении циферблата тот же QR ставит актуальную версию (GitHub CDN может отдавать прежнюю версию до 5 минут).

## Файлы

- `Amazfit_black_test.zpk` — установочный пакет
- `device.zip` — содержимое для устройства (то же, что внутри пакета)
- `project.zip` — полный проект Zepp OS
- `Amazfit_black_test-watch.png` — дневной, основной циферблат в полном качестве
- `Amazfit_black_test-night.png` — ночной циферблат в полном качестве
- `Amazfit_black_test-aod.png` — превью AOD в полном качестве
- `Amazfit_black_test-watch-200.png` — уменьшенный дневной мокап высотой 200 px
- `Amazfit_black_test-watch-qr.png` — мокап часов с циферблатом и QR-кодом
- `Amazfit_black_test-tap-zones.png` — карта зон нажатия: что открывается по тапу
- `Amazfit_black_test-watch.gif` — анимированное превью циферблата (GIF)
- `Amazfit_black_test.watchface.json` — исходник циферблата для редактора AmazFace («Открыть»)
- `amazface-publish.json` — служебный файл AmazFace: защищает папку от случайной перезаписи другим проектом
