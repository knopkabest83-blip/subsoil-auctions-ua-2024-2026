# Аукціони спецдозволів на користування надрами в Україні, 2025–2026: база даних
# Subsoil use permit auctions in Ukraine, 2025–2026: dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Автори / Authors:** Iryna Samchuk ([ORCID 0000-0002-8117-6117](https://orcid.org/0000-0002-8117-6117)), Ivan Demydenko ([ORCID 0009-0000-7661-3450](https://orcid.org/0009-0000-7661-3450)), Vladyslav Binkovskyi ([ORCID 0009-0003-3853-4921](https://orcid.org/0009-0003-3853-4921)), Dmytro Shelushyn ([ORCID 0009-0005-6760-8648](https://orcid.org/0009-0005-6760-8648)) — Department of Fundamental and Applied Geology, V. N. Karazin Kharkiv National University, Ukraine.

**Стан даних / Data as of:** 22.11.2026  **Версія / Version:** 1.0.0

---

## Українською

База даних охоплює всі аукціони з продажу спеціальних дозволів на користування надрами, оголошені Державною службою геології та надр України (Держгеонадра) у 2025 р. (12 аукціонів) і у 2026 р. до 22 листопада (8 аукціонів), з усіма повторними раундами: **166 ділянок** і **259 раундів торгів** на Prozorro.Продажі. Дані є основою статті:

> Самчук І., Демиденко І., Біньковський В., Шелушин Д. Аукціони спецдозволів на надра в Україні 2025–2026: попит, конкуренція, прозорість. *Вісник Харківського національного університету імені В. Н. Каразіна. Серія «Геологія. Географія. Екологія»* (подано до друку).

### Файли

| Файл | Зміст |
|---|---|
| `data/plots.csv` | 1 рядок = 1 ділянка (166): корисна копалина, розташування, ціни, фактичний результат за договором, покупець, рівень геологічної вивченості, доступність аукціонної документації, тривалість процедури, статус критичної сировини, координати центроїда |
| `data/rounds.csv` | 1 рядок = 1 раунд торгів на Prozorro.Продажі (259): дати, стартова ціна, гарантійний внесок, кількість заявок і учасників, переможець, договір |
| `data/winner_deprivations.csv` | Накази Держгеонадр про позбавлення переможців аукціонів права на отримання дозволу (2025–2026) |
| `data/deprivation_orders_by_year.csv` | Кількість таких наказів за 2022–2026 рр. |
| `data/list_vs_contract_discrepancies.csv` | Розбіжності між офіційними переліками «проданих» ділянок і фактичними договорами |
| `data/bids_per_round.csv` | Розподіл раундів за кількістю заявок |
| `data/study_level_summary.csv` | Частка проданих ділянок за групами корисних копалин і рівнем вивченості |
| `data/codebook.csv` | Опис усіх полів (назва англійською й українською, пояснення, одиниці) |
| `data/subsoil_auctions_ua_2025_2026.xlsx` | Ті самі таблиці в Excel з українськими заголовками |

CSV у кодуванні UTF-8, роздільник – кома, десятковий знак – крапка, дати у форматі РРРР-ММ-ДД. Таблиці `plots` і `rounds` зв’язані полем `plot_id`.

### Важливі визначення і застереження

1. **Фактичний результат** (`outcome`) визначено за укладеними договорами купівлі-продажу на Prozorro.Продажі, а не за офіційними переліками «проданих» ділянок. Переліки фіксують переможця торгів, який інколи відмовляється від дозволу або позбавляється права на нього. Для двох ділянок, карток яких на Prozorro не знайдено, використано офіційний перелік (`outcome_source`). Можливі значення: «продано (договір оплачено)», «договір підписано, очікує оплати», «переможця визначено, договір у процесі», «продано (за офіційним переліком)», «не продано», «торги тривають».
2. **Рівень геологічної вивченості** (`study_level_auto`) визначено автоматично за текстом пояснювальної записки пакета аукціонної документації (згадки про затверджені/апробовані запаси, протоколи ДКЗ, оцінені ресурси). Шкала: **3** – запаси на ділянці затверджені/апробовані ДКЗ; **2** – оцінені прогнозні/перспективні ресурси; **1б** – затверджені запаси є лише на сусідніх об’єктах; **1** – запаси/ресурси не оцінені (ділянка геологічного вивчення). Для 2 ділянок, пакети документації яких недоступні, поле порожнє (у `study_level_summary` позначено «?»). Поле `note_quote` містить фрагмент записки, на якому ґрунтується класифікація.
3. **Координати** (`lat`, `lon`, WGS 84) – центроїд ділянки, обчислений як середнє значення координат кутових точок, наведених у пакеті аукціонної документації. Для 3 ділянок координат у пакеті немає. Координати придатні для дрібномасштабного картографування, а не для визначення меж ділянок.
4. Дати видачі самих спецдозволів у відкритих наказах Держгеонадр не публікуються, тому тривалість процедури виміряно до дати договору й оплати.
5. Назви покупців і переможців, зокрема фізичних осіб-підприємців, та їхні ідентифікаційні коди подано так, як їх оприлюднено у відкритих джерелах (Prozorro.Продажі, переліки й накази Держгеонадр).
6. Ділянки, торги за якими тривали станом на 22.11.2026 (9), мають у полі `outcome` статус «торги тривають».
7. Нафтогазові аукціони позначено в полі `auction` (наприклад, «IX (нафтогазовий)»).

### Джерела

- Офіційні переліки лотів і результатів аукціонів Держгеонадр: <https://www.geo.gov.ua/auctions/>
- Картки лотів і договори Prozorro.Продажі (API): <https://procedure.prozorro.sale/>
- Пакети аукціонної документації (PDF) з карток лотів
- Накази Держгеонадр: <https://www.geo.gov.ua/diyalnist/nakazy/>

### Як цитувати

Див. `CITATION.cff` або кнопку «Cite this repository» на GitHub. Постійний ідентифікатор архівної версії: DOI Zenodo (буде додано після першого випуску).

### Ліцензія

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Дані можна вільно використовувати з посиланням на авторів.

---

## English

The dataset covers all auctions for special subsoil use permits announced by the State Service of Geology and Subsoil of Ukraine (Derzhgeonadra) in 2025 (12 auctions) and in 2026 up to 22 November (8 auctions), including all repeated rounds: **166 plots** and **259 auction rounds** on the Prozorro.Sale platform. It underlies the paper:

> Samchuk, I., Demydenko, I., Binkovskyi, V., & Shelushyn, D. Permit auctions for subsoil use in Ukraine, 2025–2026: demand, competition, transparency. *Visnyk of V. N. Karazin Kharkiv National University. Series Geology. Geography. Ecology* (submitted).

**Files.** `data/plots.csv` (one row per plot), `data/rounds.csv` (one row per auction round, linked by `plot_id`), auxiliary tables on winner deprivations, list/contract discrepancies, bids per round and study level, and `data/codebook.csv` with descriptions of all fields. Cell values are in Ukrainian, as in the original sources. CSV files are UTF-8, comma-separated, dates in ISO 8601.

**Key notes.** (1) The outcome is based on actual sale contracts on Prozorro.Sale, not on the official lists of “sold” plots, which record the auction winner even if the winner later loses the right to the permit. (2) The geological study level is an automatic classification from the explanatory note of the auction documentation package (scale 3 / 2 / 1б / 1, empty if the package is unavailable; see `codebook.csv`). (3) Coordinates are plot centroids (mean of corner points, WGS 84) for 163 of 166 plots, suitable for small-scale mapping only. (4) Names and identification codes of buyers are given as published in open official sources.

**License.** CC BY 4.0. **Contact:** Iryna Samchuk, samchuk@karazin.ua
