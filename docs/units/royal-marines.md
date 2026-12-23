# Royal Marine Commandos (Британія)

[← До переліку нововведень](../index.md)

Елітна штурмова піхота з [Naval Headquarters](../buildings/naval-headquarters.md). Сильніша за ванільних Commandos у прямому бою, але не ховається. Може сама викликати залп есмінця.

> **Стан: у розробці, у грі не перевірено.** Числа — стартові пропозиції.

## Параметри

| Параметр | Royal Marines | Commandos (ваніль) |
|---|---|---|
| Де наймати | Naval Headquarters, позиція 34 | Доктрина |
| Вимога | Дослідження Royal Marines: 200 mp, 60 fuel, 60 с, позиція 24 | — |
| Склад | 4 із Thompson + 1 із Bren | 5 із глушеними Sten |
| Здоров'я бійця | 100 | 80 |
| Отримувана точність (`target_size`) | 0.72 | 0.72 |
| Ціна | 450 mp (90 за бійця) | 350 mp (70) |
| Найм | 40 с | ~36 с |
| `personnel_pop` загону | 9 | 4 |
| Ліміт | 2 загони одночасно | — |

Дослідження лишається після втрати штабу, але наймати без штабу ніде.

## Здібності

| Здібність | Ціна | Коротко |
|---|---|---|
| Shore Fire Control | 70 mu, раз на 120 с | 8 снарядів 120 мм по видимій цілі до 45 м від загону, радіус 12, попередження 3 с. Потрібен добудований Naval Headquarters |
| Gammon Bomb | 35 mu | Ванільна, як у Commandos |
| Smoke Grenades | 15 mu | Ванільна, з ветеранством |

Прибрано маскування, тихе вбивство, вибухівку й режим «не стріляти». Ветеранство ванільне, від Commandos.

Shore Fire Control дешевший за Destroyer Strike зі штабу (100 mu), але загін має підійти до цілі, а другий і третій есмінці залпу не додають.

## Що перевірити в грі

1. Загін з'являється зі штабу й не застрягає між шлюпками та окопами.
2. До дослідження найм заблоковано, третій загін не наймається.
3. Моделі зброї: четверо з Thompson, один з Bren, анімації правильні.
4. Поповнення повертає саме того бійця, який загинув, зокрема з Bren.
5. Shore Fire Control: дальність 45, лише видима ціль; без штабу кнопка неактивна.
6. Баланс проти Obersoldaten, Panzergrenadiers і Rangers.

## Файли

- Загін: [md_royal_marine_squad_mp.xml](../../instances/sbps/races/british/soldiers/md_marines/md_royal_marine_squad_mp.xml)
- Бійці: [md_marines/](../../instances/ebps/races/british/soldiers/md_marines/)
- Shore Fire Control: [md_fleet_marine_fire_mp.xml](../../instances/abilities/md/british/md_fleet_marine_fire_mp.xml)
- Дослідження: [md_fleet_marines_mp.xml](../../instances/upgrade/md/research/british/md_fleet_marines_mp.xml)
- Тексти: рядки 662–669 у [english.ucs](../../locale/english/english.ucs)
