Так, це можна зробити тільки Tuning. Будівля з авіа-здібностями по всій карті має ванільний прецедент: британські `british_building_1_mp` / `_2_mp` викликають залпи 25-фунтовок через `ability_ext`, з `range` 1000. Літаки теж вже є: P-47 у USF і Typhoon у UK. Нам треба лише клонувати ванільні командирські удари й повісити їх на будівлю.

## 1. Модель
Підійшло три кандидати (усі з [icon-catalog/models.html](icon-catalog/models.html)):

| Модель | Анімація | Плюси / мінуси |
|---|---|---|
| **Диспетчерська вежа** `environment\buildings\eastern_industrial\buildings\brick_01_2x3_control_tower\...\brick_01_2x3_control_tower` | ✅ рекомендую | Гравець одразу впізнає аеродром. Площа 2×3, компактна. |
| Ангар `...\brick01_3x1_hangar_01\...` | запасний | Дуже довгий (3×1), його важко поставити на базі. |
| Мобільний радар `environment\objects\base_perimeter\mobile_radar` | запасний | Маленький об'єкт, найімовірніше без стадій руйнування. |

У World Builder вежа лежить у `ebps\environment\art_ambient\buildings\normandy_industrial\buildings\brick_01_2x3_control_tower`.

Як і з будинком, у моделей оточення немає стадій будівництва: будівля одразу з'явиться цілою.

## 2. Будівля: дві ebps
Здібності у фракцій різні (P-47 і Typhoon), тому одна спільна ebps не підійде. Зробіть дві, обидві клоном вашого `md_logistics_hub_mp`:
- `ebps\races\aef\buildings\md_airfield_aef_mp`
- `ebps\races\british\buildings\md_airfield_british_mp`

Що змінити:
- `animator` = вежа;
- `requirement_ext` → ліміт 1 на гравця;
- `construction_ext`: власна територія;
- будівельники: `rear_echelon_squad_mp` і `sapper_squad_mp` → `basic_infantry`. Позицію 24 зайняв хаб, тож перевірте, чи вільна 23;
- `ability_ext` → `abilities`: удари, див. нижче;
- `upgrade_ext` → `standard_upgrades`: фази.

## 3. Фази («Air Operations», аналог Battle Phase)
Два player-upgrade, як Battle Phase в Ostheer. Фаза I доступна одразу після будівництва.

| Upgrade | Вимога | Позиція |
|---|---|---|
| `md_air_ops_2_mp` | — | `command_panel` 11 |
| `md_air_ops_3_mp` | `required_player_upgrade` на II | `command_panel` 12 |

`owner_type player` означає, що відкриті фази лишаються після знищення аеродрому і діють після відбудови, так само як Battle Phase.

## 4. Здібності

**Удари треба клонувати, а не посилатися на ванільні інстанси.** Ванільні використовують командири. Якщо додати вимогу фази в оригінал, зламається командир, у якого цей удар є.

| Фаза | USF (P-47) | UK (Typhoon) |
|---|---|---|
| I | Recon sweep ← `recon_sweep` (60 mu / 60 s) | Recon ← `command_hq_recon_plane` (60 / 120) |
| I | Smoke drop, етап 2, див. нижче | Smoke drop, етап 2 |
| II | Strafing run ← `usf_strafing_run` (125 / 93) | Strafing run ← `strafing_run` (200 / 240) |
| III | Rocket attack ← `p47_rocket_attack` (240 / 120) | Bombing raid ← `allied_strategic_bombing` (250 / 120) |

Ціни в дужках ванільні, як орієнтир.

У кожному клоні змініть:
- `range` 1000, як у 25-фунтовок. Ванільна дальність 100 рахується від кастера, тобто від будівлі;
- `requirements` → `required_player_upgrade` на свою фазу, `reason usage`: кнопку видно, але вона неактивна до дослідження;
- `can_target_in_fow` залиште False. Без огляду по цілі вдарити не можна, і саме тому розвідка стоїть у фазі I;
- `ui_group group_primary`, свої `ui_position`.

**Димова завіса з повітря.** У ваніли союзники не мають авіа-диму, його має тільки Stuka (`stuka_smoke_bomb`). Щоб зробити свій, потрібен ланцюжок із трьох клонів:
1. ability ← `stuka_smoke_bomb`;
2. `aircraft_squad_name` → новий sbps-клон `p47_strafes` або `strafe_hawker_typhoon_mp`;
3. у його ebps зброя замінена на димову бомбу Stuka.

Це найризикованіша частина, тому пропоную окремий етап після того, як запрацюють основні удари.

## 5. Тексти (`english.ucs`, продовжуємо після 23)
Назви ударів беруться з клонованих ванільних інстансів, нові рядки потрібні тільки для будівлі й фаз.
```
24	Forward Airfield
25	Air operations centre. Calls in aircraft to support the front line.
26	The Forward Airfield coordinates air support for your army. Research Air Operations to unlock heavier air strikes. Requires vision of the target area.
27	Calls in P-47 Thunderbolt reconnaissance, strafing runs and rocket strikes.
28	Calls in Hawker Typhoon reconnaissance, strafing runs and bombing raids.
29	Only one Forward Airfield can be built.
30	Air Operations II
31	Unlocks strafing runs at the Forward Airfield. Remains in effect if the airfield is destroyed.
32	Air Operations III
33	Unlocks the heaviest air strikes at the Forward Airfield. Remains in effect if the airfield is destroyed.
34	Requires Air Operations II.
35	Requires Air Operations III.
```
- рядок 27 → `extra_text` USF, рядок 28 → `extra_text` UK;
- рядок 29 → `ui_name` ліміту;
- рядки 34–35 → `ui_name` у вимогах ударів і фази III.

## 6. Іконки
| Що | USF | UK |
|---|---|---|
| Будівля `icon_name` | `Icons_buildings_building_common_radio_tower` | те саме |
| `symbol_icon_name` | `Icons_symbols_building_common_radio_tower_symbol` | те саме |
| Портрет (summer / winter) | `Icons_portraits_building_common_radio_tower_s_portrait` / `_w_portrait` | те саме |
| Air Ops II | `Icons_bob_upgrades_p47_second` | `Icons_commander_cmdr_british_typhoon_loiter` |
| Air Ops III | `Icons_bob_upgrades_p47_third` | `Icons_commander_cmdr_british_air_superiority_operation` |

Запасний набір для будівлі, якщо радіовежа здається недоречною: `..._common_mobile_radar` (icon, symbol і портрети теж є).

## 7. На що звернути увагу
- **Подвійні удари.** Якщо гравець бере командира з P-47 або Typhoon, у нього будуть дві копії удару з окремими перезарядками. Варіанти: прийняти це, або дати клонам `shared_timer` з ванільними, щоб перезарядка була спільна.
- **Tickets.** Збитий літак — це загін, тож спрацює `GE_SquadKilled`. Тікети знімаються за popcap, а в літака він, найімовірніше, 0. Перевірте в лозі, що збиття літака не знімає очок.

## Що перевірити в грі
1. Аеродром будується тільки один, на своїй території.
2. Удари працюють у будь-якій точці карти з оглядом. Під туманом війни вони неактивні.
3. Без фази кнопки II/III неактивні й показують підказку 34/35.
4. Після знищення й відбудови фази лишаються.
5. Командир з тим самим ударом працює як раніше.

Від вас потрібні рішення:
- модель: вежа (рекомендую) чи ангар;
- ціна й час будівництва аеродрому, а також ціни фаз II/III;
- ціни ударів: ванільні чи свої;
- спільна перезарядка з командирськими ударами чи окрема;
- чи робимо дим зараз, чи окремим етапом.

Після цього я внесу числа в `BALANCE.md` і `CHANGELOG.md`.