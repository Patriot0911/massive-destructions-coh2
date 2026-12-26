# War Economy

[← До переліку нововведень](../index.md)

Три ендгейм-дослідження в [Logistics Hub](../buildings/logistics-hub.md), які додають дохід manpower, амуніції й палива. Відкриваються після [Total War](total-war.md) і дають змогу встигати за дорогими ресурсами пізньої гри. Доступні всім фракціям.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

Кожне дослідження одноразове й незалежне від інших: можна взяти одне, два чи всі три в будь-якому порядку.

| Дослідження | Ціна | Час | Бонус | Значення в XML | Позиція | Іконка |
|---|---|---|---|---|---|---|
| War Economy: Manpower | 600 manpower, 100 амуніції | 90 с | +150 manpower/хв | `0.3125` | 31 | `Icons_commander_cmdr_soviet_industry` |
| War Economy: Munitions | 500 manpower, 60 палива | 90 с | +60 амуніції/хв | `0.125` | 32 | `Icons_abilities_ability_west_german_munitions` |
| War Economy: Fuel | 600 manpower, 120 амуніції | 90 с | +40 палива/хв | `0.0833333` | 33 | `Icons_abilities_ability_west_german_fuel` |

Разом: 1700 manpower, 220 амуніції, 60 палива і 270 с.

Бонус додається до доходу, а не множить його, тож допомагає й гравцеві, який утратив території. Дослідження паливом і амуніцією платять іншим ресурсом, ніж прискорюють, щоб не було кола «паливо за паливо».

Окупність: manpower — ~4 хв (без урахування амуніції), амуніція — ~8 хв, паливо — 3 хв у паливі на вкладену амуніцію.

## Вимога

Будь-яке з п'яти досліджень Total War (`required_any_in_list`), тож одне спільне дослідження працює для кожної фракції. До Total War кнопки неактивні з підказкою «Requires Total War.» (рядок 614).

## Що перевірити в грі

1. Третій ряд хаба (позиції 31–33) видно, і він не перекриває інших кнопок.
2. До Total War дослідження неактивні з підказкою, після нього — доступні в кожній із п'яти фракцій.
3. Дохід зростає на вказані значення (зручно глянути на підказку ресурсу вгорі).
4. Іконки відображаються.

## Файли

- [md_war_economy_manpower_mp.xml](../../instances/upgrade/md/research/md_war_economy_manpower_mp.xml), [md_war_economy_munitions_mp.xml](../../instances/upgrade/md/research/md_war_economy_munitions_mp.xml), [md_war_economy_fuel_mp.xml](../../instances/upgrade/md/research/md_war_economy_fuel_mp.xml)
- Будівля: [md_logistics_hub_mp.xml](../../instances/ebps/races/buildings/base_building/md_logistics_hub_mp.xml)
- Модифікатори: `income_manpower_player_modifier`, `income_munition_player_modifier`, `income_fuel_player_modifier`
- Тексти: рядки 674–682 у [english.ucs](../../locale/english/english.ucs)
