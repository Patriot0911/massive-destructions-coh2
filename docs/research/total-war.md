# Total War

[← До переліку нововведень](../index.md)

Спільне ендгейм-дослідження в HQ кожної фракції. Відкриває найсерйознішу зброю фракції: атомну бомбу США, килимове бомбардування Ostheer, Tank Conveyor СРСР, лінкори Британії й газове килимове бомбардування OKW. Без нього ці кнопки неактивні з підказкою «Requires Total War.»

> **Стан: у розробці, у грі не перевірено.**

## Параметри

Однакові для всіх фракцій.

| Параметр | Значення |
|---|---|
| Ціна | 400 manpower, 150 fuel |
| Час | 120 с |
| Кількість | Одне на гравця, лишається після знищення HQ |
| Іконка | `Icons_commander_cmdr_soviet_soviet_war_machine` |

Для порівняння: Battle Phase 4 коштує 100 mp і 35 fuel, Major — 190 mp і 120 fuel, увесь Манхеттенський проєкт — 1700 mp і 650 fuel.

**Іконка.** У ванільних даних вона трапляється лише один раз, у синглплеєрній здібності `soviet_war_machine_sp` («Soviet War Machine»). У мультиплеєрі й у моді її більше ніде немає, тож гравець бачитиме її лише на цьому дослідженні. Перелік ванільних іконок є тільки в атрибутах, самих зображень на цій машині немає, тому як виглядає іконка, треба подивитися в грі.

## По фракціях

| Фракція | HQ | Поз. | Вимога | Що відкриває |
|---|---|---|---|---|
| США | `rifle_command_mp` | 2 | Викликано Major | [Атомна бомба](../buildings/research-center.md#атомна-бомба). Trinity Test теж потрібне |
| Ostheer | `german_hq_mp` | 2 | Battle Phase 4 | [Килимове бомбардування](../buildings/luftwaffe-station.md#килимове-бомбардування). Замінило вимогу Battle Phase 4, бо саме дослідження її потребує |
| СРСР | `hq_mp` | 5 | Добудований Tank Depot | [Tank Conveyor](../buildings/mobilization-office.md#tank-conveyor). Tank Depot для здібності теж лишається |
| Британія | `british_hq_truck_mp` | 4 | Добудований Company Command Post (`british_building_2_mp`) | Лінкори в [Naval Headquarters](../buildings/naval-headquarters.md): дослідження Assign Battleship і удар Battleship Broadside |
| OKW | `west_german_hq_mp` | 1 | Schwerer Panzer HQ (`building_3`) | [Gas Carpet Bombing](../abilities/gas-carpet-bombing.md) з того самого HQ. Це перше дослідження в HQ OKW: у ванілі панель покращень штабу порожня |

Крім того, Total War будь-якої фракції відкриває в [Logistics Hub](../buildings/logistics-hub.md) дослідження [War Economy](war-economy.md): більший дохід manpower, амуніції й палива.

## Таймери не змінено

Total War — ключ запуску, а не таймер. Кожна зброя рахує свій час, як і раніше:

- **Атомна бомба:** 15 хв збирання починаються після Trinity Test незалежно від Total War. Якщо дослідити Total War під час збирання, бомба стане доступною одразу, щойно буде готова.
- **Килимове бомбардування:** доступне одразу після дослідження.
- **Tank Conveyor:** 15 хв рахуються від будівництва Mobilization Office. Якщо офіс збудовано рано, хвиля доступна одразу після Total War.
- **Gas Carpet Bombing:** доступне одразу після дослідження.

Вимогу додано лише в список `requirements` здібностей, не в `requirements_self_recharge`.

## Що перевірити в грі

1. Дослідження видно на панелі HQ кожної фракції, на вказаній позиції, і воно не перекриває ванільних кнопок. Особливо OKW, бо панель покращень штабу у ванілі порожня.
2. До вимоги тіру дослідження неактивне з підказкою (Major, Battle Phase 4, Tank Depot, Company Command Post, Schwerer Panzer HQ).
3. До Total War атомна бомба, килимове бомбардування, Tank Conveyor, лінкори й газове бомбардування OKW неактивні з підказкою «Requires Total War.», а після нього працюють.
4. Відлік атомної бомби йде після Trinity Test і без Total War.
5. Іконка відображається, а не порожній квадрат.

## Файли

- Дослідження: `md_total_war_<раса>_mp.xml` в [instances/upgrade/md/research/](../../instances/upgrade/md/research/) (`aef`, `german`, `soviet`, `british`, `west_german`)
- HQ: [rifle_command_mp.xml](../../instances/ebps/races/aef/buildings/base_building/rifle_command_mp.xml), [german_hq_mp.xml](../../instances/ebps/races/german/buildings/base_building/hq/german_hq_mp.xml), [hq_mp.xml](../../instances/ebps/races/soviet/buildings/base_building/hq/hq_mp.xml), [british_hq_truck_mp.xml](../../instances/ebps/races/british/buildings/base_building/british_hq/british_hq_truck_mp.xml), [west_german_hq_mp.xml](../../instances/ebps/races/west_german/buildings/base_building/hq/west_german_hq_mp.xml)
- Здібності: [md_atomic_bomb_mp.xml](../../instances/abilities/md/aef/md_atomic_bomb_mp.xml), [md_air_carpet_bombing_ger_mp.xml](../../instances/abilities/md/air/md_air_carpet_bombing_ger_mp.xml), [md_mob_tank_conveyor_mp.xml](../../instances/abilities/md/soviet/md_mob_tank_conveyor_mp.xml), [md_gas_carpet_bombing_okw_mp.xml](../../instances/abilities/md/west_german/md_gas_carpet_bombing_okw_mp.xml)
- Тексти: рядки 607–615 у [english.ucs](../../locale/english/english.ucs)
