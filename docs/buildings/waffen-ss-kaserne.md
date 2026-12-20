# Waffen-SS Kaserne (OKW)

[← До переліку нововведень](../index.md)

Елітна казарма OKW для кінця гри. Кожен загін і танк спершу досліджують, потім викликають. Одночасно може бути лише один примірник кожного. Також тут є газові Goliath і газові війська з імунітетом до газу.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Assault Pioneers, вкладка Build OKW Support Structures, позиція 13, клавіша `S` |
| Ціна | 400 manpower, 100 fuel |
| Час будівництва | 90 с |
| Здоров'я | 1500; після завершення +35 броні й отримувана шкода ×0.5 |
| Ліміт | 1 на гравця, разом із недобудованою |
| Де можна ставити | Своя територія з постачанням |
| Вимога | Збудований Schwerer Panzer HQ (ванільне покращення гравця `building_3`) |
| Модель | Дерев'яний барак `wood_3x2_barracks_01`. Це модель оточення, тож стадій будівництва немає |

Основа — [War Factory](war-factory.md), але без доходу, ремонту, режимів і вибуху.

## Дослідження

Панель покращень будівлі. Дослідження належать гравцеві й лишаються після знищення казарми.

| Поз. | Дослідження | Ціна | Час | Відкриває |
|---|---|---|---|---|
| 1 | SS-Sturmgruppe | 300 mp, 120 mu, 20 fuel | 60 с | Штурмовий загін |
| 2 | SS-Panzerjäger | 300 mp, 140 mu, 25 fuel | 60 с | Протитанковий загін |
| 3 | SS-Gastruppe | 225 mp, 100 mu, 15 fuel | 45 с | Газові війська і газовий Goliath |
| 4 | SS-Panzerabteilung | 400 mp, 150 fuel | 90 с | SS Panther. Потрібне будь-яке з досліджень 1–3 |

## Загони

Кнопки виклику: 11–14 (загони й танк), 21 (Goliath). До дослідження кнопка неактивна. Поки загін живий, другий викликати не можна.

Звичайний піхотинець OKW має 80 здоров'я.

| Загін | Склад | Здоров'я | Особливості | Ціна | Ліміт армії |
|---|---|---|---|---|---|
| SS-Sturmgruppe | 4 × StG 44, 1 × MG 34 | 115 | Отримана точність ×0.8, точність зброї ×1.15, гранати Fallschirmjäger | 600 mp, 80 mu | 12 |
| SS-Panzerjäger | 2 × Panzerschreck, 2 × StG 44 | 115 | Отримана точність ×0.85 (автоматники ×0.8), точність зброї ×1.15, камуфляж поза боєм, як у Jaeger | 560 mp, 90 mu | 11 |
| SS-Gastruppe | 1 × MP 40, 4 × Kar 98k | 145 | Імунітет до газу, отримана точність ×0.9, шкода зброї ×0.8, газова граната | 500 mp | 10 |
| SS Panther | Panther Ausf. G | 1120 (звичайна 960) | Точність гармати ×1.15, перезарядка ×0.85 | 800 mp, 250 fuel | 18 |

Піхота з'являється без ветеранства, натомість має вищі базові показники (таблиця вище). Panther з'являється з ветеранством 2. Таблиця ветеранства піхоти взята в Obersoldaten.

Моделі: піхота використовує модель Obersoldaten, а протитанкісти — модель Volksgrenadier, бо вона вміє тримати Panzerschreck.

## Газ

### Газовий Goliath

| Параметр | Значення |
|---|---|
| Ціна | 90 munitions, 20 с |
| Ліміт | 2 одночасно |
| Вибух | 40 шкоди (звичайний Goliath: 200), хмара газу радіусом 8 на 20 с |
| Коли вибухає | Під час самопідриву і коли його знищують |

Хмара діє так само, як Gas Strike аеродрому США: шкодить і сповільнює піхоту, вимикає зброю техніки.

### Газова граната SS-Gastruppe

Клон Blendkörper, але з нашим газом. Ціна 40 munitions, перезарядка 45 с, радіус 5, хмара 19 с.

### Імунітет

Газові війська мають клас `set_piece_soldier`. У ванільних інстансах він не використовується. Захист працює так:

1. Шкода газу й сповільнення в `md_gas_dot_mp` діють лише на піхоту, яка **не** має цього класу (`required_not`).
2. У таблиці цілей газової зброї для цього класу шкода й придушення ×0.

Газ спільний з Gas Strike США, тож імунітет діє і проти нього.

## Що перевірити в грі

1. Без Schwerer Panzer HQ казарму не можна збудувати, підказка показує причину.
2. До дослідження кнопки загонів неактивні. Після виклику другий такий самий загін не викликається.
3. Піхота виходить без ветеранства, Panther — з ветеранством 2.
4. Різна зброя видна в руках бійців, а Panzerschreck у моделі Volksgrenadier виглядає нормально.
5. **Імунітет:** газові війська стоять у хмарі Goliath і не втрачають здоров'я. Інша піхота, своя теж, втрачає.
6. Газовий Goliath лишає хмару і після самопідриву, і коли його знищують.
7. Газова граната лишає хмару, яка шкодить.
8. Як і в Obersoldaten, після набуття ветеранства 1 у бійців з'являється димова граната Blendkörper. Перевірте, чи в газових військ не плутаються дві схожі кнопки.

## Файли

- Будівля: [md_ss_kaserne_mp.xml](../../instances/ebps/races/west_german/buildings/base_building/md_ss_kaserne_mp.xml)
- Дослідження: [instances/upgrade/md/research/west_german/](../../instances/upgrade/md/research/west_german/)
- Бійці: [instances/ebps/races/west_german/soldiers/md_ss/](../../instances/ebps/races/west_german/soldiers/md_ss/)
- Загони: [instances/sbps/races/west_german/soldiers/md_ss/](../../instances/sbps/races/west_german/soldiers/md_ss/)
- Panther: `md_ss_panther` в `ebps/` і `sbps/races/west_german/vehicles/`
- Goliath: `md_gas_goliath` в `ebps/` і `sbps/races/west_german/vehicles/`, здібність [md_gas_goliath_detonate_mp.xml](../../instances/abilities/md/west_german/md_gas_goliath_detonate_mp.xml), зброя [md_gas_goliath_mp.xml](../../instances/weapon/md/west_german/md_gas_goliath_mp.xml)
- Граната: [md_ss_gas_grenade_mp.xml](../../instances/abilities/md/west_german/md_ss_gas_grenade_mp.xml), предмет у `slot_item/md/west_german/`, зброя в `weapon/md/west_german/`
- Імунітет: [md_gas_dot_mp.xml](../../instances/weapon/md/air/md_gas_dot_mp.xml)
- Меню: [assault_pioneer_squad_mp.xml](../../instances/sbps/races/west_german/soldiers/assault_pioneer_squad/assault_pioneer_squad_mp.xml)
- Тексти: рядки 203–237 у [english.ucs](../../locale/english/english.ucs)
