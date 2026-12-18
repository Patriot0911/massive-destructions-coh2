# Capture Bunker

[← До переліку нововведень](../index.md)

Інженери будь-якої фракції можуть захопити порожній ворожий бункер. Загін стоїть біля бункера, поки йде відлік, і після нього бункер переходить до гравця.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто може | Combat Engineers, Pioneers, Assault Pioneers, Rear Echelon, Assault Engineers (обидві версії), Royal Engineers (усі три версії) |
| Кнопка | позиція 30, клавіша `J` |
| Ціна | безкоштовно, без перезарядки |
| Дальність | 4 |
| Час захоплення | 30 с, бронебійний бункер 60 с |
| Ціль | ворожий бункер без гарнізону |
| Умова для загону | 10 с поза боєм |

## Які бункери можна захопити

| Бункер | Фракція |
|---|---|
| Bunker (`bunker_mp`), разом із варіантами медичного, ремонтного й командного | Ostheer |
| Reinforced HMG Bunker (`concrete_bunker_commander_mp`) | Ostheer, командир |
| Reinforced Repair Bunker (`concrete_repair_bunker_commander_mp`) | Ostheer, командир |
| Стартовий бункер Ostheer (`axis_bunker_starting_position_mp`) | Ostheer |
| Bunker (`bunker_westgerman_mp`) | OKW |
| [Anti-Tank Bunker](../buildings/at-bunker.md) | OKW, мод |

У ванілі немає окремого типу «бункер»: `defence_building` і `tactical_structure` мають також мішки з піском, міни й дріт. Тому бункери позначено двома типами, які ваніль ніде не використовує:

| Тип | Значення |
|---|---|
| `coho_raid_4` | бункер, який можна захопити |
| `procurement` | бронебійний бункер, довший відлік |

Щоб додати ще одну будівлю, допишіть їй `coho_raid_4` у вільний слот `type_ext`.

## Як працює

1. Кнопка неактивна, якщо загін був у бою останні 10 с.
2. Ціль має бути ворожою, мати тип `coho_raid_4` і не мати піхоти всередині. Кулеметні й мінометні розрахунки теж рахуються як піхота.
3. Під час відліку стан загону перевіряється постійно. Якщо загін вступає в бій, захоплення скасовується.
4. Наприкінці відліку гра ще раз перевіряє, чи бункер порожній. Якщо ворог устиг зайти, бункер лишається ворожим.
5. Бункер переходить до гравця через `change_ownership self`.

Здібність триває 60 с для будь-якої цілі, бо тривалість у CoH2 одна на всю здібність. Після захоплення звичайного бункера (30 с) загін стоїть до кінця цих 60 с, якщо не дати йому інший наказ.

## Що перевірити в грі

1. Чи передає `change_ownership self` будівлю іншого гравця. У ванілі ця дія використана лише на нейтральному об'єкті кампанії.
2. Чи скасовує бій захоплення посеред відліку (`kill_action_on_failed_requirements`).
3. Чи заходять наші загони в захоплений бункер і чи працюють його покращення.
4. Чи рахується захоплений бронебійний бункер у ліміт 2 нового власника.
5. Чи не ламає позначка `coho_raid_4` / `procurement` поведінку AI.
6. Кнопка не перекриває інші в усіх дев'яти загонів.

## Файли

- Здібність: [md_capture_bunker_mp.xml](../../instances/abilities/md/global/md_capture_bunker_mp.xml)
- Позначені бункери: [bunker/ Ostheer](../../instances/ebps/races/german/buildings/defensive_structure/bunker/), [bunker/ OKW](../../instances/ebps/races/west_german/buildings/defensive_structures/bunker/), [md_at_bunker_mp.xml](../../instances/ebps/races/west_german/buildings/defensive_structures/md_at_bunker_mp.xml)
- Інженери: `squad_ability_ext` у `rear_echelon_squad_mp`, `assault_engineer_squad_mp`, `assault_engineer_squad_5_man_mp`, `sapper_squad_mp`, `sapper_squad_demolition_mp`, `sapper_squad_recovery_mp`, `pioneer_squad_mp`, `combat_engineer_squad_mp`, `assault_pioneer_squad_mp`
- Тексти: рядки 191–197 у [english.ucs](../../locale/english/english.ucs)
