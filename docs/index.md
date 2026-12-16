# Massive Destructions: нововведення мода

Massive Destructions — Tuning Pack для Company of Heroes 2. Мод розширює економіку та ліміт армії: додає нові будівлі, дослідження й покращення вантажівки постачання.

Кожне нововведення описано в окремому файлі. Числа взято з XML у [instances/](../instances/).

## Будівлі

| Нововведення | Фракції | Коротко |
|---|---|---|
| [Apartment Block](buildings/apartment-block.md) | СРСР | +10 до ліміту армії, два покращення по +5. До 4 на гравця |
| [Logistics Hub](buildings/logistics-hub.md) | усі | Економічні дослідження та виклик вантажівок постачання. 1 на гравця |

## Дослідження

| Нововведення | Де | Коротко |
|---|---|---|
| [Reduce upkeep cost I–III](research/logistics.md) | Logistics Hub | Зменшує витрати на утримання армії |
| [Increasing Manpower income I–III](research/manpower.md) | Logistics Hub | +100, +125 і +150 manpower за хвилину |

## Техніка

| Нововведення | Фракції | Коротко |
|---|---|---|
| [Supply Truck](units/supply-truck.md) | усі | Вантажівка з чотирма покращеннями доходу палива та амуніції. До 3 на гравця |

## Зміни фракцій

| Нововведення | Фракція | Коротко |
|---|---|---|
| [Ліміт армії СРСР](factions/soviet.md) | СРСР | Верхню межу ліміту піднято зі 106 до 1000 |

## Відомі проблеми

Розбіжності між текстами й числами та речі, які треба перевірити в грі: [known-issues.md](known-issues.md).

## Заплановано або в роботі

| Ідея | Фракції | Опис |
|---|---|---|
| Forward Airfield: авіаудари з будівлі. Розпочато: є заготовка [md_airfield_aef_mp.xml](../instances/ebps/races/aef/buildings/base_building/md_airfield_aef_mp.xml), поки копія Logistics Hub | USF, UKF | [todos/air.md](../todos/air.md) |
| War Factory: дохід амуніції та палива | Ostheer | [todos/factory.md](../todos/factory.md) |
| Vehicle Demolition: підрив власної техніки | СРСР | [todos/destructive_trucks_todo.md](../todos/destructive_trucks_todo.md) |

## Як додати нове нововведення

1. Створіть файл у відповідній теці: `buildings/`, `research/`, `units/` або `factions/`.
2. Додайте рядок у таблицю вище. Якщо ідея була в «Заплановано або в роботі», приберіть її звідти.
3. Наприкінці файлу перелічіть XML, які реалізують нововведення.

Дохід у XML записано не за хвилину: `value × 480 = за хвилину`. Наприклад, `0.2083333` — це +100 manpower/хв.
