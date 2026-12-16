# Increasing Manpower income I–III

[← До переліку нововведень](../index.md)

Три послідовні дослідження, які збільшують дохід manpower. Доступні всім фракціям у [Logistics Hub](../buildings/logistics-hub.md). Бонуси додаються один до одного.

| Рівень | Ціна | Час | Бонус | Разом | Значення в XML | Вимога | Позиція |
|---|---|---|---|---|---|---|---|
| I | 800 manpower | 60 с | +100/хв | +100/хв | `0.2083333` | — | 21 |
| II | 1100 manpower | 60 с | +125/хв | +225/хв | `0.2604167` | рівень I | 22 |
| III | 1300 manpower | 60 с | +150/хв | +375/хв | `0.3125` | рівень II | 23 |

Разом: 3200 manpower і 180 с.

Кожен рівень окуповується приблизно за 8–9 хвилин після завершення.

## Файли

- [md_manpower_1_mp.xml](../../instances/upgrade/md/research/md_manpower_1_mp.xml), [md_manpower_2_mp.xml](../../instances/upgrade/md/research/md_manpower_2_mp.xml), [md_manpower_3_mp.xml](../../instances/upgrade/md/research/md_manpower_3_mp.xml)
- Модифікатор: `income_manpower_player_modifier`
- Тексти: рядки 13–24 у [english.ucs](../../locale/english/english.ucs)
