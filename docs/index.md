# Massive Destructions: нововведення мода

Massive Destructions — Tuning Pack для Company of Heroes 2. Мод розширює економіку та ліміт армії: додає нові будівлі, дослідження й покращення вантажівки постачання.

Кожне нововведення описано в окремому файлі. Числа взято з XML у [instances/](../instances/).

## Будівлі

| Нововведення | Фракції | Коротко |
|---|---|---|
| [Apartment Block](buildings/apartment-block.md) | СРСР | +10 до ліміту армії, два покращення по +5. До 4 на гравця |
| [Logistics Hub](buildings/logistics-hub.md) | усі | Економічні дослідження та виклик вантажівок постачання. 1 на гравця |
| [Forward Airfield](buildings/forward-airfield.md) | США, Британія | Авіаудари, десант і постачання з будівлі. У розробці |
| [Luftwaffe Radio Station](buildings/luftwaffe-station.md) | Ostheer | Stuka з будівлі: розвідка, дим, кулеметні обстріли, слабша протитанкова Stuka. Висотний дим не збивається. 1 на гравця. У розробці |
| [War Factory](buildings/war-factory.md) | Ostheer | Дохід амуніції та палива, режими виробництва, Goliath, Pioneers, ремонт техніки. 2 на гравця. У розробці |
| [Observation Tower](buildings/observation-tower.md) | Ostheer, СРСР | Вежа з оглядом 70 і гарнізоном на 1 загін. До 3 на гравця. У розробці |
| [Repair Bay](buildings/repair-bay.md) | OKW | Майстерня, що ремонтує техніку поруч. 1 на гравця. У розробці |
| [Anti-Tank Bunker](buildings/at-bunker.md) | OKW | 2000 здоров'я, гарнізон на 4 загони, пробиття ×2.5 і дальність ×0.65, лікування всередині. 2 на гравця. У розробці |
| [Flak Emplacement](buildings/flak-emplacement.md) | OKW | Статична зенітка з дальністю 45, як у мобільного ППО. До 3 на гравця. У розробці |
| [Manhattan Research Center](buildings/research-center.md) | США | Манхеттенський проєкт: 4 дорогі дослідження відкривають атомну бомбу (радіус 40, 3600 шкоди). Silverplate робить бомбардувальник недосяжним для ППО. 1 на гравця. У розробці |
| [Forward Operating Base](buildings/forward-operating-base.md) | Британія | Передова база поза сектором штабу: найм піхоти, поповнення, одна спеціалізація (дохід, лікування й відступ або ремонт). Дохід лише при зв'язку зі штабом. 2 на гравця, 5 ліміту армії. У розробці |
| [Waffen-SS Kaserne](buildings/waffen-ss-kaserne.md) | OKW | Еліта для кінця гри: дослідження відкривають 3 SS-загони й SS Panther, по одному одночасно. Газові Goliath і газові війська з імунітетом. 1 на гравця. У розробці |
| [Heeres-Versuchsanstalt](buildings/heeres-versuchsanstalt.md) | Ostheer | Дослідження вишколу окремих загонів піхоти. Після Battle Phase 4 — одна з двох доктрин: піхота з'являється ветеранами або танки отримують бонуси й дим. 1 на гравця. У розробці |
| [Mobilization Office](buildings/mobilization-office.md) | СРСР | Мобілізація (більші й швидші загони Conscripts, Engineers, Penal) і пропаганда (піхоту важче придушити). Після Tank Depot — доктрина Human Wave або Order No. 227 з Комісаром і здібністю Hold at All Costs. 1 на гравця. У розробці |
| [OSS Headquarters](buildings/oss-headquarters.md) | США | Штаб спецпризначенців: Devil's Brigade, Jedburgh Team (лише парашутом будь-де поза ворожою базою) і Alamo Scouts. По одному загону кожного типу. Табір довкола будівлі. 1 на гравця. У розробці |

## Дослідження

| Нововведення | Де | Коротко |
|---|---|---|
| [Reduce upkeep cost I–III](research/logistics.md) | Logistics Hub | Зменшує витрати на утримання армії |
| [Increasing Manpower income I–III](research/manpower.md) | Logistics Hub | +75, +100 і +150 manpower за хвилину |

## Техніка

| Нововведення | Фракції | Коротко |
|---|---|---|
| [Supply Truck](units/supply-truck.md) | усі | Вантажівка з чотирма покращеннями доходу палива та амуніції. До 3 на гравця |
| [Vehicle Demolition](units/vehicle-demolition.md) | СРСР | Підрив легкого транспорту й вантажівка-бомба. У розробці |

## Здібності

| Нововведення | Фракції | Коротко |
|---|---|---|
| [Capture Bunker](abilities/capture-bunker.md) | усі | Інженери захоплюють порожній ворожий бункер за 30 с, бронебійний за 60 с. Лише поза боєм. У розробці |
| [Lay Minefield](abilities/carrier-minefield.md) | Британія | Universal Carrier за 26 с закладає 6 протипіхотних і 2 протитанкові міни довкола вибраної точки. 75 амуніції. У розробці |

## Зміни фракцій

| Нововведення | Фракція | Коротко |
|---|---|---|
| [Ліміт армії СРСР](factions/soviet.md) | СРСР | Верхню межу ліміту піднято зі 106 до 1000 |

## Відомі проблеми

Розбіжності між текстами й числами та речі, які треба перевірити в грі: [known-issues.md](known-issues.md).

## Заплановано або в роботі

Зараз порожньо. Початкові нотатки лежать у [todos/](../todos/).

## Як додати нове нововведення

1. Створіть файл у відповідній теці: `buildings/`, `research/`, `units/`, `abilities/` або `factions/`.
2. Додайте рядок у таблицю вище. Якщо ідея була в «Заплановано або в роботі», приберіть її звідти.
3. Наприкінці файлу перелічіть XML, які реалізують нововведення.

Дохід у XML записано не за хвилину: `value × 480 = за хвилину`. Наприклад, `0.2083333` — це +100 manpower/хв.
