# Vehicle Demolition

[← До переліку нововведень](../index.md)

Дослідження СРСР. Дозволяє підривати легкий транспорт і відкриває вантажівку-бомбу. Вибух такий самий, як у Goliath.

> **Стан: у розробці, у грі не перевірено.**

## Дослідження

Штаб СРСР, панель покращень, позиція 4. Ціна 150 manpower і 20 fuel, 30 с.

## Яка техніка вибухає

| Техніка | Де взяти | Відлік | Ціна підриву |
|---|---|---|---|
| Demolition Truck | Штаб СРСР, позиція 13 | немає | — |
| M3A1 Scout Car | Казарма | 3 с | 50 амуніції |
| M5 Halftrack | Моторпул | 3 с | 50 амуніції |
| Supply Truck | Logistics Hub | 3 с | 50 амуніції |

Під час відліку машина стоїть. Якщо її знищать раніше, вибуху не буде. Кнопка підриву є лише в гравця СРСР: позиція 32, клавіша `D`.

Танки, самохідки й «Катюша» підриву не мають. ZiS-6 не додано, бо у звичайному матчі вона недоступна: вимагає Theatre of War 1941. M5 із командирського виклику (`m5_halftrack__assault_squad_mp`) теж без підриву.

## Demolition Truck

| Параметр | Значення |
|---|---|
| Ціна | 100 manpower, 75 амуніції |
| Час | 25 с |
| Здоров'я / броня | 160 / 7 |
| Швидкість | 7 |
| Займає ліміт армії | 2 |

Не возить піхоту. Як і Goliath, вибухає також тоді, коли її знищує ворог.

## Вибух

| Параметр | Значення |
|---|---|
| Шкода | 200 |
| Радіус | 8 |
| Шкода залежно від відстані | 100% до 2.5, 75% на 5, далі спадає до 25% |
| Пробиття | 1000 |
| Шкода своїм | так |

## Чому потрібен `explosion_ext`

`self_destruction_action` стріляє зброєю детонації лише тоді, коли в машини є `ebpextensions\explosion_ext`. Без нього машина просто зникає, без вибуху і без шкоди. У ванілі цей блок є в усіх, хто вибухає через цю дію: Goliath, будівлі OKW, заряд сапера `demo_charge_mp`. Тому він скопійований з Goliath (там він такий самий, як у будівель OKW) у всі чотири машини з таблиці вище.

## Що перевірити в грі

1. До дослідження кнопка неактивна, після нього працює і на вже наявній техніці.
2. Під час відліку машина стоїть і видно смугу прогресу.
3. Вибух видно, він шкодить піхоті, техніці й будівлям.
4. Demolition Truck вибухає один раз, а не двічі.
5. В інших фракцій кнопки підриву на Supply Truck немає.

## Файли

- Зброя: [md_vehicle_demolition_mp.xml](../../instances/weapon/md/explosive_weapons/md_vehicle_demolition_mp.xml)
- Здібності: [instances/abilities/md/soviet/](../../instances/abilities/md/soviet/)
- Дослідження: [md_vehicle_demolition_mp.xml](../../instances/upgrade/md/research/soviet/md_vehicle_demolition_mp.xml)
- Demolition Truck: [загін](../../instances/sbps/races/soviet/vehicles/md_demolition_truck/md_demolition_truck_mp.xml), [машина](../../instances/ebps/races/soviet/vehicles/md_demolition_truck/md_demolition_truck_mp.xml)
- Копії ванільних файлів: `m3a1_scout_car_mp`, `m5_halftrack_mp`, їхні загони, `barracks_mp`, `motorpool_mp`
- Тексти: рядки 153–163 у [english.ucs](../../locale/english/english.ucs)
