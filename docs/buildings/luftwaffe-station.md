# Luftwaffe Radio Station

[← До переліку нововведень](../index.md)

Радіостанція Ostheer, з якої викликають Stuka в будь-яку точку карти. Головне в ній — кулеметні обстріли та дим. Важких бомбардувань немає. Після дослідження Höhenabwurf димову Stuka не можна збити.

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

## Здібності

| Поз. | Здібність | Ціна | Перезарядка | Вимога | Звідки взято |
|---|---|---|---|---|---|
| 11 | Розвідка Stuka | 60 mu | 90 с | — | `stuka_air_recon` |
| 12 | Димова бомба | 40 mu | 45 с | — | `stuka_smoke_bomb` |
| 13 | Обстріл, 1 захід | 60 mu | 93 с | Air Support I | `stuka_aerial_superiority_strafing_run` |
| 14 | Обстріл, 3 заходи; з Schwarm 2 Stuka | 150 mu | 180 с | Air Support II | `stuka_strafing_run` |
| 21 | Протитанкова Stuka, 1 літак | 120 mu | 165 с | Air Support II | `stuka_close_air_support` |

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

## Що перевірити в грі

1. Pioneers бачать станцію на позиції 31 меню `advanced`, модель радара показується, і будівлю можна виділити.
2. Усі здібності працюють з будівлі на відстані всієї карти.
3. Без Höhenabwurf Ostwind або зенітка можуть збити димову Stuka. З Höhenabwurf не можуть, і дим лягає в ціль.
4. Чи не розлітається дим із висоти 90. Якщо розлітається, знизьте `preferred_height_dive` у [md_stuka_smoke_high_mp.xml](../../instances/ebps/races/german/vehicles/md_stuka/md_stuka_smoke_high_mp.xml) до 60–70.
5. Із Schwarm прилітають дві Stuka, без нього одна.
6. Протитанкова Stuka прилітає одна.
7. Покращення (позиції 1–4) не перекривають кнопки здібностей.
8. Модель радара маленька. Перевірте, що будівлю видно й по ній можна влучити.

## Файли

- Будівля: [md_luftwaffe_station_mp.xml](../../instances/ebps/races/german/buildings/base_building/md_luftwaffe_station_mp.xml)
- Здібності: `md_air_*_ger_mp.xml` в [instances/abilities/md/air/](../../instances/abilities/md/air/)
- Покращення: `md_luft_*.xml` в [instances/upgrade/md/air/research/](../../instances/upgrade/md/air/research/)
- Висотна Stuka: [ebps](../../instances/ebps/races/german/vehicles/md_stuka/md_stuka_smoke_high_mp.xml), [sbps](../../instances/sbps/races/german/vehicles/md_stuka/md_stuka_smoke_high_squad_mp.xml)
- Меню: [pioneer_squad_mp.xml](../../instances/sbps/races/german/soldiers/pioneer_squad/pioneer_squad_mp.xml)
- Тексти: рядки 261–280 у [english.ucs](../../locale/english/english.ucs)
