---
title: Модификации очков DJI
icon: material/puzzle-outline
description: 'Какие моды ставить на Goggles 2, Integra, 3 и N3: аналог без внешнего приёмника, HDZero, экран ПК, OSD и нужные прошивки'
---

# Модификации DJI Goggles 2, Integra, 3 и N3

Сторонние проекты для очков DJI: аналог и HDZero на штатном радиомодуле, экран ПК, шрифты OSD, темы, вывод видео. Сведения взяты из документации разработчиков и обзоров, сами мы моды не испытывали. Последняя проверка: **30.12.2026**.

!!! warning "Это экспериментальное ПО"
    DJI эти моды не поддерживает и может отказать в гарантии. Неудачная установка может вывести очки из строя, а картинка может пропасть в полёте.

    - Не обновляйте прошивку, пока не проверите, что мод её поддерживает.
    - Не ставьте две мод-платформы сразу: сначала удалите одну, потом ставьте другую.
    - Если есть временный режим (RAM), начните с него: после перезагрузки мод исчезнет.
    - До установки прочитайте, как вернуть очки в исходное состояние.
    - Первую проверку делайте на столе, со снятыми пропеллерами.

## Что ставить на ваши очки

| Очки | Прошивка для модов | Аналог без внешнего приёмника | Экран ПК и симуляторы |
| --- | --- | --- | --- |
| Goggles 3 | v01.00.1600 | [Tinkerglass](#tinkerglass), [Raven](#raven) | [Shramko Goggles Link](#shramko-goggles-link), Tinkerglass |
| Goggles N3 | v01.00.0900 | [OpenN3Display](#openn3display), [Tinkerglass](#tinkerglass) | [OpenN3Display](#openn3display) |
| Goggles 2 | зависит от мода | [HaloOS](#haloos), бета по коду доступа | [Goggles Bridge](#goggles-bridge), без взлома |
| Goggles Integra | зависит от мода | [HaloOS](#haloos), закрытый тест | [Goggles Bridge](#goggles-bridge), без взлома |

Прошивки от 24.12.2026 выпущенные аналоговые моды пока не поддерживают:

- **v01.00.1700 для Goggles 3.** Разработчики Tinkerglass просят на неё не обновляться, пока не проверят. Закрыла ли DJI доступ для модов, неизвестно.
- **v01.00.1500 для N3.** Доступ есть, поддержка в Tinkerglass [готовится](#dji-goggles-n3-что-действительно-известно).

## Кто что умеет

**Да**: разработчик выпустил эту функцию для этих очков. **Тест**: бета, альфа или единичные испытания. **—**: поддержка не заявлена. «Да» не означает, что мод надёжен в полёте.

### Аналог 5,8 ГГц на штатном радиомодуле

| Проект | G3 | N3 | G2 | Integra | Условия |
| --- | --- | --- | --- | --- | --- |
| [Tinkerglass](#tinkerglass) | Да | Тест | — | — | Бесплатно, открытый код |
| [Raven](#raven) | Тест | — | — | — | Бесплатно, код опубликован |
| [OpenN3Display](#openn3display) | — | Тест | — | — | Бесплатно, открытый код |
| [HaloOS](#haloos) | — | — | Тест | Тест | Бесплатно, нужен код доступа |
| [OpenGoggles](#opengoggles) | Тест | — | — | — | Бесплатно, открытый код |
| [Shramko Analog FPV Link](#shramko-analog-fpv-link) | Тест | Тест | Тест | — | Бесплатно, открытый код |
| [OpenDJI](#opendji) | Тест | Тест | Тест | — | Исследования, для разработчиков |

### Другие цифровые системы

| Проект | Что принимает | G3 | N3 |
| --- | --- | --- | --- |
| [OpenOFDM](#openofdm) | HDZero | Тест | Тест |
| [Open Avatar](#open-avatar) | Walksnail Avatar | Тест | — |
| [fpvOS для Tinkerglass](#fpvos-tinkerglass) | Ascent, BETAFPV P1 и другие на чипе AR8030, прошитые в fpvOS | Тест | Тест, только своя сборка |

### Экран ПК, OSD, темы и вывод видео

| Функция | G3 | N3 | G2 | Integra |
| --- | --- | --- | --- | --- |
| Экран ПК в очках | Shramko, Tinkerglass, OpenG3 | OpenN3Display, Shramko (бета), N3 ROOT, [PC Sim N3](https://github.com/vsserafim/tinkerglass-mod-pcsim-n3) | Goggles Bridge, [Goggles Cast](#goggles-cast), YMirror, HaloOS | Goggles Bridge, Goggles Cast, YMirror, Shramko |
| Head tracking для ПК | Shramko, Tinkerglass | — | HaloOS | HaloOS (тест) |
| Шрифты OSD | Tinkerglass, [OpenG3](#openg3) | [N3 Font](https://github.com/Claus-GS/n3-FontPicker) (тест) | HaloOS | — |
| Темы и фон | Tinkerglass, OpenG3 | Tinkerglass | HaloOS | HaloOS (тест) |
| Видео из очков наружу | [YStreamer](#ystreamer), Tinkerglass, OpenG3, [FPV Studio](https://github.com/knpuma/goggle-3-liveview), [IM-LINK](https://github.com/IMFPV/IM-LINK), [IM-TAP](https://github.com/IMFPV/IM-TAP) | YStreamer, [N3 ROOT](#n3-root) | YStreamer, HaloOS | YStreamer, IM-TAP |

## Мод-платформы и аналог

### Tinkerglass

Открытая платформа модов. Ставится из Chrome или Edge по USB, системный раздел не меняет, работает во временном или постоянном режиме.

- **G3, v01.00.1600.** Аналог с объединением четырёх антенн разработчики считают стабильным. Есть шрифты OSD, темы, фон, звуки, экран ПК, трансляция на ПК, OpenTrack.
- **N3, пока только v01.00.0900.** Поддержка экспериментальная, версия для v01.00.1500 готовится. Для N3 заявлены [аналог](https://github.com/tinkerglass-org/tinkerglass-mod-analog), [фон](https://github.com/tinkerglass-org/tinkerglass-mod-background), [темы](https://github.com/tinkerglass-org/tinkerglass-mod-themes), [список дронов](https://github.com/tinkerglass-org/tinkerglass-mod-aircraft-list) и [мелкие улучшения](https://github.com/tinkerglass-org/tinkerglass-mod-qol). Шрифты OSD, звуки и экран ПК выпущены только для G3. По данным Oscar Liang, аналог для N3 есть в сборке для разработки, а не на основном сайте.

Интересные моды других авторов. Если мода нет в каталоге установщика, его можно добавить по ссылке в режиме разработчика:

- [Whoop Gates](https://github.com/Quintin-Online/tinkerglass-mod-whoopgates): виртуальные гоночные ворота по распечатанным меткам, G3 и N3, бета.
- [ELRS Backpack](https://github.com/FLORIANSV35/tinkerglass-mod-backpack): head tracking и смена канала через аппаратуру с ExpressLRS, G3, бета.
- [AirDrop](https://github.com/Quintin-Online/tinkerglass-mod-airdrop): скачивание записей с SD-карты по Wi-Fi, G3, бета.
- [RAW stream](https://github.com/felizey/tinkerglass-mod-raw-stream): видео с дрона на ПК без пережатия, G3. С H.265 бывают артефакты, лучше H.264.

[Сайт и установщик](https://tinkerglass.org/) · [GitHub](https://github.com/tinkerglass-org/tinkerglass) · [Что проверено на очках](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/safety.md) · [Моды на GitHub](https://github.com/topics/tinkerglass-mod)

### OpenN3Display

Проект только для N3 и только для **v01.00.0900**. Принимает аналог на все четыре антенны, знает 40 каналов, ищет канал сам, пишет DVR на SD-карту. После установки ПК не нужен: аналог включается в меню очков. Ещё умеет показывать в очках экран Windows.

По замеру автора, задержка от камеры до экрана в среднем 29,6 мс: одна камера и одни очки. Для установки нужен компьютер с Windows 10 или 11.

[GitHub](https://github.com/nitinbngowda/OpenN3Display) · [Релизы](https://github.com/nitinbngowda/OpenN3Display/releases) · [Безопасность и восстановление](https://github.com/nitinbngowda/OpenN3Display/blob/main/docs/SAFETY.md)

### HaloOS

Платформа для Goggles 2, встроенная в штатное меню: темы, цветные шрифты OSD, музыка, head tracking, трансляция по Wi-Fi и USB, HDMI-вход через карту захвата.

- **Аналог на G2.** Принимает на четыре антенны, но пока есть только в тестовой версии: в обычную публичную сборку, по словам разработчиков, он войдёт со следующим выпуском. По данным Oscar Liang, бета открыта всем, нужен бесплатный код доступа.
- **Integra.** Идёт закрытый тест. Функций с Wi-Fi и Bluetooth не будет, потому что в очках нет этих модулей.
- **Установка перепрошивает очки.** При первой настройке G2 установщик в несколько шагов ставит нужную версию прошивки. Не отключайте USB и питание, пока он не закончит.

Возможности с пометкой «coming soon» на сайте есть только в тестовой версии. Через тот же установщик можно получить root на юнитах o4 и o4 Pro.

[Сайт](https://halo.racecopter.io/) · [Аналог](https://halo.racecopter.io/analog.html) · [Установщик](https://halo.racecopter.io/installer.html)

### Raven

Аналог для G3 на **v01.00.1600** с объединением четырёх антенн, поиском каналов и DVR. Ставится из браузера, есть временный режим. Своя среда запуска не уживается с другими мод-платформами; для Tinkerglass есть [отдельная альфа-сборка](https://github.com/raven-analog/tinkerglass-mod-raven), которую разработчики ещё не проверили на очках. N3 официально не поддерживается.

[GitHub](https://github.com/raven-analog/raven) · [Установщик](https://github.com/raven-analog/raven-webflasher) · [Релизы](https://github.com/raven-analog/raven/releases)

### OpenGoggles

Аналог, меню, DVR, темы и звуки для G3 на **v01.00.1600**. Чтобы запускаться при включении, меняет штатный файл `gps.default.so` в `/vendor`, поэтому риск выше, чем у временных модов. Установщик для Windows сначала сохраняет копию файла.

[GitHub](https://github.com/morrob955/OpenGoggles)

### Shramko Analog FPV Link

Альфа-версия аналога.

- **G3:** для v01.00.1600 автор советует v0.6.0, внутри работает приёмник Tinkerglass. Для v01.00.1400 есть отдельный пакет.
- **N3:** пакет v0.7.0 для v01.00.0900 работает до выключения очков и принимает на две антенны. У автора нет N3, сам он этот пакет не проверял.
- **G2:** тоже только временный запуск, сначала нужен root через [OpenG2](#openg2).

[GitHub](https://github.com/AndriiShramko/shramko-analog-fpv-link) · [Релизы](https://github.com/AndriiShramko/shramko-analog-fpv-link/releases)

### OpenDJI

Исследования радиомодулей, прошивок и интерфейса G2, G3 и N3, на которые опираются многие проекты из этого каталога. Полезен разработчикам. Если нужно просто летать на аналоге, выбирайте готовый мод.

[GitHub](https://github.com/LAP87/OpenDJI)

### OpenG3

Темы, шрифты и цвета OSD, экран ПК в очках, трансляция на ПК и в OBS. Только для G3 на **v01.00.1600**, нужен компьютер с Windows.

Чтобы моды загружались при каждом включении, установщик меняет одну из библиотек DJI. Исходную он сохраняет и возвращает при удалении. Автор проверял мод только с Avata 2, работу с o4 Pro и другими юнитами не проверял. Аналога нет, автор может вернуться к нему в январе 2027 года.

[GitHub](https://github.com/LeZed97/OpenG3)

## HDZero и другие цифровые системы

### OpenOFDM

Мод для Tinkerglass: принимает видео HDZero на радиомодуль очков, без внешнего приёмника. Работает на G3 с v01.00.1600 и N3 с v01.00.0900. Разработчики предупреждают, что картинка может зависнуть и дрон можно потерять. Версия для N3 ещё более сырая, её просят ставить только тестеров.

[Сайт и установщик](https://openofdm.org/) · [GitHub](https://github.com/OpenOFDM/openofdm)

### fpvOS для Tinkerglass { #fpvos-tinkerglass }

Ранняя альфа для приёма [fpvOS](https://github.com/gehee/fpvOS), открытой прошивки для цифровых систем на чипе AR8030: Caddx Ascent, BETAFPV P1, Skyzone, HGLRC. Со стоковой прошивкой передатчика мод не работает.

На G3 с v01.00.1600 было несколько коротких полётов, и только с BETAFPV P1. Ascent и другие передатчики с модом не проверяли. На N3 с v01.00.0900 его запускали на столе на одних очках, готового пакета нет.

!!! warning "очки не только принимают, но и передают"
    До включения очков поставьте антенны на все разъёмы. На N3 мощность передатчика не регулируется, и защиты от перегрева нет.

[GitHub](https://github.com/bkleiner/tinkerglass-mod-fpvos)

### Open Avatar

Мод для Tinkerglass: принимает видео Walksnail Avatar на радиомодуль G3, без внешнего приёмника. Работает только на G3 с v01.00.1600. Это альфа-версия, первая сборка вышла 29.12.2026.

**Живое видео есть, но пока только на столе.** Автор проверял мод на одних очках с двумя передатчиками Moonlight, на расстоянии в несколько метров. В полёте мод не испытывали, другие передатчики Avatar тоже.

По замерам автора:

- картинка 1080p60 или 720p100, задержка от камеры до экрана около 34 мс;
- работают привязка, смена канала, настройки камеры и OSD из Betaflight;
- при сильных помехах картинка может рассыпаться, а после потери связи возвращается примерно за 4 секунды.

!!! warning "очки не только принимают, но и передают"
    До включения очков поставьте антенны на все разъёмы. Не ставьте мод вместе с fpvOS: оба занимают радиомодуль.

[GitHub](https://github.com/Rockthecasbahh/open-avatar) · [Релизы](https://github.com/Rockthecasbahh/open-avatar/releases)

### OpenIPC

Мод для G3 [g3-openipc](https://github.com/wdunn001/g3-openipc) только разрабатывается: на очках его ещё не запускали, видео он не показывает.

## Экран ПК и вывод видео

### Shramko Goggles Link

Показывает экран компьютера в очках по USB: симуляторы, видео, на G3 ещё и head tracking.

- **G3:** работает на v01.00.1300, v01.00.1400 и v01.00.1600. У части владельцев установка не проходит, причина неизвестна.
- **Integra:** работает, проверено на v01.09.0000.
- **N3:** бета, только v01.00.0900 и v01.00.0400.
- **G2:** бета.

[GitHub](https://github.com/AndriiShramko/shramko-goggles-link)

### Goggles Bridge

Передаёт экран Windows или macOS в Goggles 2 и Integra через штатный режим DJI Virtual Flight. Прошивку не меняет. Автор проверял G2 на v01.11.0000, v01.12.0000 и v01.14.0000, Integra на v01.09.0000.

[GitHub](https://github.com/Ammaar-Alam/goggles-bridge)

### Goggles Cast

Передаёт экран Windows в Goggles 2 и Integra по USB через DJI Virtual Flight, 60 или 100 Гц. Прошивку не меняет. Ставится обычным установщиком, Python не нужен, но нужен USB-драйвер из DJI Assistant 2 и кабель USB-A — USB-C. По Wi-Fi работает только на очках с HaloOS.

[GitHub](https://github.com/baldden/goggles-cast) · [Релизы](https://github.com/baldden/goggles-cast/releases)

### YMirror

Показывает экран Android-телефона или компьютера в Goggles 2 и Integra по USB. Прошивку не меняет. Готовых сборок пока нет, приложение нужно собирать из исходников. Если это не подходит, возьмите [Goggles Bridge](#goggles-bridge) или [Goggles Cast](#goggles-cast).

[GitHub](https://github.com/YLabs-FPV/YMirror)

### Goggles 2 Android Bridge

Приложение для Android выводит в Goggles 2 экран или камеру телефона, картинку с USB-приёмника аналога или с карты захвата HDMI. Работает через DJI Virtual Flight, взлом очков не нужен.

[GitHub](https://github.com/devilcg/goggles2-android-bridge) · [Релизы](https://github.com/devilcg/goggles2-android-bridge/releases)

### YStreamer

Не мод, а программа для Raspberry Pi 4B. Забирает видео из G2, Integra, G3 или N3 по USB и отдаёт на HDMI, в браузер, RTSP, SRT, RTMP и UDP, умеет записывать. Очки V1 и V2 поддерживает экспериментально.

[Сайт и документация](https://ystreamer.yarosfpv.com/) · [GitHub](https://github.com/YLabs-FPV/YStreamer)

## Инструменты для разработчиков

### Toolya

Root и ADB для G3 из браузера, захват экрана, управление интерфейсом. Проверен на v01.00.0900, v01.00.1500 и v01.00.1600.

[Веб-интерфейс](https://toolya.dev/) · [GitHub](https://github.com/grom-labs/toolya)

### N3 ROOT

Программа для Windows: root на N3 до перезагрузки, темы, экран ПК в очках и вывод видео из очков на ПК. Проверена на v01.00.0900, поддержка v01.00.1300 экспериментальная.

Автор предупреждает: запись в системный раздел `/system` превращает очки в кирпич, и способа восстановить их нет. Сама программа туда не пишет.

[GitHub](https://github.com/E420Z/DJI-GOGGLE-N3-ADB-ROOT-SHELL-APP)

### OpenG2

Root для Goggles 2. Получают его на v01.05.0000, после чего очки можно обновить до v01.14.0000 с сохранением доступа. Весь путь автор прошёл один раз на одних очках. Аналога нет.

[GitHub](https://github.com/unRealityWorks/OpenG2)

## N3: какие прошивки подходят для модов { #dji-goggles-n3-что-действительно-известно }

Коротко: **выпущенные моды рассчитаны на v01.00.0900**. Если они вам нужны сейчас, не обновляйтесь.

| Прошивка N3 | Root | Моды |
| --- | --- | --- |
| v01.00.0900 | Есть | Работают выпущенные версии |
| v01.00.1000, v01.00.1100, v01.00.1300 | Получен новым способом на одних очках | Не проверены |
| v01.00.1500 | Получен новым способом | Tinkerglass и его аналог проверены на столе, но ещё не выпущены |

Старый способ получить доступ в v01.00.1000 закрыли, поэтому OpenN3Display и другие моды просят не обновляться. В конце декабря 2026 года разработчики Tinkerglass нашли обход, который работает и на новых версиях. Поддержка v01.00.1500 [ждёт выпуска](https://github.com/tinkerglass-org/tinkerglass/pull/358), [аналог для неё](https://github.com/tinkerglass-org/tinkerglass-mod-analog/pull/93) ещё не проверяли в полёте. Новые версии модов Tinkerglass для N3 планируют выпускать только под v01.00.1500.

**Можно ли откатиться?** Разработчик Tinkerglass вернул очки на v01.00.0900 и проверил на них моды. OpenDJI по файлам прошивок тоже пришёл к выводу, что до v01.00.1300 включительно защита от отката выключена, и советует DJI Assistant 2. Успешный пример пока один, поэтому это не гарантия.

Источники: [поддержка v01.00.1500 в Tinkerglass и замеры на пяти прошивках](https://github.com/tinkerglass-org/tinkerglass/pull/358), [OpenN3Display](https://github.com/nitinbngowda/OpenN3Display#compatibility-and-safety), [разбор прошивок OpenDJI](https://github.com/LAP87/OpenDJI/blob/main/findings/firmware/zv300-firmware-matrix.md), [релизы DJI](https://www.dji.com/goggles-n3/downloads).

## Закрытые, ранние и старые проекты

- [AnalG3N](https://github.com/0x796935/AnalG3N): в архиве, автор перешёл в Tinkerglass.
- [Analog-N3](https://github.com/TamairNV/analog-n3): прекращён, разработка продолжается в Tinkerglass. Перед переходом удалите старый мод.
- [GxVRX](https://github.com/Twotoz/GxVRX): root для G2 на v01.05.0000, аналога пока нет.
- [TWGlass](https://github.com/ArkanaDigital/TWGlass) и [G3 Fusion](https://github.com/perico85/g3-fusion): сборки на основе Tinkerglass со своими меню и темами.
- [WTFOS](https://github.com/fpv-wtf/wtfos): для старых DJI FPV Goggles V1 и V2. Goggles 2, Integra и Goggles 3 не поддерживает. Не путайте Goggles 2 и FPV Goggles V2.

## Обзоры

- [Oscar Liang: сравнение аналоговых модов для G3, N3, G2 и Integra](https://oscarliang.com/dji-goggles-mods/), обновлено 29.12.2026
- [Joshua Bardwell: обзор модов](https://www.fpvknowitall.com/dji-goggles-3-analog-mods-info-brief/), обновлено 14.12.2026
- [Mads Tech FPV Wiki](https://fpvwiki.co.uk/dji-goggles-3-hacks-mods)

Нашли ошибку или проверили мод на своих очках? Напишите в [чат DJI FPV RU](https://t.me/djifpvru) или создайте [Issue](https://github.com/benmozes/djifpvdocs/issues). Укажите модель и версию прошивки.
