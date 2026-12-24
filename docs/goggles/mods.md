---
icon: material/puzzle-outline
---

# Модификации DJI Goggles 2, 3 и N3

Каталог сторонних проектов: аналоговый FPV, шрифты OSD, root, интерфейс, симуляторы и вывод видео. Последняя проверка ссылок и документации: **24.12.2026**.

!!! warning "Экспериментальное ПО"
    Это не официальные модификации DJI. Возможны потеря гарантии, сбой загрузки очков и потеря изображения в полёте. Проверяйте точную модель, версию прошивки и инструкцию восстановления. Не устанавливайте несколько мод-платформ одновременно. Тестируйте сначала на стенде, по возможности в RAM-режиме. Не обновляйте и не понижайте прошивку ради модов без подтверждённой процедуры для вашей модели.

## Совместимость

**Да** — разработчик документирует доступную поддержку конкретной модели для указанных функций; это не означает стабильность. **Тест** — ограниченные испытания, прототип или неподтверждённый релиз, не рекомендация для полётов. **—** — доступная поддержка не подтверждена.

| Проект | G2 | G3 | N3 | Основные функции |
| --- | --- | --- | --- | --- |
| [OpenDJI](https://github.com/LAP87/OpenDJI) | Тест | Тест | Тест | Исследования, root, SDR, аналог |
| [Tinkerglass](https://github.com/tinkerglass-org/tinkerglass) | — | Да | Тест | Платформа модов, аналог, OSD (G3) |
| [Shramko Goggles Link](https://github.com/AndriiShramko/shramko-goggles-link) | Тест | Да | Тест | Симуляторы, USB-дисплей, head tracking (G3) |
| [OpenN3Display](https://github.com/nitinbngowda/OpenN3Display) | — | — | Тест | Аналог, DVR, экран ПК |
| [Goggles Bridge](https://github.com/Ammaar-Alam/goggles-bridge) | Да | — | — | Экран ПК через USB |
| [YStreamer](https://github.com/YLabs-FPV/YStreamer) | Да | Да | Да | Внешний видеовыход через Raspberry Pi |
| [OpenGoggles](https://github.com/morrob955/OpenGoggles) | — | Да | — | Постоянный root, аналог, меню |
| [Toolya](https://github.com/grom-labs/toolya) | — | Да | — | Root/ADB, инструменты разработчика |
| [Raven](https://github.com/raven-analog/raven) | — | Да | — | Аналоговый приём, QuadFusion |
| [HaloOS](https://halo.racecopter.io/) | Тест | — | — | Темы, видео, OSD, head tracking |

## Проекты

### OpenDJI

Исследовательский проект: Pigeon (G2), Sparrow2 (G3/N3), SDR, root/ADB, модификация UI. Цветной аналог на G2 и G3 показан на стенде. Для N3 документированы root и SDR на 01.00.0900; не следует считать это готовым аналоговым приёмником для полёта.

- [GitHub](https://github.com/LAP87/OpenDJI)
- [Mod framework](https://github.com/LAP87/OpenDJI/tree/main/mods)

### Tinkerglass

Открытая платформа плагинов с браузерным установщиком. На G3 (01.00.1600) документированы аналог, шрифты OSD, фон, звуки и другие расширения. Для N3 (01.00.0900) подтверждены ограниченные тесты root, загрузчика, аналогового мода, фона и выключения экрана. Совместимость остальных плагинов и стабильность полётов на N3 не подтверждены.

- [Сайт и установщик](https://tinkerglass.org/)
- [GitHub](https://github.com/tinkerglass-org/tinkerglass)
- [Матрица аппаратных тестов](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/safety.md)
- [OSD Fonts](https://github.com/tinkerglass-org/tinkerglass-mod-osd-fonts) — проверка шрифтов на G3; не заявляем поддержку N3.

### Shramko Goggles Link

Передача рабочего стола в очки по USB для симуляторов и видео; head tracking подтверждён на G3. G2 и N3 экспериментальны, разработчики не проверили релизы на собственных экземплярах этих моделей. Отдельный аналоговый проект имеет альфа-поддержку G3; аналог на N3 и G2 не подтверждён.

- [GitHub](https://github.com/AndriiShramko/shramko-goggles-link)
- [Analog FPV Link](https://github.com/AndriiShramko/shramko-analog-fpv-link)

### OpenN3Display

Специализированный проект для N3 **только на 01.00.0900**. Windows-приложение, экран ПК через USB, экспериментальный цветной аналоговый приём на штатном радиочипе, меню, поиск каналов, объединение антенн, DVR на SD. Не считаем подтверждёнными надёжность на дистанции полёта, PAL во всех режимах или совместимость с новыми прошивками. Это не основание покупать N3 ради аналога.

- [GitHub и документация](https://github.com/nitinbngowda/OpenN3Display)
- [Релизы](https://github.com/nitinbngowda/OpenN3Display/releases)

### Goggles Bridge

Передача изображения Windows/macOS на Goggles 2 и Integra через USB с использованием Virtual Flight без изменения штатной прошивки.

- [GitHub](https://github.com/Ammaar-Alam/goggles-bridge)

### YStreamer

Программа для Raspberry Pi 4B: получает видеопоток очков по USB, выводит его через HDMI, браузер, RTSP/SRT/RTMP/UDP, позволяет записывать видео. В документации перечислены G2, G3 и N3. Это внешний видеовыход, не мод прошивки и не нативный аналоговый приёмник.

- [GitHub](https://github.com/YLabs-FPV/YStreamer)
- [Сайт и документация](https://ystreamer.yarosfpv.com/)

### OpenGoggles

Модификация G3 на 01.00.1600: постоянный root, аналоговый режим, меню, DVR, темы и звуки. Модифицирует штатный файл в /vendor; риск выше, чем у временных модов. Поддержка N3 не подтверждена.

- [GitHub](https://github.com/morrob955/OpenGoggles)

### Toolya

Инструментарий для разработчиков G3: root через WebUSB, ADB, захват экрана, управление интерфейсом, установка модов. Не является аналоговым приёмником. Поддержка N3 не заявлена.

- [GitHub](https://github.com/grom-labs/toolya)
- [Веб-интерфейс](https://toolya.dev/)

### Raven

Аналоговый приём G3 (01.00.1600) с когерентным объединением четырёх антенн. Сканирование каналов, меню, временная установка в RAM. Для N3 есть демонстрация радиотракта, но проверенная установка и поддержка отсутствуют.

- [GitHub](https://github.com/raven-analog/raven)
- [Релизы](https://github.com/raven-analog/raven/releases)

### HaloOS

Мод-платформа для G2: темы, OSD, видео через USB/Wi-Fi, head tracking, HDMI-вход через внешнюю карту захвата. Нативный аналог и некоторые дополнительные функции находятся в тестировании; проверяйте доступность в конкретной публичной сборке. Интеграция с N3 и G3 не заявлена.

- [Официальный сайт](https://halo.racecopter.io/)

## DJI Goggles N3: что действительно известно

!!! caution "Версия прошивки критична"
    Известные методы root и нативного аналога относятся к 01.00.0900. В 01.00.1000 доступ, используемый этими модами, закрыт. Для более новых прошивок рабочий альтернативный способ в перечисленных проектах не подтверждён. Возможность отката не гарантирована.

| Функция | Подтверждение для N3 |
| --- | --- |
| Root / ADB | Документирован на 01.00.0900 (OpenDJI, Tinkerglass) |
| Нативный аналог 5,8 ГГц | Ограниченные аппаратные тесты (OpenN3Display, Tinkerglass); эксплуатационная надёжность не подтверждена |
| DVR аналогового видео | Реализован в экспериментальных проектах; стабильность не гарантирована |
| Экран Windows / симулятор | OpenN3Display на 01.00.0900; Shramko — экспериментально |
| Вывод видеопотока из очков | Заявлен в YStreamer (внешняя Raspberry Pi 4B) |
| Кастомные шрифты Betaflight / INAV | Подтверждённой поддержки не найдено |
| Замена системных шрифтов DJI | Подтверждённой поддержки не найдено |
| Head tracking для ПК | Подтверждённой поддержки не найдено |
| Поддержка актуальных прошивок для root/аналога | Не подтверждена |

## Другие репозитории

- [GxVRX](https://github.com/Twotoz/GxVRX) — G2: root, разработка аналогового приёма; готового аналога нет.
- [AnalG3N](https://github.com/0x796935/AnalG3N) — архивирован; автор перешёл в Tinkerglass.
- [Analog-N3](https://github.com/TamairNV/analog-n3) — прекращён как самостоятельный проект; разработка перенесена в Tinkerglass.
- [WTFOS](https://github.com/fpv-wtf/wtfos) — для старых DJI FPV Goggles V1/V2; не поддерживает G2, G3 или N3. Не путайте DJI Goggles 2 и DJI FPV Goggles V2.

## Дополнительные источники

- [Oscar Liang — сравнение аналоговых модов](https://oscarliang.com/dji-goggles-mods/)
- [Joshua Bardwell — обзор модификаций](https://www.fpvknowitall.com/dji-goggles-3-analog-mods-info-brief/)
- [Mads Tech FPV Wiki](https://fpvwiki.co.uk/dji-goggles-3-hacks-mods)
- [DJI Goggles N3 — официальные обновления и загрузки](https://www.dji.com/goggles-n3/downloads)

Сведения сверены с документацией и публикациями разработчиков, а не с собственными испытаниями. Если нашли ошибку или есть подтверждённый тест конкретной модели и прошивки, сообщите в [сообщество DJI FPV RU](https://t.me/djifpvru) или создайте [Issue](https://github.com/benmozes/djifpvdocs/issues).
