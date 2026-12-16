# Logistics Hub

[← До переліку нововведень](../index.md)

Центр постачання, спільний для всіх п'яти фракцій. Тут досліджують економічні покращення й викликають вантажівки постачання. Раніше ці дослідження були в штабах; тепер їх перенесено сюди.

## Параметри

| Параметр | Значення |
|---|---|
| Фракції | усі |
| Ціна | 130 manpower |
| Час будівництва | 50 с |
| Здоров'я | 500 |
| Захист після завершення | +35 броні, отримувана шкода ×0.5 |
| Радіус огляду | 35 |
| Ліміт | 1 на гравця, разом із недобудованим |
| Де можна ставити | Командна територія (сектор бази) з постачанням |
| Гаряча клавіша | немає |

## Хто будує

В усіх загонах хаб стоїть на позиції 24.

| Фракція | Загін |
|---|---|
| СРСР | Combat Engineers (меню `advanced`) |
| Ostheer | Pioneers (меню `advanced`) |
| OKW | Assault Pioneers (`assault_pioneer_squad_mp`) |
| USF | Rear Echelon |
| UKF | Sappers |

## Можливості

| Позиція | Дія | Опис |
|---|---|---|
| 11–13 | Reduce upkeep cost I–III | [Дешевше утримання армії](../research/logistics.md) |
| 14 | Виклик вантажівки | [Supply Truck](../units/supply-truck.md), приїжджає з точки входу на карту |
| 21–23 | Increasing Manpower income I–III | [Більший дохід manpower](../research/manpower.md) |

Дослідження належать гравцеві, а не будівлі. За описом у грі, вони діють і після знищення хаба.

## Файли

- Будівля: [md_logistics_hub_mp.xml](../../instances/ebps/races/buildings/base_building/md_logistics_hub_mp.xml)
- Меню будівництва: [combat_engineer_squad_mp.xml](../../instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad_mp.xml), [pioneer_squad_mp.xml](../../instances/sbps/races/german/soldiers/pioneer_squad/pioneer_squad_mp.xml), [assault_pioneer_squad_mp.xml](../../instances/sbps/races/west_german/soldiers/assault_pioneer_squad/assault_pioneer_squad_mp.xml), [rear_echelon_squad_mp.xml](../../instances/sbps/races/aef/soldiers/rear_echelon_squad/rear_echelon_squad_mp.xml), [sapper_squad_mp.xml](../../instances/sbps/races/british/soldiers/sapper_squad/sapper_squad_mp.xml)
- Найм змінених інженерів у штабах: [hq_mp.xml](../../instances/ebps/races/soviet/buildings/base_building/hq/hq_mp.xml), [german_hq_mp.xml](../../instances/ebps/races/german/buildings/base_building/hq/german_hq_mp.xml), [west_german_hq_mp.xml](../../instances/ebps/races/west_german/buildings/base_building/hq/west_german_hq_mp.xml), [rifle_command_mp.xml](../../instances/ebps/races/aef/buildings/base_building/rifle_command_mp.xml)
- Тексти: рядки 64–73 у [english.ucs](../../locale/english/english.ucs)
