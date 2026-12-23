# RE Field Company (Британія)

[← До переліку нововведень](../index.md)

Фортифікаційні сапери Royal Engineers. Британський аналог [Festungspioniere](festungspioniere.md): будують оборону дешевше й швидше за звичайних Sappers, але не мають наступальних можливостей. Наймаються лише у [Forward Operating Base](../buildings/forward-operating-base.md).

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Де наймати | Лише FOB, командна панель, позиція 13. Найм лише при з'єднанні бази зі штабом |
| Склад | 4 бійці |
| Ціна | 250 manpower (62.5 за бійця). Sappers: 210 (52.5) |
| Ліміт | 2 загони одночасно |
| Швидкість будівництва | ×1.5 від Sappers |
| Під час будівництва | Без штрафу. У Sappers отримувана точність ×2 |
| Міношукач | Вбудований, загін виходить із ним безкоштовно, як Festungspioniere |
| Бійці | Клон ванільного сапера `sapper_mp`, змінено лише ціну |

## Меню оборонних споруд

Ванільне меню британських оборонних споруд (`basic_infantry`). Мішки з піском та їжаки Sappers не будують: мішки у Британії ставлять лише Infantry Sections, а їжаків британці у ванілі не мають. Обидві споруди безкоштовні й без вимог, тож узято ванільні інстанси без копій.

| Поз. | Споруда | Sappers | RE Field Company |
|---|---|---|---|
| 11 | Міна | 30 mu | 21 mu |
| 12 | Колючий дріт | безкоштовно | безкоштовно |
| 13 | Мішки з піском (британські, як в Infantry Section) | — | безкоштовно |
| 23 | Протитанкові їжаки (ванільні американські, як у Rear Echelon) | — | безкоштовно |
| 14 | Мінометна позиція | 350 mp | 245 mp |
| 21 | 17-pounder | 400 mp, 75 fuel | 280 mp, 52.5 fuel |
| 22 | Bofors | 280 mp, 30 fuel | 196 mp, 21 fuel |
| 22 | Багаття (лише в завірюху) | 50 mp | 50 mp |

Вимоги скопійовано з ванільних споруд без змін: мінометна позиція й Bofors потребують Platoon Command Post (Bofors — ще й ванільних досліджень цієї будівлі), 17-pounder — Company Command Post.

Меню Build Support Structures (Logistics Hub, аеродром, FOB) і ванільної Forward Assembly у загону немає: він не будує базу.

## Чим відрізняється від Sappers

Прибрано наступальне: HEAT-гранату, покупку вогнемета й Vickers K (`sappers_heavy_squad_mp`). Окрема покупка міношукача теж не потрібна. Залишилися ремонт техніки й споруд, бонус укриття інженерів, маскування, розбирання емплейсментів і [Capture Bunker](../abilities/capture-bunker.md).

## Як зроблено дешевше

Як і в [Festungspioniere](festungspioniere.md#дешевші-споруди): рушій не знижує ціну споруди для одного загону, тому загін будує окремі копії ванільних споруд з ціною ×0.7.

Емплейсмент у CoH2 після будівництва стає загоном з обслугою, а загін посилається на свою споруду. Тому кожен емплейсмент скопійовано парою, як модулі FOB: споруда `md_re_*` з `on_construction_squad` на свою обслугу `md_re_*_squad_mp`, а склад обслуги вказує на копію споруди. Для захоплення ворогом (`capture_squad_blueprint`) лишилася ванільна обслуга, як у модулях FOB. 17-pounder використовує ванільну гармату `brit_17_pounder_gun_mp`.

## Що перевірити в грі

1. Загін наймається в FOB на позиції 13 і виходить із бази. Третій не наймається. У штабі його немає.
2. Ціни в меню нижчі, ніж у Sappers; вимоги до мінометної позиції, Bofors і 17-pounder ті самі.
3. Емплейсменти після будівництва отримують обслугу і стріляють, як ванільні. Мінометна позиція має ті самі здібності.
4. Будує помітно швидше за Sappers, по загону під час будівництва не влучають частіше.
5. Мішки з піском та їжаки ставляться лінією, як в Infantry Section і Rear Echelon; їжаки зупиняють техніку, піхота проходить.
6. Загін виходить із міношукачем; кнопок вогнемета, Vickers K і HEAT-гранати немає.
7. Ворог може захопити покинутий емплейсмент.

## Файли

- Загін: [md_re_field_company_squad_mp.xml](../../instances/sbps/races/british/soldiers/md_re/md_re_field_company_squad_mp.xml)
- Боєць: [md_re_field_engineer_mp.xml](../../instances/ebps/races/british/soldiers/md_re/md_re_field_engineer_mp.xml)
- Споруди: `md_re_*` в [emplacements/](../../instances/ebps/races/british/buildings/emplacements/) і [md_re_brit_mine_mp.xml](../../instances/ebps/races/british/buildings/defensive_structures/md_re_brit_mine_mp.xml)
- Обслуга: [instances/sbps/races/british/team_weapons/md_re/](../../instances/sbps/races/british/team_weapons/md_re/)
- Найм: [md_fob_british_mp.xml](../../instances/ebps/races/british/buildings/defensive_structures/md_fob_british_mp.xml)
- Тексти: рядки 624–628 у [english.ucs](../../locale/english/english.ucs)
