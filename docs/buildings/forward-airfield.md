# Forward Airfield

[← До переліку нововведень](../index.md)

Диспетчерська вежа, з якої викликають авіацію в будь-яку точку карти. США і Британія мають окремі будівлі з різними здібностями.

> **Стан: у розробці, у грі не перевірено.** Тимчасово обидва аеродроми будують Combat Engineers СРСР (меню `advanced`, позиції 31 і 32). Rear Echelon і Sappers їх ще не мають.

## Параметри

| Параметр | Значення |
|---|---|
| Ціна | 130 manpower |
| Час будівництва | 50 с |
| Здоров'я | 500 |
| Ліміт | 1 кожного типу на гравця |
| Де можна ставити | Сектор бази з постачанням |

## Покращення

Діють і після знищення аеродрому.

| Покращення | Аеродром | Ціна | Час | Вимога |
|---|---|---|---|---|
| Air Operations I | обидва | 100 manpower, 40 fuel | 45 с | — |
| Air Operations II | обидва | 100 manpower, 40 fuel | 45 с | Air Operations I |
| Veteran Airborne | США | 250 manpower, 60 fuel | 45 с | Air Operations I |
| Commando Doctrine: Raiders | Британія | 250 manpower, 60 fuel | 45 с | Air Operations I, виключає Tank Hunters |
| Commando Doctrine: Tank Hunters | Британія | 250 manpower, 60 fuel | 45 с | Air Operations I, виключає Raiders |

## Здібності: США

| Поз. | Здібність | Ціна | Перезарядка | Вимога |
|---|---|---|---|---|
| 11 | Розвідка P-47 | 60 mu | 60 с | — |
| 12 | Supply Drop: 2 ящики по 10 fuel і 2 по 30 munitions | 200 mp | 180 с | — |
| 13 | Обстріл P-47 | 125 mu | 93 с | Air Operations I |
| 14 | Ракети P-47 | 240 mu | 120 с | Air Operations II |
| 21 | Paratroopers, після покращення ★★ | 360 mp | 46 с | Air Operations I |
| 22 | Airborne Support Squad ★ | 360 mp | 46 с | Veteran Airborne |
| 23 | Pathfinders ★★ | 290 mp | 46 с | Veteran Airborne |
| 24 | Gas Strike: 4 бомби, хмара близько 20 с | 200 mu | 150 с | Air Operations II |

Уся висадка (21–23) має спільну перезарядку, також із командирським десантом США.

## Здібності: Британія

| Поз. | Здібність | Ціна | Перезарядка | Вимога |
|---|---|---|---|---|
| 11 | Розвідка Typhoon | 60 mu | 120 с | — |
| 12 | Leaflet Raid: ворожа піхота отримує більше влучань | 80 mu | 90 с | — |
| 13 | Обстріл і ракети Typhoon | 200 mu | 240 с | Air Operations I |
| 21 | Планер із Commandos; Raiders ★★ або PIAT ★ після доктрини | 390 mp | 60 с | Air Operations I |
| 24 | Tallboy: 1200 шкоди, радіус 16, без розкиду | 300 mu | 240 с | Air Operations II |

## Що перевірити в грі

1. Кожна здібність працює з будівлі на відстані всієї карти.
2. Покращення (панель 1–4) не перекривають кнопки здібностей.
3. Загони висаджуються з потрібним рангом.
4. Після вибору однієї доктрини інша недоступна, навіть якщо поставити обидві в чергу.
5. Tallboy влучає точно в точку, видно обидва ефекти вибуху.
6. Газ видно, він шкодить піхоті й вимикає гармати техніки. Фактична шкода невідома: 0.75 за імпульс.
7. Збитий літак не знімає тікетів.

## Файли

- Будівлі: [md_airfield_aef_mp.xml](../../instances/ebps/races/aef/buildings/base_building/md_airfield_aef_mp.xml), [md_airfield_british_mp.xml](../../instances/ebps/races/british/buildings/base_building/md_airfield_british_mp.xml)
- Здібності: [instances/abilities/md/air/](../../instances/abilities/md/air/)
- Покращення: [instances/upgrade/md/air/research/](../../instances/upgrade/md/air/research/)
- Зброя: [instances/weapon/md/air/](../../instances/weapon/md/air/), снаряд газу [md_gas_bomb_mp.xml](../../instances/ebps/projectile/md_gas_bomb_mp.xml)
- Літаки, планери й загони: файли `md_*` в `ebps/` та `sbps/` фракцій `aef` і `british`
- Тексти: рядки 74–134 у [english.ucs](../../locale/english/english.ucs)
