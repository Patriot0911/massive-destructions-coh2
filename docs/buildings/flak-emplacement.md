# Flak Emplacement (OKW)

[← До переліку нововведень](../index.md)

Статична 20-мм зенітка OKW з екіпажем. Збита з ванільного командирського окопу `flak_emplacement`, але доступна без командира.

> **Стан: у розробці, у грі не перевірено.**

## Параметри

| Параметр | Значення |
|---|---|
| Хто будує | Assault Pioneers, меню оборонних споруд (`basic_infantry`), позиція 32 (поряд із ванільним командирським окопом на 31), клавіша `F` |
| Ціна | 90 manpower, 20 fuel (як у ванілі) |
| Час будівництва | 90 с |
| Здоров'я | 470 |
| Екіпаж | 2 бійці, займає 2 ліміту армії |
| Ліміт | 3 на гравця, разом із недобудованими |
| Дальність | **45** (у ванільного окопу 40) |

## Дальність

Дальність вирівняно з мобільним ППО:

| ППО | Дальність |
|---|---|
| Sd.Kfz. 251/17 Flak (OKW) | 45 |
| M15A1 (США) | 45 |
| M5 Quad (СРСР, Британія) | 45 |
| Bofors (Британія, окоп) | 45 |
| Ostwind (Ostheer) | 40 |
| Ванільний Flak-окоп OKW | 40 |
| **Flak Emplacement мода** | **45** |

Шкода, точність і пробиття лишилися ванільні.

## Що перевірити в грі

1. Після будівництва з'являється екіпаж і зброя стріляє.
2. Окоп збиває літаки і б'є по легкій техніці на 45.
3. Четвертий окоп збудувати не можна.

## Файли

- Будівля: [md_flak_emplacement_mp.xml](../../instances/ebps/races/west_german/buildings/defensive_structures/md_flak_emplacement_mp.xml)
- Екіпаж: [md_flak_emplacement_mp.xml](../../instances/sbps/races/west_german/team_weapons/md_flak_emplacement/md_flak_emplacement_mp.xml)
- Зброя: [md_flak_emplacement_20mm_mp.xml](../../instances/weapon/md/west_german/md_flak_emplacement_20mm_mp.xml)
- Меню: [assault_pioneer_squad_mp.xml](../../instances/sbps/races/west_german/soldiers/assault_pioneer_squad/assault_pioneer_squad_mp.xml)
- Тексти: рядки 184–190 у [english.ucs](../../locale/english/english.ucs)
