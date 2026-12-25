# OSS Headquarters (США)

[← До переліку нововведень](../index.md)

Штаб американських сил спеціального призначення (Office of Strategic Services). Тут досліджують три елітні загони, а потім викликають їх. Одночасно може бути лише один загін кожного типу. Jedburgh Team не виходить зі штабу: її скидають парашутом.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Rear Echelon або Assault Engineers, вкладка Build Support Structures, позиція 21 |
| Ціна | 350 manpower, 80 fuel |
| Час будівництва | 90 с |
| Здоров'я | 1200; після завершення +35 броні, отримувана шкода ×0.5 |
| Ліміт | 1 на гравця, разом із недобудованим |
| Де можна ставити | Своя територія з постачанням. `extra_build_test_footprint` 4, щоб табору вистачило місця |
| Вимога | Викликано Captain (ванільне покращення `captain_dispatched_upgrade_mp`) |
| Модель | Американська казарма `armies\aef\structures\aef_barracks`. Це декорація бази США зі станом `physical_state`; після завершення будівництва вмикається стан `active` |

Основа — [Manhattan Research Center](research-center.md): той самий захист після будівництва.

## Табір

Коли будівництво завершено, довкола казарми з'являються декорації. Це копії ванільних об'єктів, тому вони не мають власника і дають укриття всім. Коли штаб знищено, декорації в радіусі 30 м руйнуються разом із ним. Радіовежа не має гарнізону.

| Декорація | Зсув x, z (м) |
|---|---|
| Склад-намет США (`aef_supplytent`) | −15, 4 |
| Сховище США (`aef_storagebunker`) | 15, 4 |
| Намет | −13, −10 |
| Радіовежа | 13, −11 |
| Прапор союзників / прожектор | −6, 12 / 6, 12 |
| Стінки з мішків з піском | −11, 12 і 11, 12 |
| Бочки пального / ящики | −6, −13 / 6, −13 |

Склад-намет і сховище — ванільні декорації бази США. Вони вмикаються, коли гравець викликав Captain. Штаб і так цього вимагає.

## Дослідження

Панель покращень будівлі. Дослідження належать гравцеві й лишаються після знищення штабу.

| Поз. | Дослідження | Ціна | Час | Відкриває |
|---|---|---|---|---|
| 1 | Devil's Brigade | 300 mp, 100 mu, 30 fuel | 75 с | Devil's Brigade (кнопка 11) |
| 2 | Operation Jedburgh | 250 mp, 80 mu, 15 fuel | 60 с | Здібність штабу Insert Jedburgh Team (кнопка 13) |
| 3 | Alamo Scouts | 250 mp, 60 mu, 15 fuel | 60 с | Alamo Scouts (кнопка 12) |

## Загони

Звичайний піхотинець США має 80 здоров'я. Кожен загін з'являється без ветеранства; таблиця ветеранства взята в базового ванільного загону.

| Загін | Склад | Здоров'я | Особливості | Ціна | Ліміт армії |
|---|---|---|---|---|---|
| Devil's Brigade | 4 × Thompson (модель Ranger), 1 × M1919A6 (модель Paratrooper) | 110 | Отримана точність ×0.8, отримана шкода ×0.9, точність зброї ×1.15 | 550 mp, 80 mu | 11 |
| Jedburgh Team | 1 × Thompson (модель Ranger), 2 × M1A1 Carbine (модель Pathfinder) | 100 | Отримана точність ×0.85, отримана шкода ×0.9 | 350 mp, 60 mu (через здібність) | 6 |
| Alamo Scouts | 3 × M1 Garand з прицілом (модель Pathfinder) | 90 | Отримана точність ×0.75, точність ×1.2, дальність зброї ×1.3 (35 → ~45), огляд ×1.2 (50 → 60) | 360 mp, 45 mu | 6 |

### Здібності

| Загін | Здібності |
|---|---|
| Devil's Brigade | Камуфляж, коли загін стоїть в укритті (як у Pathfinders); спринт Rangers; осколкова граната Mk2; **Night Raid** |
| Jedburgh Team | Камуфляж в укритті; Hold Fire; підривний заряд Paratroopers; **Radio Artillery** |
| Alamo Scouts | Камуфляж в укритті; Hold Fire; **Recon Flares** |

Нові здібності — копії ванільних без командирських вимог:

| Здібність | Основа | Що робить |
|---|---|---|
| Night Raid | Assault Ambush штурмовиків Ostheer, 25 mu, перезарядка 40 с | 10 с: точність основної зброї ×1.5, черги ×2.5, але по загону влучають ×1.5 і він рухається повільніше |
| Radio Artillery | Support Artillery Pathfinders, 140 mu, перезарядка 60 с | Залп 155-мм артилерії по цілі |
| Recon Flares | Flares Riflemen, 35 mu, перезарядка 30 с | Освітлювальні ракети відкривають огляд у районі цілі |

### Insert Jedburgh Team

Здібність штабу. Літак скидає команду парашутом у будь-яку точку карти, крім ворожої бази. Основа — висадка Pathfinders з [Forward Airfield](forward-airfield.md), але без спільної перезарядки з десантом. Ціна 350 mp і 60 mu, перезарядка 60 с, потрібно 6 вільного ліміту армії. Поки команда жива, другу скинути не можна.

Команда разом з Alamo Scouts дає огляд у глибині ворожої території. Атомній бомбі з [Manhattan Research Center](research-center.md) потрібен огляд цілі.

## Що перевірити в грі

1. Без Captain штаб не можна збудувати, підказка показує причину.
2. Під час будівництва казарма виглядає незавершеною, після будівництва — готовою (стан `active`).
3. **Табір:** декорації стоять довкола казарми, а не всередині неї. Зсуви в `on_construction_actions` можна підправити. Чи повертаються вони разом з будівлею (зсув у локальних координатах), не перевірено.
4. Після знищення штабу декорації табору зникають.
5. M1919A6 у моделі Paratrooper, Thompson у моделі Ranger і приціл Garand у моделі Pathfinder видно в руках.
6. Jedburgh Team не можна скинути на ворожу базу, і друга команда не скидається, поки жива перша.
7. Night Raid, Radio Artillery і Recon Flares доступні без командирських доктрин.

## Файли

- Будівля: [md_oss_hq_mp.xml](../../instances/ebps/races/aef/buildings/base_building/md_oss_hq_mp.xml)
- Декорації табору: [instances/ebps/races/aef/buildings/md_oss/props/](../../instances/ebps/races/aef/buildings/md_oss/props/)
- Дослідження: `md_oss_*` в [instances/upgrade/md/research/aef/](../../instances/upgrade/md/research/aef/)
- Бійці: [instances/ebps/races/aef/soldiers/md_oss/](../../instances/ebps/races/aef/soldiers/md_oss/)
- Загони: [instances/sbps/races/aef/soldiers/md_oss/](../../instances/sbps/races/aef/soldiers/md_oss/)
- Здібності: `md_oss_*` в [instances/abilities/md/aef/](../../instances/abilities/md/aef/)
- Літак Jedburgh: `md_plane_jedburgh` в `ebps/` і `sbps/races/aef/vehicles/paradrop_plane/`
- Меню: [rear_echelon_squad_mp.xml](../../instances/sbps/races/aef/soldiers/rear_echelon_squad/rear_echelon_squad_mp.xml)
- Тексти: рядки 362–390 у [english.ucs](../../locale/english/english.ucs)
