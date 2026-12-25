# Heavy Tank Battalion (США)

[← До переліку нововведень](../index.md)

Штаб важкого танкового батальйону. Дає США важку броню для кінця гри без командирської доктрини: M26 Pershing, експериментальний T26E4 Super Pershing і Easy Eight. Тут же є два покращення для всіх Shermans.

> **Стан: у розробці, у грі не перевірено.**

## Навіщо

У ванілі Pershing є лише в доктрині Forward Assault Company, і одночасно може бути тільки один. Наступний за силою танк США, Easy 8, теж доктринний. Без них проти Tiger, King Tiger і Jagdtiger у США лишаються Sherman (640 здоров'я, 160 броні) і Jackson з відкритим верхом.

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Rear Echelon або Assault Engineers, вкладка Build Support Structures, позиція 22 |
| Ціна | 400 manpower, 120 fuel |
| Час будівництва | 120 с |
| Здоров'я | 2000; після завершення +35 броні й отримувана шкода ×0.5, як у ванільного Tank Depot |
| Ліміт | 1 на гравця, разом із недобудованим |
| Де можна ставити | Своя територія з постачанням. `extra_build_test_footprint` 3 (у Tank Depot 2) |
| Вимога | Викликано Major (ванільне покращення `major_dispatched_upgrade_mp`) |
| Модель | Tank Depot США `armies\aef\structures\aef_base_building_4`. Після завершення будівництва вмикається стан `active` |

Основа — ванільний Tank Depot (`armor_command_mp`). Прибрано:

- типи `motor_pool_light`, `annihilation_condition` і `aef_armor_command`, щоб будівля не вважалася ванільним Tank Depot і не впливала на умову поразки;
- виклик SCAR `AE_AEFBaseGroup`;
- перемикання стану за Major. Стан `active` тепер вмикається після будівництва.

Будівлю можна ставити будь-де й повертати, як інші будівлі мода. Танки, як і з ванільного Tank Depot, виїжджають з краю карти.

## Дослідження

Дослідження належать гравцеві й лишаються після знищення будівлі.

| Поз. | Дослідження | Ціна | Час | Що дає |
|---|---|---|---|---|
| 1 | Heavy Tank Program | 300 mp, 100 fuel | 90 с | M26 Pershing (кнопка 11) |
| 2 | T26E4 Super Pershing | 400 mp, 150 fuel | 120 с | T26E4 (кнопка 12). Потрібне дослідження 1 |
| 3 | Easy Eight Production | 200 mp, 60 fuel | 60 с | M4A3E8 Easy Eight (кнопка 13) без доктрини |
| 4 | Applied Armor | 200 mp, 75 fuel | 75 с | Shermans: здоров'я ×1.15, броня ×1.15 |
| 5 | HVAP Ammunition | 150 mp, 120 mu | 60 с | Shermans: пробиття основної гармати ×1.25 |

Applied Armor діє на M4A3 Sherman, 76-мм Sherman, Easy Eight, командирський 76-мм Sherman і Bulldozer. HVAP діє на ті самі танки, крім Bulldozer: його 105-мм гаубиця стріляє фугасами. Обидва покращення діють і на танки, викликані через доктрини, і на танки з ванільного Tank Depot. Покращення застосовуються через `filter_action` до ванільних EBP (як у [Heeres-Versuchsanstalt](heeres-versuchsanstalt.md)), тому діють і на вже наявні танки.

Приблизно після покращень: Sherman має 736 здоров'я та 184 броні, Easy Eight — 828 здоров'я та 247 броні.

## Техніка

| Танк | Здоров'я | Броня (лоб / тил) | Швидкість | Гармата | Ціна | Ліміт армії | Скільки одночасно |
|---|---|---|---|---|---|---|---|
| M26 Pershing (ванільний) | 960 | 270 / 110 | 6 | 160 шкоди, пробиття 260/240/220, дальність 45 | 600 mp, 230 fuel, 60 с | 19 | 1, з доктриною 3 |
| T26E4 Super Pershing | 1120 | 320 / 120 | 5.4 | шкода ×1.25 (200), пробиття ×1.15 (~299 впритул), дальність ×1.15 (~52) | 800 mp, 280 fuel, 90 с | 22 | 1 |
| Easy Eight (ванільний) | 720 | 215 / 95 | 6.1 | 76 мм | як у ванілі | як у ванілі | без обмежень |

T26E4 — клон ванільного Pershing з тією ж моделлю. Бонуси гармати задано модифікаторами в `modifier_apply_ext`, як у SS Panther. З'являється з ветеранством 2 (6140 досвіду, `veterancy_action`), таблиця ветеранства та сама, що в Pershing.

### Ліміт Pershing

Pershing з будівлі й Pershing з доктрини — той самий ванільний загін `m26_pershing_mp`, тому ліміт спільний:

| Гравець | Скільки Pershing одночасно | Звідки |
|---|---|---|
| Без Forward Assault Company | 1 | Лише з будівлі |
| З Forward Assault Company | 3 разом | З будівлі й через виклик доктрини |

Як це зроблено:

- **Загін** (`sbps\races\aef\vehicles\m26_pershing\m26_pershing_mp`, перевизначення ванілі). У `squad_requirement_ext` записано: дослідження Heavy Tank Program, а також «є доктрина і загонів менше 3» **або** «доктрини немає і загонів менше 1». Ці вимоги перевіряє лише будівля.
- **Виклик доктрини** (`m26_pershing_dispatch`, перевизначення ванілі). Замість «на полі немає жодного Pershing» стоїть `required_squad` з лімітом 3. Перезарядка 180 с іде, поки Pershing менше 3. У `reinforcements_action` увімкнено `ignore_requirements`, щоб виклику не потрібне було дослідження з будівлі. Решта як у ванілі: 630 mp, 230 fuel, 12 command points, потрібен Major.

Що доктрина обрана, гра бачить за ванільним покращенням `upgrade\aef\commander\ability\m26_pershing_dispatch`. Його ж перевіряє ванільний виклик.

Опис доктрини в меню командира ванільний, тож ліміт «до 3» там не згадано. Про нього пишуть підказка будівлі й дослідження Heavy Tank Program.

## Що перевірити в грі

1. Без Major будівлю не можна збудувати, підказка показує причину. Друга будівля не ставиться.
2. Модель Tank Depot під час будівництва виглядає незавершеною, а після нього готовою (стан `active`). Чи не заважають будівлі виїзні точки та розмір моделі, якщо ставити її поза базою.
3. Кнопки 11–13 неактивні до відповідних досліджень. T26E4 недоступне, поки немає Heavy Tank Program.
4. **Ліміт без доктрини:** з будівлі можна взяти один Pershing. Поки він живий, кнопка неактивна і показує рядок 507.
5. **Ліміт з доктриною:** будь-яка комбінація будівлі й виклику дає не більше трьох Pershing. Виклик працює без дослідження з будівлі.
6. **Важливо:** чи рахує `required_squad` загін, який ще в черзі виробництва. Якщо ні, можна поставити в чергу більше танків, ніж дозволено. Так само зроблено OSS і SS Panther.
7. T26E4 з'являється з ветеранством 2. Шкода, пробиття й дальність видно в підказці гармати, і вони більші, ніж у Pershing.
8. Applied Armor і HVAP діють на вже наявні Shermans, на нові й на доктринні.
9. Easy Eight з будівлі виходить без доктрини Rifle Company, а у ванільному Tank Depot, як і раніше, потребує доктрини.

## Файли

- Будівля: [md_heavy_tank_battalion_mp.xml](../../instances/ebps/races/aef/buildings/base_building/md_heavy_tank_battalion_mp.xml)
- Дослідження: `md_htb_*` в [instances/upgrade/md/research/aef/](../../instances/upgrade/md/research/aef/)
- T26E4: [md_t26e4_pershing_mp.xml](../../instances/ebps/races/aef/vehicles/md_t26e4/md_t26e4_pershing_mp.xml) (EBP) і [md_t26e4_pershing_squad_mp.xml](../../instances/sbps/races/aef/vehicles/md_t26e4/md_t26e4_pershing_squad_mp.xml) (загін)
- Easy Eight з будівлі: [md_htb_easy_8_squad_mp.xml](../../instances/sbps/races/aef/vehicles/md_htb/md_htb_easy_8_squad_mp.xml). Клон ванільного загону з ванільним EBP, вимога лише дослідження
- Перевизначення ванілі: [m26_pershing_mp.xml](../../instances/sbps/races/aef/vehicles/m26_pershing/m26_pershing_mp.xml) (загін Pershing), [m26_pershing_dispatch.xml](../../instances/abilities/aef/modal_ability/commander_ability/m26_pershing_dispatch.xml) (виклик доктрини)
- Меню: [rear_echelon_squad_mp.xml](../../instances/sbps/races/aef/soldiers/rear_echelon_squad/rear_echelon_squad_mp.xml)
- Тексти: рядки 490–513 у [english.ucs](../../locale/english/english.ucs)
