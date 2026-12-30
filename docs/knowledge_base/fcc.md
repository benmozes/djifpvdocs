---
icon: simple/fcc
tags:
    - first_gen
    - second_gen
    - third_gen
title:  FCC хак
description: Как снять ограничение мощности и открыть больше каналов
---
# FCC hack

* :material-roman-numeral-1: первое поколение:
    - Air Unit + DJI FPV Goggles/DJI FPV Goggles V2
    - Caddx Vista + DJI FPV Goggles/DJI FPV Goggles V2
* :material-roman-numeral-2:/:material-roman-numeral-3: второе и третье поколение:
    - Air Unit + Goggles 2/Integra
    - Caddx Vista + Goggles 2/Integra
    - o3 Air Unit + DJI FPV Goggles V2/Goggles 2/Integra/Goggles 3
    - o4 Air Unit + Goggles 2/Integra/Goggles 3/Goggles N3
    - o4 Air Unit Pro + Goggles 2/Integra/Goggles 3/Goggles N3

=== ":material-roman-numeral-1: первое поколение"
    
    
    ???+ info
        * во время хака очков юнит должен быть выключен
        * во время хака передатчика очки должны быть выключены
        * если создаёте файлы сами, включите показ расширений и проверьте, что расширение правильное:
        * :material-microsoft-windows: проводник → Вид → Параметры → Вид → снять галочку _“Скрывать расширения для зарегистрированных типов файлов”_
        * :material-apple-finder: Finder → Настройки → Дополнения → поставить галочку Показывать все расширения имен файлов

    1. naco.txt + naco\_pwr.txt <a href="https://storage.yandexcloud.net/djifpv.ru/naco_files.zip" target="_blank">скачать файлы:material-file-download-outline:</a>
    2. извлечь из архива
        - очки
            - если хватает 700 mW, ничего делать не нужно
            - если нужна большая мощность:
                - скопировать файл naco\_pwr.txt на SD карту очков;
                - перезагрузить очки (выключить, включить, дождаться загрузки)
        - Air Unit/Caddx Vista
            - Скопировать файл _naco.txt_ на SD Air Unit’а или напрямую на Caddx Vista (да, в Vista нет SD карты, но она отлично определяется как съёмный диск);
            - перезагрузить передатчик (выключить, включить)

    !!! success ""
        _Проверить, сработал ли хак, можно по числу каналов: на 25 Мбит их должно быть 8, на 50 Мбит — 4._


    После хака файлы на устройствах можно не хранить.

    Если после обновления прошивки очков и видеомодуля режим FCC не работает, повторите хак.

    Если запутались в файлах, скопируйте оба и в очки, и в видеомодуль.

    ???+ info "список параметров naco.txt"
        * 1 – FCC mode for US, 8 Channels
        * 2 – FCC mode for Canada 4 Channels
        * 3 – HK CE 4 Channels
        * 4 – CN SRRC 4 Channels
        * 5 – JP Japan 3 Channels
        * 6 – KR Korea 4 Channels
        * 7 – BR Brazil 4 Channels
        * 8 – FR CCA 4 Channels

=== ":material-roman-numeral-2:/:material-roman-numeral-3: второе и третье поколение"
    
    ???+ info
        * во втором и третьем поколении DJI сильно упростили FCC hack: достаточно положить в очки один файл
        * в архиве пустой файл без расширения и с нулевым размером: так и должно быть

    1. ham_cfg_support <a href="https://storage.yandexcloud.net/djifpv.ru/ham_cfg_support.zip" target="_blank">скачать файл:material-file-download-outline:</a>
    2. извлечь из архива
    3. поместить в корень microSD карты очков

    !!! success ""
        _Проверить, сработал ли хак, можно по числу каналов: на 40 MHz их должно быть 3._
