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
| Communal Apartments | 350 manpower, 60 палива | 75 с | ще +40, разом 60 (утричі більше) | Housing Expansion II, добудований Tank Depot, будинок не цех | 13 |
| Hidden Workshop I | 200 manpower, 20 палива | 45 с | +3 амуніції за хвилину | будинок не комуналка | 21 |
| Hidden Workshop II | 250 manpower, 40 палива | 60 с | ще +3, разом +6 амуніції за хвилину | Hidden Workshop I | 22 |

## Комуналка або цех

Кожен будинок можна розвивати лише в один бік:

- **Communal Apartments** (ендгейм, після Tank Depot): будинок дає 60 ліміту замість 20.
- **Hidden Workshop**: у будинку прихований патронний цех. Ліміт від житла лишається, а гравець отримує +3, потім +6 амуніції за хвилину. Цех не вимагає Housing Expansion.

Вибір робиться окремо для кожного будинку. Коли одне покращення куплене або стоїть у черзі, друге неактивне (`include_queued = True`). Дохід і ліміт зникають разом із будинком.

Дохід задано як у [War Factory](war-factory.md): `income_munition_player_modifier` за такт, 0.00625 × 8 тактів × 60 с = 3 за хвилину.

## Підсумок для ліміту армії

Базовий ліміт СРСР — 100.

| Будинків | Без покращень | Housing Expansion II | Communal Apartments |
|---|---|---|---|
| 1 | 110 | 120 | 160 |
| 2 | 120 | 140 | 220 |
| 3 | 130 | 160 | 280 |
| 4 | 140 | 180 | 340 |

Доктрина Human Wave з [Mobilization Office](mobilization-office.md) додає ще 20. Якщо всі 4 будинки стали цехами, ліміт 180, а амуніції +24 за хвилину.

Покращення купуються в кожному будинку окремо (`global_max_limit = 0`). Бонус покращень зникає разом зі знищеним будинком (`permanent = False`), так само як і базові +10.

## Що перевірити в грі

1. Communal Apartments неактивне без Housing Expansion II і Tank Depot, а після покупки ліміт будинку стає 60.
2. Після цеху комуналка неактивна, і навпаки. Окремо: поставити обидва в чергу одночасно.
3. Дохід амуніції росте на 3 і 6 за хвилину та зникає зі знищеним будинком.

## Файли

- Будівля: [md_apartment_mp.xml](../../instances/ebps/races/soviet/buildings/base_building/md_apartment_mp.xml)
- Покращення: [md_apartment_1_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_1_mp.xml), [md_apartment_2_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_2_mp.xml), [md_apartment_communal_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_communal_mp.xml), [md_apartment_workshop_1_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_workshop_1_mp.xml), [md_apartment_workshop_2_mp.xml](../../instances/upgrade/md/research/soviet/md_apartment_workshop_2_mp.xml)
- Меню будівництва: [combat_engineer_squad_mp.xml](../../instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad_mp.xml)
- Тексти: рядки 46–63, 515–531 у [english.ucs](../../locale/english/english.ucs)
