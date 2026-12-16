# Reduce upkeep cost I–III

[← До переліку нововведень](../index.md)

Три послідовні дослідження, які зменшують витрати manpower на утримання армії. Доступні всім фракціям у [Logistics Hub](../buildings/logistics-hub.md).

| Рівень | Ціна | Час | Множник | Утримання за одиницю ліміту | Вимога | Позиція |
|---|---|---|---|---|---|---|
| — | — | — | — | 1.5 manpower/хв (ваніль) | — | — |
| I | 650 manpower | 45 с | ×0.8333 | 1.25 | — | 11 |
| II | 850 manpower | 60 с | ×0.8 | 1.0 | рівень I | 12 |
| III | 1200 manpower | 120 с | ×0.8 | 0.8 | рівень II | 13 |

Разом: 2700 manpower і 225 с. Утримання зменшується приблизно на 47%.

Приклад: армія на 100 одиниць ліміту коштує 150 manpower/хв без досліджень і 80 — з усіма трьома.

> Підказка рівня III у грі обіцяє 0.65, а числа в XML дають 0.8. Див. [відомі проблеми](../known-issues.md#reduce-upkeep-cost-iii-текст-і-число-не-збігаються).

## Файли

- [md_logistics_1_mp.xml](../../instances/upgrade/md/research/md_logistics_1_mp.xml), [md_logistics_2_mp.xml](../../instances/upgrade/md/research/md_logistics_2_mp.xml), [md_logistics_3_mp.xml](../../instances/upgrade/md/research/md_logistics_3_mp.xml)
- Модифікатор: `income_upkeep_manpower_player_modifier`
- Тексти: рядки 1–12 у [english.ucs](../../locale/english/english.ucs)
