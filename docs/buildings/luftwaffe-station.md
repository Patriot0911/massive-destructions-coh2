# Luftwaffe Radio Station

[← До переліку нововведень](../index.md)

Радіостанція Ostheer, з якої викликають Stuka в будь-яку точку карти. Головне в ній — кулеметні обстріли та дим. Після дослідження Höhenabwurf димову Stuka не можна збити. Наприкінці гри (дослідження [Total War](../research/total-war.md) у штабі, після Battle Phase 4) відкривається [килимове бомбардування](#килимове-бомбардування).

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Pioneers, меню `advanced`, позиція 31 |
| Модель | мобільний радар `environment\objects\base_perimeter\mobile_radar` |
| Ціна | 130 manpower |
| Час будівництва | 50 с |
| Здоров'я | 500 |
| Ліміт | 1 на гравця |
| Де можна ставити | Сектор бази з постачанням |

Будівля — копія [Forward Airfield](forward-airfield.md) з іншою моделлю, здібностями й покращеннями.

## Покращення

Діють і після знищення станції.

| Поз. | Покращення | Ціна | Час | Вимога | Відкриває |
|---|---|---|---|---|---|
| 1 | Air Support I | 100 manpower, 40 fuel | 45 с | — | Обстріл на 1 захід |
| 2 | Air Support II | 100 manpower, 40 fuel | 45 с | Air Support I | Обстріл на 3 заходи, протитанкова Stuka |
| 3 | High-Altitude Drop (Höhenabwurf) | 150 manpower, 50 fuel | 60 с | Air Support I | Висотний дим, який не можна збити |
| 4 | Schwarm | 200 manpower, 60 fuel | 60 с | Air Support II | Обстріл на 3 заходи двома Stuka |
| 5 | High-Altitude Bombers, **одноразове** | 200 manpower, 75 fuel | 75 с | Air Support II | Наступне килимове бомбардування летить вище ППО. Витрачається одним ударом |

## Здібності

| Поз. | Здібність | Ціна | Перезарядка | Вимога | Звідки взято |
|---|---|---|---|---|---|
| 11 | Розвідка Stuka | 60 mu | 90 с | — | `stuka_air_recon` |
| 12 | Димова бомба | 40 mu | 45 с | — | `stuka_smoke_bomb` |
| 13 | Обстріл, 1 захід | 60 mu | 93 с | Air Support I | `stuka_aerial_superiority_strafing_run` |
| 14 | Обстріл, 3 заходи; з Schwarm 2 Stuka | 150 mu | 180 с | Air Support II | `stuka_strafing_run` |
| 21 | Протитанкова Stuka, 1 літак | 120 mu | 165 с | Air Support II | `stuka_close_air_support` |
| 22 | Килимове бомбардування | 450 mu, 100 fuel | 360 с | Air Support II і [Total War](../research/total-war.md) | `strategic_bombing` |

Перезарядка своя, не спільна з командирськими Stuka. Якщо командир має той самий удар, у гравця буде дві незалежні копії.

### Висотний дим

Котрий літак прилетить, вирішується в момент удару (`requirement_action` на Höhenabwurf), як Silverplate в [Manhattan Research Center](research-center.md).

| | Без Höhenabwurf | З Höhenabwurf |
|---|---|---|
| Літак | ванільний `stuka_smoke_squad` | `md_stuka_smoke_high_squad_mp` |
| Висота підльоту / атаки / виходу | 60 / 10 / 15 | 150 / 90 / 150 |
| Чи може ППО збити | так | ні: `is_invincible`, `target_size` 0, `can_be_targeted` False |

Зброя та сама, `stuka_nc_50kg_smoke_bomb`, її дальність 175.

### Schwarm

Другу Stuka додає окремий `requirement_action` на Schwarm. Вона вилітає через 7.5 с після першої і з іншого боку, як другий літак у ванільній протитанковій Stuka.

### Слабша протитанкова Stuka

У ванільному `stuka_close_air_support` прилітають дві Stuka. Тут лишилася одна, а ціна впала з 200 до 120 mu. Шкода за удар удвічі менша.

### Килимове бомбардування

Зброя кінця гри, слабша за [атомну бомбу](research-center.md#атомна-бомба). Ядерна бомба б'є 3600 у точку й тримає радіус 40. Тут сотня звичайних важких бомб розсипається по ділянці радіусом близько 45 м: усе, що в ній стоїть, дістає кілька влучань, але одне влучання не вбиває танк.

| Параметр | Значення |
|---|---|
| Ціна | 450 munitions, 100 fuel |
| Перезарядка | 360 с (6 хв), перша доступна одразу після Total War |
| Дальність | уся карта |
| Куди можна | лише туди, де є огляд (`can_target_in_fow` False), і не в сектор штабу (`not is_command_sector`) |
| Попередження | ворог бачить димову позначку й чує сирену V1 |
| Літаки | 4 бомбардувальники Ju 52 (`tactical_bomber`), з інтервалом 2–3 с |
| Бомби | 24 на літак (6 с по 4 за секунду), разом близько 96 |
| Шкода бомби | 250, пробиття 1000. До 3 м ×1, до 5.5 м ×0.4, до 8 м ×0.1 |
| Розкид | кут 30°, відстань до 25 м (у ванільному Strategic Bombing 20° і 7 м) |
| Свої війська | теж отримують шкоду |
| Гарнізон / траншея / виробничі будівлі | ×0.4 / ×0.3 / ×0.75 |
| Будівлі | профіль `aoe_profile_he_shell_extreme`, шкода будівлям до 3 м ×1, до 5.5 м ×0.3 |
| Вибух і вирва | ефект `bomb_heavy`, вирва 4–6 м (у ванільної FAB-50 2–3 м) |

Ванільний Strategic Bombing командира Ostheer: 3 таких самих літаки й один точний, бомби по 300 шкоди з розкидом 7 м, 300 munitions і 12 CP. Килимове бомбардування накриває значно більшу площу, але кожна бомба трохи слабша.

#### Висота

Як і з атомною бомбою, котрі літаки прилетять, вирішується в момент удару (`requirement_action` на High-Altitude Bombers).

| | Без High-Altitude Bombers | З High-Altitude Bombers |
|---|---|---|
| Літаки | `md_carpet_bomber_mp` | `md_carpet_bomber_high_mp` |
| Висота підльоту / атаки / виходу | 80 / 80 / 100 | 150 / 90 / 150 |
| Здоров'я | 1000 | невразливі |
| Чи може ППО збити | так | ні: `is_invincible`, `target_size` 0, `can_be_targeted` False |

**Дослідження одноразове.** У тій самій гілці, що викликає висотні літаки, `player_target_action` → `upgrade_remove` знімає High-Altitude Bombers з гравця (ванільний прецедент — `command_vehicle_active_player` у британських машинах). Для наступного висотного удару дослідження треба купити знову. Так само тепер працює Silverplate для атомної бомби.

## Що перевірити в грі

1. Pioneers бачать станцію на позиції 31 меню `advanced`, модель радара показується, і будівлю можна виділити.
2. Усі здібності працюють з будівлі на відстані всієї карти.
3. Без Höhenabwurf Ostwind або зенітка можуть збити димову Stuka. З Höhenabwurf не можуть, і дим лягає в ціль.
4. Чи не розлітається дим із висоти 90. Якщо розлітається, знизьте `preferred_height_dive` у [md_stuka_smoke_high_mp.xml](../../instances/ebps/races/german/vehicles/md_stuka/md_stuka_smoke_high_mp.xml) до 60–70.
5. Із Schwarm прилітають дві Stuka, без нього одна.
6. Протитанкова Stuka прилітає одна.
7. Покращення (позиції 1–4) не перекривають кнопки здібностей.
8. Модель радара маленька. Перевірте, що будівлю видно й по ній можна влучити.
9. Килимове бомбардування неактивне до Total War і Air Support II, під туманом війни й у секторі штабу.
10. Бомби вкривають усю ділянку радіусом ~45 м, а не купчаться в центрі. Якщо купчаться, збільшіть `angle_scatter` / `distance_scatter_max` у [md_carpet_bomb_mp.xml](../../instances/weapon/md/air/md_carpet_bomb_mp.xml); якщо розлітаються за межі кола, зменшіть.
11. Пехота в зоні гине майже вся, танки отримують важкі пошкодження, але не завжди гинуть. Будинки в зоні руйнуються.
12. Без High-Altitude Bombers зенітка може збити бомбардувальник. З ним не може.
13. Після висотного удару дослідження High-Altitude Bombers знову доступне на станції (кнопка 5), а наступний удар без нього летить низько.
14. Чотири літаки з ефектом `bomb_heavy` не просаджують FPS. Якщо просаджують, у зброї поверніть `shell_artillery` або зменште `rate_of_fire`.

## Файли

- Будівля: [md_luftwaffe_station_mp.xml](../../instances/ebps/races/german/buildings/base_building/md_luftwaffe_station_mp.xml)
- Здібності: `md_air_*_ger_mp.xml` в [instances/abilities/md/air/](../../instances/abilities/md/air/)
- Покращення: `md_luft_*.xml` в [instances/upgrade/md/air/research/](../../instances/upgrade/md/air/research/)
- Килимове бомбардування: [здібність](../../instances/abilities/md/air/md_air_carpet_bombing_ger_mp.xml), [зброя](../../instances/weapon/md/air/md_carpet_bomb_mp.xml), [снаряд із вирвою](../../instances/ebps/projectile/md/md_carpet_bomb_projectile_mp.xml), літаки `md_carpet_bomber` в `ebps/races/german/vehicles/` та `sbps/races/german/vehicles/`, [дослідження висоти](../../instances/upgrade/md/air/research/md_luft_high_bomber_mp.xml)
- Висотна Stuka: [ebps](../../instances/ebps/races/german/vehicles/md_stuka/md_stuka_smoke_high_mp.xml), [sbps](../../instances/sbps/races/german/vehicles/md_stuka/md_stuka_smoke_high_squad_mp.xml)
- Меню: [pioneer_squad_mp.xml](../../instances/sbps/races/german/soldiers/pioneer_squad/pioneer_squad_mp.xml)
- Тексти: рядки 261–280 і 391–396 у [english.ucs](../../locale/english/english.ucs)
