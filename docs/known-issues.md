# Відомі проблеми

[← До переліку нововведень](index.md)

Знайдено під час порівняння XML мода з ванільними файлами CoH2 Tools. У грі ці пункти не перевірялися.

## Числа й тексти

### Підказки вантажівки без чисел

Рядки 28–45 описують бонус без значення, наприклад «yields a further munitions». Фактичні числа є в [описі вантажівки](units/supply-truck.md#покращення).

### Немає пояснення ліміту будинків

Коли збудовано 4 будинки, гра не має що показати: в `requirement_ext` стоїть `ui_name = 0`. У Logistics Hub такі тексти є (рядки 72–73).

### Іконка будинку

`icon_name` у [md_apartment_mp.xml](../instances/ebps/races/soviet/buildings/base_building/md_apartment_mp.xml) вказує на стійку з базуками USF (`Icons_portraits_building_aef_weapon_rack_m9_bazooka_s_portrait`). Схоже на тимчасову іконку.

## Перевірити в грі

### Посилання без GUID мода

Частина посилань веде на інстанси мода з GUID, а частина — за ванільним іменем. Якщо гра не підміняє ванільні інстанси версіями мода, ці місця візьмуть оригінал:

| Де | Посилання без GUID | Що тоді зламається |
|---|---|---|
| [md_logistics_hub_mp.xml](../instances/ebps/races/buildings/base_building/md_logistics_hub_mp.xml) | `opel_blitz_supply_squad` | Вантажівка буде без покращень і ліміту 3 |
| Ліміт в [opel_blitz_supply_squad.xml](../instances/sbps/races/german/vehicles/opel_blitz_supply_squad/opel_blitz_supply_squad.xml) | `opel_blitz_supply_squad` | Рахуватимуться не ті вантажівки |
| Ванільні `tommy_increased_squad_size_mp` і виклик `brit_hq_engineer_call_in` | `sapper_squad_mp` | Покращення розміру загону не подіє на Sappers; викликані Sappers не матимуть будівель мода |
| Ванільні файли армій Ostheer і OKW | стартові інженери | Стартовий загін не матиме хаба в меню, а найнятий у штабі — матиме |
| Ванільні штаб і будівлі Ostheer | Grenadiers, Panzergrenadiers, MG42, міномет, снайпер | [Veteranenkader](buildings/heeres-versuchsanstalt.md#veteranenkader) не подіє: загони з'являтимуться без зірки |

У [massive_destructions.xml](../massive_destructions.xml) увімкнено `override_instances`, тому підміна може працювати. Перевірка: викликати вантажівку з хаба й подивитися, чи є в неї покращення.

### Порожня казарма в `soviet.xml`

У стартовій будівлі з ключем `tier1` посилання на `barracks_mp` стало порожнім. На звичайний старт це не має впливати, бо він використовує ключ `default_mp`, але зміна схожа на випадкову.

## Порядок у проєкті

- [british_hq_truck_mp.xml](../instances/ebps/races/british/buildings/base_building/british_hq/british_hq_truck_mp.xml) тепер збігається з ванільним, крім службових ID. Найімовірніше, його можна прибрати з мода.
- У [todos/air.md](../todos/air.md) і [todos/destructive_trucks_todo.md](../todos/destructive_trucks_todo.md) нові тексти починаються з рядків 24 і 19, але рядки 1–73 вже зайняті. [todos/factory.md](../todos/factory.md) планує 74–82, тож решті ідей потрібні номери від 83.

### Кнопки, перенесені через конфлікт позицій

Кнопка меню будівництва ділить сітку зі здібностями загону. Щоб ніщо не ховало наші вкладки, дві ванільні здібності перенесено в копіях мода:

| Здібність | Загін | Було | Стало | Чому |
|---|---|---|---|---|
| Димова граната `cover_smoke_grenades_sappers` | Сапери з Field Recovery | 23 | 24 | На 23 вкладка Build Support Structures |
| Різання дроту `assault_pioneer_barbed_wire_cutting_ability_mp` | Assault Pioneers | 22 | 30 | На 22 вкладка Build OKW Support Structures, 24 — поповнення |

Перевірте, що обидві кнопки видно. Позицію 30 у ванілі мають переважно здібності командира, а не загону. Якщо різання дроту на 30 не з'являється, треба шукати інше місце.
