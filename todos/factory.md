Завод можна зробити **тільки в Tuning Pack**, без SCAR. За основу беремо ваш `md_apartment_mp`: у ньому вже налаштовано будівництво, ліміт кількості й покращення. У грі це ще не перевірено, але кожне рішення нижче має приклад у ванілі.

## Що вийде

| | Значення |
|---|---|
| Базовий завод | +4 амуніції/хв, +2 палива/хв |
| Покращення, окреме для кожного заводу | ще +2 / +1, разом **+6 / +3** (моя пропозиція) |
| Pop cap | 4 за завод |
| Максимум | 2 на гравця |
| Два покращені заводи | +12 / +6 за 8 pop |

Для порівняння: базовий дохід Німеччини становить 6 амуніції та 4 палива за хвилину, тож два покращені заводи додають більше, ніж уся база.

**Формула:** `значення = за хвилину ÷ 480`.

| За хвилину | У полі `value` |
|---|---|
| +4 амуніції | `0.008333334` |
| +2 палива | `0.004166667` |
| +2 амуніції (покращення) | `0.004166667` |
| +1 палива (покращення) | `0.002083333` |

---

## Крок 1. Будівля
Клонуйте `md_apartment_mp` у `ebps\races\german\buildings\base_building\md_factory_mp`.

**`entity_blueprint_ext` → `animator`:**

| Модель | Примітка |
|---|---|
| `environment\buildings\eastern_industrial\buildings\brick01_2x2_notchroof_01\brick01_2x2_notchroof_01\brick01_2x2_notchroof_01` | ✅ рекомендую: судячи з назви, пилкоподібний заводський дах і компактні 2×2 |
| `...\brick01_3x2_tripleroof_01\...` | більший, 3×2 |
| `...\brick01_2x4_notchroof_01\...` | довгий, 2×4, важче поставити |

Подивитися їх можна у World Builder: `environment\art_ambient\buildings\normandy_industrial\buildings\brick01_2x2_notchroof_01`.

**Інші поля:**

| Розширення | Поле | Значення |
|---|---|---|
| `health_ext` | `hitpoints` | 1000 (у німецьких штабів 1500–2000) |
| `cost_ext` | `manpower` / `time_seconds` | 300 / 90 (пропозиція; ванільний склад палива 250 / 80) |
| `construction_ext` | `construction_state_name` | лишити `build_shovel_sandbag_state`, як у німецьких штабів |
| `construction_ext` | територія | лишити як є: будь-де на своїй території з постачанням |

**`modifier_apply_ext`: видаліть повністю.** Там лежить +10 до ліміту армії від будинку.

## Крок 2. Дохід
`construction_ext` → `on_construction_actions` → додайте **другу** дію `action\apply_modifiers_action`. Наявну дію з бронею не чіпайте.

```
duration    0
permanent   False
modifiers:
  modifiers\income_munition_player_modifier
    application_type  apply_to_player
    exclusive         False
    usage_type        addition
    value             0.008333334
  modifiers\income_fuel_player_modifier
    application_type  apply_to_player
    exclusive         False
    usage_type        addition
    value             0.004166667
```

Саме тут ванільний `fuel_post_german_mp` вмикає свій бонус. Тому дохід має піти після завершення будівництва і зникнути разом із будівлею.

## Крок 3. Pop cap
Додайте `ebpextensions\population_ext`:
```
personnel_pop  4
medic_pop      0
vehicle_pop    0
```
Так само німецький `concrete_bunker_commander_mp` займає 2 pop. Поле `popcap` у `cost_ext` лишіть 0.

## Крок 4. Ліміт 2 штуки
`requirement_ext` → `required_not` → `required_structure`:
- `structure_name` = **`md_factory_mp`** (після клонування там лишиться будинок);
- `required_structure_count` = **2**;
- `require_construction_complete` = False;
- `ui_name` = рядок 79, і в `required_not`, і в `required_structure`.

## Крок 5. Покращення
Клонуйте `md_apartment_1_mp` у `upgrade\md\research\german\md_factory_1_mp`.

| Поле | Значення |
|---|---|
| `owner_type` | `self` |
| `local_max_limit` | 1 |
| **`global_max_limit`** | **0**, інакше, найімовірніше, покращити вдасться лише один завод |
| **`permanent`** | **False**, щоб бонус зник разом із заводом |
| Ціна / час | 200 manpower / 45 с (пропозиція) |
| `ui_group` / `ui_position` | `command_panel` / 11 |

У `actions` замініть `personnel_cap_player_modifier` на два модифікатори з кроку 2, зі значеннями `0.004166667` (амуніція) і `0.002083333` (паливо).

Потім у `md_factory_mp` → `upgrade_ext` → `standard_upgrades` видаліть обидва покращення будинку й додайте `md_factory_1_mp`.

## Крок 6. Меню піонерів
`pioneer_squad_mp` → `squad_engineer_ext` → `construction_groups` → група **`advanced`** (вкладка будівель, не оборонних споруд) → новий запис:
- `ebp` = `md_factory_mp`;
- `ui_position` = **23**. Це єдине вільне місце у другому ряду: 21, 22 і 24 зайняті складами та хабом.

## Крок 7. Тексти
У вашому `english.ucs` зайнято рядки 1–73, тому продовжуємо з 74:
```
74	War Factory
75	Produces munitions and fuel. Uses army capacity.
76	Provides a steady income of munitions and fuel while it stands. Each factory uses army capacity. Income is lost if the factory is destroyed.
77	Produces munitions and fuel.
78	Can be upgraded once to increase output.
79	Only two War Factories can be built.
80	Expanded Production
81	Increases this factory's munitions and fuel output.
82	Additional machinery and work shifts increase this factory's output. The bonus is lost if the factory is destroyed.
```

| Поле | Будівля | Покращення |
|---|---|---|
| `screen_name`, `screen_name_short` (у будівлі ще `screen_name_world`) | 74 | 80 |
| `brief_text` | 75 | 81 |
| `help_text` (у будівлі ще `help_text_world`) | 76 | 82 |
| `extra_text` | 78 | 81 |
| `extra_text_world` | 77 | — |

## Крок 8. Іконки

| Поле | Значення |
|---|---|
| `icon_name` | `Icons_buildings_building_soviet_light_factory` |
| `symbol_icon_name` | `Icons_symbols_building_soviet_light_factory_symbol` |
| `portrait_icon_summer` | `Icons_portraits_building_common_industrial_s_portrait` |
| `portrait_icon_winter` | `Icons_portraits_building_common_industrial_w_portrait` |
| Іконка покращення | `Icons_abilities_ability_german_resource_boost_enable` |

`hotkey_name`: спробуйте `F`. Літери B, D, S і H вже зайняті німецькими штабами.

---

## Що перевірити в грі
1. Під час будівництва дохід не змінюється, а після завершення стає +4 / +2.
2. Завод додає 4 до зайнятого pop cap. Окремо спробуйте збудувати його **при повному ліміті**: я не знаю, чи гра це заборонить.
3. Третій завод збудувати не можна, навіть якщо швидко поставити кілька контурів поспіль.
4. Обидва заводи покращуються незалежно.
5. Після знищення покращеного заводу зникають і дохід, і 4 pop.

## Схожа помилка в будинках СРСР
**Виправлено.** У `md_apartment_1_mp` та `md_apartment_2_mp` стояло `global_max_limit` = 1 і `permanent` = True. Через це, найімовірніше, покращити можна лише один будинок із чотирьох, а бонус лишиться після його знищення. Поставте там **0** і **False**: так зроблено у ванільних покращеннях німецького бункера.

Якщо ціни та бонус покращення (+2 / +1) підходять, напишіть, і я внесу їх у `BALANCE.md` та `CHANGELOG.md`.