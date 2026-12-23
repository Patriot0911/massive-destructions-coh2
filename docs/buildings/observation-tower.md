# Observation Tower

[← До переліку нововведень](../index.md)

Дерев'яна вежа для спостереження. Бачить далеко, помічає замаскованих ворогів поруч і вміщує один загін. Спільна для Ostheer і СРСР.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Pioneers і Combat Engineers, меню оборонних споруд (`basic`), позиція 34, клавіша `O` |
| Ціна | 150 manpower |
| Час будівництва | 40 с |
| Здоров'я | 400, без додаткової броні |
| Ліміт | 3 на гравця, разом із недобудованими. Для Ostheer рахуються разом звичайні башти й дешевші башти [Festungspioniere](../units/festungspioniere.md#дешевші-споруди) |
| Де можна ставити | На своїй території, постачання не потрібне |
| Огляд | 70 (піхота бачить приблизно на 35) |
| Виявлення маскування | 10 |
| Гарнізон | 1 загін: піхота, снайпери, кулемети |

Модель і гарнізон узято з ванільної вежі-точки `watchtower`. Там огляд 100, у моді його зменшено до 70.

## Що перевірити в грі

1. Модель показується, і будівництво має нормальну анімацію.
2. Загін заходить усередину і стріляє з вежі.
3. Огляд справді більший, а замасковані загони поруч видно.
4. Четверту вежу збудувати не можна.

## Варіант Festungspioniere

Festungspioniere будують окремий інстанс `md_fest_observation_tower_mp` за 105 mp замість 150. Ліміт 3 спільний: обидва варіанти перевіряють, чи не стоїть уже 3 башти будь-якого типу (3 + 0, 2 + 1, 1 + 2, 0 + 3), через `required_not` → `required_any_in_list` з `required_all_in_list` для змішаних пар. Окремої вимоги «сума двох типів» у грі немає.

## Файли

- Будівля: [md_observation_tower_mp.xml](../../instances/ebps/races/buildings/defensive_structures/md_observation_tower_mp.xml)
- Меню: [pioneer_squad_mp.xml](../../instances/sbps/races/german/soldiers/pioneer_squad/pioneer_squad_mp.xml), [combat_engineer_squad_mp.xml](../../instances/sbps/races/soviet/soldiers/combat_engineer_squad/combat_engineer_squad_mp.xml)
- Тексти: рядки 167–171 у [english.ucs](../../locale/english/english.ucs)
- Варіант Festungspioniere: [md_fest_observation_tower_mp.xml](../../instances/ebps/races/german/buildings/defensive_structure/md_fest_observation_tower_mp.xml)
