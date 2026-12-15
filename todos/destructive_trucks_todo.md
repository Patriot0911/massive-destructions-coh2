У грі вже є готовий механізм `action\self_destruction_action`: він знищує техніку й одночасно стріляє вказаною «зброєю детонації», яка б'є по площі. Так працюють Goliath (`goliath_self_destruct_mp`) і підрив будівель OKW (`building_self_destruct`).

## Що потрібно створити (3 нові інстанси + правки техніки)

### 1. Дослідження `upgrade\soviet\research\md_vehicle_demolition_mp`
Клонуйте ванільне `hq_anti_tank_grenade_mp`. Саме так ваніль відкриває ПТ-гранати.

| Поле | Значення |
|---|---|
| `owner_type` | `player` |
| `global_max_limit` / `local_max_limit` | 1 / 1 |
| `ui_group` | `unit_upgrade_panel` (як у ванільних радянських досліджень) |
| `ui_position` | вільна позиція в будівлі, де буде дослідження |
| `time_cost` | вирішите ви (у ПТ-гранат 125 MP / 10 fuel) |

Дослідження треба додати в `standard_upgrades` радянської будівлі. Найпростіше покласти його в `hq_mp` поряд із гранатами. Логічніше покласти в танковий штаб (T3/T4), бо воно для техніки.

### 2. Зброя вибуху `weapon\soviet\explosive_weapons\md_vehicle_demolition_mp`
Клон однієї з ванільних:

| Основа | Шкода | Радіус | Для чого |
|---|---|---|---|
| `self_destruct_goliath_mp` | 200 | 8 | легка техніка |
| `self_destruct_primary_mp` (OKW) | 640 | 10 | важка, руйнує будівлі |

Поля, які варто налаштувати:
- `damage` → `min` / `max`;
- `area_effect` → `area_info` → `radius`;
- `area_effect` → `distance` near/mid/far (2.5 / 5 / 10);
- `area_effect` → `damage` near/mid/far (множники 1 / 0.75 / 0.25);
- `has_friendly_fire` = True (у Goliath так і є; свої теж постраждають);
- `aoe_penetration` = 1000 (пробиває будь-яку броню);
- `weapon_building_damage` = `aoe_profile_demolitions`. Для «Massive Destructions» це важливо: вибух руйнує будівлі.

### 3. Здібність `abilities\soviet\timed_ability\md_vehicle_demolition_mp`
Клонуйте `goliath_self_destruct_mp` і змініть:

**`start_self_actions`:**
- **Видаліть** `animator_set_state` `detonated`. Цей стан є тільки в моделі Goliath, у танків його немає.
- Додайте `apply_modifiers_action` із `move_enable_modifier` (`usage_type enable`, `value -1`), як у `scuttle_pak43_mp`. Техніка зупиниться на час відліку.
- Додайте `action\delay` (`delay` 5, `progress_bar` True). Усередині, у `delayed_actions`, поставте `self_destruction_action` → `detonation_weapon_name` = ваша зброя з кроку 2.

Затримка дає ворогу кілька секунд відповісти. Без неї вийде миттєва бомба. Якщо техніку знищать під час відліку, вибуху не буде.

**Інші поля:**
- `can_interrupt` False, `duration_time` ≥ затримки;
- `recharge_time` неважливий, бо здібність одноразова;
- `squad_caster` `one_entity`.

**`requirements`:**
```
requirements\required_player_upgrade
  reason          usage
  is_present      True
  min_completed   1
  upgrade_name    upgrade\soviet\research\md_vehicle_demolition_mp
  ui_name         <рядок "Requires Vehicle Demolition research">
```
`reason usage`: кнопка видна, але неактивна до дослідження (як у гранат). Якщо хочете повністю сховати кнопку, поставте `display`.

Необов'язково, проти зловживань: `requirements\required_health` з `health_range_min_percentage` 0 і `health_range_max_percentage` 0.5. Тоді підірвати можна лише техніку, яка має менше половини HP. Без цього гравець може підірвати повну Т-34 в натовпі.

**UI:**
- `ui_group` `group_primary`;
- `ui_position` у третьому ряду. Goliath має 31; у кожній техніці перевірте, чи позиція вільна;
- `hotkey_name` D.

### 4. Підключення до техніки
У `sbps` кожного обраного загону відкрийте `squad_ability_ext` → `abilities` і додайте вашу здібність. Ванільні здібності танків, наприклад ремонт екіпажем, теж підключені тут, у `t_34_76_squad_mp`.

Пропоную такий початковий список:

| Техніка | sbps |
|---|---|
| ZiS-6 вантажівка | `zis_6_transport_truck_mp` («вантажівка-бомба») |
| M3A1 | `m3a1_scout_car_squad_mp` |
| M5 halftrack | `m5_halftrack_squad_mp` |
| T-70 | `t-70m_mp` |
| SU-76 | `su-76m_mp` |
| T-34/76 | `t_34_76_squad_mp` |

Не варто додавати:
- літаки (`il-2_*`);
- гармати й гаубиці (`zis-3`, `b-4`, `ml_20`), бо це не техніка з екіпажем;
- важку техніку (KV, IS-2, ISU), якщо хочете, щоб підрив був для дешевих машин.

Пізніше можна зробити дві здібності: легку на базі Goliath і важку на базі OKW, різні для різних класів техніки.

## Наслідок для режиму Tickets
[md-tickets-core.scar](md-tickets-core.scar) знімає з команди тікети за будь-який знищений загін, рівні його popcap. Підрив теж рахується як втрата: самознищена Т-34 коштує своїй команді тікетів так само, як підбита ворогом. Убивцею в лозі буде сам гравець.

Я вважаю це чесною ціною, і тоді нічого міняти не треба. Якщо хочете, щоб підрив не коштував тікетів, це окрема правка в SCAR. Скажіть, і я її зроблю.

## Тексти (`english.ucs`, продовжуємо після 18)
```
19	Vehicle Demolition
20	Vehicle crews are issued demolition charges and can scuttle their vehicle in a powerful explosion.
21	Scuttle Vehicle
22	The crew primes the demolition charges. After a short countdown the vehicle explodes, damaging everything nearby, including friendly units.
23	Requires Vehicle Demolition research.
```

Іконки (усі з каталогу):
- **дослідження:** `Icons_abilities_ability_soviet_demo_charge` (радянська, відрізняється від ваших попередніх);
- **здібність:** `Icons_abilities_ability_west_german_self_destruct` (зрозуміліша для гравця), або `Icons_tooltips_detonate_1`.

## Що перевірити в грі
1. Без дослідження кнопка неактивна; після дослідження активна на всій вказаній техніці, зокрема на тій, що вже на полі.
2. Під час відліку техніка стоїть, і видно прогрес-бар.
3. Вибух б'є по піхоті, техніці й будівлях у радіусі; свої теж отримують шкоду.
4. Чи лишається остов. У OKW після підриву стоїть `make_wreck_action`, а в Goliath його немає. Якщо остова немає, додайте `make_wreck_action` у `delayed_actions` після вибуху.
5. Техніка, яку знищили під час відліку, не вибухає.
6. Режим Tickets: тікети знімаються, а в лозі з'являється рядок про вбивство.

Мені потрібні від вас:
- остаточний список техніки;
- шкода й радіус: легкий варіант (200 / 8) чи важкий (640 / 10);
- ціна дослідження і де воно буде: HQ чи танковий штаб;
- чи потрібне обмеження за HP.

Після цього я внесу числа в `BALANCE.md` і `CHANGELOG.md`.