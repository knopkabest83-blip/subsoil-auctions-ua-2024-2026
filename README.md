# Аукціони спецдозволів на користування надрами в Україні, 2024–2026: база даних
# Subsoil use permit auctions in Ukraine, 2024–2026: dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24729494.svg)](https://doi.org/10.5281/zenodo.24729494) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Автори / Authors:** Iryna Samchuk ([ORCID 0000-0002-8117-6117](https://orcid.org/0000-0002-8117-6117)), Ivan Demydenko ([ORCID 0009-0000-7661-3450](https://orcid.org/0009-0000-7661-3450)), Vladyslav Binkovskyi ([ORCID 0009-0003-3853-4921](https://orcid.org/0009-0003-3853-4921)), Dmytro Shelushyn ([ORCID 0009-0005-6760-8648](https://orcid.org/0009-0005-6760-8648)) — Department of Fundamental and Applied Geology, V. N. Karazin Kharkiv National University, Ukraine.

**Стан даних / Data as of:** 2025–2026 – 22.11.2026; 2024 – 01.12.2026  **Версія / Version:** 1.0.0

---

## Українською

База даних охоплює всі аукціони з продажу спеціальних дозволів на користування надрами, оголошені Державною службою геології та надр України (Держгеонадра) у 2024 р. (12 аукціонів), 2025 р. (12 аукціонів) і 2026 р. до 22 листопада (8 аукціонів), з усіма повторними раундами: **313 ділянок** (2024 р. – 147, 2025 р. – 100, 2026 р. – 66) і **521 раунд торгів** на Prozorro.Продажі. Дані є основою статті:

> Самчук І., Демиденко І., Біньковський В., Шелушин Д. Аукціони спецдозволів на надра в Україні 2024–2026: попит, конкуренція, прозорість. *Вісник Харківського національного університету імені В. Н. Каразіна. Серія «Геологія. Географія. Екологія»* (подано до друку).

### Файли

| Файл | Зміст |
|---|---|
| `data/plots.csv` | 1 рядок = 1 ділянка (313): корисна копалина, розташування, ціни, фактичний результат за договором, покупець, рівень геологічної вивченості, доступність аукціонної документації, тривалість процедури, статус критичної сировини, координати центроїда |
| `data/rounds.csv` | 1 рядок = 1 раунд торгів на Prozorro.Продажі (521): дати, стартова ціна, гарантійний внесок, кількість заявок і учасників, переможець, договір |
| `data/winner_deprivations.csv` | Накази Держгеонадр про позбавлення переможців аукціонів права на отримання дозволу (2024–2026) |
| `data/deprivation_orders_by_year.csv` | Кількість таких наказів за 2022–2026 рр. |
| `data/list_vs_contract_discrepancies.csv` | Розбіжності між офіційними переліками «проданих» ділянок і фактичними договорами |
| `data/bids_per_round.csv` | Розподіл раундів за кількістю заявок за роками |
| `data/study_level_summary.csv` | Частка проданих ділянок за групами корисних копалин і рівнем вивченості |
| `data/codebook.csv` | Опис усіх полів (назва англійською й українською, пояснення, одиниці) |
| `data/subsoil_auctions_ua_2024_2026.xlsx` | Ті самі таблиці в Excel з українськими заголовками |

CSV у кодуванні UTF-8, роздільник – кома, десятковий знак – крапка, дати у форматі РРРР-ММ-ДД. Таблиці `plots` і `rounds` зв’язані полем `plot_id`.

### Важливі визначення і застереження

1. **Фактичний результат** (`outcome`) визначено за укладеними договорами купівлі-продажу на Prozorro.Продажі, а не за офіційними переліками «проданих» ділянок. Переліки фіксують переможця торгів, який інколи відмовляється від дозволу або позбавляється права на нього. Для двох ділянок (по одній у 2025 і 2026 рр.), карток яких на Prozorro не знайдено, використано офіційний перелік (`outcome_source`). Можливі значення: «продано (договір оплачено)», «договір підписано, очікує оплати», «переможця визначено, договір у процесі», «продано (за офіційним переліком)», «не продано», «торги тривають».
2. **Раунди однієї ділянки** пов’язано за полем `previousAuctionId` карток Prozorro.Продажі (кожен повторний раунд посилається на попередній). Назву раунду (`round`) узято з офіційних переліків результатів за датою; раунди, проведені після позбавлення переможця права, позначено «повторний (повторне виставлення)».
3. **Рівень геологічної вивченості** (`study_level_auto`) визначено автоматично за текстом пояснювальної записки пакета аукціонної документації (згадки про затверджені/апробовані запаси, протоколи ДКЗ, оцінені ресурси), за однаковими правилами для всіх років. Шкала: **3** – запаси на ділянці затверджені/апробовані ДКЗ; **2** – оцінені прогнозні/перспективні ресурси; **1б** – затверджені запаси є лише на сусідніх об’єктах; **1** – запаси/ресурси не оцінені (ділянка геологічного вивчення). Якщо пакет документації недоступний, поле порожнє (у `study_level_summary` позначено «?»). Поле `note_quote` містить фрагмент записки, на якому ґрунтується класифікація.
4. **Координати** (`lat`, `lon`, WGS 84) – центроїд ділянки, обчислений як середнє значення координат кутових точок, наведених у пакеті аукціонної документації; є для 308 із 313 ділянок. Координати придатні для дрібномасштабного картографування, а не для визначення меж ділянок.
5. Дати видачі самих спецдозволів у відкритих наказах Держгеонадр не публікуються, тому тривалість процедури виміряно до дати договору й оплати.
6. Назви покупців і переможців, зокрема фізичних осіб-підприємців, та їхні ідентифікаційні коди подано так, як їх оприлюднено у відкритих джерелах (Prozorro.Продажі, переліки й накази Держгеонадр).
7. Ділянки, торги за якими тривали станом на 22.11.2026 (9), мають у полі `outcome` статус «торги тривають». Нафтогазові аукціони позначено в полі `auction` (наприклад, «IX (нафтогазовий)»).
8. 2024 р.: перелік лотів X аукціону на сайті Держгеонадр недоступний, тому лоти цього аукціону визначено за картками Prozorro.Продажі та переліком результатів, а вартість пакета АД для них не заповнена. Основний раунд «Південно-Літкинської ділянки» (I аукціон 2024 р.) скасовано на Prozorro.Продажі.

### Джерела

- Офіційні переліки лотів і результатів аукціонів Держгеонадр: <https://www.geo.gov.ua/auctions/>, архів результатів: <https://www.geo.gov.ua/auctions-results-archive/>
- Картки лотів і договори Prozorro.Продажі (API): <https://procedure.prozorro.sale/>
- Пакети аукціонної документації (PDF) з карток лотів
- Накази Держгеонадр: <https://www.geo.gov.ua/diyalnist/nakazy/>

### Як цитувати

Samchuk, I., Demydenko, I., Binkovskyi, V., & Shelushyn, D. (2026). *Subsoil use permit auctions in Ukraine, 2024–2026: dataset* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24729495

Архівна версія 1.0.0: [10.5281/zenodo.24729495](https://doi.org/10.5281/zenodo.24729495); усі версії (завжди найновіша): [10.5281/zenodo.24729494](https://doi.org/10.5281/zenodo.24729494). Див. також `CITATION.cff` або кнопку «Cite this repository» на GitHub.

### Ліцензія

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Дані можна вільно використовувати з посиланням на авторів.

---

## English

The dataset covers all auctions for special subsoil use permits announced by the State Service of Geology and Subsoil of Ukraine (Derzhgeonadra) in 2024 (12 auctions), 2025 (12 auctions) and 2026 up to 22 November (8 auctions), including all repeated rounds: **313 plots** and **521 auction rounds** on the Prozorro.Sale platform. It underlies the paper:

> Samchuk, I., Demydenko, I., Binkovskyi, V., & Shelushyn, D. Permit auctions for subsoil use in Ukraine, 2024–2026: demand, competition, transparency. *Visnyk of V. N. Karazin Kharkiv National University. Series Geology. Geography. Ecology* (submitted).

**Files.** `data/plots.csv` (one row per plot), `data/rounds.csv` (one row per auction round, linked by `plot_id`), auxiliary tables on winner deprivations, list/contract discrepancies, bids per round and study level, and `data/codebook.csv` with descriptions of all fields. Cell values are in Ukrainian, as in the original sources. CSV files are UTF-8, comma-separated, dates in ISO 8601.

**Key notes.** (1) The outcome is based on actual sale contracts on Prozorro.Sale, not on the official lists of “sold” plots, which record the auction winner even if the winner later loses the right to the permit. (2) Rounds of the same plot are linked through the `previousAuctionId` field of Prozorro.Sale records. (3) The geological study level is an automatic classification from the explanatory note of the auction documentation package (scale 3 / 2 / 1б / 1, empty if the package is unavailable; see `codebook.csv`). (4) Coordinates are plot centroids (mean of corner points, WGS 84) for 308 of 313 plots, suitable for small-scale mapping only. (5) Names and identification codes of buyers are given as published in open official sources.

**How to cite.** Samchuk, I., Demydenko, I., Binkovskyi, V., & Shelushyn, D. (2026). *Subsoil use permit auctions in Ukraine, 2024–2026: dataset* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24729495 (all versions: https://doi.org/10.5281/zenodo.24729494).

**License.** CC BY 4.0. **Contact:** Iryna Samchuk, samchuk@karazin.ua
