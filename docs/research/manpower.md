# Increasing Manpower income I–III

[← До переліку нововведень](../index.md)

Три послідовні дослідження, які збільшують дохід manpower. Доступні всім фракціям у [Logistics Hub](../buildings/logistics-hub.md). Бонуси додаються один до одного.

| Рівень | Ціна | Час | Бонус | Разом | Значення в XML | Вимога | Позиція |
|---|---|---|---|---|---|---|---|
| I | 350 manpower, 30 палива | 60 с | +75/хв | +75/хв | `0.15625` | — | 21 |
| II | 500 manpower, 60 палива | 75 с | +100/хв | +175/хв | `0.2083333` | рівень I | 22 |
| III | 900 manpower, 130 палива | 90 с | +150/хв | +325/хв | `0.3125` | рівень II | 23 |

Разом: 1750 manpower, 220 палива і 225 с.

У manpower рівні окуповуються за ~4.7, 5 і 6 хвилин. Справжня ціна — паливо: його беруть, щоб економіка конкурувала з технологіями. Рівень III навмисно найдорожчий і непропорційний: +150/хв за ціну, близьку до T3.

## Файли

- [md_manpower_1_mp.xml](../../instances/upgrade/md/research/md_manpower_1_mp.xml), [md_manpower_2_mp.xml](../../instances/upgrade/md/research/md_manpower_2_mp.xml), [md_manpower_3_mp.xml](../../instances/upgrade/md/research/md_manpower_3_mp.xml)
- Модифікатор: `income_manpower_player_modifier`
- Тексти: рядки 13–24 у [english.ucs](../../locale/english/english.ucs)
