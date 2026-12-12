# Návrh Silver modelu – squad 1: přepravní kontroly, pohledávky a kvalita dat

**Tým 04 · otázky 5, 6, 7, 8, 14 · verze 0.2 (návrh) · 7. 12. 2026**

Verze 0.2 zapracovává připomínky guildy ze 7. 12.: H01 a H02 nejsou vady (oddíl 2.4 a otázka 14), T16 po deduplikaci
prodejů, recidivista podle definice squadu 4 (otázka 8).

Navazuje na [standard Silver guildy](https://github.com/leonidfilippov/dpp-silver-standard) (verze 0.1) a na
[soubor business otázek](https://github.com/leonidfilippov/dpp-silver-standard/blob/main/05-business-otazky-final.md).
Názvy tabulek a sloupců, technické sloupce, převod časů a pseudonymizace se řídí standardem, tady je neopakujeme.

Počty v dokumentu jsme ověřili nad naší kopií dat Fabric SQL. Kopie je shodná s Bronze z milníku 1 (zdroj se už nemění).
Co ověřené není, je označeno *(k ověření)*.

Zdroje značíme stejně jako soubor business otázek: **[F]** Fabric SQL `SQL_4IT433`, **[A]** Azure SQL `sqdb4it433`,
**[G]** PID GTFS, **[P]** seznam zastávek PID, **[H]** Nager.Date.

## 1. Přehled tabulek

| # | Tabulka | Grain (1 řádek =) | Business key | Zdroj v Bronze | SCD2 | Core / optional |
|---|---|---|---|---|---|---|
| 1 | `silver_cestujici` | osoba v CRM DPP | `person_sk` (alternativní `person_crm_id`) | [F] CESTUJICI | ne | core |
| 2 | `silver_revizor` | revizor s obdobím platnosti | `inspector_sk` | [F] REVIZOR | ne (platnost ze zdroje) | optional (7, 14) |
| 3 | `silver_prepravni_kontrola` | přepravní kontrola s uloženou přirážkou (případ) | `inspection_case_sk` (`case_id`) | [F] PREPRAVNI_KONTROLA | ne | core |
| 4 | `silver_pohledavka` | pohledávka z přirážky | `receivable_sk` (`receivable_id`) | [F] POHLEDAVKA | ne | core |
| 5 | `silver_platba` | pokus o úhradu pohledávky | `payment_sk` (`payment_id`) | [F] PLATBA | ne | core |
| 6 | `silver_collection_vymahani` | krok vymáhání pohledávky | `collection_action_sk` (`collection_action_id`) | [F] COLLECTION_VYMAHANI | ne | core |
| 7 | `silver_claim_reklamace_pokuty` | reklamace přirážky | `claim_sk` (`claim_id`) | [F] CLAIM_REKLAMACE_POKUTY | ne | core |
| 8 | `silver_refund` | pokus o vrácení peněz z reklamace | `refund_sk` (`refund_id`) | [F] REFUND | ne | core |
| 9 | `silver_map_passenger_to_canonical_passenger` | dvojice záznam osoby → kanonická osoba | `person_sk` | odvozeno z [F] CESTUJICI | ne | optional (8, 14) |
| 10 | `silver_ref_receivable_status` | stav pohledávky | `code` | odvozeno (číselník) | ne | core |
| 11 | `silver_ref_collection_action_type` | druh kroku vymáhání | `code` | odvozeno | ne | core |
| 12 | `silver_ref_claim_reason`, `silver_ref_claim_status`, `silver_ref_claim_resolution` | důvod / stav / výsledek reklamace | `code` | odvozeno | ne | core |
| 13 | `silver_ref_refund_status`, `silver_ref_payment_method`, `silver_ref_payment_channel` | stav vratky, způsob a kanál platby | `code` | odvozeno | ne | core |
| 14 | `silver_ref_surcharge_tariff` | výše přirážky a podmínka zvýhodnění | `code` + `valid_from` | odvozeno (pravidla z dat) | ne | core |
| 15 | `meta_dq_rule` | DQ pravidlo | `rule_id` | konfigurace (`dq_rules.toml`) | ne | core (standard) |
| 16 | `meta_dq_result` | výsledek pravidla v běhu Silver | `_silver_run_id` + `rule_id` | – | ne (append) | core (standard) |
| 17 | `meta_dq_issue` *(návrh rozšíření standardu)* | porušení pravidla jedním záznamem v běhu | `_silver_run_id` + `rule_id` + `source_table` + `record_key` | – | ne (append) | optional (14) |
| 18 | `meta_dq_quarantine` | záznam vyřazený do karantény | `_silver_run_id` + `source_table` + `record_key` + `rule_id` | – | ne (append) | core (standard) |

Řádky 12 a 13 sdružují víc číselníků. Každý je samostatná tabulka se stejnými atributy: grain = jedna hodnota kódu,
business key `code`, zdroj odvozený z hodnot sloupce v Bronze, bez SCD2, core.

**Proč nikde SCD2:** Fabric SQL se načítá jednou (zadání V4), takže každá tabulka má jedinou verzi (standard, oddíl 6).
Historii případu proto neuchováváme verzemi řádků, ale **datovanými událostmi** v samostatných tabulkách (oddíl 3).
Stavové sloupce (`status`, `outstanding_amount`, `claim_status`…) platí k okamžiku načtení Bronze (`_ingested_at`).
To je zároveň referenční datum („as of“) pro definice, které závisí na čase (nevymahatelná pohledávka, po splatnosti).

### Které otázky naše tabulky používají (podle souboru business otázek)

| Zdroj | Otázky | Tabulka v Silver |
|---|---|---|
| [F] PREPRAVNI_KONTROLA | 1, 2, 4, 5, 7, 8, 11, 15, 16 | `silver_prepravni_kontrola` |
| [F] CESTUJICI | 4, 8, 11, 15 | `silver_cestujici` |
| [F] POHLEDAVKA, COLLECTION_VYMAHANI | 5, 8, 15 | `silver_pohledavka`, `silver_collection_vymahani` |
| [F] PLATBA | 5, 6, 8, 15 | `silver_platba` |
| [F] CLAIM_REKLAMACE_POKUTY | 6, 7, 8, 11, 16 | `silver_claim_reklamace_pokuty` |
| [F] REFUND | 6 | `silver_refund` |
| [F] REVIZOR | 7 | `silver_revizor` |
| všechny tabulky [F] a [A] | 14 | všechny tabulky výše + `meta_dq_*` |

### Tabulky z jiných domén (uvádíme jen název a vazbu)

Podle zadání guildy u tabulek z cizí domény stačí název a požadovaná vazba. Tabulku navrhne squad, kterému doména patří.
Názvy jsou naše návrhy podle standardu (oddíl 2) *(k ověření, dokud je squad dané domény nepotvrdí)*:
`silver_map_internal_stop_to_gtfs_stop`, `silver_gtfs_route_hist`, `silver_ref_holiday` a `silver_map_passenger_to_app_user`
jsou přímo ve standardu, `silver_ticket_sale` plyne z pravidla `silver_<zdrojová tabulka>`, `silver_ref_transport_mode`
a `silver_ref_line` jsou náš odhad.

| Tabulka | Squad | Vazba z našeho modelu | Otázka |
|---|---|---|---|
| `silver_map_internal_stop_to_gtfs_stop`, [P] + [G] | 3 | `silver_prepravni_kontrola.station_stop_name` → zastávka / uzel PID se souřadnicemi | 7, 14 |
| `silver_ref_transport_mode` | 3 | `silver_prepravni_kontrola.transport_mode` | 7 |
| `silver_ref_line` / `silver_gtfs_route_hist`, [G] | 3 | `silver_prepravni_kontrola.line_id` → linka (podle `route_id`, ne čísla linky) | 7 |
| `silver_ref_holiday` / kalendář, [H] | 3 | `inspected_local_date`, `issue_date` → pracovní den / svátek | 5, 8 |
| `silver_map_passenger_to_app_user`, [F] + [A] | 2 | `silver_cestujici.person_sk` ↔ `app_user_id` | 14 (duplicity napříč zdroji) |
| `silver_ticket_sale`, [A] | 2 | jen pravidla DQ (pozdní zápis prodejů) v `meta_dq_*` | 14 |

## 2. Tabulky podrobně

Vynecháváme povinné technické sloupce (`_source`, `_run_id`, `_ingested_at`, `_dq_issues`) a sloupce převzaté ze
zdroje beze změny. Uvádíme jen klíče, vazby, odvozené sloupce a to, co je pro otázky podstatné.

### 2.1 `silver_cestujici` · core
- **Klíče:** `person_sk` (PK, vazba na kontroly přes `prepravni_kontrola.person_id`, ve zdroji jiný název sloupce),
  `person_crm_id` (interní, vazba na `APP_USER`), `passenger_key` (HMAC z `person_sk`).
- **Sloupce pro otázky:** `birth_year`, `registration_country`, `document_type`, `document_key`, `city_district`.
- **Bez** jména, data narození, adresy, čísla dokladu (standard, oddíl 7).
- 61 964 osob, z toho 4 220 s aspoň jednou kontrolou.

### 2.2 `silver_revizor` · optional (7, 14)
- **Klíč:** `inspector_sk`. Zdroj má 1 řádek na revizora (300 řádků, 300 klíčů), tedy jedno období platnosti
  `valid_from` – `valid_to` (`NULL` = platí dosud). Pokud by revizor mohl mít víc období, grain se změní na
  revizor × období *(k ověření, v datech zatím ne)*.
- `badge_no` a `employee_no` jsou osobní údaje zaměstnance *(k ověření s guildou, zda do Silver)*.
  `organisational_unit` je konstantní, vynechat.
- `is_current` a `employment_status` jsou odvoditelné z `valid_to` (100 % shoda), zůstávají jako zdrojové sloupce
  a jejich soulad hlídá DQ pravidlo R01.

### 2.3 `silver_prepravni_kontrola` · core
- **Klíč:** `inspection_case_sk`, byznys `case_id`.
- **FK:** `person_id` → `silver_cestujici.person_sk`, `inspector_sk` → `silver_revizor`.
- **Odvozené:** `inspected_at` (UTC, složeno z `inspection_date` + `inspection_time`, zóna Europe/Prague),
  `inspected_local_date`, `inspected_local_hour`, `transport_mode` (kód z číselníku, `Metro` → `METRO`…, původní hodnota v `transport_mode_raw`), boolean
  `police_assistance`, `identification_provided`, `paid_on_site`, `is_outside_validity` (otázka 7, standard oddíl 5).
- **Lokace:** jen text `station_stop_name` (57 hodnot, všech 57 se přesně shoduje se seznamem zastávek PID) a `line_id`.
  Na GTFS mapuje squad 3. Pozor: 14 % kontrol je na lince, která podle aktuálního seznamu PID zastávkou neprojíždí
  (pravidlo X01) *(k ověření proti GTFS k datu kontroly)*.
- **3NF poznámka:** `case_status` (zjednodušený stav pohledávky) a `paid_on_site` jsou odvoditelné z pohledávky a platby.
  Zůstávají jako zdrojové sloupce, ale analýzy mají brát stav z `silver_pohledavka`. Soulad hlídají K06 a K07.
- 5 000 kontrol, 28. 10. 2024 – 1. 11. 2026, 279 revizorů.

### 2.4 `silver_pohledavka` · core
- **Klíč:** `receivable_sk`, byznys `receivable_id`. **FK:** `inspection_case_sk` (UNIQUE, vazba 1 : 1 s kontrolou).
- **Ze zdroje:** `surcharge_original` (vždy 2 000), `surcharge_due` (1 200 / 1 500 / 2 000 / 0), `issue_date`,
  `discount_deadline` (+15 dní), `due_date` (+30 dní), `status`, `outstanding_amount`.
- **Odvozené** (lze i jako pohled):
  - `surcharge_tariff_code` → `silver_ref_surcharge_tariff` (`ON_SITE_1200`, `WITHIN_15_DAYS_1500`, `FULL_2000`, `CANCELLED_0`).
    `CANCELLED_0` se určuje podle `status = CANCELLED` (53), ne podle `surcharge_due = 0` (46): 7 zrušených pohledávek
    má `surcharge_due` 2 000 Kč, protože je zrušila uznaná reklamace (`surcharge_after` = 0). Nulovou přirážku hlásí
    pravidlo standardu `surcharge_due_zero`.
    U 2 pohledávek s 0 Kč je reklamace REJECTED, a přesto `surcharge_after` = 0 *(k ověření, možná vada)*.
  - `surcharge_paid_amount` = součet úspěšných plateb,
  - `surcharge_effective_amount` = `surcharge_after` z uznané nebo částečně uznané reklamace, jinak `surcharge_due`,
  - `outstanding_calc_amount` = `surcharge_effective_amount` − `surcharge_paid_amount`. Bez zohlednění reklamace by
    zdrojový `outstanding_amount` neseděl u 6 pohledávek a 12 pohledávek PAID by vypadalo jako nedoplatek. Nejde o vady,
    rozdíl vysvětluje uznaná reklamace (ověřil squad 4, viz otázka 14),
  - `first_paid_at`, `days_to_payment` (od `issue_date` do efektivního data úhrady).
- `status` → `silver_ref_receivable_status`. Ve zdroji: PAID 4 440, OVERDUE 193, COLLECTION 189, PARTIALLY_PAID 115,
  CANCELLED 53, OPEN 10.

### 2.5 `silver_platba` · core
- **Klíč:** `payment_sk`, byznys `payment_id`. **FK:** `receivable_sk` (UNIQUE).
- **Grain:** pokus o úhradu (`payment_status` SUCCESS / FAILED). Zdroj má **max. 1 platbu na pohledávku**, takže
  neúspěšný pokus, po kterém následuje úspěšný, v datech nevidíme *(k ověření, zda je to vlastnost zdroje, nebo vada)*.
- **Odvozené:** `payment_at` (UTC), `payment_local_date`, `payment_local_hour`, `payment_effective_at` = u platby na místě čas kontroly
  (zapsaný čas plateb na místě se od kontroly liší až o ±22 h u 72 %, pravidlo M02), jinak `payment_at`.
- `payment_method` a `payment_channel` → číselníky. `variable_symbol` a `transaction_reference` do Silver ne.

### 2.6 `silver_collection_vymahani` · core
- **Klíč:** `collection_action_sk`, byznys `collection_action_id`. **FK:** `receivable_sk` (0..4 kroky na pohledávku).
- **Ze zdroje:** `action_type`, `action_date` (místní datum), `amount_at_action` (dlužná částka v okamžiku kroku),
  `additional_cost` (náklady kroku), `external_party_id` (advokát / exekutor), `status`.
- **Odvozené:** `step_order` z `silver_ref_collection_action_type` (REMINDER 1 → LEGAL_HANDOVER 2 → COURT_PROCEEDING 3 →
  ENFORCEMENT 4). Pořadí kroků hlídá C04.

### 2.7 `silver_claim_reklamace_pokuty` · core
- **Klíč:** `claim_sk`, byznys `claim_id`. **FK:** `inspection_case_sk` (UNIQUE, 0..1 reklamace na kontrolu).
- **Ze zdroje:** `submitted_at`, `resolved_at` (UTC), `submission_channel`, `claim_reason`, `claim_status`,
  `resolution`, `surcharge_before`, `surcharge_after`, `refund_amount`.
- **Odvozené:** `resolution_days`, `is_successful` (z `silver_ref_claim_resolution`: ACCEPTED a PARTIALLY_ACCEPTED
  *(k ověření, definici určí squad 4)*), `surcharge_reduction_amount` = `surcharge_before` − `surcharge_after`,
  `is_after_deadline` (lhůta vyřízení *(k ověření, např. 30 dní)*).
- **3NF poznámka:** `refund_amount` = `surcharge_before` − `surcharge_after` jen u zaplacené pohledávky. Zůstává jako
  zdrojový sloupec (je to rozhodnutí o vratce, ne skutečná vratka), skutečně vrácené peníze jsou v `silver_refund`.

### 2.8 `silver_refund` · core
- **Klíč:** `refund_sk`, byznys `refund_id`. **FK:** `claim_sk` → reklamace (0..2 pokusy), `payment_sk` → platba,
  která se vrací (vždy platba téže pohledávky).
- `refund_method` odpovídá způsobu platby (CARD → CARD_REVERSAL, CASH → CASH, BANK_TRANSFER → BANK_TRANSFER),
  `refund_status` (REQUESTED, PROCESSING, COMPLETED, FAILED), `refund_at` (UTC).
- Dvě vazby nahoru tvoří kruh (vratka → reklamace → kontrola → pohledávka → platba ← vratka). Soulad obou cest
  hlídá pravidlo F02.

### 2.9 `silver_map_passenger_to_canonical_passenger` · optional (8, 14)
- **Grain:** záznam osoby v CRM, který je možnou duplicitou jiné osoby. **Klíč:** `person_sk`.
- **Sloupce:** `canonical_person_sk`, `match_method` (normalizované jméno + datum narození), `match_status`
  (`matched` / `ambiguous` / `unmatched`), podle standardu oddíl 4 bod 6.
- Párování probíhá nad Bronze před pseudonymizací, do Silver jdou jen klíče.
- V datech 6 záznamů (3 dvojice) se stejným jménem a datem narození, ale **různým dokladem** → stav `ambiguous`,
  osoby nesloučíme *(k ověření, zda jde o duplicitu)*. Recidivu (otázka 8) počítáme podle `person_sk`, citlivost
  na sloučení uvedeme zvlášť.

### 2.10 Číselníky `silver_ref_*` · core
Sloupce podle standardu (`code`, `name`, `sort_order`) a navíc:

| Číselník | Doplňující sloupce | Hodnoty (ze zdroje) |
|---|---|---|
| `silver_ref_receivable_status` | `is_final`, `case_status_code` (mapování na `CASE_STATUS` kontroly) | OPEN, OVERDUE, PARTIALLY_PAID, COLLECTION, PAID, CANCELLED |
| `silver_ref_collection_action_type` | `step_order` | REMINDER, LEGAL_HANDOVER, COURT_PROCEEDING, ENFORCEMENT |
| `silver_ref_claim_reason` | – | 8 důvodů, mj. VALID_TICKET, VALID_SEASON_TICKET, PAYMENT_ALREADY_MADE, WRONG_SURCHARGE, IDENTITY_ERROR, TECHNICAL_ISSUE, OTHER |
| `silver_ref_claim_status` | `is_final` | OPEN, IN_REVIEW, RESOLVED, CANCELLED |
| `silver_ref_claim_resolution` | `is_successful` | ACCEPTED, PARTIALLY_ACCEPTED, REJECTED, WITHDRAWN |
| `silver_ref_refund_status` | `is_final`, `is_successful` | REQUESTED, PROCESSING, COMPLETED, FAILED |
| `silver_ref_payment_method`, `silver_ref_payment_channel` | – | CARD, CASH, BANK_TRANSFER · ON_SITE, ONLINE, CASH_DESK, BANK_TRANSFER |
| `silver_ref_surcharge_tariff` | `amount`, `condition`, `valid_from`, `valid_to` | ON_SITE_1200 (na místě), WITHIN_15_DAYS_1500 (do 15 dnů), FULL_2000, CANCELLED_0 |

`silver_ref_surcharge_tariff` zapisuje pravidlo, které jsme dohledali v datech (100 % řádků, `CANCELLED_0` podle stavu, viz 2.4). Platnost tarifu v čase
a právní základ jsou *(k ověření)*.

### 2.11 DQ tabulky (otázka 14)
`meta_dq_rule`, `meta_dq_result` a `meta_dq_quarantine` přebíráme ze standardu (oddíl 5). Pro otázku 14 navrhujeme:

- **`meta_dq_rule` doplnit o** `source_system` (Fabric SQL / Azure SQL / …), `business_process` (prodej, kontrola,
  vymáhání, reklamace, CRM…) a `impact_amount_expr` (výraz, ze kterého se počítá dotčená částka, např. `payment_amount`).
  Díky tomu jde výsledek seskupit podle systému a procesu, který vadu vyrábí.
- **Nová tabulka `meta_dq_issue`:** jeden řádek = jedno porušení pravidla jedním záznamem v jednom běhu.
  Sloupce `_silver_run_id`, `rule_id`, `source_table`, `record_key` (text, klíč `_sk` zdrojového řádku),
  `impact_amount` (dotčená částka v Kč, `NULL` u nefinančních vad), `detected_at`.
  - Kanál, zařízení, revizor a období vady se **neukládají** do `meta_dq_issue`, ale dohledají se spojením
    `record_key` se zdrojovou Silver tabulkou (jinak by šlo o tranzitivní závislost, porušení 3NF).
  - **Připomínka ke standardu:** sloupec `_dq_issues` (kódy oddělené středníkem) není v 1NF. Navrhujeme brát
    `meta_dq_issue` jako hlavní zdroj a `_dq_issues` jen jako pohodlný odvozený sloupec.
- `meta_dq_result` zůstává agregací za běh (trend kvality v čase). `meta_dq_issue` dává detail pro analýzu.

## 3. Vazby a historie případu

```mermaid
erDiagram
    silver_cestujici ||--o{ silver_prepravni_kontrola : "person_sk = person_id"
    silver_revizor ||--o{ silver_prepravni_kontrola : "inspector_sk"
    silver_prepravni_kontrola ||--|| silver_pohledavka : "inspection_case_sk"
    silver_pohledavka ||--o| silver_platba : "receivable_sk"
    silver_pohledavka ||--o{ silver_collection_vymahani : "receivable_sk (0..4)"
    silver_prepravni_kontrola ||--o| silver_claim_reklamace_pokuty : "inspection_case_sk"
    silver_claim_reklamace_pokuty ||--o{ silver_refund : "claim_sk (0..2)"
    silver_platba ||--o{ silver_refund : "payment_sk"
    silver_cestujici ||--o| silver_map_passenger_to_canonical_passenger : "person_sk"
    silver_cestujici ||--o{ silver_map_passenger_to_canonical_passenger : "canonical_person_sk"
    meta_dq_rule ||--o{ meta_dq_issue : "rule_id"

    silver_cestujici {
        int person_sk PK
        string person_crm_id
        string passenger_key
    }
    silver_revizor {
        int inspector_sk PK
        date valid_from
        date valid_to
    }
    silver_prepravni_kontrola {
        int inspection_case_sk PK
        string case_id
        int person_id FK
        int inspector_sk FK
    }
    silver_pohledavka {
        int receivable_sk PK
        string receivable_id
        int inspection_case_sk FK "UNIQUE"
    }
    silver_platba {
        int payment_sk PK
        string payment_id
        int receivable_sk FK "UNIQUE"
    }
    silver_collection_vymahani {
        int collection_action_sk PK
        string collection_action_id
        int receivable_sk FK
    }
    silver_claim_reklamace_pokuty {
        int claim_sk PK
        string claim_id
        int inspection_case_sk FK "UNIQUE"
    }
    silver_refund {
        int refund_sk PK
        string refund_id
        int claim_sk FK
        int payment_sk FK
    }
    silver_map_passenger_to_canonical_passenger {
        int person_sk PK
        int canonical_person_sk FK
        string match_status
    }
    meta_dq_rule {
        string rule_id PK
    }
    meta_dq_issue {
        string _silver_run_id PK
        string rule_id PK
        string source_table PK
        string record_key PK
    }
```

Vratka má dvě vazby nahoru (na reklamaci a na platbu), takže vzniká kruh vratka → reklamace → kontrola → pohledávka →
platba ← vratka. Soulad obou cest hlídá pravidlo F02. `meta_dq_issue` ukazuje přes (`source_table`, `record_key`) na
libovolnou Silver tabulku, proto v diagramu nemá vazbu. Číselníky `silver_ref_*` v diagramu kvůli přehlednosti
vynecháváme, vazby na ně jsou v oddílu 2.

| Vazba | Kardinalita | Ověřeno |
|---|---|---|
| osoba → kontroly | 1 : 0..N | ano (max. 10 kontrol na osobu) |
| revizor → kontroly | 1 : 0..N | ano |
| kontrola → pohledávka | 1 : 1 | ano (`case_id` a `receivable_id` sdílí datum i pořadové číslo) |
| pohledávka → platba | 1 : 0..1 | ano (UNIQUE ve zdroji), 0 osiřelých plateb |
| pohledávka → kroky vymáhání | 1 : 0..4 | ano, kroky vždy ve stejném pořadí |
| kontrola → reklamace | 1 : 0..1 | ano (UNIQUE) |
| reklamace → vratky | 1 : 0..2 | ano (2 = neúspěšný pokus + další pokus) |
| vratka → platba | N : 1 | ano, vždy platba téže pohledávky a stejný způsob |

**Historie případu** se skládá z událostí s vlastním časem, každá je v jedné tabulce:
vznik (`inspected_at`, `issue_date`) → zvýhodnění do `discount_deadline` → platba (`payment_effective_at`) →
kroky vymáhání (`action_date`) → reklamace (`submitted_at`, `resolved_at`) → vratka (`refund_at`).
Časovou osu případu sestaví pohled (např. `v_case_timeline`, SQL endpoint nebo Gold) spojením přes
`inspection_case_sk` a `receivable_sk`. Do Silver ji jako tabulku nedáváme, protože by duplikovala data.

## 4. Jak model odpoví na otázky

### Otázka 5 – Křivka úhrady a mezní výnos vymáhání · `core`
- **Tabulky:** [F] POHLEDAVKA, PLATBA, COLLECTION_VYMAHANI, PREPRAVNI_KONTROLA → `silver_pohledavka`, `silver_platba`,
  `silver_collection_vymahani`, `silver_prepravni_kontrola`.
- **Kohortní křivka:** `silver_pohledavka` (kohorta = měsíc kontroly, `issue_date` je vždy den kontroly) + úspěšné `silver_platba`
  (`payment_effective_at`) → podíl uhrazených po 0, 15, 30, 60, 90 dnech. Kontroly, po kterých zbývá v datech
  méně než 90 dní, se z delších bodů křivky vyřadí.
- **Zvýhodněná úhrada:** `surcharge_tariff_code`. V datech je úspěšně zaplaceno 3 606 pohledávek na místě (1 200 Kč),
  670 do 15 dnů (1 500 Kč) a 279 v plné výši (2 000 Kč). Počty pohledávek podle výše přirážky bez ohledu na úhradu jsou
  3 606 / 673 / 675 (shodně s `04-zjisteni-z-dat.md` guildy).
- **Kolik končí ve vymáhání či exekuci:** pohledávky podle nejvyššího `step_order`. V datech 4 417 bez vymáhání,
  393 skončí na REMINDER, 56 na LEGAL_HANDOVER, 65 na COURT_PROCEEDING a 69 v exekuci (ENFORCEMENT).
- **Mezní výnos kroku:** pro každý `step_order` k porovnat pohledávky, které krokem k prošly, s těmi, které skončily
  na kroku k − 1: úspěšné platby po `action_date` minus `additional_cost`.
- **Zjištění pro definici:** úspěšná platba se v datech vyskytuje jen u pohledávek, jejichž poslední krok je
  REMINDER (95 PAID, 104 PARTIALLY_PAID). Po předání právníkovi (LEGAL_HANDOVER a dál) není žádná úspěšná platba
  (189 pohledávek ve stavu COLLECTION). Buď vymáhání u soudu a exekuce opravdu nic nepřináší, nebo výnos z nich
  zdroj neeviduje *(k ověření, zásadní pro „mezní výnos“ a „nevymahatelnou pohledávku“)*.
- **Pozor na násobení částek:** platby a kroky vymáhání spojovat přes agregaci na `receivable_sk`, ne přímým joinem.
- **Definice:** výtěžnost a nevymahatelná pohledávka podle standardu Silver (squad 4), vstupy v oddílu 5.

### Otázka 6 – Cena reklamací · `core`
- **Tabulky:** [F] CLAIM_REKLAMACE_POKUTY, REFUND, PLATBA → `silver_claim_reklamace_pokuty`, `silver_refund`, `silver_platba`.
- **Důvody, které uspějí:** `silver_claim_reklamace_pokuty` × `silver_ref_claim_reason` × `is_successful`.
  Ze 425 vyřízených je 116 uznaných, 49 částečně, 260 zamítnutých.
- **Doba vyřízení a lhůta:** `resolution_days`, `is_after_deadline` *(lhůta k ověření)*.
- **Ztracený výnos:** vrácené peníze = úspěšné vratky v `silver_refund` (148 300 Kč) a k tomu snížení přirážky
  u dosud nezaplacených pohledávek (`surcharge_reduction_amount`, bez vratky). Přesná definice podle squadu 4.
- **Selhání vratek podle způsobu platby:** `silver_refund` → `silver_platba.payment_method`. V datech 6 neúspěšných
  vratek (hotovost 3, karta 2, převod 1).
- **Proč vratka selhala:** REFUND nemá sloupec s důvodem selhání (jen `refund_status`). Model proto příčinu nezjistí,
  ukáže jen rozpad podle způsobu platby a kanálu. Jde o omezení zdroje.

### Otázka 7 – Normalizovaný výkon a nemožné přesuny revizorů · `optional`
- **Tabulky:** [F] REVIZOR, PREPRAVNI_KONTROLA, CLAIM_REKLAMACE_POKUTY · [G] routes · [P] souřadnice zastávek →
  `silver_revizor`, `silver_prepravni_kontrola`, `silver_claim_reklamace_pokuty` + tabulky squadu 3.
- **Výkon na aktivní den** (den s aspoň jednou kontrolou): `silver_prepravni_kontrola` seskupit podle `inspector_sk`
  a `inspected_local_date`.
- **Podíl asistence policie:** `police_assistance` (124 kontrol). **Podíl reklamací:** kontrola → `silver_claim_reklamace_pokuty`.
- **Odlehlí revizoři:** podíl reklamací se od průměru liší o víc než 2 směrodatné odchylky (výpočet nad stejnými
  tabulkami, nic dalšího model nepotřebuje).
- **Mimo platnost:** `is_outside_validity` (místní datum kontroly vůči `valid_from` / `valid_to`), v datech 1 případ.
- **Nemožné přesuny:** dvojice kontrol téhož revizora do 10 minut (`inspected_at`) a vzdálenost zastávek nad 5 km.
  Souřadnice z mapování squadu 3 (statický seznam zastávek PID, uzel nebo průměr souřadnic nástupišť *(k ověření)*).

### Otázka 8 – Odrazuje vymáhání od opakování? · `core`
- **Tabulky:** [F] CESTUJICI, PREPRAVNI_KONTROLA, POHLEDAVKA, PLATBA, COLLECTION_VYMAHANI, CLAIM_REKLAMACE_POKUTY →
  odpovídající Silver tabulky + `silver_map_passenger_to_canonical_passenger`. Osoba jen přes `passenger_key` / `person_sk`.
- **Recidivista (definice squadu 4, definice 4):** osoba (`person_sk`, ve zdroji `PERSON_ID` kontroly) s aspoň 2
  kontrolami během 12 po sobě jdoucích měsíců. Počítají se jen kontroly s prokázanou totožností
  (`identification_provided`) a bez plně uznané reklamace (`ACCEPTED`). Kontrola s částečně uznanou reklamací se počítá.
  V datech **297 osob** z 4 220 kontrolovaných.
- **Citlivost na definici:** bez 12měsíčního okna 350 osob, bez jakéhokoli omezení (aspoň 2 kontroly za celé období
  28. 10. 2024 – 1. 11. 2026) 420 osob (250 × 2, 100 × 3, 60 × 5, 10 × 10 kontrol, zjevně syntetická struktura).
  Sloučení možných duplicit osob (P06) širší variantu nemění.
- **Interval návratu:** rozdíl `inspected_at` po sobě jdoucích kontrol osoby, medián.
- **První pohledávka:** výsledek první pohledávky osoby podle `surcharge_tariff_code` a nejvyššího `step_order`
  vymáhání → pravděpodobnost další kontroly.
- **Platební morálka recidivistů vůči ostatním:** podíl úhrady na místě (`surcharge_tariff_code`), `days_to_payment`,
  podíl pohledávek ve vymáhání a podíl reklamací, porovnat skupiny podle počtu kontrol osoby.
- **Duplicitní osoby:** citlivostní varianta přes `canonical_person_sk`.

### Otázka 14 (vlastní) – Spolehlivost provozních systémů DPP · `optional`
- **Tabulky:** všechny tabulky [F] a [A] a výsledky DQ pravidel a karantény ze Silver → `meta_dq_rule`,
  `meta_dq_result`, `meta_dq_issue`, `meta_dq_quarantine`. Vadné řádky zůstávají v Bronze beze změny.
Každá sledovaná vada je pravidlo v `meta_dq_rule` (s `business_process` a `impact_amount_expr`), porušení jsou
v `meta_dq_issue`. Kanál, zařízení, revizor a období se dohledají přes `record_key`.
Kódy pravidel (H01, K01…) jsou pracovní kódy z katalogu našeho týmu (`config/dq_rules.toml`). Kódy ve standardu
(snake_case, např. `orphan_fk`) přidělí guilda *(k ověření)*.
Tabulky Azure SQL navrhuje squad 2, PODNET_CESTUJICIHO squad 3 (otázka 16). DQ pravidla nad nimi (např. pozdní
zápis prodejů, `free_text_pii`) se ukládají do stejných `meta_dq_*` tabulek. Kdo je napíše, zda squad 1 v rámci
otázky 14, nebo squad, který tabulku navrhuje, musí squad 1 domluvit se squady 2 a 3 *(k ověření)*.

| Vada (zadání otázky 14) | Pravidlo | Tabulka | Případů v datech | Dotčená částka |
|---|---|---|---:|---|
| platba bez pohledávky | `orphan_fk` | `silver_platba` | 0 | `payment_amount` |
| platba vyšší než přirážka + náklady vymáhání | nové *(kód přidělí guilda)* | `silver_platba` | 0 | přeplatek |
| vratka bez uznané reklamace | nové / F02 | `silver_refund` | 0 | `refund_amount` |
| uznaná reklamace s částkou k vrácení bez vratky | L05 | `silver_claim_reklamace_pokuty` | 1 | `refund_amount` |
| vymáhání po zaplacení / zrušené pohledávky | C02, C03 | `silver_collection_vymahani` | 12 / 10 | `additional_cost` |
| kontrola mimo platnost revizora | K01 | `silver_prepravni_kontrola` | 1 | `surcharge_due` |
| data v budoucnosti | M01, C01, L01 | platba, vymáhání, reklamace | 5 / 1 / 8 | podle tabulky |
| duplicitní osoby | P06 | `silver_cestujici` (+ mapa 2.9) | 6 záznamů | – |
| prodeje zapsané pozdě | T16 (náš katalog Azure SQL, autor k ověření, viz výše) | `silver_ticket_sale` | 10 912 po deduplikaci podle `TICKET_SALE_ID` (> 1 den, bez 25 prodejů s časem 1970) | `net_revenue_amount` *(k ověření)* |

Mezi vady nepatří H01 (stav PAID s nedoplatkem, 12) a H02 (nesedící `outstanding_amount`, 6). Všech 18 pohledávek má
uznanou nebo částečně uznanou reklamaci a rozdíly vysvětluje přirážka po reklamaci (`surcharge_after`), ověřil squad 4.
Pravidla proto porovnávají s `surcharge_effective_amount` (oddíl 2.4).

T16 počítáme až po deduplikaci prodejů podle `TICKET_SALE_ID` (ponechán první zápis). Bez ní vycházelo 11 782 prodejů,
protože 800 znovu zaslaných prodejů má `CREATED_AT` o 1–3 dny později a zpoždění nadsazuje (spolu s 5 673 shodnými
řádky). Po deduplikaci 10 912 z 1 076 234 prodejů (1,0 %).

Pravidla s 0 případy necháváme v katalogu. Hlídají budoucí data Azure SQL a dokládají, že jsme vadu hledali.
Podle standardu (oddíl 5) jdou do karantény jen zcela nepoužitelné záznamy a nepřevoditelné povinné hodnoty. Všechny vady
v tabulce výše jsou varování: řádek zůstává v Silver, nesmyslný okamžik v budoucnosti se nahradí `NULL` (standard,
oddíl 3 bod 8). Kdyby se vadná pohledávka vyřadila do karantény, rozpadla by se vazba 1 : 1 s kontrolou.
Řádky v karanténě se do vad počítají stejně jako varování, jen nejsou v Silver tabulce.

## 5. Vstupy pro business definice (squad 4)

| Definice | Sloupce v našem modelu |
|---|---|
| čistý výnos (z přirážek) | *(k ověření)* úspěšné `silver_platba.payment_amount` − úspěšné `silver_refund.refund_amount`, odečítat i náklady vymáhání? |
| výtěžnost | `surcharge_paid_amount` / `surcharge_original` nebo `surcharge_due`, podle cesty vymáhání (`step_order`) |
| nevymahatelná pohledávka | `status`, `outstanding_calc_amount`, poslední `step_order` a jeho `status`, stáří vůči `due_date` k datu načtení |
| recidivista | podle definice 4 squadu 4: kontroly na `person_sk` (příp. `canonical_person_sk`) do 12 měsíců, `identification_provided`, reklamace `ACCEPTED` vyřazena → 297 osob |
| zvýhodněná úhrada | `surcharge_tariff_code`, `payment_effective_at` vůči `discount_deadline` |
| doba úhrady | `days_to_payment` (od `issue_date` do `payment_effective_at`) |
| úspěšná reklamace | `silver_ref_claim_resolution.is_successful` (ACCEPTED + PARTIALLY_ACCEPTED *(k ověření)*) |

## 6. K otevřeným bodům souboru otázek (oddíl 5) z naší profilace

Ověřeno nad naší kopií Fabric SQL, kopií Azure SQL z mirroru lektorů a staženým seznamem zastávek PID.

- **Bod 1 – vazba CESTUJICI ↔ APP_USER:** přes `PERSON_CRM_ID`. Vyplněné u 10 746 uživatelů (16,7 %), všichni napárovaní,
  jméno, příjmení i datum narození sedí ve 100 %. Bez `PERSON_CRM_ID` přes jméno + datum narození jen 1 další.
  Otázka 11: 397 z 4 220 kontrolovaných osob má účet v aplikaci.
- **Bod 2 – lokace kontroly a prodeje:** kontrola má text `STATION_STOP_NAME` (57 hodnot, 100 % shoda se seznamem
  zastávek PID) a `LINE_ID`. Prodej podle kanálu:

  | Kanál | Prodejů | se `STOP_ID` | s `LINE_ID` |
  |---|---:|---:|---:|
  | MOBILE_APP | 428 277 | 0 | 0 |
  | VEHICLE_TERMINAL | 261 596 | 100 % | 100 % |
  | TICKET_MACHINE | 210 404 | 99,5 % | 0 |
  | SMS | 104 900 | 0 | 0 |
  | SALES_POINT | 77 529 | 0 | 0 |

  Aplikace a SMS lokaci nemají, předpoklad v otázce 1 platí. `STOP_ID` je interní číselník `STOP_xxxxxx`
  (stejný jako v podnětech), ne GTFS. 171 prodejů má hodnotu s mezerou a malými písmeny (` stop_000012`), jde o DQ vadu.
- **Bod 3 – časová zóna Azure SQL:** nejednoznačné. Hodina 02:xx v den přechodu na letní čas (29. 3. 2026) **existuje**
  v prodejích, událostech i relacích, takže to není skutečný pražský čas. Ranní špička prodejů i událostí je ale
  ve všech měsících v 07 h, v zimě i v létě. Kdyby šlo o UTC, posunula by se v létě o hodinu. Nejspíš jde o místní
  čas generovaný bez letního času. Test podle standardu (oddíl 8: „chybí-li hodina 02:xx, jde o místní čas, jinak UTC“)
  by tu dal chybný závěr UTC *(k ověření s lektory)*.
- **Bod 4 – kampaň a verze v APP_EVENT:** APP_EVENT nemá ani kampaň, ani verzi aplikace. Obojí je v **APP_SESSION**
  (`CAMPAIGN_ID`, `APP_VERSION`, `OS`, `ENTRY_POINT`) a událost se na relaci napojí přes `SESSION_ID` (100 %).
- **Bod 5 – podněty:** mají `CATEGORY` (11 hodnot), `SUBCATEGORY` (38), `LINE_ID`, interní `STOP_ID` a `RESOLVED_AT`.
- **Bod 6 – linky v seznamu zastávek PID:** ano. Každé nástupiště má seznam linek (`lines`: id, číslo, druh dopravy),
  tarifní pásmo (`zone`), souřadnice a `gtfsIds`. Skupina zastávek má i průměrné souřadnice uzlu (`avgLat`, `avgLon`).

## 7. Otevřené body (k ověření)

1. Výnos z kroků LEGAL_HANDOVER, COURT_PROCEEDING a ENFORCEMENT: v datech žádná úspěšná platba. Eviduje zdroj platby
   z exekuce jinde?
2. Max. 1 platba na pohledávku: neúspěšný pokus zakryje pozdější úspěšnou úhradu. Je to záměr zdroje?
3. Lhůta pro vyřízení reklamace (otázka 6).
4. Platnost tarifu přirážky v čase (`silver_ref_surcharge_tariff.valid_from`).
5. Duplicitní osoby (P06, různé doklady): sloučit, nebo ne?
6. Souřadnice zastávky kontroly: uzel, nebo nástupiště? (otázka 7, squad 3)
7. Patří `badge_no` a `employee_no` revizora do Silver?
8. Guilda: přijmout `meta_dq_issue` a doplňující sloupce `meta_dq_rule`?
9. Kdo napíše DQ pravidla nad tabulkami squadů 2 a 3 (prodeje, aplikace, podněty) pro otázku 14? Squad 1 musí domluvit
   se squady 2 a 3.
