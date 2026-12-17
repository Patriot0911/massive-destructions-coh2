# Відомі проблеми

[← До переліку нововведень](index.md)

Знайдено під час порівняння XML мода з ванільними файлами CoH2 Tools. У грі ці пункти не перевірялися.

## Числа й тексти

### Reduce upkeep cost III: текст і число не збігаються

Підказка (рядок 10) каже «from 1.0 to 0.65 multiplier», але в [md_logistics_3_mp.xml](../instances/upgrade/md/research/md_logistics_3_mp.xml) стоїть `0.8`, що дає 0.8. Треба або поставити `0.65`, або виправити текст.

### Підказки вантажівки без чисел

Рядки 28–45 описують бонус без значення, наприклад «yields a further munitions». Фактичні числа є в [описі вантажівки](units/supply-truck.md#покращення).

### Немає пояснення ліміту будинків

Коли збудовано 4 будинки, гра не має що показати: в `requirement_ext` стоїть `ui_name = 0`. У Logistics Hub такі тексти є (рядки 72–73).

### Іконка будинку

`icon_name` у [md_apartment_mp.xml](../instances/ebps/races/soviet/buildings/base_building/md_apartment_mp.xml) вказує на стійку з базуками USF (`Icons_portraits_building_aef_weapon_rack_m9_bazooka_s_portrait`). Схоже на тимчасову іконку.

## Перевірити в грі

### Покращення будинків і `global_max_limit`

В обох покращеннях [Apartment Block](buildings/apartment-block.md) стоїть `global_max_limit = 1` і `permanent = True`. Імовірні наслідки:

- кожне покращення можна купити лише раз на гравця, а не в кожному будинку;
- бонус +5 лишається після знищення будинку.

Запропоноване виправлення: `0` і `False`. Його вже описано в [todos/factory.md](../todos/factory.md).

### Посилання без GUID мода

Частина посилань веде на інстанси мода з GUID, а частина — за ванільним іменем. Якщо гра не підміняє ванільні інстанси версіями мода, ці місця візьмуть оригінал:

| Де | Посилання без GUID | Що тоді зламається |
|---|---|---|
| [md_logistics_hub_mp.xml](../instances/ebps/races/buildings/base_building/md_logistics_hub_mp.xml) | `opel_blitz_supply_squad` | Вантажівка буде без покращень і ліміту 3 |
| Ліміт в [opel_blitz_supply_squad.xml](../instances/sbps/races/german/vehicles/opel_blitz_supply_squad/opel_blitz_supply_squad.xml) | `opel_blitz_supply_squad` | Рахуватимуться не ті вантажівки |
| Ванільні `tommy_increased_squad_size_mp` і виклик `brit_hq_engineer_call_in` | `sapper_squad_mp` | Покращення розміру загону не подіє на Sappers; викликані Sappers не матимуть будівель мода |
| Ванільні файли армій Ostheer і OKW | стартові інженери | Стартовий загін не матиме хаба в меню, а найнятий у штабі — матиме |

У [massive_destructions.xml](../massive_destructions.xml) увімкнено `override_instances`, тому підміна може працювати. Перевірка: викликати вантажівку з хаба й подивитися, чи є в неї покращення.

### Порожня казарма в `soviet.xml`

У стартовій будівлі з ключем `tier1` посилання на `barracks_mp` стало порожнім. На звичайний старт це не має впливати, бо він використовує ключ `default_mp`, але зміна схожа на випадкову.

## Порядок у проєкті

- [british_hq_truck_mp.xml](../instances/ebps/races/british/buildings/base_building/british_hq/british_hq_truck_mp.xml) тепер збігається з ванільним, крім службових ID. Найімовірніше, його можна прибрати з мода.
- У [todos/air.md](../todos/air.md) і [todos/destructive_trucks_todo.md](../todos/destructive_trucks_todo.md) нові тексти починаються з рядків 24 і 19, але рядки 1–73 вже зайняті. [todos/factory.md](../todos/factory.md) планує 74–82, тож решті ідей потрібні номери від 83.
