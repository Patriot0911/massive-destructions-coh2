# Apartment Block

[← До переліку нововведень](../index.md)

Житловий будинок для СРСР, який збільшує ліміт армії. Верхню межу ліміту для цього [піднято до 1000](../factions/soviet.md).

## Параметри

| Параметр | Значення |
|---|---|
| Фракція | СРСР |
| Хто будує | Combat Engineers, меню `advanced`, позиція 23 |
| Ціна | 200 manpower |
| Час будівництва | 60 с |
| Здоров'я | 700 |
| Захист після завершення | +35 броні, отримувана шкода ×0.5 |
| Радіус огляду | 35 |
| Ліміт | 4 на гравця, разом із недобудованими |
| Де можна ставити | Своя територія з постачанням |
| Гаряча клавіша | R |

## Ефект

Кожен будинок дає **+10 до ліміту армії**.

## Покращення

Купуються в самому будинку, панель команд.

| Покращення | Ціна | Час | Ефект | Вимога | Позиція |
|---|---|---|---|---|---|
| Housing Expansion I | 150 manpower | 30 с | +5, разом 15 | — | 11 |
| Housing Expansion II | 200 manpower, 15 палива | 40 с | ще +5, разом 20 | Housing Expansion I | 12 |

## Підсумок для ліміту армії

Базовий ліміт СРСР — 100.

| Будинків | Без покращень | Усі повністю покращені |
|---|---|---|
| 1 | 110 | 120 |
| 2 | 120 | 140 |
| 3 | 130 | 160 |
| 4 | 140 | 180 |

Покращення купуються в кожному будинку окремо (`global_max_limit = 0`). Бонус покращень зникає разом зі знищеним будинком (`permanent = False`), так само як і базові +10.

## Файли

- Будівля: [md_apartment_mp.xml](../../instances/ebps/races/soviet/buildings/base_building/md_apartment_mp.xml)
- Покращення: [md_apartment_1_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_1_mp.xml), [md_apartment_2_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_2_mp.xml)
- Меню будівництва: [combat_engineer_squad_mp.xml](../../instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad_mp.xml)
- Тексти: рядки 46–63 у [english.ucs](../../locale/english/english.ucs)
