---
icon: material/bug-outline
title: Известные баги
description: 'Известные баги очков и юнитов DJI: какие уже исправлены, а какие ещё нет'
glightbox: true
---

# Известные баги

* :material-bug-play-outline:{ .red_cross } баг не исправлен
* :material-bug-check:{ .green_check } баг исправлен

## :material-bug-check:{ .green_check }  Goggles 3 и Goggles N3 мешают ELRS 2.4

!!! note ""
    начиная с Goggles 3 и Goggles N3 DJI перевели протокол управления юнитами из связки 
    !!! quote ""
        FPV Remote Controller :material-arrow-left-right: Air Unit</br>
        FPV Remote Controller :material-arrow-left-right: Goggles
    в связку 
    !!! quote ""
        FPV Remote Controller :material-arrow-left-right: Goggles :material-arrow-left-right: Air Unit
    
    это позволило убрать кучу железа из Remote Controller и оставить только чипы связи для <a href="https://fpvwiki.co.uk/dji-fpv-remote-v3" target="_blank">2.4 GFSK</a>, поэтому без FPV Remote Controller очки шумят в эфире 2.4 ГГц 

    ELRS 2.4 до версии 3.5.3 включительно мог <a href="https://github.com/ExpressLRS/ExpressLRS/pull/3154" target="_blank">принять этот шум за свой сигнал</a>: LQ резко падал, иногда вплоть до RXLoss

!!! success "fixed"
    исправлено в <a href="https://github.com/ExpressLRS/ExpressLRS/releases/tag/3.5.4" target="_blank">ExpressLRS V3.5.4</a>

## :material-bug-check:{ .green_check }  низкий битрейт o4/o4 pro

при автоматическом выборе канала юниты o4 выдают не больше 15/30 Mbps

!!! success "fixed"
    обновите прошивку o4 Air Unit или o4 Air Unit Pro до версии v01.00.03.00 или выше