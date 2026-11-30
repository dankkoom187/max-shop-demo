# Фото для mock: группа MAX + локальные Tommy Hilfiger

Подборка из 8 изображений для внутреннего демо `max-shop-bot`. Дата загрузки и обработки: **30.11.2026**.

**Разрешение владельца Полины получено 30.11.2026, только для mock; для реального сайта права подтвердить отдельно.**

| Файл | Товар | Источник | Дата | Примечание |
|---|---|---|---|---|
| `nb-1.jpg` | New Balance 997H, чёрные мужские кроссовки | Группа MAX, пост с подборкой обуви (`i.oneme.ru`, nb-1) | 30.11.2026 | Бренд читается на язычке и стельке; розовый ценник поста обрезан |
| `nb-2.jpg` | New Balance 237, бело-красные мужские кроссовки | Группа MAX, пост с подборкой обуви (`i.oneme.ru`, nb-2) | 30.11.2026 | Бренд читается на язычке и стельке; ценник обрезан |
| `nb-3.jpg` | New Balance 237, серо-чёрные мужские кроссовки | Группа MAX, пост с подборкой обуви (`i.oneme.ru`, nb-3) | 30.11.2026 | Бренд читается на язычке и стельке; ценник обрезан |
| `mk-1.jpg` | Michael Kors, чёрные босоножки на каблуке | Группа MAX, пост с подборкой обуви (`i.oneme.ru`, mk-1) | 30.11.2026 | Ценник с названием бренда обрезан; на самом кадре логотип не читается |
| `mk-2.jpg` | Michael Kors, чёрные босоножки (lifestyle-кадр на модели) | Группа MAX, пост с подборкой обуви (`i.oneme.ru`, mk-2) | 30.11.2026 | Lifestyle-кадр: видны ноги модели, лица нет; бренд в кадре не читается |
| `tommy-blue.jpg` | Tommy Hilfiger, тёмно-синий свитер крупной вязки | Локальный файл `shopping-usa-demo/assets/img/sweater-blue.jpg` (исходник из группы MAX) | 30.11.2026 | Флаг Tommy Hilfiger на груди читается; лицо и ценник обрезаны в исходнике |
| `tommy-violet.jpg` | Tommy Hilfiger, фиолетовый свитер крупной вязки | Локальный файл `shopping-usa-demo/assets/img/sweater-violet.jpg` (исходник из группы MAX) | 30.11.2026 | Флаг Tommy Hilfiger на груди читается; лицо и ценник обрезаны в исходнике |
| `tommy-sand.jpg` | Tommy Hilfiger, песочный свитер крупной вязки | Локальный файл `shopping-usa-demo/assets/img/sweater-sand.jpg` (исходник из группы MAX) | 30.11.2026 | Флаг Tommy Hilfiger на груди читается; лицо и ценник обрезаны в исходнике |

## Исходные ссылки (действовали на 30.11.2026, доступ по истечении `expires` не гарантирован)

- nb-1: `https://i.oneme.ru/i?r=B09HQN0Qr3SEKX3_pN2aAMnVVlL9Yp19JKNHCk6TdbZjxBAfg58sPdf4_ls84NJ6jhUFr75dSdUaPc-Hy1gs5_nI2y8o0AQYo5ybtiInA7Y&expires=1796058978722&fn=w_600`
- nb-2: `https://i.oneme.ru/i?r=B09HQN0Qr3SEKX3_pN22fZXX5FWGBDsCo-0wuGSftt7xL2oUgGgr5Uh8GuBHebENZSxjal9hyCv8YHBnxQFrKlSm_28LOR-A4I2AxuS2hYY&expires=1796060980485&fn=w_600`
- nb-3: `https://i.oneme.ru/i?r=B09HQN0Qr3SEKX3_pN05diuueKRg5zCOVxYbxEnqKLjFr3GN1GFFU8Ymgq9nrkULy2syQoBDBKLqY7bo7Y-khEsK7ID17ci5s-LuW-zIjHk&expires=1796063628040&fn=w_480`
- mk-1: `https://i.oneme.ru/i?r=B09HQN0Qr3SEKX3_pN2--6VUK6CaqEpljebH1GeKXNeimUHezIvYzscF5-fpZi0iXte8bhjqKJ5L7G_qWuvOBb_TdUXlzjxUih10jRwpDZo&expires=1796117108395&fn=w_600`
- mk-2: `https://i.oneme.ru/i?r=B09HQN0Qr3SEKX3_pN0f-lzo_kd2GjY9nW8dmUixL9Af1p30jEIpEiw02K-8e-B-t_eodQrvhbLJuOCyMKrNm4Q8ypvJfcTakm_2gWPXMns&expires=1796119755950&fn=w_600`

## Обработка

Загрузка: Python `requests`, заголовки `Referer: https://web.max.ru/` и браузерный `User-Agent`; все 5 ссылок ответили HTTP 200 (`image/webp`). Обход авторизации не применялся. Tommy Hilfiger взяты из уже обрезанных `assets/img/*.jpg` (не из `_source/photos`, где есть лица и ценники).

Обрезка до 4:3 и перекодирование: Pillow, `LANCZOS` → 800×600, JPEG quality 82, `subsampling=0`, EXIF не записывается. Розовые ценники MAX и серые поля поста обрезаны где возможно.

## Проверка

Все 8 файлов открыты и просмотрены: товар виден, лиц и водяных знаков нет, чужих персональных данных нет. Ограничения: на `mk-1` и `mk-2` бренд в кадре не читается (принадлежность к Michael Kors известна только из подписи поста), `mk-2` — lifestyle-кадр с видимыми ногами модели (без лица). Для реального сайта нужно подтвердить права отдельно, включая согласие модели на `mk-2`.

Итог: 8 JPEG 800×600, EXIF = 0 у каждого, суммарно 341 088 байт (0,33 МБ) при лимите 2,5 МБ.
