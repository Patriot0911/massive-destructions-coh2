# Festungspioniere (Ostheer)

[← До переліку нововведень](../index.md)

Фортифікаційні сапери з [Festungsbau-Stab](../buildings/festungsbau-stab.md). Будують і обслуговують оборону: мають власне меню оборонних споруд разом із бетонними укріпленнями Stab, будують швидше й на 30% дешевше за Pioneers і ремонтують техніку та споруди.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Де наймати | Лише Festungsbau-Stab, позиція 11, клавіша `F` |
| Склад | 4 бійці, з Veteran Squad Leader 5 |
| Ціна | 240 manpower (60 за бійця), поповнення за половину ціни |
| Ліміт | 2 загони одночасно |
| Швидкість будівництва | ×1.5 від Pioneers |
| Ціна споруд | На 30% нижча, ніж у Pioneers, див. [Дешевші споруди](#дешевші-споруди) |
| Під час будівництва | Без штрафу. У Pioneers отримувана точність ×2 |
| Міношукач | Вбудований: загін виходить із ним, безкоштовно. Бачить міни в радіусі 25 і знешкоджує їх |
| Бійці | Клон ванільного Pioneer `pioneer_mp`: ті самі здоров'я, зброя й різання дроту, змінено лише ціну |

## Командна панель

| Поз. | Кнопка |
|---|---|
| 22 | Меню **Build Defensive Structures**, клавіша `B` |
| 24 | Поповнення |
| 31 | Ремонт |
| 32 | Різання дроту |
| 33 | Відступ до передового штабу (командир) або підрив (командир) |
| 34 | Аптечки |

Також: [Capture Bunker](../abilities/capture-bunker.md). Покращення загону: Veteran Squad Leader. Міношукач видається під час найму через `squad_upgrade_apply_ext`, так само як ванільні Guards отримують PTRS.

Порівняно з Pioneers прибрано вогнемет, Breakthrough Package, сумку з вибухівкою, руйнування укриттів, спринт і hull down. Це наступальні або командирські кнопки, а загін створено для оборони.

## Меню оборонних споруд

| Поз. | Споруда | Звідки |
|---|---|---|
| 11 | Бункер, 105 mp | Pioneers, дешевша копія |
| 12 | Колючий дріт | Pioneers |
| 13 | Протитанкові міни Teller, 35 mu | Pioneers, дешевша копія |
| 14 | Мінне поле, 10 mu за секцію | Pioneers, дешевша копія |
| 21 | Мішки з піском | Pioneers |
| 22 | Окоп | Pioneers |
| 23 | [Observation Tower](../buildings/observation-tower.md), 105 mp | Мод, дешевша копія |
| 31 | Бетонна стіна | Festungsbau-Stab, після Betonbau |
| 32 | Бетонні драконячі зуби | Festungsbau-Stab, після Betonbau |
| 33 | Башта Panther | Festungsbau-Stab, після Panzerstellung |

Клітинки 24 і 34 вільні. Командирських споруд Pioneers (гаубиця, Pak 43, бетонні бункери, протитанкові їжаки) у меню немає, тому кнопки не накладаються.

Бетонні укріплення тепер будують лише Festungspioniere. У Pioneers окремого меню Fortifications більше немає, бо воно займало слот 24 і ховало кнопку поповнення.

## Дешевші споруди

Рушій не вміє знижувати ціну споруди лише для одного загону: модифікатори ціни діють на тип споруди для всього гравця. Тому Festungspioniere будують окремі копії ванільних споруд з нижчою ціною. Так у ванілі зроблено командирські варіанти тих самих споруд.

| Споруда | Pioneers | Festungspioniere | Копія |
|---|---|---|---|
| Бункер | 150 mp | 105 mp | `md_fest_bunker_mp` |
| Міни Teller | 50 mu | 35 mu | `md_fest_teller_mine_mp` |
| Мінне поле | 15 mu за секцію | 10 mu за секцію | `md_fest_mine_field_mp` |
| Observation Tower | 150 mp | 105 mp | `md_fest_observation_tower_mp` |

Дріт, мішки з піском і окоп і так безкоштовні. Бетонні стіни, зуби й башту Panther будують лише Festungspioniere, тож їхні ціни не змінено.

Копія — та сама споруда: модель, здоров'я, покращення бункера (MG42, медпункт, командний пункт) і типи юніта для [Capture Bunker](../abilities/capture-bunker.md). Ліміт башт спільний з Pioneers, див. [Observation Tower](../buildings/observation-tower.md#варіант-festungspioniere).

Що копії не отримують: бонуси розвідзведень (intel bulletins) і армійських предметів, які у ванілі прив'язано саме до `bunker_mp`, `teller_mine_mp` і `mine_field_mp`, наприклад здоров'я й броня бункера Pioneers.

## Що перевірити в грі

1. Загін наймається в Festungsbau-Stab і виходить із будівлі, не застрягаючи в моделі.
2. Третій загін найняти не можна.
3. Біля бази є кнопка поповнення.
4. Меню оборонних споруд відкривається, кнопки не накладаються, кнопка «Назад» на місці.
5. Бетонна стіна й зуби неактивні до Betonbau, башта — до Panzerstellung.
6. Будівництво помітно швидше, ніж у Pioneers.
7. Ремонт техніки працює.
8. Загін виходить уже з міношукачем, кнопки купити його немає. Окремо: чи лишається міношукач після загибелі бійця, який його ніс, і поповнення.
9. У Pioneers біля бази знову є кнопка поповнення.
10. Ціни в меню Festungspioniere нижчі (бункер 105, Teller 35, мінне поле 10 за секцію, башта 105), у Pioneers — як були.
11. Бункер Festungspioniere має ті самі покращення, його можна захопити.
12. Башти: 2 від Pioneers + 1 від Festungspioniere — четверта не ставиться жодним загоном.

## Файли

- Загін: [md_festungspionier_squad_mp.xml](../../instances/sbps/races/german/soldiers/md_festungspionier/md_festungspionier_squad_mp.xml)
- Боєць: [md_festungspionier_mp.xml](../../instances/ebps/races/german/soldiers/md_festungspionier/md_festungspionier_mp.xml)
- Меню: [md_fortifications.xml](../../instances/construction_menu/md_fortifications.xml)
- Дешевші споруди: `md_fest_*` у [defensive_structure/](../../instances/ebps/races/german/buildings/defensive_structure/)
- Найм: [md_festungsbau_stab_mp.xml](../../instances/ebps/races/german/buildings/base_building/md_festungsbau_stab_mp.xml)
- Тексти: рядки 536–537 і 602–606 у [english.ucs](../../locale/english/english.ucs)
