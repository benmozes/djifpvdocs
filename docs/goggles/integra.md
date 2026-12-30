---
tags:
  - p1
  - e3t
  - second_gen
title: DJI Goggles Integra
description: 'Актуальная прошивка Goggles Integra, совместимость с юнитами, характеристики, расположение антенн и трансляция на другие очки'
---
# DJI Goggles Integra
<figure markdown="span">
  ![Image title](./images/goggles_integra_light.webp#only-light){ width="50%" }
  ![Image title](./images/goggles_integra_dark.webp#only-dark){ width="50%" }
  <figcaption>DJI Goggles Integra</figcaption>
</figure>

### дата релиза
- 2023-03-28

### актуальная прошивка
- v01.11.0000
- рекомендуемый софт для прошивки - <a href="https://www.dji.com/downloads/softwares/dji-assistant-2-consumer-drones-series" target="_blank">DJI Assistant 2 (Consumer Drones Series):octicons-link-external-16:</a>
    - [зеркало](https://www.djifpv.ru/knowledge_base/dji_assistant/#dji-assistant-2-consumer-drone-series) :material-file-download-outline:

### совместимость
* юниты:
    * :material-link:{ .green_check } Air Unit[^1]
    * :material-link:{ .green_check } Air Unit (lite) aka Caddx Vista/Runcam Link[^2]
    * :material-link:{ .green_check } o3 Air Unit
    * :material-link:{ .green_check } o4 Air Unit
    * :material-link:{ .green_check } o4 Air Unit pro
* аппаратура управления:
    * :material-link-off:{ .red_cross } FPV Remote Controller 
    * :material-link:{ .green_check } FPV Remote Controller 2
    * :material-link-off:{ .red_cross } FPV Remote Controller 3
* модификация прошивки
    * :material-link-off:{ .red_cross } WTFOS

### ключевые параметры
??? abstract "список параметров"
    1. **Вес**
        - ~410 г (включая батарею)
    2. **Размер дисплея**
        - 0.49 дюйма x2
    3. **Разрешение дисплеев**
        - 1920×1080 на каждый
    4. **Частота дисплеев**
        - до 100 Гц
    5. **Диапазон частот**
        - 2.400-2.4835 ГГц [^3]
        - 5.725-5.850 ГГц 
    6. **Формат видеопередачи и записи**
        - MOV
    7. **Поддерживаемые форматы видео**
        - MP4, MOV (video formats: H.264, H.265; audio formats: AAC, PCM)
    8. **Диапазон питания**
        - :warning: для USB type-C 5.6-8.4V 
    9. **FOV**
        - 44°
    10. **Диапазон межзрачкового расстояния**
        - 56-72 мм
    11. **Разъем питания**
        - встроенная батарея, которая заряжается по USB type-C
        - можно заряжать во время полета от powerbank с поддержкой Power Delivery
        - максимальная мощность зарядки 15Вт (в выключенном состоянии)
        - ёмкость 2450 mAh
    12. **Разъем антенн**
        - антенны несъемные[^4]
    13. **Формат карт памяти** 
        - microSD (до 512GB)
    14. **AV-in**
        - нет 
    15. **Подстройка диоптрий**
        - нет[^5]
    16. **GPS**
        - да[^6]

### расположение антенн

<figure markdown="span">
  ![Антенны DJI Goggles Integra — 2 × TX/RX, 2 × RX](./images/goggles_integra_antennas_light.webp#only-light){ width="85%" }
  ![Антенны DJI Goggles Integra — 2 × TX/RX, 2 × RX](./images/goggles_integra_antennas_dark.webp#only-dark){ width="85%" }
  <figcaption>TX/RX — приём и передача, RX — только приём. Расположение антенн показано схематично.</figcaption>
</figure>

### audience mode/broadcast (трансляция)
* :material-link-off:{ .red_cross }  DJI FPV Goggles
* :material-link:  DJI FPV Goggles V2
    * :material-link-off:{ .red_cross } первое поколение юнитов
    * :material-link:{ .green_check } o3 Air Unit
* :material-link:{ .green_check }  DJI Goggles 2
* :material-link:{ .green_check }  DJI Goggles Integra
* :material-link-off:{ .red_cross }  DJI Goggles 3
* :material-link-off:{ .red_cross }  DJI Goggles N3
    

[^1]: видеопередатчик должен быть на прошивке v01.01.00.00
[^2]: видеопередатчик должен быть на прошивке v01.01.00.00
[^3]: используется с Avata и другими готовыми дронами DJI в странах, где диапазон 5.8 ГГц не разрешён
[^4]: можно заменить две внешние антенны, но это потребует разбора очков. NB: это не хотелка DJI, а требование сертификации 
[^5]: в комплекте есть набор съемных линз с разными поправками диоптрий
[^6]: используется только в США, где, согласно правилам Remote ID, нужно передавать и точку пилота; на работу DIY юнитов не влияет

