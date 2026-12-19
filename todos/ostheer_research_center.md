# Heeres-Versuchsanstalt (Ostheer): план

Дослідницький центр Ostheer. Він робить піхоту якіснішою, а не численнішою: кращі стати, стандартне озброєння одразу при появі, ветерани. Наприкінці гри гравець обирає одну з двох доктрин: піхотну (піхота з'являється ветеранами) або танкову (покращення й нові здібності танків).

> **Етап 1 реалізовано 2026-12-19:** будівля, лінія A, Infanterie-Doktrin I і Panzer-Doktrin I (дим узято з ванільного маркера `panzer_tactician`, а не через перевизначення танків). Фактичні числа: [docs/buildings/heeres-versuchsanstalt.md](../docs/buildings/heeres-versuchsanstalt.md). Далі: лінія B, рівні II доктрин.

Усе робиться **тільки в Tuning Pack**. Кожна механіка нижче має ванільний прецедент. У грі нічого не перевірено. Числа — пропозиції.

## 1. Механіки та звідки вони беруться

| Що треба | Як зробити | Прецедент |
|---|---|---|
| Дослідження діє лише на один тип загону | Покращення `owner_type player` → `filter_action`: `deprecated_squad_type` = sbps, `target_squad True`, `apply_to_future_units True` → `apply_modifiers_action`, `permanent True` | `upgrade\aef\commander\passive\elite_vehicle_crews.xml` |
| Бонус до зброї | `accuracy_` / `damage_` / `reload_` / `cooldown_` / `weapon_suppression_weapon_modifier`, `apply_to_weapon`, `target_type_name hardpoint_01` | `army_item_small_arms_training.xml`, британська `assault` |
| Бонус до загону | `received_accuracy_modifier`, `received_suppression_squad_modifier`, `health_maximum_modifier`, `apply_to_squad` | Ванільний `grenadier_squad_mp` (вет-лідер дає `received_accuracy` ×0.9) |
| Загін одразу з апгрейдом | У sbps → `squad_action_apply_ext` → `requirement_action` з `required_player_upgrade` (наше дослідження) і `required_squad_upgrade is_present False` → `upgrade_add` ванільного апгрейду загону | Спавн-дія: `grenadier_squad_mg42lmg_mp` (`slot_item_add` LMG). Вимога гравця в спавн-дії: `pm_riflemen_squad_omcg` |
| Відкрити командирську фічу без командира | Дія дослідження `upgrade_add` → `upgrade\german\commander\passive\infantry_veteran_squad` (порожній маркер гравця) | Пасивка командира `infantry_veteran_squads` |
| Загін з'являється ветераном | Спавн-дія `requirement_action` → `veterancy_action`, `number_of_experience_points` = поріг вет-1 | `riflemen_squad_veteran_mp`, `tiger_ace_squad_mp`, командирське `troop_training` Ostheer |
| Взаємовиключні дослідження | Обгортка `owner_type self` на будівлі → `upgrade_add` дослідження гравця; вимоги на відсутність іншої гілки | Британські Hammer / Anvil |
| Бонус лише танкам | `filter_action` з `required_unit_type armour` або списком sbps | `elite_vehicle_crews.xml` (`vehicle`) |
| Нова здібність загону після дослідження | `squad_ability_ext` + `required_player_upgrade` у здібності, або `add_ability_action` | Mills bomb; `ambush_camou_package` |
| Тимчасовий баф усієї піхоти | Здібність гравця з `filter_action` за класом/типом загону і `apply_modifiers_action` з `duration` | Британська командирська `assault` (влучність ×1.25 для Tommy, 70 амуніції, 120 с) |

### Чому «спавн з апгрейдом» через `upgrade_add`, а не `slot_item_add`

`requirement_action` у `squad_action_apply_ext` перевіряє вимогу постійно (`no_retrigger False` у ваніллі). Якщо дати зброю напряму, то загін, що втратив кулеметника, може отримати новий LMG безкоштовно, а загін, який уже купив LMG, — другий. `upgrade_add` позначає апгрейд як куплений: вимога `required_squad_upgrade is_present False` більше не виконується, а кнопка покупки в загону гасне, як після звичайної покупки. Запасний варіант, якщо `upgrade_add` не виконує дії апгрейду: `slot_item_add` з `no_retrigger True` і перевіркою `required_slot_item max_owned 0`.

Окремий варіант загону (`grenadier_squad_mg42lmg_mp`) не підходить: його не можна підмінити у виробництві казарми без другої кнопки найму.

## 2. Будівля

| Параметр | Пропозиція |
|---|---|
| Назва | Heeres-Versuchsanstalt (Army Research Establishment) |
| Хто будує | Pioneers, меню `advanced`; позицію знайти під час реалізації (23 зайняв завод) |
| Ціна | 300 manpower, 60 fuel, 90 с |
| Здоров'я | 1000; після завершення броня й ×0.5 шкоди, як у інших будівель мода |
| Ліміт | 1 на гравця, разом із недобудованою |
| Вимога | Battle Phase 2 (`battle_phase_2_mp`, досліджується в штабі) |
| Основа | [War Factory](../docs/buildings/war-factory.md) без доходу, режимів, Goliath і вибуху |
| Модель | Модель оточення з цегляних заводських, обрати при реалізації |

Дослідження належать гравцеві й лишаються після знищення будівлі.

## 3. Дослідження

### Лінія A. Вишкіл (стати), Battle Phase 2

| Поз. | Дослідження | На кого | Ефект | Ціна, час |
|---|---|---|---|---|
| 1 | Schießausbildung | Grenadiers (обидва sbps) | Влучність ×1.15, пауза між пострілами ×0.9 (`hardpoint_01`) | 150 mp, 30 fuel, 60 с |
| 2 | Laufwechsel | MG42 HMG | Перезарядка ×0.8, придушення ×1.2 | 125 mp, 25 fuel, 45 с |
| 3 | Sturmausbildung | Panzergrenadiers | Влучність ×1.1, отримана влучність ×0.9. Потрібна Battle Phase 3 | 175 mp, 40 fuel, 60 с |
| 4 | Pionierlehrgang | Pioneers | Отримана влучність ×0.85, придушення ×0.75 | 100 mp, 20 fuel, 45 с |

### Лінія B. Стандартне озброєння (спавн з апгрейдом), Battle Phase 3

Діє на нові й наявні загони, у яких ще немає цього апгрейду.

| Поз. | Дослідження | Ефект | Ціна, час |
|---|---|---|---|
| 11 | MG42 für jede Gruppe | Grenadiers отримують ванільний `grenadier_mg42_lmg_mp` (60 амуніції за загін) | 150 mp, 150 амуніції, 90 с |
| 12 | Minensucher-Ausstattung | Pioneers отримують міношукач `pioneer_minesweeper_mp` | 100 mp, 60 амуніції, 45 с |
| 13 | Erfahrene Unteroffiziere | Відкриває ванільних вет-лідерів (G43) для Grenadiers і Pioneers та пакет підтримки PG без командира | 200 mp, 50 fuel, 60 с |

Panzerschreck для PG навмисно не пропоную: це вибір ролі, а не якість, і після спавну його не зняти.

### Лінія C. Доктрина кінця гри, Battle Phase 4

Гравець обирає **одну** з двох доктрин. Кожна має два рівні; рівень II вимагає рівня I тієї самої доктрини. Після вибору друга доктрина закрита назавжди.

**Як зробити вибір.** Так само, як британські Hammer і Anvil (`upgrade\british\research\company_hammer_building_mp` / `company_hammer_mp`):
- на будівлі — покращення `owner_type self` з `upgrade_add` → дослідження гравця;
- вимоги: `required_player_upgrade` іншої доктрини `is_present False` **і** `required_entity_upgrade` покращення-обгортки іншої доктрини `is_present False`. Друга вимога потрібна, бо `required_player_upgrade` не бачить черги, і без неї обидві доктрини можна поставити в чергу одночасно.

Обгортка на будівлі зникає разом із будівлею, але дослідження гравця лишається. Тобто вибір після знищення центру не скидається: перевірити в грі, чи на новій будівлі кнопки другої доктрини теж неактивні.

#### Infanterie-Doktrin

| Поз. | Рівень | Ефект | Ціна, час |
|---|---|---|---|
| 21 | I. Veteranenkader | Нова піхота з'являється на вет-1 | 350 mp, 100 fuel, 90 с |
| 22 | II. Kampferprobte Truppen | Нова піхота з'являється на вет-2 | 450 mp, 175 fuel, 150 с |

У ванілі поріг вет-2 рівно вдвічі більший за вет-1, тож кожен рівень додає ту саму кількість XP:

| Загін | XP за рівень (вет-1 / вет-2 / вет-3) |
|---|---|
| Grenadiers, MG42, міномет 81 мм | 480 (480 / 960 / 1920) |
| Panzergrenadiers | 680 (680 / 1360 / 2720) |
| Pioneers | 400 (400 / 800 / 1600) |
| Sniper | 720 (720 / 1440 / 2880) |

Реалізація: у кожному sbps дві спавн-дії `requirement_action` з `no_retrigger True`, кожна зі своїм `required_player_upgrade` і `veterancy_action` на «XP за рівень». Наявні загони теж отримають XP один раз у момент завершення дослідження.

#### Panzer-Doktrin

Не ветеранство, а покращення й нові активні здібності.

| Поз. | Рівень | На кого | Ефект | Ціна, час |
|---|---|---|---|---|
| 23 | I. Panzertaktik | Усі танки (`required_unit_type armour`, як у `elite_vehicle_crews`) | Перезарядка ×0.9, швидкість повороту ×1.15. Нова здібність **Panzer Defensive Smoke** (ванільна командирська Ostheer, 30 амуніції) | 350 mp, 125 fuel, 90 с |
| 24 | II. Schwere Panzerabteilung | Panther | Здібність **HEAT shells**: клон OKW `heat_shells_ability_mp` з Ostheer Panther замість OKW-танків | 450 mp, 200 fuel, 150 с |
| | | Panzer IV (усі варіанти) | Здібність **аварійний ремонт** (`vehicle_emergency_repair_ability_tiger_mp`, 35 амуніції, перезарядка 60 с) | |
| | | Tiger (командирський) | Броня ×1.1 і аварійний ремонт | |
| | | StuG III | Влучність ×1.1, дальність ×1.1 | |

Здібності танкам додаються одним зі способів:
- у `squad_ability_ext` танка, з вимогою `required_player_upgrade` у самій здібності (як Mills bomb). Кнопка буде видна, але неактивна до дослідження. Потрібне перевизначення sbps кожного танка;
- або `add_ability_action` у `filter_action` дослідження. Без перевизначення sbps, але прецедент є лише для апгрейдів загону (`ambush_camou_package`), а не гравця.

Tiger і Elefant у Ostheer є лише в командирів, тож їхні бонуси подіють, тільки якщо обрано відповідного командира.

#### Відкладено (можна повернути пізніше)

- Здібність будівлі **Totaler Krieg**: 60 с уся піхота влучніша й стійкіша. Можна додати як бонус до Infanterie-Doktrin II.
- **Sturmgewehr-Programm**: апгрейд Grenadiers на 2× StG44 від Volks. Ризик із моделями й анімаціями.

## 4. Які ванільні файли перевизначаються

| Файл | Навіщо |
|---|---|
| `sbps\...\grenadier_squad\grenadier_squad_mp` (+ `_mg42lmg_mp`) | Спавн-дії ліній B і C |
| `sbps\...\pioneer_squad\pioneer_squad_mp` | Вже є в моді; додати спавн-дії |
| `sbps\...\panzer_grenadier_squad_mp`, `mg42_heavy_machine_gun_squad_mp`, `mortar_team_81mm_mp`, `sniper_squad_mp` | Infanterie-Doktrin |
| `sbps\...\panther_squad_mp`, `panzer_iv_squad_mp` (+ command, stubby), `tiger_squad_mp`, `stug_iii_*` | Panzer-Doktrin, якщо здібності додаємо через `squad_ability_ext` |

## 5. Що перевірити в грі

1. Бонус `hardpoint_01` діє на гвинтівки Grenadiers, але чи діє на LMG і G43, невідомо.
2. `upgrade_add` апгрейду загону видає LMG, і кнопка покупки після цього неактивна.
3. Загін, який втратив кулеметника, не отримує новий LMG безкоштовно.
4. Загін, що вже купив LMG до дослідження, не отримує другий.
5. «Erfahrene Unteroffiziere» не ламає нічого, якщо командир уже дав цей маркер.
6. Veteranenkader: новий загін з'являється з однією зіркою, після рівня II — з двома, і XP не нараховується повторно.
7. Після вибору однієї доктрини кнопки другої неактивні, у тому числі коли перша ще в черзі й після перебудови центру.
8. Panzertaktik діє лише на танки (`armour`), а не на бронетранспортери.
9. HEAT shells і аварійний ремонт з'являються лише після рівня II і лише на своїх танках.
