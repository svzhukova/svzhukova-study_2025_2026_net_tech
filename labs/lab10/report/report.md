---
## Front matter
title: "Лабораторная работа № 7"
subtitle: "Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу OSPF"
author: "Жукова София Викторовна"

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

Изучение принципов маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.


# Выполнение лабораторной работы

Таблица адресов сетей (рис. [-@fig:024]).

![Таблица 7.1](image/24.png){#fig:024 width=70%}

Таблица адресации (рис. [-@fig:025]).

![Таблица 7.2](image/25.png){#fig:025 width=70%}

Моделируемая сеть (рис. [-@fig:023]).

![Моделируемая сеть.](image/23.png){#fig:023 width=70%}

Запустим GNS3, создадим новый проект и повторим топологию сети Рис. 7.1.
В рабочем пространстве разместим и соединим устройства в соответствии
с топологией. Используем маршрутизаторы FRR. Изменим отображаемые названия устройств. Включим захват трафика на соединении между коммутатором sw-01 и маршрутизатором gw-01, а также между коммутатором sw-02 и маршрутизатором gw-03. (рис. [-@fig:001]).

![Рис. 7.1. Топология сети](image/1.png){#fig:001 width=70%}

Присвоим IPv4-адреса оконечным устройствам PC1 и PC2 в соответствии с данными в табл. 7.2 (рис. [-@fig:002]).

![Адреса](image/2.png){#fig:002 width=70%}

Настроим IPv4-адреса на интерфейсах маршрутизаторов (рис. [-@fig:003]).

![msk-user-gw-01](image/3.png){#fig:003 width=70%}

Настроим IPv4-адреса на интерфейсах маршрутизаторов (рис. [-@fig:004]).

![msk-user-gw-02](image/4.png){#fig:004 width=70%}

Присвойте IPv6-адреса оконечным устройствам PC1 и PC2 в соответствии с данными в табл. 7.2 (рис. [-@fig:005]).

![РС1](image/5.png){#fig:005 width=70%}

Посмотрим конфигурацию (рис. [-@fig:006]).

![РС2](image/6.png){#fig:006 width=70%}

**Настройка динамической маршрутизации по протоколу OSPF.**

На маршрутизаторах настройте OSPFv2 для сетей IPv4 (рис. [-@fig:007]).

![msk-user-gw-01](image/7.png){#fig:007 width=70%}

msk-user-gw-02 (рис. [-@fig:008]).

![msk-user-gw-02](image/8.png){#fig:008 width=70%}

Пропингуем PC2 c РС1 (рис. [-@fig:009]).

![РС1](image/9.png){#fig:009 width=70%}

Проверим таблицу маршрутизации протокола OSPFv2 (рис. [-@fig:010]).

![проверка](image/10.png){#fig:010 width=70%}


Предположим, что пакет проходит через маршрутизатор msk-user-gw-02. Отключим на маршрутизаторе msk-user-gw-02 интерфейс: (рис. [-@fig:011]).

![Отключим msk-user-gw-02 интерфейс](image/11.png){#fig:011 width=70%}

С PC1 пропингуем PC2 и определим путь следования пакетов. (рис. [-@fig:012]).

![пропингуем](image/12.png){#fig:012 width=70%}

Включим на маршрутизаторе msk-user-gw-02 интерфейс и снова с PC1 пропингуем PC2 и определим путь следования пакетов (рис. [-@fig:013]).

![выполнение](image/13.png){#fig:013 width=70%}


На маршрутизаторах настроим OSPFv3 для сетей IPv6 (рис. [-@fig:014]).

![msk-user-gw-02](image/14.png){#fig:014 width=70%}


С PC1 пропингуем PC2 и определим путь следования пакетов (рис. [-@fig:015]).

![пропингуем](image/15.png){#fig:015 width=70%}

Проверим таблицу маршрутизации протокола OSPFv3 (рис. [-@fig:016]).

![OSPFv3](image/16.png){#fig:016 width=70%}


С PC1 пропингуем PC2 и определим путь следования пакетов. (рис. [-@fig:017]).

![Путь следования пакетов](image/17.png){#fig:017 width=70%}

путь остался через gw-04. Оба пути (через gw-02 и через gw-04) одинаковы по числу прыжков и цене, поэтому OSPFv3 не обязан возвращаться на прежний.

**Задание для самостоятельного выполнения**

Создаем новый проект и повторяем топологию с рис. 7.2 (рис. [-@fig:018]).

![Устройства](image/18.png){#fig:018 width=70%}


Задам IP адреса (рис. [-@fig:019]).З

![РС1](image/19.png){#fig:019 width=70%}


На маршрутизаторах настройте адреса (рис. [-@fig:020]).

![msk-user-gw-01](image/20.png){#fig:020 width=70%}


Проверим ip (рис. [-@fig:021]).

![msk-user-gw-01](image/21.png){#fig:021 width=70%}

Пропингуем с РС1 (рис. [-@fig:022]).

![Пропингуем РС1](image/22.png){#fig:022 width=70%}

# Выводы

Мы изучили принципы маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.


