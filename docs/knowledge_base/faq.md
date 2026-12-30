---
icon: material/frequently-asked-questions
title: FAQ
description: 'Дальность, антенны и разъёмы, FCC, OSD, запись DVR, Gyroflow и файлы .LRF: короткие ответы на частые вопросы'
glightbox: true
---

## какие лимиты дальности?
!!! tip ""
    Результаты замеров в режиме FCC.

    | Air Unit                     |             FPV Goggles |       FPV Goggles V2 |       Goggles 2/Integra |       Goggles 3 |       Goggles N3 |
    |:-----------------------------|------------------------:|----------------------:|-------------------------:|-----------------:|------------------:|
    |     FPV Air Unit/Caddx Vista |                 13.4км |               13.4км |                    30км |              ❌ |               ❌ |
    |     o3 Air Unit              |                    ❌ |               23.4км |                  23.4км |           <span style="background-color: #ffeeba; padding: 0.2em 0.4em; border-radius: 4px; color: #212529;">25.5км</span>[^1] |               ❌ |
    |     o4 Air Unit              |                    ❌ |                  ❌ |                  25.5км |           25.5км |            25.5км |
    |     o4 Air Unit Pro          |                    ❌ |                  ❌ |                  25.5км |           28.3км |            28.3км |

[^1]: по Goggles 3 + o3 Air Unit информация не подтверждена

## что с чем совместимо?
!!! tip ""
    см. [общая таблица совместимости](compatibility.md#общая-таблица-совместимости)

## какой ассистент нужен?
!!! tip ""
    см. [DJI Assistant 2](dji_assistant.md)

    !!! note "для первого поколения:"

        * DJI Air Unit
        * Caddx Vista
        * DJI FPV Goggles
        * DJI FPV Goggles V2

        скачайте [DJI Assistant 2 (DJI FPV series)](dji_assistant.md#dji-assistant-2-dji-fpv-series)

    !!! note "для второго и третьего поколения:"

        * DJI o3 Air Unit
        * DJI o4 Air Unit
        * DJI o4 Air Unit Pro
        * DJI Goggles 2
        * DJI Goggles Integra
        * DJI Goggles 3
        * DJI Goggles N3

        скачайте [DJI Assistant 2 (Consumer Drone Series)](dji_assistant.md#dji-assistant-2-consumer-drone-series)

## можно ли заменить антенны на очках?
!!! tip ""
    | очки                   | возможность замены антенн   | разъём   |
    |:-----------------------|------------------------------:|--------------:|
    | DJI FPV Goggles        | да, все четыре                | RP-SMA        |
    | DJI FPV Goggles V2     | да, все четыре                | RP-SMA        |
    | DJI Goggles 2          | да, две внешние               | MCX           |
    | DJI Goggles Integra    | ❌                            | ❌            |
    | DJI Goggles 3          | ❌                            | ❌            |
    | DJI Goggles N3         | ❌                            | ❌            |

## какой разъём антенны на юните?
!!! info "MMCX"
    * DJI FPV Air Unit
!!! info "U.FL"
    * Caddx Vista
    * o3 Air Unit
    * o4 Air Unit
    * o4 Air Unit Pro

    !!! note ""
        он же I-PEX MHF I, IPEX1, IPX1, MHF, MHF I, MHF1, AMC, MCRF, GS, TXR, UM, UMC, UMCX, ultra-miniature coaxial
## какой разъём антенны на очках? { #какой-разъем-антенны-на-очках }
!!! tip ""
    см. [можно ли заменить антенны на очках?](#можно-ли-заменить-антенны-на-очках)

## как снять ограничение мощности (FCC hack)? { #как-сделать-хак }
!!! tip ""
    см. [FCC hack](fcc.md#fcc-hack)

## как настроить OSD?
!!! tip ""
    см. [Настройка OSD](osd.md#настройка-osd)

## взаимозаменяемы ли коаксиальные шлейфы o4 и o4 Pro? { #можно-ли-заменить-coaxial-шлейфы-o4-и-o4-pro }
!!! success "да"
    разъёмы и распиновка одинаковые, отличается только длина: 50 мм у o4 и 130 мм у o4 Pro

## можно ли записывать OSD на DVR в очках?
!!! failure "нельзя: первое поколение очков"

    * FPV Goggles (V1)
    * FPV Goggles V2

!!! success "можно: второе и третье поколение очков"

    * Goggles 2
    * Goggles Integra
    * Goggles 3
    * Goggles N3

    !!! warning ""
        в Goggles 2 и Goggles Integra этой настройки нет в меню, если они работают с DJI FPV Air Unit или Caddx Vista</br></br>чтобы включить или отключить запись, переключите очки в режим o3 и измените настройку там: она сохранится и для юнитов первого поколения

    === "RU"
        настройки → камера → расширенные настройки камеры → запись обзора камеры :material-toggle-switch-outline:

    === "EN"
        settings → camera → advanced camera settings → camera view record :material-toggle-switch-outline:

## какие настройки нужны для стабилизации видео в Gyroflow?
!!! tip ""
    * отключите внутреннюю стабилизацию RockSteady (EIS)
    * выберите широкий угол камеры (wide)
    !!! warning "не ищите отдельный файл с данными гироскопа"
        при таких настройках данные гироскопа уже встроены в видео

## что за .LRF файлы и можно ли их отключить?
!!! failure "нельзя"
    * это копии видео в низком разрешении для предпросмотра
    * камера создаёт их сама, но не всегда: от чего это зависит, мы пока не знаем
    * настройки, которая их отключает, нет

## как подключить юнит к полетному контроллеру?
!!! tip ""
    * по схеме подключения (wiring diagram) вашего полётного контроллера
    * распиновка юнитов:
    === "FPV Air Unit"
        <figure markdown="span">
        ![Image title](./images/og_au_wiring_light.png){ width="100%" .on-glb }
        <figcaption>FPV Air Unit wiring</figcaption>
        </figure>
    === "Caddx Vista"
        <figure markdown="span">
        ![Image title](./images/caddx_vista_wiring_light.png){ width="100%" .on-glb }
        <figcaption>Caddx Vista wiring</figcaption>
        </figure>
    === "o3 Air Unit"
        <figure markdown="span">
        ![Image title](./images/o3_wiring_light.png){ width="100%" .on-glb }
        <figcaption>o3 Air Unit wiring</figcaption>
        </figure>
    === "o4 Air Unit"
        <figure markdown="span">
        ![Image title](./images/o4lite_wiring_light.png){ width="100%" .on-glb }
        <figcaption>o4 Air Unit wiring</figcaption>
        </figure>
    === "o4 Pro Air Unit"
        <figure markdown="span">
        ![Image title](./images/o4pro_wiring_light.png){ width="100%" .on-glb }
        <figcaption>o4 Pro Air Unit wiring</figcaption>
        </figure>

## как активировать юнит?
!!! tip ""
    - установите нужный DJI Assistant 2
        - см. [какой ассистент нужен](#какой-ассистент-нужен)
    - подключите питание; какое нужно, зависит от юнита:
        - DJI FPV Air Unit
            - :material-battery-plus-outline:{ .red_cross } нужно внешнее питание
        - Caddx Vista
            - :material-battery-plus-outline:{ .red_cross } нужно внешнее питание
        - DJI o3 Air Unit
            - :material-usb-c-port:{ .green_check } хватит питания от USB
        - DJI o4 Air Unit
            - :material-battery-plus-outline:{ .red_cross } нужно внешнее питание
        - DJI o4 Pro Air Unit
            - :material-battery-plus-outline:{ .red_cross } нужно внешнее питание

## почему падает связь ELRS 2.4 при работе с Goggles 3 или Goggles N3?
!!! tip ""
    см. [Goggles 3 и Goggles N3 мешают ELRS 2.4](known_bugs.md#goggles-3-и-goggles-n3-мешают-elrs-24)