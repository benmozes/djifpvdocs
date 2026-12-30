---
tags:
  - s2
  - e3t
  - third_gen
  - vtx
title: DJI o4 Pro Air Unit
description: 'Актуальная прошивка o4 Pro, характеристики, совместимость с очками, схема подключения и CAD-файлы'
---
# DJI o4 Pro Air Unit
<figure markdown="span">
  ![Image title](./images/light_o4_pro.webp#only-light){ width="50%" }
  ![Image title](./images/dark_o4_pro.webp#only-dark){ width="50%" }
  <figcaption>DJI o4 Pro Air Unit</figcaption>
</figure>

### дата релиза
- 2025-01-09

### актуальная прошивка
!!! danger ""
    :material-battery-plus-outline:{ .red_cross } для активации и для калибровки камеры после замены нужно внешнее питание
!!! success ""
    :material-usb-c-port:{ .green_check } для прошивки хватит питания от USB
!!! warning ""
    :material-microsoft-windows: если юнит не активируется, проверьте, что у вашей учётной записи есть права администратора

- v01.00.08.00
- рекомендуемый софт для прошивки - <a href="https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series" target="_blank">DJI Assistant 2 (Consumer Drones Series):octicons-link-external-16:</a>
    - [зеркало](https://www.djifpv.ru/knowledge_base/dji_assistant/#dji-assistant-2-consumer-drone-series) :material-file-download-outline:

### официальные инструкции от DJI

см. [туториалы](https://www.djifpv.ru/knowledge_base/dji_tutorials/)

### ключевые параметры
??? abstract "список параметров"
    1. **Вес**
        - Air Unit (без модуля камеры): 15.6 г
        - Air Unit (включая модуль камеры): 32 г
        - антенна: ~2.1 г (каждая)
    2. **Размеры**
        - передатчик: 33.5×33.5×13 мм
        - камера: 25.55×20×23.30 мм
        - коаксиальный кабель: 130 мм
        - 6 pin кабель к полетнику: 100 мм
        - антенна: 110 мм
    3. **Частота**
        - 5.170-5.250 ГГц [^1]
        - 5.725-5.850 ГГц
    4. **Мощность передачи (EIRP[^2])**
        - <33 dBm (FCC) ~2Вт
        - максимальная мощность доступная для выбора - 1200мВт
    5. **Формат передачи видео в очки**
        - 1080P@30/48/50/60/100fps
    6. **Каналы**
        - авто
        - ручные настройки:
            - при работе с DJI Goggles 3 или DJI Goggles N3:
            - 60/40/20/10 MHz
            - при работе с DJI Goggles 2 или Goggles Integra：
            - 40/20/10 MHz
    6. **Сенсор**
        - 1/1.3 дюйма CMOS сенсор
    7. **Линза**
        - FOV: 155°
        - The equivalent focal length: 12 mm
        - Aperture: f/2.8
        - Focus: 0.6 m to ∞ 
    8. **Диапазон ISO**
        - 100-25600 
    9. **Разрешение видео**
        - 4K (4:3): 3840×2880@30/48/50/60fps
        - 4K (16:9): 3840×2160@30/48/50/60/100/120fps
        - 2.7K (4:3): 2888×2016@30/48/50/60fps
        - 2.7K (16:9): 2688×1512@30/48/50/60/100/120fps
        - 1080p (4:3): 1440×1080@30/48/50/60/100/120fps
        - 1080p (16:9): 1920×1080@30/48/50/60/100/120fps
    10. **Формат видео**
        - MP4
    11. **Максимальный битрейт видео**
        - 130 Mbps
    12. **Цветовые режимы**
        - Normal Mode
        - D-Log M
    13. **Настраиваемая ширина угла камеры**
        - Standard
        - Wide-Angle
        - Ultra Wide-Angle
    14. **Стабилизация изображения**
        - RockSteady 3.0+[^3]
        - Stabilization function off (supports Gyroflow)
    15. **Диапазон питания o4 Air Unit Pro**
        - 7.4-26.4 V
    16. **Поддерживаемые карты памяти**
        - microSD (до 512 GB)
    17. **Рекомендованные карты памяти**
        - Lexar Professional 1066x 64GB U3 A2 V30 microSDXC
        - Lexar Professional 1066x 128GB U3 A2 V30 microSDXC
        - Lexar Professional 1066x 256GB U3 A2 V30 microSDXC
        - Lexar Professional 1066x 512GB U3 A2 V30 microSDXC
        - Kingston CANVAS GO! Plus 64GB U3 64GB/A2/V30 microSDXC
        - Kingston CANVAS GO! Plus 128GB U3 64GB/A2/V30 microSDXC
        - Kingston Canvas GO! Plus 256GB U3 A2 V30 microSDXC
        - Kingston Canvas GO! Plus 512GB U3 A2 V30 microSDXC

### совместимость
* очки:
    * :material-link-off:{ .red_cross } DJI FPV Goggles
    * :material-link-off:{ .red_cross } DJI FPV Goggles V2
    * :material-link:{ .green_check } DJI Goggles 2[^4]
    * :material-link:{ .green_check } DJI Goggles Integra[^5]
    * :material-link:{ .green_check } DJI Goggles 3
    * :material-link:{ .green_check } DJI Goggles N3
* аппаратура управления:
    * :material-link-off:{ .red_cross } FPV Remote Controller 
    * :material-link:{ .green_check } FPV Remote Controller 2[^6]
    * :material-link:{ .green_check } FPV Remote Controller 3[^7]
* модификация прошивки
    * :material-link-off:{ .red_cross } WTFOS

### схема подключения

распиновка DJI o4 Pro Air Unit 

<figure markdown="span">
![Image title](./images/o4pro_wiring_light.png){ width="100%" .on-glb }
<figcaption>o4 Pro Air Unit wiring</figcaption>
</figure>

### cad файлы
* оригинал на <a href="https://grabcad.com/library/dji-o4-air-unit-pro-1" target="_blank">GrabCAD</a>
* <a href="https://storage.yandexcloud.net/djifpv.ru/dji-o4-air-unit-pro.zip" target="_blank">зеркало</a>

[^1]: не для всех регионов
[^2]: EIRP — мощность после антенны, с учётом её усиления, по методике FCC
[^3]: При включенной стабилизации RockSteady доступен только нормальный (Standard) угол камеры
[^4]: с ограничениями: нет race mode и канала шириной 60 MHz (60 Mbit) 
[^5]: с ограничениями: нет race mode и канала шириной 60 MHz (60 Mbit) 
[^6]: при работе с очками Goggles 2/Integra
[^7]: при работе с очками Goggles 3/Goggles N3
