# Reduce upkeep cost I–III

[← До переліку нововведень](../index.md)

Три послідовні дослідження, які зменшують витрати manpower на утримання армії. Доступні всім фракціям у [Logistics Hub](../buildings/logistics-hub.md).

| Рівень | Ціна | Час | Множник | Утримання за одиницю ліміту | Вимога | Позиція |
|---|---|---|---|---|---|---|
| — | — | — | — | 1.5 manpower/хв (ваніль) | — | — |
| I | 300 manpower, 20 палива | 40 с | ×0.8333 | 1.25 | — | 11 |
| II | 400 manpower, 40 палива | 60 с | ×0.8 | 1.0 | рівень I | 12 |
| III | 500 manpower, 60 палива | 90 с | ×0.8 | 0.8 | рівень II | 13 |

Разом: 1200 manpower, 120 палива і 190 с. Утримання зменшується приблизно на 47%.

Приклад: армія на 100 одиниць ліміту коштує 150 manpower/хв без досліджень і 80 — з усіма трьома.

## Файли

- [md_logistics_1_mp.xml](../../instances/upgrade/md/research/md_logistics_1_mp.xml), [md_logistics_2_mp.xml](../../instances/upgrade/md/research/md_logistics_2_mp.xml), [md_logistics_3_mp.xml](../../instances/upgrade/md/research/md_logistics_3_mp.xml)
- Модифікатор: `income_upkeep_manpower_player_modifier`
- Тексти: рядки 1–12 у [english.ucs](../../locale/english/english.ucs)
