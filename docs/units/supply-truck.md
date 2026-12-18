# Supply Truck

[← До переліку нововведень](../index.md)

Вантажівка Opel Blitz, яка дає паливо й амуніцію, коли розгорнута в секторі з точкою ресурсів. У ваніллі це командирська здібність Ostheer. У моді її викликає кожна фракція через [Logistics Hub](../buildings/logistics-hub.md), і вона має чотири нові покращення.

## Параметри

| Параметр | Значення | Змінено модом |
|---|---|---|
| Ціна | 250 manpower | так (ваніла 300; змінює й командирську вантажівку Ostheer) |
| Час виклику | 25 с | так (ваніла 20) |
| Здоров'я / броня | 160 / 7 | ні |
| Займає ліміт армії | 0 | ні |
| Ліміт | 3 на гравця | так |
| Розгортання | здібність на клавіші T, позиція 31 | бонуси покращень |

## Базовий дохід розгорнутої вантажівки

Ванільні значення за хвилину, мод їх не змінює.

| Точка в секторі | Паливо | Амуніція |
|---|---|---|
| Звичайна | +3 | +5 |
| Паливна | +7 | — |
| Точка амуніції | — | +11 |

## Покращення

Купуються окремо для кожної вантажівки. Вона має стояти на своїй території з постачанням. Гілки палива й амуніції незалежні, тож можна взяти обидві.

| Покращення | Ціна | Час | Бонус за хвилину | Вимога |
|---|---|---|---|---|
| Munitions Unloading Crew | 120 manpower | 30 с | +3 амуніції | — |
| Munitions Depot Equipment | 150 manpower, 15 палива | 40 с | ще +3, разом +6 | Munitions Unloading Crew |
| Fuel Unloading Crew | 150 manpower, 15 амуніції | 30 с | +2 палива | — |
| Fuel Depot Equipment | 180 manpower, 20 амуніції | 40 с | ще +2, разом +4 | Fuel Unloading Crew |

- Бонус діє, лише поки вантажівка розгорнута на вашій точці. Якщо вона поїде або її знищать, бонус зникне.
- Бонус не залежить від типу точки: паливне покращення працює і на точці амуніції, і навпаки.

## Максимальний дохід

Одна вантажівка з усіма чотирма покращеннями, за хвилину:

| Точка в секторі | Паливо | Амуніція |
|---|---|---|
| Звичайна | +7 | +11 |
| Паливна | +11 | +6 |
| Точка амуніції | +4 | +17 |

Усі чотири покращення коштують 600 manpower, 15 палива й 35 амуніції. Покращення амуніції частково оплачуються паливом, а палива — амуніцією, щоб бонус не окуповував сам себе.

## Файли

- Загін і ліміт: [opel_blitz_supply_squad.xml](../../instances/sbps/races/german/vehicles/opel_blitz_supply_squad/opel_blitz_supply_squad.xml)
- Вантажівка й перелік покращень: [opel_blitz_supply_truck_mp.xml](../../instances/ebps/races/german/vehicles/opel_blitz_truck/opel_blitz_supply_truck_mp.xml)
- Розгортання та бонуси: [supply_truck_lockdown.xml](../../instances/abilities/german/toggle_ability/commander_ability/supply_truck_lockdown.xml)
- Покращення: [md_unload_munition_1_mp.xml](../../instances/upgrade/md/items/md_unload_munition_1_mp.xml), [md_unload_munition_2_mp.xml](../../instances/upgrade/md/items/md_unload_munition_2_mp.xml), [md_unload_fuel_1_mp.xml](../../instances/upgrade/md/items/md_unload_fuel_1_mp.xml), [md_unload_fuel_2_mp.xml](../../instances/upgrade/md/items/md_unload_fuel_2_mp.xml)
- Тексти: рядки 25–45 у [english.ucs](../../locale/english/english.ucs)

Самі покращення не містять ефектів. Бонуси записано в `supply_truck_lockdown.xml`, який перевіряє, чи покращення куплене. Змінювати числа треба там.
