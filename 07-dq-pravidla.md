# Pravidla datové kvality Silver

| Údaj | Hodnota |
| --- | --- |
| Verze | 1.0 · Milník 5 / Silver II |
| Datum | 13. 12. 2026 |
| Navazuje na | [Standard Silver V2, kap. 5](01-definice-standardu.md#5-kvalita-dat-a-karanténa) · [Silver Table Catalog](06-datovy-model-silver.md#3-silver-table-catalog) |

Dokument je registr pravidel pro `meta.dq_rule`. Každé pravidlo má kód v `snake_case`, cílovou tabulku, podmínku, závažnost, reakci a odpovědnou doménu podle [standardu V2, § 5.1](01-definice-standardu.md#51-povinné-kontroly-kvality). Kontroly, které potřebují původní osobní hodnoty (datum narození, volný text), běží nad Bronze s omezeným přístupem ještě před pseudonymizací.

## 1. Závažnost a reakce

| Závažnost | Co se stane | Kam se zapíše |
| --- | --- | --- |
| `quarantine` | Řádek nejde do Silver. | `silver.quarantine_<tabulka>` s kódem pravidla, `run_id` a odkazem na zdroj. |
| `warning` | Řádek zůstane v Silver. Nepoužitelná nepovinná hodnota je `NULL`. | Kód pravidla v `_dq_issues` (víc kódů oddělených `;`) a souhrn v `meta.dq_results`. |
| `block` | Zápis dotčené tabulky se zastaví. Běh skončí `FAILED` a pipeline pošle upozornění. Bronze se načítá dál. | `meta.run_log` a `meta.dq_results`. |

Každé vyhodnocení se zapíše do `meta.dq_results` (běh × tabulka × pravidlo, počet kontrolovaných a selhaných řádků). Nález na konkrétním řádku se zapíše do `meta.dq_issue` jako podklad pro otázku 14.

**Domény:** S1 kontroly a finance · S2 aplikace a prodej · S3 doprava a kontext · SG společné (vedení guildy).

Prahy označené *(k ověření)* jsou pracovní. Potvrdí se po profilování Bronze a zapíší do `meta.dq_rule`.

---

## 2. Společná pravidla pro všechny tabulky

| `rule_id` | Podmínka | Závažnost | Reakce | Doména |
| --- | --- | --- | --- | --- |
| `pk_missing` | Klíč tabulky podle katalogu je `NULL` nebo prázdný. | `quarantine` | Řádek do karantény. | SG |
| `key_not_unique` | Po deduplikaci zůstává víc řádků se stejným klíčem. | `block` | Zastavit zápis tabulky, opravit deduplikaci. | SG |
| `dup_tiebreak` | Mezi rozdílnými řádky se stejným klíčem rozhodlo pomocné kritérium (standard § 4.3). | `warning` | Ponechat vybraný řádek, ostatní evidovat k revizi. | SG |
| `required_null` | Povinný sloupec podle katalogu je `NULL`. | `quarantine` | Řádek do karantény. | SG |
| `type_cast_failed` | Povinnou hodnotu nelze převést na cílový typ (např. text místo částky). | `quarantine` | Řádek do karantény. | SG |
| `type_cast_optional` | Nepovinnou hodnotu nelze převést na cílový typ. | `warning` | Hodnota `NULL`, původní hodnota podle klasifikace. | SG |
| `orphan_fk` | Cizí klíč odkazuje na neexistující nadřazený záznam (sirotek). | `warning` | Řádek zůstane, výpočty používají jen potvrzené vazby. | SG |
| `ref_unknown` | Hodnota není v příslušném číselníku `silver.ref_*`. | `warning` | Kód `NULL`, původní hodnota v `_raw`. | SG |
| `bool_unknown` | Boolean mimo `A`, `Y`, `1`, `true`, `N`, `0`, `false`. | `warning` | Hodnota `NULL`. | SG |
| `future_timestamp` | Okamžik události je pozdější než `_ingested_at` dávky. Neplatí pro sloupce, které budoucí být mohou (splatnost, konec platnosti). | `warning` | U nepovinného sloupce `NULL`. | SG |
| `dst_nonexistent_hour` | Místní čas spadá do neexistující hodiny při přechodu na letní čas. | `warning` | Převod podle standardu § 3.3. | SG |
| `dst_repeated_hour` | Místní čas spadá do opakované hodiny při přechodu na zimní čas. | `warning` | Převod podle standardu § 3.3. | SG |
| `key_incomplete` | Chybí vstup pro technický klíč nebo pseudonym (HMAC). | `warning` | Klíč `NULL`. | SG |
| `volume_anomaly` | Počet řádků dávky je mimo očekávaný rozsah *(práh k ověření, např. pod 50 % mediánu předchozích dávek)*. | `block` | Zastavit zápis tabulky, upozornění z pipeline. | SG |
| `pii_in_log` | Hodnota z osobního sloupce by se zapsala do logu, chybové zprávy nebo `_dq_issues`. | `block` | Zastavit běh. Logy obsahují jen kódy, počty a technické klíče. | SG |

### Pravidla pro tabulky SCD2 (`_hist`)

| `rule_id` | Podmínka | Závažnost | Reakce | Doména |
| --- | --- | --- | --- | --- |
| `hist_overlap` | Intervaly `[_valid_from, _valid_to)` jedné identity se překrývají. | `block` | Pozastavit časové vazby na tabulku do opravy intervalů. | SG |
| `hist_multiple_current` | Jedna identita má víc otevřených verzí (`_valid_to IS NULL`). | `block` | Jako `hist_overlap`. | SG |
| `hist_nonpositive_interval` | Uzavřený interval má `_valid_to <= _valid_from`. | `block` | Jako `hist_overlap`. | SG |
| `hist_current_flag_mismatch` | `_is_current` neodpovídá `_valid_to IS NULL`. | `block` | Přepočítat příznak. | SG |

### Pravidla pro číselníky (`ref_*`) a mapy (`map_*`)

| `rule_id` | Podmínka | Závažnost | Reakce | Doména |
| --- | --- | --- | --- | --- |
| `ref_code_duplicate` | Kód číselníku není unikátní. | `block` | Zastavit zápis číselníku. | SG |
| `ref_description_missing` | Kód nemá popis. | `warning` | Doplnit popis. | SG |
| `map_multiple_results` | Na jedno zrno mapy připadá víc než jeden výsledek. | `block` | Zastavit zápis mapy. | SG |
| `map_ambiguous` | Vstup má víc kandidátů na shodu (`match_status = ambiguous`). | `warning` | Cíl `NULL`, do analytického JOIN nevstupuje. | SG |
| `map_unmatched` | Vstup nemá kandidáta (`match_status = unmatched`). | `warning` | Cíl `NULL`, vykázat pokrytí mapy. | SG |
| `map_coverage_low` | Podíl potvrzených shod je pod prahem *(k ověření, např. 80 %)*. | `warning` | Upozornit doménu, výsledky dotčených otázek označit jako neúplné. | SG |

---

## 3. Kontroly a finance (S1)

### `silver.cestujici`
Kontroly data narození běží nad Bronze, protože Silver ukládá jen rok narození.

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `birthdate_out_of_range` | `PERSON_BIRTHDATE` je v budoucnosti nebo před `1900-01-01`. | `warning` | `birth_year = NULL`. |
| `birthdate_implausible` | Věk k datu běhu je nad 110 let. Profilování našlo 1 082 osob narozených do roku 1915. | `warning` | Hodnota se nemění, osoba se ve věkových analýzách vykáže zvlášť. |
| `person_duplicate_suspect` | Různé `PERSON_SK` mají stejné normalizované jméno, příjmení a datum narození. | `warning` | Neslučovat, evidovat jako podklad pro otázku 14. |
| `crm_id_not_unique` | `PERSON_CRM_ID` se opakuje u různých `PERSON_SK`. | `warning` | Párování přes CRM ID pro dotčené osoby označit `ambiguous`. |
| `registration_country_invalid` | `PERSON_REGISTRATION` není platný dvoupísmenný kód země. | `warning` | Kód `NULL` (`ref_unknown`). |

### `silver.revizor`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `inspector_validity_inverted` | `VALID_TO < VALID_FROM`. | `warning` | Platnost nepoužít pro `is_outside_validity`. |
| `inspector_current_flag_mismatch` | `IS_CURRENT = 'Y'`, ale `VALID_TO` je v minulosti, nebo naopak. | `warning` | Pro výpočty používat `VALID_FROM` a `VALID_TO`, ne zdrojový příznak. |

### `silver.prepravni_kontrola`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `time_no_date` | Čas kontroly má technické datum 1970. | `warning` | Okamžik složit z `INSPECTION_DATE` a časové složky (standard § 3.2). |
| `inspection_outside_validity` | Místní datum kontroly je mimo období platnosti revizora. | `warning` | Řádek zůstane s `is_outside_validity = true` (otázka 7). |
| `identification_missing` | `IDENTIFICATION_PROVIDED = 'N'`. | `warning` | Případ se do recidivy nepočítá, vykazuje se zvlášť (otázka 8). |
| `paid_on_site_no_payment` | `PAID_ON_SITE = 'Y'`, ale k pohledávce neexistuje úspěšná platba v den kontroly. | `warning` | Evidovat jako nesoulad procesu (otázka 14). |
| `line_unmapped` | `LINE_ID` a `TRANSPORT_MODE` nelze přiřadit k `silver.ref_line`. | `warning` | Linka `NULL`, případ vstupuje jen do celosíťových výpočtů. |
| `stop_unmapped` | `STATION_STOP_NAME` nemá potvrzený uzel v `silver.map_internal_stop_to_pid_node`. | `warning` | Uzel `NULL`, případ nevstupuje do prostorových agregací. |
| `impossible_move` | Dvě kontroly téhož revizora do 10 minut na uzlech vzdálených přes 5 km *(prahy k ověření)*. | `warning` | Evidovat pro otázky 7 a 14. |

### `silver.pohledavka`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `surcharge_due_zero` | `SURCHARGE_DUE = 0`. Profilování našlo 46 případů. | `warning` | Ověřit vazbu na uznanou reklamaci. Bez ní evidovat jako vadu. |
| `surcharge_due_gt_original` | `SURCHARGE_DUE > SURCHARGE_ORIGINAL`. | `warning` | Pohledávku vyloučit z výpočtu zvýhodněné úhrady. |
| `surcharge_rate_unknown` | `SURCHARGE_DUE` není 1 200, 1 500 ani 2 000 Kč a nevysvětluje ji reklamace. | `warning` | Evidovat. Nižší částka sama o sobě není chyba (zvýhodněná úhrada). |
| `deadline_order_invalid` | Neplatí `ISSUE_DATE <= DISCOUNT_DEADLINE <= DUE_DATE`. | `warning` | Lhůty nepoužít pro zvýhodněnou úhradu a dobu úhrady. |
| `issue_before_inspection` | `ISSUE_DATE` je dřív než místní datum kontroly. | `warning` | Evidovat. |
| `outstanding_negative` | `OUTSTANDING_AMOUNT < 0`. | `warning` | Zůstatek `NULL`, evidovat jako přeplatek. |
| `outstanding_mismatch` | `OUTSTANDING_AMOUNT` se liší od `SURCHARGE_DUE` minus úspěšné platby s ohledem na rozhodnuté reklamace. | `warning` | Pro výpočty použít doložené platby. Snížení po uznané reklamaci je očekávaný stav. |
| `multiple_receivables_per_case` | Jedna kontrola má víc pohledávek. | `warning` | Ověřit kardinalitu (k ověření). |

### `silver.platba`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `payment_amount_nonpositive` | Úspěšná platba má `PAYMENT_AMOUNT <= 0`. | `warning` | Nezapočítat do čistého výnosu. |
| `payment_exceeds_due` | Součet úspěšných plateb pohledávky přesahuje `SURCHARGE_DUE` plus náklady vymáhání. | `warning` | Evidovat přeplatek (otázka 14). |
| `payment_before_inspection` | `PAYMENT_TIMESTAMP` je dřív než okamžik kontroly. | `warning` | Platbu nepoužít pro dobu úhrady. |
| `payment_reference_duplicate` | `TRANSACTION_REFERENCE` se opakuje u různých plateb. | `warning` | Evidovat jako podezření na duplicitní platbu. |
| `payment_vs_missing` | Bankovní převod nemá `VARIABLE_SYMBOL`. | `warning` | Evidovat jako nespárovatelnou platbu. |

### `silver.collection_vymahani`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `collection_amount_negative` | `AMOUNT_AT_ACTION < 0` nebo `ADDITIONAL_COST < 0`. | `warning` | Částku `NULL`. |
| `collection_before_due` | Krok vymáhání má `ACTION_DATE` před `DUE_DATE` pohledávky. | `warning` | Evidovat. |
| `collection_step_order` | Pozdější krok (např. exekuce) má dřívější datum než předchozí krok (upomínka). | `warning` | Pro cestu vymáhání použít pořadí podle data, evidovat. |
| `collection_after_full_payment` | Krok vymáhání je až po plné úhradě pohledávky. | `warning` | Evidovat (otázka 14). |
| `collection_status_combo_unknown` | Kombinace `ACTION_TYPE` × `STATUS` není v číselníku konečných stavů. | `warning` | Pohledávku vykázat jako neurčenou pro nevymahatelnost. |

### `silver.claim_reklamace_pokuty`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `claim_resolved_no_time` | Rozhodnutá reklamace nemá `RESOLVED_AT`. | `warning` | Doba vyřízení `NULL`. |
| `claim_resolved_before_submitted` | `RESOLVED_AT < SUBMITTED_AT`. | `warning` | Doba vyřízení `NULL`. |
| `claim_resolution_status_mismatch` | `RESOLUTION` je vyplněné u otevřené reklamace, nebo chybí u rozhodnuté. | `warning` | Reklamaci vykázat zvlášť mimo úspěšnost. |
| `claim_surcharge_increased` | `SURCHARGE_AFTER > SURCHARGE_BEFORE`. | `warning` | Evidovat. |
| `claim_refund_without_acceptance` | `REFUND_AMOUNT > 0` u zamítnuté reklamace. | `warning` | Evidovat (otázka 14). |
| `claim_before_inspection` | `SUBMITTED_AT` je dřív než okamžik kontroly. | `warning` | Evidovat. |

### `silver.refund`

| `rule_id` | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- |
| `refund_without_accepted_claim` | Vratka patří k reklamaci, která není uznaná úplně ani zčásti. | `warning` | Nezapočítat do čistého výnosu, evidovat (otázka 14). |
| `refund_exceeds_payment` | `REFUND_AMOUNT` je vyšší než částka původní platby. | `warning` | Evidovat. |
| `refund_case_mismatch` | Původní platba a reklamace patří k různým kontrolám. | `warning` | Vratku nepoužít ve výpočtu za pohledávku. |
| `refund_completed_no_time` | Dokončená vratka nemá `REFUND_TIMESTAMP`. | `warning` | Čas vratky `NULL`. |
| `refund_before_claim_resolution` | `REFUND_TIMESTAMP` je dřív než `RESOLVED_AT` reklamace. | `warning` | Evidovat. |

---

## 4. Aplikace a prodej (S2)

### `silver.ticket_sale` a `silver.ticket_sale_status_observation`

| `rule_id` | Tabulka | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- | --- |
| `test_record` | `ticket_sale`, `app_*` | Identifikátor má testovací tvar (např. `TS_TEST_`, `TM_TEST_`). | `quarantine` | Testovací záznam nejde do Silver. |
| `sale_price_unusual` | `ticket_sale` | Cena je mimo očekávaný rozsah pro typ jízdenky a kategorii *(rozsah k ověření)*. | `warning` | Automaticky neopravovat (standard § 5.2). |
| `validity_minutes_invalid` | `ticket_sale` | `VALIDITY_MINUTES` chybí nebo je `<= 0`. | `warning` | Prodej nepoužít pro stav jízdenky při kontrole. |
| `record_delay_negative` | `ticket_sale` | První pozorované `CREATED_AT` je dřív než čas prodeje. | `warning` | Zpoždění záznamu `NULL` (otázka 10). |
| `record_delay_extreme` | `ticket_sale` | Zpoždění záznamu je delší než 30 dní *(k ověření)*. | `warning` | Vykázat zvlášť mimo rozdělení zpoždění. |
| `status_observation_duplicate` | `ticket_sale_status_observation` | Pro jeden prodej a dávku existuje víc stavů. | `block` | Zastavit zápis tabulky. |
| `status_regression` | `ticket_sale_status_observation` | Stav v pozdější dávce se vrací z konečného stavu (storno, vrácení) na úspěšný. | `warning` | Evidovat k ověření významu stavů. |

### Účty, relace a události aplikace

| `rule_id` | Tabulka | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- | --- |
| `app_user_key_collision` | `app_user` | Různá `APP_USER_ID` dávají po normalizaci stejný vstup HMAC. | `block` | Zastavit zápis, upravit normalizaci. |
| `registration_after_first_session` | `app_user` | Čas registrace je pozdější než první relace účtu. | `warning` | Evidovat. |
| `crm_id_not_found` | `map_app_user_to_passenger` | `PERSON_CRM_ID` účtu neexistuje v `CESTUJICI`. | `warning` | Výsledek mapy `unmatched`. |
| `session_end_before_start` | `app_session` | Konec relace je dřív než začátek. | `warning` | Délka relace `NULL`. |
| `event_outside_session` | `app_event` | Čas události leží mimo interval její relace. | `warning` | Evidovat. |
| `event_sequence_invalid` | `app_event` | Úspěšný nákup bez předchozího zahájení platby v téže relaci. | `warning` | Evidovat pro nákupní trychtýř (otázka 12). |
| `campaign_sent_negative` | `app_campaign` | `SENT_COUNT < 0`. | `warning` | Hodnota `NULL`. |
| `rating_out_of_range` | `app_store_review` | `RATING` mimo 1–5. | `quarantine` | Recenze do karantény. |

---

## 5. Doprava a kontext (S3)

| `rule_id` | Tabulka | Podmínka | Závažnost | Reakce |
| --- | --- | --- | --- | --- |
| `coords_invalid` | `gtfs_stop_hist`, `pid_stop`, `pid_stop_group` | Souřadnice chybí nebo leží mimo oblast PID *(rozsah k ověření)*. | `warning` | Souřadnice `NULL`, uzel nevstupuje do vzdálenostních výpočtů. |
| `gtfs_snapshot_incomplete` | `gtfs_*_hist` | Ve snímku chybí některý ze souborů `agency`, `routes`, `stops`. | `block` | Snímek nepoužít pro uzavírání verzí. |
| `route_agency_dangling` | `gtfs_route_sub_agency_hist` | Dvojice odkazuje na linku nebo dopravce, který ve stejném snímku neexistuje. | `warning` | Dvojici nepoužít. |
| `pid_stop_without_group` | `pid_stop` | Nástupiště nepatří žádnému uzlu. | `warning` | Jako `orphan_fk`. |
| `zone_code_unknown` | `pid_stop_zone` | Kód pásma není v `silver.ref_tariff_zone`. | `warning` | Jako `ref_unknown`. |
| `district_ambiguous` | `map_pid_stop_group_to_city_district` | Uzel leží na hranici nebo ve více městských částech. | `warning` | Výsledek `ambiguous`. |
| `district_geometry_invalid` | `ref_city_district` | Geometrie městské části je neplatná nebo prázdná. | `block` | Zastavit prostorové přiřazení. |
| `weather_hour_gap` | `openmeteo_weather` | V hodinové řadě chybí hodina. | `warning` | Hodinu vykázat jako bez počasí. |
| `weather_value_out_of_range` | `openmeteo_weather` | Teplota mimo −40 až 45 °C nebo záporné srážky. | `warning` | Hodnota `NULL`. |
| `weather_tz_undocumented` | `openmeteo_weather` | Chybí doklad o časové zóně požadavku. | `warning` | `_tz_verified = false`. |
| `holiday_year_missing` | `ref_holiday` | Pro analyzovaný rok nejsou svátky. | `warning` | Výsledky otázky 4 za daný rok označit jako neúplné. |
| `csu_total_mismatch` | `csu_*` | Součet skupin nesedí s celkem za stejné období a území. | `warning` | Použít jen celek. |
| `submission_subcategory_mismatch` | `podnet_cestujiciho` | Podkategorie nepatří ke kategorii. | `warning` | Podkategorie `NULL`. |
| `submission_resolved_before_submitted` | `podnet_cestujiciho` | `RESOLVED_AT < SUBMITTED_AT`. | `warning` | Doba vyřízení `NULL`. |
| `incident_after_submission` | `podnet_cestujiciho` | Datum incidentu je po podání podnětu. | `warning` | Datum incidentu `NULL`. |
| `free_text_pii` | `podnet_cestujiciho` (kontrola nad Bronze) | Odvozovaný údaj z `SUBMISSION_TEXT` by obsahoval e-mail, telefon nebo jméno. | `warning` | Text se do Silver nepřenáší (`drop` nebo `derive`), nález se eviduje bez hodnoty. |

---

## 6. Vazba na otázky

| Otázka | Pravidla, ze kterých vychází |
| --- | --- |
| 14 – spolehlivost systémů DPP | Všechna pravidla se závažností `warning` a `quarantine` přes `meta.dq_issue`. Finanční dopad pravidel nad tabulkami `pohledavka`, `platba`, `refund` a `claim_reklamace_pokuty`. |
| 5, 8 – úhrada a recidiva | `surcharge_*`, `deadline_order_invalid`, `outstanding_*`, `payment_*`, `collection_*`, `identification_missing`. |
| 6 – reklamace a vratky | `claim_*`, `refund_*`. |
| 7 – revizoři | `inspection_outside_validity`, `inspector_*`, `impossible_move`. |
| 1, 2 – lokace | `line_unmapped`, `stop_unmapped`, `map_*`, `coords_invalid`, `district_ambiguous`. |
| 10, 11 – prodej a aplikace | `record_delay_*`, `status_*`, `validity_minutes_invalid`, `crm_id_not_found`, `test_record`. |
