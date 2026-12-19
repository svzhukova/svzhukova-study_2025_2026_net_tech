---
## Front matter
title: "Лабораторная работа № 8"
subtitle: "Адресация IPv4 и IPv6. Туннелирование IPv6 поверх IPv4"
author: "Жукова София Викторона"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Изучение принципов маршрутизации в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.


# Выполнение лабораторной работы

Cоздадим новый проект в GNS3. В рабочем пространстве разместим и соединим устройства в соответствии с топологией, приведённой на рис. 8.1. Используем маршрутизаторы VyOS.
Изменим отображаемые названия устройств. На соединении между первым и третьим маршрутизаторами подключим анализатор трафика. (рис. [-@fig:001]).

![Топология](image/1.png){#fig:001 width=70%}

Присвоим адреса оконечным устройствам PC1 и PC2 в соответствии с данными в табл. 8.1(рис. [-@fig:002]).

![PC1](image/2.png){#fig:002 width=70%}

Для всех маршрутизаторов перейдем в режим конфигурирования, изменим имя устройства и удалим указание на назначение ip-адреса по dhcp для интерфейса eth0:(рис. [-@fig:003]).

![Выполнение](image/4.png){#fig:003 width=70%}

Настроим адреса на интерфейсах маршрутизаторов (рис. [-@fig:004]).

![Натсройка](image/3.png){#fig:004 width=70%}

На маршрутизаторе 2 и 3 (рис. [-@fig:005]).

![маршрутизатор 2](image/5.png){#fig:005 width=70%}

Убедимся, что на PC появились адреса ближайших к ним маршрутизаторов (рис. [-@fig:006]).

![Появилось](image/6.png){#fig:006 width=70%}


Настроим маршрутизацию IPv4(рис. [-@fig:007]).

![Настройка](image/7.png){#fig:007 width=70%}


Тоже самое для 2 и 3(рис. [-@fig:008]).

![3](image/8.png){#fig:008 width=70%}


Проверим маршруты(рис. [-@fig:009]).

![Туннель работает](image/9.png){#fig:009 width=70%}

Вывод **после включения RIP**

| Команда | Результат | Как это объяснить |
|---|---|---|
| `trace 10.0.0.2` | 1 прыжок: 10.0.0.2 | R3 в непосредственно подключённой сети, маршрут не нужен |
| `trace 20.0.0.1` | 1 прыжок: 20.0.0.1 | пакет идёт на R3, а 20.0.0.1 это адрес самого R3 на `eth1`, поэтому он отвечает сразу |
| `trace 20.0.0.2` | 2 прыжка: 10.0.0.2, затем 20.0.0.2 | путь R1 → R3 → R2, маршрут в сеть 20.0.0.0/8 gw-01 узнал по RIP |

Первый `trace` дольше (5–6 мс против 1 мс), потому что в нём сработал ARP. 


Создадим туннель IPv6 через сеть IPv4:. (рис. [-@fig:010]).

![Создадим](image/10.png){#fig:010 width=70%}

Тоже самое для маршрутизатора 2(рис. [-@fig:011]).

![vyos@msk-user-gw-02](image/11.png){#fig:011 width=70%}

Настроим статическую маршрутизацию IPv6 (рис. [-@fig:012]).

![vyos@msk-user-gw-01](image/12.png){#fig:012 width=70%}

Проверим доступность оконечных устройств (рис. [-@fig:013]).

![РС1](image/13.png){#fig:013 width=70%}

Для РС2 З (рис. [-@fig:014]).

![РС2](image/14.png){#fig:014 width=70%}

Туннели работают

| Направление | Прыжок 1 | Прыжок 2 | Прыжок 3 |
|---|---|---|---|
| PC1 → PC2 | 1000::1 (R1, eth0) | 1001::2 (R2, конец туннеля) | 1002::a (PC2) |
| PC2 → PC1 | 1002::1 (R2, eth0) | 1001::1 (R1, конец туннеля) | 1000::a (PC1) |

Промежуточный маршрутизатор R3 в трассировке нет. Для IPv6-пакета туннель выглядит как один переход: R3 пересылает пакет по внешнему IPv4-заголовку и IPv6-пакет внутри не разбирает, поэтому не отвечает на пробы. Пинги идут в обе стороны без потерь (по 5 из 5), а первый ответ на PC1 дольше остальных (27 мс против 5–8 мс), потому что узлы ещё определяют соседей. Для подсчёта прыжков поле `ttl` не используйте, считайте только по `trace`.




# Выводы

Мы изучили принципы маршрутизации в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.

