# Návrh Silver modelu – squad 2: mobilní aplikace a prodej jízdenek

**Guilda Silver, squad 2 · otázky 10, 11, 12, 13, 15 · verze 1.0 · 5. 12. 2026**

Navazuje na **Standard vrstvy Silver (verze 0.1)** a na **soubor business otázek (verze 1.0)**. Názvy tabulek a sloupců,
technické sloupce, převod časů a pseudonymizace se řídí standardem, tady je neopakujeme. Odkazy „standard, odd. X“ míří do standardu.

Počty v dokumentu vycházejí ze snapshotu Azure SQL z mirroru lektorů (30. 11.), z profilace squadu 1 nad Fabric SQL
a z připomínek squadu 1 k verzi 0.2. Co ověřené není, je označeno *(k ověření)*.

Zdroje značíme stejně jako soubor business otázek: **[F]** Fabric SQL `SQL_4IT433`, **[A]** Azure SQL `sqdb4it433` (schéma `src`).

**Klíčová rozhodnutí:**
1. Uživatel aplikace se s cestujícím propojuje přes mapovací tabulku `silver_map_passenger_to_app_user` podle standardu
   (odd. 1.3, 7.4). Hlavní metoda párování je společné `PERSON_CRM_ID`, záložní jméno + datum narození. `PERSON_CRM_ID`
   do Silver nepřebíráme, vazbu nese jen mapovací tabulka.
2. **Prodej** má jeden řádek na `TICKET_SALE_ID`, ne na technický `TICKET_SALE_SK`. Zdroj posílá některé prodeje znovu s novým SK.
3. **TICKET_SALE nemá ID uživatele.** Prodej z aplikace se k uživateli přiřadí přes událost: `APP_EVENT.TICKET_SALE_ID`
   → `SESSION_ID` → `APP_SESSION.APP_USER_ID`. K osobě tak jdou přiřadit **jen jízdenky z aplikace**. SMS, automat,
   terminál ve vozidle a prodejní místo jsou anonymní.
4. **Stav jízdenky v okamžiku kontroly** se neukládá. Dopočítá se z koupě, první aktivace (`TICKET_ACTIVATED`)
   a vypršení (aktivace + `VALIDITY_MINUTES`).
5. Prodeje se nehistorizují (poslední verze, všechny verze zůstávají v Bronze). SCD2 u uživatele aplikace jen za podmínky,
   že Bronze načítá APP_USER pokaždé celý (oddíl 2.2).

## 1. Přehled tabulek

| # | Tabulka | Grain (1 řádek =) | Business key | Zdroj v Bronze | SCD2 | Core / optional |
|---|---|---|---|---|---|---|
| 1 | `silver_ticket_sale` | jeden prodej jízdenky (poslední verze) | `ticket_sale_id` | [A] TICKET_SALE (+ APP_EVENT, APP_SESSION pro `app_user_id`) | ne | core (10, 11, 12, 15) |
| 2 | `silver_app_user_hist` | verze uživatele aplikace v čase | `app_user_id` + `_valid_from` | [A] APP_USER | ano, jen při plném načtení (2.2) | core (11, 13, 15) |
| 3 | `silver_map_passenger_to_app_user` | spárovaná dvojice uživatel aplikace × cestující | `app_user_id` + `person_sk` | odvozeno z [F] CESTUJICI + [A] APP_USER | ne | core (11, 15) |
| 4 | `silver_app_session` | relace uživatele v aplikaci | `session_id` | [A] APP_SESSION | ne | core (11, 12, 13, 15) |
| 5 | `silver_app_event` | událost v aplikaci | `event_id` | [A] APP_EVENT | ne | core (11, 12, 13, 15) |
| 6 | `silver_app_campaign` | kampaň (push, sociální deeplink, QR kód) | `campaign_id` | [A] APP_CAMPAIGN | ne | optional (13) |
| 7 | `silver_app_store_review` | recenze v obchodě s aplikacemi | `review_id` | [A] APP_STORE_REVIEW | ne | optional (12) |
| 8 | `silver_ref_ticket_type` | typ jízdenky | `code` | odvozeno z TICKET_SALE (`TICKET_TYPE`, `VALIDITY_MINUTES`) | ne | core |
| 9 | `silver_ref_sale_status` | stav transakce | `code` | odvozeno z TICKET_SALE (`TRANSACTION_STATUS`) | ne | core |
| 10 | `silver_ref_sales_channel` | prodejní kanál | `code` | odvozeno z TICKET_SALE (`CHANNEL`) | ne | core |
| 11 | `silver_ref_passenger_category` | kategorie cestujícího | `code` | odvozeno z TICKET_SALE (`PASSENGER_CATEGORY`) | ne | optional (4) |
| 12 | `silver_ref_app_event_type` | typ události | `code` | odvozeno z APP_EVENT (`EVENT_NAME`) | ne | core |
| 13 | `silver_ref_os` | operační systém | `code` | odvozeno z APP_USER, APP_SESSION | ne | optional (12, 13) |
| 14 | `silver_ref_store` | obchod s aplikacemi | `code` | odvozeno z APP_STORE_REVIEW (`STORE`) | ne | optional (12) |
| 15 | `silver_ref_campaign_type` | typ kampaně | `code` | odvozeno z APP_CAMPAIGN (`CAMPAIGN_TYPE`) | ne | optional (13) |
| 16 | `silver_ref_campaign_target` | cílení kampaně | `code` | odvozeno z APP_CAMPAIGN (`TARGET`) | ne | optional (13) |

Číselník sdílený více squady vzniká jen jednou a ostatní na něj odkazují. `silver_ref_payment_method` navrhuje squad 1,
my na něj jen mapujeme `TICKET_SALE.PAYMENT_METHOD` (oddíl 1, Tabulky z jiných domén).
**Core** jsou tabulky, které potřebuje core otázka 11.

### Které otázky naše tabulky používají (podle souboru business otázek)

| Zdroj | Otázky | Tabulka v Silver |
|---|---|---|
| [A] TICKET_SALE | 1, 3, 4, 10, 11, 12, 14, 15 | `silver_ticket_sale` |
| [A] APP_USER | 11, 12, 13, 14, 15 | `silver_app_user_hist`, `silver_map_passenger_to_app_user` |
| [A] APP_SESSION | 11, 12, 13, 15 | `silver_app_session` |
| [A] APP_EVENT | 11, 12, 13, 15 | `silver_app_event` |
| [A] APP_CAMPAIGN | 13 | `silver_app_campaign` |
| [A] APP_STORE_REVIEW | 12 | `silver_app_store_review` |

APP_SESSION a APP_EVENT potřebují i otázky 11 a 15, protože jen přes ně vede vazba prodej → uživatel.

### Tabulky z jiných domén (uvádíme jen název a vazbu)

| Tabulka | Squad | Vazba z našeho modelu | Otázka |
|---|---|---|---|
| `silver_cestujici` | 1 | `silver_map_passenger_to_app_user.person_sk` → `silver_cestujici.person_sk` | 11, 15 |
| `silver_prepravni_kontrola` | 1 | kontrola → cestující (`person_id` → `person_sk`), `inspected_at` (UTC) | 11, 15 |
| `silver_claim_reklamace_pokuty` | 1 | reklamace → kontrola (`inspection_case_sk`), výsledek, `submitted_at`, `resolved_at` | 11, 15 |
| `silver_pohledavka` | 1 | pohledávka → kontrola (1 : 1), `surcharge_tariff_code` | 15 |
| `silver_platba` | 1 | platba → pohledávka (1 : 0..1), `payment_effective_at`, způsob úhrady | 15 |
| `silver_collection_vymahani` | 1 | krok vymáhání → pohledávka, `step_order`, `action_date` | 15 |
| `silver_ref_payment_method` | 1 | `silver_ticket_sale.payment_method` → `code` (sdílený číselník) | 10, 12 |
| `meta_dq_rule`, `meta_dq_result`, `meta_dq_quarantine` | 1 / standard | DQ pravidla nad našimi tabulkami | 10, 14 |
| `silver_map_internal_stop_to_gtfs_stop` | 3 | `silver_ticket_sale.stop_id` (interní `STOP_xxxxxx`) → zastávka | 1 (squad 3) |

## 2. Tabulky podrobně

Vynecháváme povinné technické sloupce (`_source`, `_run_id`, `_ingested_at`, `_dq_issues`) a sloupce převzaté ze zdroje
beze změny. Uvádíme jen klíče, vazby, odvozené sloupce a to, co je pro otázky podstatné. Klíče `APP_USER_ID`, `SESSION_ID`,
`EVENT_ID` a `REVIEW_ID` jsou ve zdroji unikátní (ověřeno).

**Časy Azure SQL (standard, odd. 3 a 8):** test „chybí-li hodina 02:xx, jde o místní čas, jinak UTC“ tu nerozhodne.
29. 3. 2026 je ve 02:xx 10 prodejů a hodina existuje i v událostech a relacích, ranní špička je ale v březnu i dubnu shodně
v 7 h. Na to sedí „místní čas generovaný bez přechodu na letní čas“ stejně jako „UTC bez posunu špičky“. Podzimní přechod
ověřit nejde, data končí 1. 8. Hlavní je, aby Fabric SQL i Azure SQL převáděly stejně, jinak se u otázky 11 kontroly
a jízdenky posunou o 1–2 h. Převádíme proto stejně jako Fabric SQL z `Europe/Prague` na UTC, původní hodnotu ukládáme
do sloupce `_raw` a záznamy v neexistující hodině 02:xx dostanou DQ varování *(k ověření s lektory)*.

### 2.1 `silver_ticket_sale` · core
- **Klíč:** `ticket_sale_id` (business). Technický `ticket_sale_sk` zůstává jako sloupec, klíčem není.
- **Zdrojové sloupce:** `TICKET_SALE_SK`, `TICKET_SALE_ID`, `SALE_TIMESTAMP`, `SALE_DATE`, `CHANNEL`, `TICKET_TYPE`,
  `PASSENGER_CATEGORY`, `VALIDITY_MINUTES`, `PRICE_AMOUNT`, `CURRENCY`, `PAYMENT_METHOD`, `DEVICE_ID`, `LINE_ID`, `STOP_ID`,
  `TRANSACTION_STATUS`, `NET_REVENUE_AMOUNT`, `CREATED_AT`, `UPDATED_AT`.
- **Deduplikace:**
  - 5 673 úplně stejných řádků se odstraní.
  - 800 prodejů přišlo znovu se stejným `TICKET_SALE_ID`, novým SK a `CREATED_AT` o 1–3 dny později. Zůstane jeden řádek,
    `created_at` = první `CREATED_AT`, opakované zaslání se zapíše jako DQ varování (vada pro otázku 14).
  - Ostatní verze řeší standard, odd. 4.3: platí nejnovější `UPDATED_AT`, při shodě pozdější `_ingested_at`, pak `sort_order`
    stavu, pak hash obsahu.
- **FK:** `ticket_type`, `channel`, `status` (z `TRANSACTION_STATUS`), `passenger_category`, `payment_method` → číselníky,
  původní hodnoty v `_raw`.
- **Odvozené:**
  - `app_user_id`: jen u prodejů v aplikaci, z události s `TICKET_SALE_ID` → `SESSION_ID` → `APP_SESSION.APP_USER_ID`.
    Každý ze 425 664 prodejů v aplikaci má právě jednoho uživatele. Ostatní kanály mají `NULL`.
  - `sale_at` (z `SALE_TIMESTAMP`), `sale_local_date`, `sale_local_hour`; `created_at` (první zápis do DB); `updated_at`.
    `UPDATED_AT` **není čas storna** (u 11 261 storen se od `CREATED_AT` liší jen u 257).
  - `activation_at` = první událost `TICKET_ACTIVATED` k prodeji; `expires_at` = `activation_at` + `validity_minutes`.
  - `refund_requested_at` = událost `REFUND_REQUESTED` k prodeji (2 500 událostí), jinak `NULL`.
- **Lokace:** `stop_id` a `line_id` beze změny. Mají je jen VEHICLE_TERMINAL (100 %) a TICKET_MACHINE (`STOP_ID` 99,5 %).
  171 hodnot `STOP_ID` má mezeru a malá písmena → trim a velká písmena + DQ varování.
- **DQ:**

  | Vada | Počet | Reakce |
  |---|---:|---|
  | testovací transakce (`TS_TEST_%`, automat `TM_TEST_*`, cena 1 Kč) | 45 | karanténa |
  | poškozený řádek (`TRANSACTION_STATUS` je `NULL`) | 1 | karanténa |
  | čas i datum 1970-01-01 | 25 | `sale_at` = `NULL` + varování; ve výpočtech zpoždění se vynechají |
  | cena 100× vyšší než ceník (jen SALES_POINT) | 89 | cena / 100, původní v `price_amount_raw` + varování |
  | `NET_REVENUE_AMOUNT` nesedí se stavem (storno s tržbou / úspěšný prodej s nulou) | 122 / 91 | varování, rozhodnutí squad 4 (oddíl 5) |
  | opakovaně zaslaný prodej | 800 | jeden řádek + varování |
  | `STOP_ID` s mezerou a malými písmeny | 171 | oprava + varování |

  Dále `ref_unknown` u číselníků a `volume_anomaly` (počet prodejů za den pod prahem).
- **Poznámky:**
  - `PAYMENT_METHOD` potřebuje normalizaci (Hotovost / Karta / Mobil, u prodejních míst malá písmena). Mapuje se na sdílený
    `silver_ref_payment_method` squadu 1.
  - `VALIDITY_MINUTES` ve 100 % odpovídá `TICKET_TYPE`, proto patří do `silver_ref_ticket_type` (3NF). Soulad hlídá DQ pravidlo.
  - TICKET_SALE nemá platnost od–do. 1 prodej = 1 jízdenka (původní zadání: „prodeje jednotlivých jízdenek“).

### 2.2 `silver_app_user_hist` · core
- **Klíč:** `app_user_id` + `_valid_from`.
- **Sloupce:** `registered_at`, `registered_local_date`, `acquisition_source`, `profile_category`, `os` → `silver_ref_os`,
  `language`, `is_push_opt_in` (z `PUSH_OPT_IN` 0/1; souhlas má 28 083 uživatelů), `email_key` (HMAC, standard odd. 7).
- **Bez** jména, e-mailu, data narození a `PERSON_CRM_ID` (zůstávají jen v Bronze). APP_USER nemá telefon.
- **SCD2:** APP_USER nemá `UPDATED_AT` (ten má jen TICKET_SALE). Při přírůstkovém načítání se změněný uživatel znovu
  nenačte a nová verze nevznikne. SCD2 má smysl jen tehdy, když Bronze načte APP_USER pokaždé celý a změnu pozná podle
  hashe obsahu (nový požadavek na Bronze, oddíl 9). Jinak tabulka drží jen aktuální stav a jmenuje se `silver_app_user`.
- **DQ:** unikátnost (`app_user_id`, `_valid_from`); `hist_overlap`; `key_incomplete` u `email_key`; `bool_unknown` u `PUSH_OPT_IN`.

### 2.3 `silver_map_passenger_to_app_user` · core
- **Grain:** spárovaná dvojice uživatel aplikace × cestující. Uživatel bez shody v tabulce nemá řádek (nespárovaný).
- **Klíč:** `app_user_id` + `person_sk`. **FK:** `person_sk` → `silver_cestujici`, `app_user_id` → `silver_app_user_hist`.
- **Sloupce:** `match_method` (`crm_id` / `name_birthdate`), `match_status` (`matched` / `ambiguous`), podle standardu odd. 4 bod 6.
- **Párování** probíhá nad Bronze před pseudonymizací, do Silver jdou jen klíče:
  1. `PERSON_CRM_ID`: vyplněné u 10 746 uživatelů (16,7 %), všichni se napárují na CESTUJICI. Jméno a datum narození sedí
     u 10 744, zbylé 2 se liší jen mezerami na konci příjmení.
  2. Normalizované jméno, příjmení a datum narození (jen bez `PERSON_CRM_ID`): napáruje 1 dalšího uživatele. Zástupné datum
     narození 1900-01-01 (300 uživatelů) se k párování nepoužije.
- **Víc účtů jedné osoby je běžný stav `matched`:** 10 746 uživatelů má 10 683 různých `PERSON_CRM_ID`, tj. 126 účtů sdílí 63 osob.
- **`ambiguous`** jen tehdy, když jeden uživatel má víc kandidátních osob (záložní párování). Pak má víc řádků a DQ varování.
- Tabulku využije i squad 1 pro otázku 14 (duplicitní osoby napříč zdroji).

### 2.4 `silver_app_session` · core
- **Klíč:** `session_id`. **FK:** `APP_USER_ID` → `silver_app_user_hist`; `CAMPAIGN_ID` → `silver_app_campaign` (jen relace
  spuštěné z kampaně); `OS` → `silver_ref_os`.
- **Sloupce:** `session_start_at` (a konec), `APP_VERSION` (text beze změny), `ENTRY_POINT` (způsob spuštění).
- Verze aplikace zůstává sloupcem, nemá vlastní atributy ze zdroje (3NF).
- **DQ:** 1 140 relací patří 104 uživatelům, kteří v APP_USER nejsou → `orphan_fk`, relace zůstávají.

### 2.5 `silver_app_event` · core
- **Klíč:** `event_id`. **FK:** `SESSION_ID` → `silver_app_session` (100 %); `TICKET_SALE_ID` → `silver_ticket_sale`
  (u nákupu, aktivace a vratky); `EVENT_NAME` → `silver_ref_app_event_type`.
- **Odvozené:** `event_at`, `event_local_date`, `event_local_hour`.
- **`EVENT_NAME` má 13 hodnot:** nákup (TICKET_SELECTED → PAYMENT_STARTED → PURCHASE_COMPLETED nebo PAYMENT_FAILED),
  aktivace a vratky (TICKET_ACTIVATED, REFUND_REQUESTED), pády (APP_CRASH) a prohlížení (VIEW_DEPARTURES, SEARCH_CONNECTION,
  VIEW_DISRUPTIONS, VIEW_OFFER, VIEW_PRICES, VIEW_APP_UPDATE).
- **Aktivace:** 416 076 událostí TICKET_ACTIVATED u 412 531 prodejů, všechny SUCCESS. 3 545 prodejů je aktivováno dvakrát →
  platí první aktivace + DQ varování. 13 296 prodejů v aplikaci nemá aktivaci vůbec (běžný stav „neaktivovaná“, ne vada).
  Medián aktivace je 1,2 min po koupi.
- Kampaň ani verzi APP_EVENT nemá, berou se z relace.

### 2.6 `silver_app_campaign` · optional (13)
- **Klíč:** `campaign_id`. **FK:** `CAMPAIGN_TYPE` → `silver_ref_campaign_type`, `TARGET` → `silver_ref_campaign_target`.
- **Sloupce:** `campaign_start_at`, obsah, `sent_count` (z `SENT_COUNT`, počet zařízení).
- `SENT_COUNT` chybí u dvou kampaní, které se neodesílají. Jde o běžný stav, ne vadu. Seznam příjemců zdroj neobsahuje.

### 2.7 `silver_app_store_review` · optional (12)
- **Klíč:** `review_id`. **Sloupce:** `review_local_date` (z `REVIEW_DATE`, jen datum, nepřevádí se na UTC), `RATING` 1–5,
  `APP_VERSION`, `LANGUAGE`, `STORE` → `silver_ref_store` (a přes něj OS), text recenze.
- Recenze nejde napojit na uživatele, jen přes `APP_VERSION` a OS. Na text navrhujeme pravidlo `free_text_pii`.

### 2.8 Číselníky `silver_ref_*`
Sloupce podle standardu (`code`, `name`, `sort_order`) a navíc:

| Číselník | Doplňující sloupce | Hodnoty (ze zdroje) |
|---|---|---|
| `silver_ref_ticket_type` | `validity_minutes` | hodnoty `TICKET_TYPE` *(výčet k ověření)* |
| `silver_ref_sale_status` | `sort_order` pro shodu verzí (standard, odd. 4.3); význam stavů pro otázku 11 v oddílu 4 | SUCCESS, CANCELLED, REFUNDED |
| `silver_ref_sales_channel` | `is_attributable` (lze přiřadit osobě: jen MOBILE_APP) | MOBILE_APP, SMS, TICKET_MACHINE, VEHICLE_TERMINAL, SALES_POINT |
| `silver_ref_passenger_category` | – | ADULT, CHILD, SENIOR, STUDENT |
| `silver_ref_app_event_type` | `event_group` (nákup / aktivace a vratky / pád / prohlížení), `funnel_step` | 13 hodnot `EVENT_NAME` (2.5) |
| `silver_ref_os` | – | `IOS`, `ANDROID` |
| `silver_ref_store` | `os_code` → `silver_ref_os` | hodnoty `STORE` (GOOGLE_PLAY…) |
| `silver_ref_campaign_type` | `is_push` | PUSH, SOCIAL_DEEPLINK, QR_CODE |
| `silver_ref_campaign_target` | `target_dimension`, `target_value` | ALL, ANDROID (OS), LANG_CS (jazyk), NEW_USERS |

Historie číselníků: změna délky platnosti by zpětně změnila výpočet vypršení. Zatím bez historie *(k ověření)*.

## 3. Vazby a historie

```mermaid
erDiagram
    silver_cestujici ||--o{ silver_map_passenger_to_app_user : "person_sk"
    silver_app_user_hist ||--o{ silver_map_passenger_to_app_user : "app_user_id"
    silver_cestujici ||--o{ silver_prepravni_kontrola : "person_sk = person_id"
    silver_prepravni_kontrola ||--|| silver_pohledavka : "inspection_case_sk"
    silver_prepravni_kontrola ||--o| silver_claim_reklamace_pokuty : "inspection_case_sk"
    silver_app_user_hist ||--o{ silver_app_session : "app_user_id"
    silver_app_session ||--o{ silver_app_event : "session_id"
    silver_ticket_sale ||--o{ silver_app_event : "ticket_sale_id"
    silver_app_campaign ||--o{ silver_app_session : "campaign_id"
    silver_ref_ticket_type ||--o{ silver_ticket_sale : "ticket_type"
    silver_ref_sale_status ||--o{ silver_ticket_sale : "status"
    silver_ref_sales_channel ||--o{ silver_ticket_sale : "channel"
    silver_ref_passenger_category ||--o{ silver_ticket_sale : "passenger_category"
    silver_ref_os ||--o{ silver_app_session : "os"
    silver_ref_store ||--o{ silver_app_store_review : "store"
    silver_ref_app_event_type ||--o{ silver_app_event : "event_name"
    silver_ref_campaign_type ||--o{ silver_app_campaign : "campaign_type"
    silver_ref_campaign_target ||--o{ silver_app_campaign : "target"
```

Tabulky `silver_cestujici`, `silver_prepravni_kontrola`, `silver_pohledavka` a `silver_claim_reklamace_pokuty` patří squadu 1.
`silver_ticket_sale.app_user_id` je odvozený sloupec (cesta událost → relace → uživatel), v diagramu proto nemá vlastní hranu.

| Vazba | Kardinalita | Ověřeno |
|---|---|---|
| cestující → uživatel aplikace (přes mapovací tabulku) | 1 : 0..N | ano: 10 746 shod přes `PERSON_CRM_ID` + 1 přes jméno a datum narození; 126 účtů sdílí 63 osob |
| uživatel → relace | 1 : 0..N | ano; 1 140 relací 104 uživatelů mimo APP_USER (`orphan_fk`) |
| relace → události | 1 : 0..N | ano (`SESSION_ID`, 100 %) |
| prodej → události (nákup, aktivace, vratka) | 1 : 0..N | ano (`TICKET_SALE_ID`) |
| prodej v aplikaci → uživatel | N : 1 | ano, každý ze 425 664 prodejů v aplikaci má právě jednoho uživatele |
| kampaň → relace | 1 : 0..N | jen relace spuštěné z kampaně |
| kontrola → pohledávka | 1 : 1 | ano (squad 1) |
| kontrola → reklamace | 1 : 0..1 | ano (squad 1) |

**Historie:** SCD2 jen u uživatele aplikace a jen při plném načtení APP_USER (2.2). Prodej drží poslední verzi, mezistavy
jsou v Bronze. Události, relace, kampaně a recenze se po vzniku nemění.

## 4. Jak model odpoví na otázky

### Otázka 10 – Storna, pozdní zápisy a okno načítání · `optional`
- **Tabulky:** [A] TICKET_SALE → `silver_ticket_sale`.
- **Storna a vrácení** podle zařízení a kanálu: `status` × `channel` × `DEVICE_ID`.
- **Zpoždění zápisu** = `created_at` (první zápis) − `sale_at`. Bez prodejů s `sale_at` = `NULL` (1970) a bez testovacích
  transakcí. Opakovaně zaslané prodeje se nezapočítají dvakrát. Z rozdělení plyne podíl záznamů po 1, 2 a 3 dnech.
- **Okno přírůstků:** změna (`UPDATED_AT`) přichází až 7 dní po `CREATED_AT`. Překryv 2–3 dny proto nejspíš nestačí,
  ověří se po prvních přírůstcích (data zatím končí 1. 8.).
- **Shluky storen:** čas storna zdroj nemá (`UPDATED_AT` není čas storna). Shluky se proto hledají podle `sale_at`
  stornovaných prodejů na jednom `DEVICE_ID` v krátkém okně.

### Otázka 11 – Pokuty, kterým šlo předejít · `core`
- **Tabulky:** [F] PREPRAVNI_KONTROLA, CESTUJICI, CLAIM_REKLAMACE_POKUTY · [A] APP_USER, APP_SESSION, APP_EVENT, TICKET_SALE
  → `silver_prepravni_kontrola` → `silver_cestujici` → `silver_map_passenger_to_app_user` → `silver_app_user_hist`
  → `silver_ticket_sale` (přes `app_user_id`).
- **Pokrytí:** 397 ze 4 220 kontrolovaných osob má účet v aplikaci (squad 1).
- **Omezení:** k osobě jdou přiřadit jen jízdenky z aplikace. „Neměl platnou jízdenku“ tedy znamená „neměl platnou jízdenku
  z aplikace“. Jízdenku z automatu, SMS, terminálu nebo prodejního místa mohl mít, model to nevidí.
- **Kategorie** pro každou kontrolu podle `inspected_at`:
  - **platná:** `activation_at` ≤ kontrola < `expires_at`;
  - **neaktivovaná:** `sale_at` ≤ kontrola a aktivace chybí nebo je po kontrole;
  - **prošlá:** `expires_at` ≤ kontrola;
  - **koupená po kontrole:** `sale_at` > kontrola (rozšíření: koupě nebo aktivace do 5 minut po kontrole).
- **Víc jízdenek u jedné kontroly:** platí pořadí platná > neaktivovaná > prošlá > koupená po kontrole.
- **Storna a vratky:** CANCELLED se bere jako jízdenka, která nikdy neplatila. U REFUNDED rozhoduje `refund_requested_at`:
  vratka před kontrolou → jízdenka se nepočítá, po kontrole → počítá se. REFUNDED bez události REFUND_REQUESTED se vykáže
  zvlášť jako „vrácená, čas neznámý“ *(k ověření)*.
- **Dvojí aktivace:** platí první (2.5).
- **Konzistence reklamací:** podíl uznaných a zamítnutých reklamací podle kategorie.
- **Riziko:** časová zóna Azure SQL (oddíl 2). Chyba 1–2 h změní klasifikaci i okno 5 minut.

### Otázka 12 – Nákupní trychtýř podle verze aplikace · `optional`
- **Tabulky:** [A] APP_SESSION, APP_EVENT, APP_STORE_REVIEW (+ TICKET_SALE pro cenu).
- **Trychtýř:** `silver_app_event` přes `session_id` na `silver_app_session` (verze, OS). Kroky podle `funnel_step`:
  TICKET_SELECTED → PAYMENT_STARTED → PURCHASE_COMPLETED nebo PAYMENT_FAILED.
- **Pády:** APP_CRASH podle verze a OS (3 076 pádů, z toho 3 068 na Androidu 4.3.0).
- **Ztracené tržby** = opuštěné nákupy × cena jízdenky.
  **Datum vydání verze** = první výskyt verze v relacích (analytický výpočet, ne uložený sloupec).
- **Recenze:** `RATING` podle `APP_VERSION` a OS (přes `silver_ref_store`), po dnech (`review_local_date`).
- Otázku není potřeba zužovat.

### Otázka 13 – Retence a únava z push notifikací · `optional`
- **Tabulky:** [A] APP_USER, APP_SESSION, APP_EVENT, APP_CAMPAIGN.
- **Kohortní retence:** kohorta = měsíc registrace a `acquisition_source`; aktivita z `silver_app_session` (≥ 1 relace za 30 dní).
- **Účinnost kampaní:** relace s `CAMPAIGN_ID` → nákupy (PURCHASE_COMPLETED) téhož uživatele do 24 h. Míra otevření =
  unikátní uživatelé, kteří otevřeli / `sent_count`.
- **Únava z push (analytický odhad, jen kampaně PUSH):** příjemci se rekonstruují ze `silver_app_user_hist` k `campaign_start_at`.
  Podmínka `is_push_opt_in` = 1 a cílení: ALL → všichni, ANDROID → `os`, LANG_CS → `language`, NEW_USERS → registrace v posledních
  N dnech (návrh 30, *k ověření*). Počet zrekonstruovaných příjemců se porovná se `sent_count`. Bez SCD2 (2.2) se použije
  aktuální stav uživatele.

### Otázka 15 – Mění přirážka chování cestujícího? · `optional`
- **Tabulky:** [F] PREPRAVNI_KONTROLA, CESTUJICI, POHLEDAVKA, PLATBA, COLLECTION_VYMAHANI, CLAIM_REKLAMACE_POKUTY ·
  [A] APP_USER, APP_SESSION, APP_EVENT, TICKET_SALE.
- Stejná cesta jako u otázky 11. Zda `registered_at` nebo pravidelné nákupy v aplikaci spadají do 30 a 90 dní po kontrole.
- Dělení podle vyřízení přirážky z tabulek squadu 1 (`surcharge_tariff_code`, `step_order`, reklamace).
- Jen spárované osoby, jen nákupy v aplikaci a kontroly, po kterých zbývá v datech aspoň 30 dní.

## 5. Vstupy pro business definice (squad 4)

| Definice | Sloupce v našem modelu |
|---|---|
| aktivní uživatel | `silver_app_session.session_start_at` (návrh: ≥ 1 relace za posledních 30 dní) |
| zpoždění záznamu | `silver_ticket_sale.created_at` (první zápis) − `sale_at` |
| pravidelně nakupující uživatel | počet prodejů v aplikaci na `app_user_id` za měsíc (návrh ≥ 2) |
| nový uživatel (cílení kampaní) | `registered_at` vůči `campaign_start_at` (N dní *k ověření*) |
| čistý výnos z jízdenek | `NET_REVENUE_AMOUNT`, nebo výpočet z `price_amount` a `status`. Sloupec má výjimky (122 storen s tržbou, 91 úspěšných prodejů s nulou), squad 4 rozhodne, co platí |

## 6. K otevřeným bodům souboru otázek (oddíl 5) z profilace

- **Bod 1 – vazba CESTUJICI ↔ APP_USER:** přes `PERSON_CRM_ID` (10 746 uživatelů, 100 % napárovaných), záložně jméno
  a datum narození (+1). Řeší mapovací tabulka (2.3).
- **Bod 3 – časová zóna Azure SQL:** z dat nejde rozhodnout, převádíme stejně jako Fabric SQL (oddíl 2) *(k ověření s lektory)*.
- **Bod 4 – kampaň a verze v APP_EVENT:** v APP_EVENT nejsou, jsou v APP_SESSION. Událost se na relaci napojí přes `SESSION_ID` (100 %).

## 7. Soulad se standardem Silver a návrhy na jeho doplnění

Model dodržuje pojmenování, technické sloupce, časy v UTC, pseudonymizaci, historizaci i mapovací tabulku podle standardu.
Pro guildu Silver navrhujeme:

| # | Návrh | Důvod |
|---|---|---|
| 1 | Povolit v `silver_ref_*` doplňkové sloupce nad rámec `code`, `name`, `sort_order` (`validity_minutes`, `funnel_step`, `os_code`…) | 3NF: vlastnost kódu patří do číselníku |
| 2 | Doplnit do seznamu číselníků (odd. 4.5) číselníky z oddílu 2.8 | sjednocení kódů v Azure SQL |
| 3 | Odd. 8: test časové zóny podle hodiny 02:xx nepoužívat; Fabric SQL a Azure SQL převádět stejně | test u Azure SQL nerozhodne, rozdílný převod posune otázku 11 o 1–2 h |
| 4 | Odd. 7: `PERSON_CRM_ID` nebrat jako interní identifikátor, vede přímo k osobě | vazbu nese mapovací tabulka, čitelné ID v Silver není potřeba |
| 5 | DQ pravidla: opakovaně zaslaný prodej, datum 1970-01-01, testovací transakce, cena 100× vyšší, dvojí aktivace | jinak dvojí započtení, chybné zpoždění zápisu a tržby |
| 6 | Zvážit pravidlo `free_text_pii` i pro text recenzí | text může obsahovat osobní údaje |

## 8. Otevřené body (k ověření)

1. Časová zóna Azure SQL: potvrdit s lektory a sjednotit převod s Fabric SQL (ot. 10, 11, 15).
2. Čas storna zdroj nemá: souhlasí guilda, že CANCELLED = jízdenka nikdy neplatila? Jak naložit s REFUNDED bez REFUND_REQUESTED? (ot. 11)
3. Načítá Bronze APP_USER pokaždé celý? Bez toho nejde SCD2 (ot. 13).
4. Čistý výnos: platí `NET_REVENUE_AMOUNT`, nebo výpočet podle stavu? (squad 4)
5. Definice „aktivní uživatel“, „pravidelně kupuje“ a „nový uživatel“ (squad 4).
6. Kampaň vidíme jen u relací spuštěných z kampaně, `sent_count` je za zařízení. Konverze je dolní odhad (ot. 13).
7. Mapování `PAYMENT_METHOD` (Hotovost / Karta / Mobil) na `silver_ref_payment_method` squadu 1, hlavně hodnota „Mobil“.
8. Stačí překryv okna přírůstků, když `UPDATED_AT` přichází až 7 dní po `CREATED_AT`? (ot. 10, Bronze)

## 9. Požadavky na ostatní squady a Bronze

**Squad 1:**
- `person_sk` v `silver_cestujici` jako cíl mapovací tabulky;
- `inspected_at` v UTC, výsledek a časy reklamace, `surcharge_tariff_code`, `payment_effective_at`, `step_order`;
- sdílený `silver_ref_payment_method` rozšířit o hodnoty z TICKET_SALE (bod 8.7);
- pravidlo T16 (pozdní zápis prodejů) počítat nad `silver_ticket_sale` po deduplikaci podle `TICKET_SALE_ID`;
- DQ varování ze `silver_map_passenger_to_app_user`, `silver_ticket_sale`, `silver_app_session` a `silver_app_event` jdou do `meta_dq_*` (ot. 14).

**Squad 4:** definice z oddílu 5.

**Bronze:**
- APP_USER načítat pokaždé celý (malá tabulka, nemá `UPDATED_AT`), jinak nejde SCD2 *(nový)*;
- překryv přírůstků TICKET_SALE aspoň 7 dní *(nový, k ověření po prvních přírůstcích)*;
- osobní údaje v APP_USER (jméno, e-mail, datum narození, `PERSON_CRM_ID`) beze změny, s omezeným přístupem *(nový)*.
