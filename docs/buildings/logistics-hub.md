# Logistics Hub

[← До переліку нововведень](../index.md)

Центр постачання, спільний для всіх п'яти фракцій. Тут досліджують економічні покращення й викликають вантажівки постачання. Раніше ці дослідження були в штабах; тепер їх перенесено сюди.

## Параметри

| Параметр | Значення |
|---|---|
| Фракції | усі |
| Ціна | 200 manpower |
| Час будівництва | 60 с |
| Здоров'я | 500 |
| Захист після завершення | +35 броні, отримувана шкода ×0.5 |
| Радіус огляду | 35 |
| Ліміт | 1 на гравця, разом із недобудованим |
| Де можна ставити | Командна територія (сектор бази) з постачанням |
| Гаряча клавіша | немає |

## Хто будує

СРСР і Ostheer мають хаб на позиції 24 звичайного меню. OKW — на позиції 11 окремої вкладки Build OKW Support Structures ([md_structures_okw.xml](../../instances/construction_menu/md_structures_okw.xml)). У США й Британії він на позиції 11 окремої вкладки Build Support Structures ([md_structures.xml](../../instances/construction_menu/md_structures.xml)).

| Фракція | Загін |
|---|---|
| СРСР | Combat Engineers (меню `advanced`) |
| Ostheer | Pioneers (меню `advanced`) |
| OKW | Assault Pioneers (меню `md_structures_okw`, позиція 11) |
| USF | Rear Echelon, Assault Engineers (меню `md_structures`) |
| UKF | Sappers, сапери з Field Recovery (меню `md_structures`) |

## Можливості

| Позиція | Дія | Опис |
|---|---|---|
| 11–13 | Reduce upkeep cost I–III | [Дешевше утримання армії](../research/logistics.md) |
| 14 | Виклик вантажівки | [Supply Truck](../units/supply-truck.md), приїжджає з точки входу на карту |
| 21–23 | Increasing Manpower income I–III | [Більший дохід manpower](../research/manpower.md) |
| 31–33 | War Economy: Manpower / Munitions / Fuel | [Ендгейм-дохід усіх ресурсів](../research/war-economy.md), після [Total War](../research/total-war.md) |

Дослідження належать гравцеві, а не будівлі. За описом у грі, вони діють і після знищення хаба.

## Файли

- Будівля: [md_logistics_hub_mp.xml](../../instances/ebps/races/buildings/base_building/md_logistics_hub_mp.xml)
- Меню будівництва: [combat_engineer_squad_mp.xml](../../instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad_mp.xml), [pioneer_squad_mp.xml](../../instances/sbps/races/german/soldiers/pioneer_squad/pioneer_squad_mp.xml), [assault_pioneer_squad_mp.xml](../../instances/sbps/races/west_german/soldiers/assault_pioneer_squad/assault_pioneer_squad_mp.xml), [rear_echelon_squad_mp.xml](../../instances/sbps/races/aef/soldiers/rear_echelon_squad/rear_echelon_squad_mp.xml), [sapper_squad_mp.xml](../../instances/sbps/races/british/soldiers/sapper_squad/sapper_squad_mp.xml)
- Найм змінених інженерів у штабах: [hq_mp.xml](../../instances/ebps/races/soviet/buildings/base_building/hq/hq_mp.xml), [german_hq_mp.xml](../../instances/ebps/races/german/buildings/base_building/hq/german_hq_mp.xml), [west_german_hq_mp.xml](../../instances/ebps/races/west_german/buildings/base_building/hq/west_german_hq_mp.xml), [rifle_command_mp.xml](../../instances/ebps/races/aef/buildings/base_building/rifle_command_mp.xml), [british_building_1_mp.xml](../../instances/ebps/races/british/buildings/base_building/british_building_1_mp.xml)
- Стартові інженери: [soviet.xml](../../instances/army/soviet.xml), [aef.xml](../../instances/army/aef.xml)
- Тексти: рядки 64–73 у [english.ucs](../../locale/english/english.ucs)
