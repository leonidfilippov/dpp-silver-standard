# Návrh Silver modelu – squad 3: doprava, prostorové a časové souvislosti

**Tým 13 · otázky 1, 2, 3, 4, 16 · verze 0.3 (návrh) · 7. 12. 2026**

Navazuje na [standard Silver guildy](https://github.com/leonidfilippov/dpp-silver-standard) (verze 0.1), na
[soubor business otázek](https://github.com/leonidfilippov/dpp-silver-standard/blob/main/05-business-otazky-final.md)
a na návrh squadu 1 (`silver_squad1_kontroly_pohledavky.md`).
Názvy tabulek a sloupců, technické sloupce, převod časů a pseudonymizace se řídí standardem, tady je neopakujeme.

Počty v dokumentu jsme ověřili dotazy nad naším Bronze (SQL analytics endpoint). Údaje o GTFS jsme navíc
ověřili nad lokální kopií GTFS PID ze stejného dne jako snímek v Bronze (1. 12. 2026, 865 linek). Jen lokální kopie
obsahuje rozšíření `route_stops.txt`, v Bronze není. Hranice MČ [D] v Bronze zatím nejsou. Údaje o nich vycházejí
z ručně stažené ukázky souboru (oddíl 2.10).
Co ověřené není, je označeno _(k ověření)_.

Zdroje značíme stejně jako soubor business otázek: **[F]** Fabric SQL `SQL_4IT433`, **[A]** Azure SQL `sqdb4it433`,
**[G]** PID GTFS, **[P]** seznam zastávek PID, **[D]** hranice MČ (`opendata.praha.eu`), **[W]** Open-Meteo,
**[H]** Nager.Date, **[C]** ČSÚ.

## 1. Přehled tabulek

| #   | Tabulka                                                                                                                                                                                                                            | Grain (1 řádek =)                               | Business key                                                   | Zdroj v Bronze                                                                                   | SCD2 | Core / optional |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---- | --------------- |
| 1   | `silver_gtfs_route_hist`                                                                                                                                                                                                           | linka GTFS ve verzi                             | `route_id` + `_valid_from`                                     | [G] routes                                                                                       | ano  | core            |
| 2   | `silver_gtfs_agency_hist`                                                                                                                                                                                                          | organizátor (agency) ve verzi                   | `agency_id` + `_valid_from`                                    | [G] agency                                                                                       | ano  | optional (1)    |
| 3   | `silver_gtfs_sub_agency_hist`                                                                                                                                                                                                      | dopravce ve verzi                               | `sub_agency_id` + `_valid_from`                                | [G] route_sub_agencies                                                                           | ano  | optional (1)    |
| 4   | `silver_gtfs_route_sub_agency_hist`                                                                                                                                                                                                | dvojice linka × dopravce ve verzi               | `route_id` + `sub_agency_id` + `_valid_from`                   | [G] route_sub_agencies                                                                           | ano  | optional (1)    |
| 5   | `silver_gtfs_stop_hist`                                                                                                                                                                                                            | zastávka / nástupiště GTFS ve verzi             | `stop_id` + `_valid_from`                                      | [G] stops                                                                                        | ano  | core            |
| 6   | `silver_pid_stop_group_hist`                                                                                                                                                                                                       | uzel (skupina zastávek stejného jména) ve verzi | `node_id` + `_valid_from`                                      | [P] `bronze_pid_stops`                                                                           | ano  | core            |
| 7   | `silver_pid_stop_hist`                                                                                                                                                                                                             | nástupiště ze seznamu PID ve verzi              | `pid_stop_id` + `_valid_from`                                  | [P] `bronze_pid_stops`                                                                           | ano  | core            |
| 7a  | `silver_pid_stop_gtfs_id_hist`                                                                                                                                                                                                     | dvojice nástupiště PID × zastávka GTFS ve verzi | `pid_stop_id` + `gtfs_stop_id` + `_valid_from`                 | [P] `bronze_pid_stops`                                                                           | ano  | core            |
| 8   | `silver_pid_stop_zone_hist`                                                                                                                                                                                                        | dvojice nástupiště × tarifní pásmo ve verzi     | `pid_stop_id` + `zone_code` + `_valid_from`                    | [P] `bronze_pid_stops`                                                                           | ano  | optional (2)    |
| 9   | `silver_pid_stop_line_hist`                                                                                                                                                                                                        | dvojice nástupiště × linka ve verzi             | `pid_stop_id` + `line_code` + `_valid_from`                    | [P] `bronze_pid_stops`                                                                           | ano  | optional (2)    |
| 10  | `silver_ref_city_district`                                                                                                                                                                                                         | městská část                                    | `code` (`kod_mc`)                                              | [D] hranice MČ (GeoJSON)                                                                         | ne   | optional (2)    |
| 11  | `silver_map_stop_group_to_city_district`                                                                                                                                                                                           | dvojice uzel → MČ                               | `node_id`                                                      | odvozeno z [P] + [D]                                                                             | ne   | optional (2)    |
| 12  | `silver_ref_line`                                                                                                                                                                                                                  | linka v interních datech DPP                    | `code`                                                         | odvozeno z [F] PREPRAVNI_KONTROLA, PODNET_CESTUJICIHO + [A] TICKET_SALE                          | ne   | core            |
| 13  | `silver_map_internal_line_to_gtfs_route`                                                                                                                                                                                           | dvojice interní linka → linka GTFS              | `line_code`                                                    | odvozeno z `silver_ref_line` + [G] routes                                                        | ne   | core            |
| 14  | `silver_map_internal_stop_to_gtfs_stop`                                                                                                                                                                                            | dvojice interní zastávka → uzel PID / GTFS      | `internal_stop_key` + `internal_key_type`                      | odvozeno z [F] PREPRAVNI_KONTROLA, PODNET_CESTUJICIHO + [A] TICKET_SALE + [P] `bronze_pid_stops` | ne   | core            |
| 15  | `silver_podnet_cestujiciho`                                                                                                                                                                                                        | podnět cestujícího                              | `submission_sk` (`submission_id`)                              | [F] PODNET_CESTUJICIHO                                                                           | ne   | optional (16)   |
| 16  | `silver_openmeteo_weather`                                                                                                                                                                                                         | hodina počasí v jednom bodě                     | `weather_at` + `latitude` + `longitude`                        | [W] Open-Meteo                                                                                   | ne   | optional (3)    |
| 17  | `silver_ref_holiday`                                                                                                                                                                                                               | státní svátek ČR                                | `holiday_date`                                                 | [H] Nager.Date                                                                                   | ne   | optional (4)    |
| 18  | `silver_csu_ubytovani_turismus`                                                                                                                                                                                                    | ukazatel × rok × územní celek × rezidence       | `ukazatel` + `roky` + `cr_reg_soudrznosti_kraje` + `rezidence` | [C] ČSÚ (ubytování)                                                                              | ne   | optional (4)    |
| 18a | `silver_ref_csu_indicator`                                                                                                                                                                                                         | ukazatel ČSÚ                                    | `code` (`ukazatel`)                                            | odvozeno z [C] ČSÚ (ubytování)                                                                   | ne   | optional (4)    |
| 19  | `silver_csu_obyvatelstvo`                                                                                                                                                                                                          | počet obyvatel MČ v roce                        | `city_district_code` + `rok`                                   | [C] ČSÚ (obyvatelstvo)                                                                           | ne   | optional (2)    |
| 20  | `silver_ref_transport_mode`                                                                                                                                                                                                        | druh dopravy                                    | `code`                                                         | odvozeno (číselník)                                                                              | ne   | core            |
| 21  | `silver_ref_tariff_zone`                                                                                                                                                                                                           | tarifní pásmo PID                               | `code`                                                         | odvozeno z [P] `bronze_pid_stops`                                                                | ne   | optional (2)    |
| 22  | `silver_ref_country`                                                                                                                                                                                                               | země (ISO 3166-1 alpha-2)                       | `code`                                                         | odvozeno z [F] CESTUJICI                                                                         | ne   | optional (4)    |
| 23  | `silver_ref_weather_code`                                                                                                                                                                                                          | kód počasí WMO                                  | `code`                                                         | odvozeno z [W] Open-Meteo                                                                        | ne   | optional (3)    |
| 24  | `silver_ref_submission_category`, `silver_ref_submission_subcategory`, `silver_ref_submission_type`, `silver_ref_submission_status`, `silver_ref_resolution_type`, `silver_ref_submission_channel`, `silver_ref_stop_match_status` | hodnoty podnětu                                 | `code`                                                         | odvozeno z [F] PODNET_CESTUJICIHO                                                                | ne   | optional (16)   |

Řádek 24 sdružuje víc číselníků. Každý je samostatná tabulka se stejnými atributy: grain = jedna hodnota kódu,
business key `code`, zdroj odvozený z hodnot sloupce v Bronze, bez SCD2, `optional (16)`.

**Proč SCD2 jen u GTFS a seznamu zastávek:** Standard (oddíl 6) historizuje linky, dopravce a zastávky. Platnost
verze se odvozuje z `_snapshot_date` (GTFS), u seznamu zastávek z `generatedAt` v JSON (`2026-12-01T04:11:58`,
v `bronze_pid_stops` je zatím 1 řádek). Do druhého stažení GTFS (14.–20. 12., harmonogram) má každá `_hist`
tabulka jedinou verzi. Ostatní zdroje se stahují jednou nebo jsou to neměnná historická data (počasí, svátky, ČSÚ).
Mají proto jedinou verzi.

**Omezení historie GTFS:** První snímek GTFS je z 1. 12. 2026. Kontroly jsou z období 28. 10. 2024 – 1. 11. 2026
a prodeje z 1. 1. – 1. 8. 2026. Verze linek a zastávek k datu kontroly proto **nemáme**. Všechna data mapujeme na
první dostupnou verzi: událost před `_valid_from` první verze se spojí s první verzí. Rozdíl zapíšeme jako omezení
(viz linka 119, oddíl 2.13).

### Které otázky naše tabulky používají (podle souboru business otázek)

| Zdroj                                               | Otázky                  | Tabulka v Silver                                                                                                                               |
| --------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [G] routes, route_sub_agencies, agency              | 1, 7, 16                | `silver_gtfs_route_hist`, `silver_gtfs_sub_agency_hist`, `silver_gtfs_route_sub_agency_hist`, `silver_gtfs_agency_hist`                        |
| [G] stops                                           | 1, 2, 7                 | `silver_gtfs_stop_hist`                                                                                                                        |
| [P] seznam zastávek                                 | 1, 2, 7                 | `silver_pid_stop_group_hist`, `silver_pid_stop_hist`, `silver_pid_stop_gtfs_id_hist`, `silver_pid_stop_zone_hist`, `silver_pid_stop_line_hist` |
| [D] hranice MČ                                      | 2                       | `silver_ref_city_district`, `silver_map_stop_group_to_city_district`                                                                           |
| [F] + [A] `LINE_ID`, `STOP_ID`, `STATION_STOP_NAME` | 1, 2, 7, 16             | `silver_ref_line`, `silver_map_internal_line_to_gtfs_route`, `silver_map_internal_stop_to_gtfs_stop`                                           |
| [F] PODNET_CESTUJICIHO                              | 16                      | `silver_podnet_cestujiciho` + číselníky                                                                                                        |
| [W] Open-Meteo                                      | 3                       | `silver_openmeteo_weather`, `silver_ref_weather_code`                                                                                          |
| [H] Nager.Date                                      | 4, 5, 8 _(volitelně 1)_ | `silver_ref_holiday`                                                                                                                           |
| [C] ČSÚ                                             | 2, 4                    | `silver_csu_ubytovani_turismus`, `silver_ref_csu_indicator`, `silver_csu_obyvatelstvo`                                                         |

### Tabulky z jiných domén (uvádíme jen název a vazbu)

Názvy přebíráme z návrhu squadu 1 a ze standardu. `silver_ticket_sale` a `silver_ref_sales_channel` jsou názvy
podle standardu _(k ověření se squadem 2)_.

| Tabulka                                                                 | Squad      | Vazba na náš model                                                                                                                                                                                                                                                                                              | Otázky     |
| ----------------------------------------------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `silver_prepravni_kontrola`                                             | 1          | `station_stop_name` → `silver_map_internal_stop_to_gtfs_stop` (`internal_key_type = STOP_NAME`); `line_id` → `silver_ref_line`; `transport_mode` → `silver_ref_transport_mode`; `inspected_local_date` → `silver_ref_holiday`                                                                                   | 1, 2, 4, 7 |
| `silver_cestujici`                                                      | 1          | `registration_country` → `silver_ref_country`                                                                                                                                                                                                                                                                   | 4          |
| `silver_claim_reklamace_pokuty`                                         | 1          | přes `silver_prepravni_kontrola` (linka, měsíc) – jen agregovaně, podnět nemá vazbu na kontrolu                                                                                                                                                                                                                 | 16         |
| `silver_ticket_sale`                                                    | 2          | `line_id` → `silver_ref_line`; `stop_id` → `silver_map_internal_stop_to_gtfs_stop` (`internal_key_type = STOP_ID`); `sale_local_date`, `sale_local_hour` → `silver_openmeteo_weather`, `silver_ref_holiday`; `sales_channel` → `silver_ref_sales_channel`; `ticket_type` → `silver_ref_ticket_type` (24h / 72h) | 1, 3, 4    |
| `silver_ref_sales_channel`                                              | 2          | kanál prodeje (`MOBILE_APP`, `SMS`, `TICKET_MACHINE`, `VEHICLE_TERMINAL`, `SALES_POINT`)                                                                                                                                                                                                                        | 1, 3       |
| `silver_ref_ticket_type`                                                | 2          | typ jízdenky (`30_MIN`, `90_MIN`, `24_HOUR`, `72_HOUR`)                                                                                                                                                                                                                                                         | 4          |
| `meta_dq_rule`, `meta_dq_result`, `meta_dq_issue`, `meta_dq_quarantine` | 1 / guilda | naše DQ pravidla (oddíl 5)                                                                                                                                                                                                                                                                                      | 14         |

## 2. Tabulky podrobně

Vynecháváme povinné technické sloupce (`_source`, `_run_id`, `_ingested_at`, `_dq_issues`, u `_hist` navíc
`_valid_from`, `_valid_to`, `_is_current`) a sloupce převzaté ze zdroje beze změny. Uvádíme jen klíče, vazby,
odvozené sloupce a to, co je pro otázky podstatné. Všechny sloupce GTFS jsou v Bronze `varchar`, proto je Silver
přetypuje (souřadnice na `decimal(9,6)`, příznaky `is_night`, `is_regional`, `is_substitute_transport` na `boolean`).

### 2.1 `silver_gtfs_route_hist` · core

- **Klíč:** `route_id` + `_valid_from`. **FK:** `agency_id` → `silver_gtfs_agency_hist`, `transport_mode` →
  `silver_ref_transport_mode` (z `route_type`, původní hodnota v `route_type_raw`).
- **Sloupce pro otázky:** `route_short_name` (číslo linky, přes ně se páruje interní `LINE_ID`), `route_long_name`,
  `is_night`, `is_regional`, `is_substitute_transport`.
- 865 linek. `route_short_name` není unikátní: 15 hodnot se opakuje (např. `S2`, `MHD 1`, `630`). Žádná z linek
  z interních dat mezi nimi není.
- Změna verze se pozná porovnáním hashe obchodních sloupců mezi snímky (standard, oddíl 1 bod 6).

### 2.2 `silver_gtfs_agency_hist` · optional (1)

- **Klíč:** `agency_id` + `_valid_from`. Jediný řádek: `99` Pražská integrovaná doprava (organizátor, ne dopravce).
- Tabulka je v modelu jen kvůli úplnosti GTFS. Dopravce je v tabulce 2.3.

### 2.3 `silver_gtfs_sub_agency_hist` · optional (1)

- **Klíč:** `sub_agency_id` + `_valid_from`. **Sloupce:** `sub_agency_name`.
- **3NF:** Ve zdroji `route_sub_agencies` závisí `sub_agency_name` jen na `sub_agency_id`, ne na celém klíči
  `(route_id, sub_agency_id)`. Proto ho vyčleňujeme. 41 dopravců, každé ID má právě jeden název.

### 2.4 `silver_gtfs_route_sub_agency_hist` · optional (1)

- **Klíč:** `route_id` + `sub_agency_id` + `_valid_from`. **FK:** obě vazby na tabulky 2.1 a 2.3.
- **Sloupce:** `route_licence_number`.
- Vazba linka : dopravce je M : N. 52 linek má víc dopravců (max. 3), duplicitní dvojice 0.
- Otázka „kdo linku provozoval v době kontroly“ (standard, oddíl 6, příklad s linkou 170) je řešitelná jen od
  prvního snímku GTFS, viz omezení v oddílu 1.

### 2.5 `silver_gtfs_stop_hist` · core

- **Klíč:** `stop_id` + `_valid_from`. **FK:** `parent_station` → `silver_gtfs_stop_hist.stop_id`, `asw_node_id` →
  `silver_pid_stop_group_hist.node_id`. Číslování sedí: uzel `876` (Albertov) má v JSON nástupiště `876/1` s
  `gtfsIds` `U876Z1P`, tedy GTFS `asw_node_id = 876`. _(Plošnou shodu ověří DQ pravidlo `orphan_fk` po rozbalení.)_
- **Sloupce:** `stop_name`, `stop_lat`, `stop_lon`, `location_type`, `platform_code`, `asw_node_id`, `asw_stop_id`,
  `wheelchair_boarding`.
- **`zone_id` se nepřebírá.** 471 řádků má víc pásem v jedné hodnotě (`2,3`, `1,2`…), což porušuje 1NF. Stejné
  fyzické nástupiště je navíc v GTFS dvakrát s různým pásmem (např. `U462Z15P` pásmo `P` a `U462Z15` pásmo `B`).
  Pásmo proto bereme ze seznamu zastávek PID (tabulka 2.8).
- 20 005 řádků, 8 558 různých názvů, 177 názvů patří víc uzlům. Párování jen podle názvu proto nestačí (viz 2.14).

### 2.6 `silver_pid_stop_group_hist` · core

- **Klíč:** `node_id` + `_valid_from`. Uzel = skupina nástupišť stejného jména (`stopGroups` v JSON).
- **Sloupce (klíč v JSON → sloupec):** `node` → `node_id`, `name`, `uniqueName` → `unique_name`, `cis`, `avgLat` /
  `avgLon` → `avg_lat`, `avg_lon` (průměrné souřadnice uzlu, WGS84), `municipality`, `districtCode` →
  `district_code` (kód okresu, např. `AB` Praha, `KH` Kutná Hora, **ne** městská část), `mainTrafficType` →
  `main_transport_mode` → `silver_ref_transport_mode`. `idosName`, `idosCategory`, `fullName` a souřadnice S-JTSK
  (`avgJtskX`, `avgJtskY`) nejsou pro otázky potřeba _(k ověření s guildou, zda vynechat)_.
- Bronze ukládá celou odpověď jako jeden text `payload` (1 řádek, 10 681 825 znaků, `dataFormatVersion` 3). Silver ho
  rozbalí na tabulky 2.6–2.9 (3NF: uzel → nástupiště → pásma, linky, GTFS ID). Seznam obsahuje celé PID včetně
  středních Čech. Uzly v Praze se odfiltrují až v dotazu (`municipality = 'Praha'` nebo pásmo `P`).

### 2.7 `silver_pid_stop_hist` · core

- **Klíč:** `pid_stop_id` + `_valid_from`. `id` má tvar `uzel/sloupek` (`876/1`). **FK:** `node_id` →
  `silver_pid_stop_group_hist`.
- **Sloupce:** `platform`, `alt_idos_name`, `lat`, `lon`, `main_transport_mode`, `wheelchair_access` (`possible`,
  `unknown`… _(úplný seznam k ověření)_).

### 2.7a `silver_pid_stop_gtfs_id_hist` · core

- **Klíč:** `pid_stop_id` + `gtfs_stop_id` + `_valid_from`. **FK:** `gtfs_stop_id` → `silver_gtfs_stop_hist`.
- `gtfsIds` je v JSON pole (1NF → vazební tabulka). Více ID má nejspíš nástupiště s dvojím pásmem (v GTFS
  `U462Z15P` a `U462Z15`) _(k ověření)_.
- Jde o mapování, které dodává sám zdroj PID. Proto ho nevedeme jako `silver_map_*`.

### 2.8 `silver_pid_stop_zone_hist` · optional (2)

- **Klíč:** `pid_stop_id` + `zone_code` + `_valid_from`. **FK:** `zone_code` → `silver_ref_tariff_zone`.
- `zone` je v JSON text (`"P"`, `"8"`). Pokud obsahuje víc pásem oddělených čárkou jako GTFS (`2,3`), rozdělí se na
  řádky _(výskyt v JSON k ověření po rozbalení)_.
- **Pásmo uzlu pro otázku 2:** Uzel může mít nástupiště v různých pásmech (např. Nádraží Veleslavín má nástupiště
  v pásmech `P` i `B`, Háje `P` a `0`). Pravidlo, které pásmo platí pro kontrolu, určí squad 4. Návrh: pásmo
  nástupišť druhu dopravy, ve kterém kontrola proběhla, jinak `P` _(k ověření)_.

### 2.9 `silver_pid_stop_line_hist` · optional (2)

- **Klíč:** `pid_stop_id` + `line_code` + `_valid_from`. `line_code` **není** FK na `silver_ref_line`: ten obsahuje
  jen 16 linek z interních dat, seznam PID všechny linky PID. Spojení s interní linkou je rovností kódu.
- `lines[].name` je číslo linky (`2`, `741`), stejný tvar jako GTFS `route_short_name`. `lines[].id` je číselné ID
  linky _(jeho vztah k `route_id` a hodnoty u metra k ověření)_.
- **Sloupce:** `pid_line_id`, `transport_mode` (z `type`: `tram`, `bus`…) → `silver_ref_transport_mode`, `is_night`
  (z `isNight`, chybí = `false`).
- Linka je v `lines` jednou pro každý směr (`direction`, `direction2`), např. 741 na nástupišti `7288/1` dvakrát.
  Směr pro otázky nepotřebujeme. Silver ukládá dvojici nástupiště × linka jednou (deduplikace), směr vynechává.
- Slouží pro otázku 2 (počet linek v oblasti) a pro pravidlo squadu 1 `X01` (linka kontroly zastávkou neprojíždí).
- GTFS `route_stops.txt` (rozšíření PID se stejnou informací) v Bronze není. `stop_times` podle souboru otázek
  nepoužíváme.

### 2.10 `silver_ref_city_district` · optional (2)

- **Klíč:** `code = kod_mc` (šestimístný kód, např. `538531`). **Sloupce:** `name` (`nazev_mc`, „Praha-Nedvězí“),
  `short_name` (`nazev_1`, „Nedvězí“), `geometry_wkt` (hranice jako text WKT).
- **Hranice MČ zatím v Bronze nejsou.** Struktura je ověřená nad ukázkou souboru staženého ručně z otevřených dat
  Prahy. **Požadavek na Bronze:** nahrát GeoJSON jednorázově do sekce `Files` týmového lakehouse, obdobně jako
  Golemio (`Files/bronze/golemio`). Navržená cesta je `Files/bronze/mestske_casti/` _(název složky k ověření s
  ingestem)_. Záznam stažení patří do `meta_ingest_log` a licence a odkaz na dataset do `README` (pravidla zadání)
  _(URL datasetu k doplnění)_.
- Poskytovatel HMP-IPR, geometrie `MultiPolygon` ve WGS84 (stejný systém jako souřadnice zastávek, převod není
  potřeba).
- Nepřebíráme `objectid`, `globalid`, `poskyt`, `id_poskyt` (technické údaje poskytovatele), ani `shape_Area` a
  `shape_Length`, které jsou ve stupních. `kod_mo` a `kod_so` jsou u ukázkových MČ prázdné _(k ověření)_.
- Počet MČ v souboru _(k ověření, Praha má 57 MČ)_.
- Spojení s ČSÚ (`praha_spravni_obvody_a_mestske_casti_mestsky_obvod_cast`) _(klíč k ověření: kód, nebo název
  `nazev_mc`)_.

### 2.11 `silver_map_stop_group_to_city_district` · optional (2)

- **Klíč:** `node_id`. **Sloupce:** `city_district_code` → `silver_ref_city_district`, `match_method`
  (`POINT_IN_POLYGON`), `match_status` (`matched` / `unmatched` pro uzly mimo Prahu, `ambiguous` pro bod na hranici).
- Počítá se z `avg_lat`, `avg_lon` uzlu prostorovým průnikem (`duckdb`, rozšíření `spatial`). Uzel je v jedné MČ,
  i když jeho nástupiště leží na hranici dvou MČ _(k ověření, zda pro otázku 2 stačí)_.

### 2.12 `silver_ref_line` · core

- **Klíč:** `code` = normalizované číslo linky (`A`, `22`, `177`). **Sloupce:** `name`, `sort_order`,
  `transport_mode` → `silver_ref_transport_mode`.
- Zdroj hodnot: `LINE_ID` v `PREPRAVNI_KONTROLA`, `TICKET_SALE` a `PODNET_CESTUJICIHO`.
- **Normalizace:** trim, velká písmena, odstranění úvodních nul u číselné linky. V prodejích je 7 hodnot s nulami
  navíc (`022`, `009`, `059`, `017`, `001`, `026`, `058`), celkem 2 212 řádků. Původní hodnota zůstane v
  `line_id_raw` a vznikne DQ varování `S01`.
- Linky v datech:

| Zdroj                            | Linky                                                                           | Pozn.                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| kontroly                         | 13: metro A, B, C · tram 1, 2, 9, 17, 22 · trolejbus 58, 59 · bus 119, 136, 177 | `TRANSPORT_MODE` česky (`Metro`, `Tramvaj`, `Trolejbus`, `Autobus`)      |
| prodeje (jen `VEHICLE_TERMINAL`) | 13 po normalizaci: 1, 2, 9, 17, 22, 26, 58, 59, 100, 119, 136, 148, 177         | metro nemá terminál ve voze                                              |
| podněty                          | 14: A, B, C, 9, 17, 22, 26, 58, 59, 100, 119, 136, 148, 177                     | `LINE_REPORTED` je volný text („bus 119“), `LINE_ID` je už normalizovaný |

### 2.13 `silver_map_internal_line_to_gtfs_route` · core

- **Klíč:** `line_code` → `silver_ref_line`. **Sloupce:** `route_id` → `silver_gtfs_route_hist`, `match_method`
  (`ROUTE_SHORT_NAME` = shoda čísla linky a druhu dopravy), `match_status`.
- Sjednocení všech tří zdrojů dává 16 linek. 15 z nich se páruje jednoznačně (`A` → `L991`, `B` → `L992`, `C` →
  `L993`, ostatní `L<číslo>`). Druh dopravy sedí (trolejbus 58 a 59 = `route_type` 11).
- **Linka 119 v GTFS není** (snímek 2026-12-01). V kontrolách i prodejích je jako autobus. Historický snímek nemáme,
  takže zůstane `unmatched`. Výsledky otázek 1 a 7 pro ni ukážeme podle interního čísla linky, bez dopravce a bez
  atributů GTFS.
- Klíč je interní linka (ne linka × verze), protože GTFS `route_id` je napříč verzemi stálý. Atributy linky k datu
  události se berou z `silver_gtfs_route_hist` podle `_valid_from` / `_valid_to`. Událost starší než první verze se
  spojí s první verzí (oddíl 1, omezení historie).

### 2.14 `silver_map_internal_stop_to_gtfs_stop` · core

Název podle standardu (oddíl 2). Cílem je **uzel** (`node_id` = GTFS `asw_node_id`), ne nástupiště, protože interní
data nástupiště neuvádějí. Tím odpovídáme na otevřený bod 6 squadu 1: souřadnice kontroly = průměrné souřadnice
uzlu.

- **Klíč:** `internal_stop_key` + `internal_key_type`. Interní data mají dva druhy identifikace zastávky:

| `internal_key_type` | Zdroj                        | Hodnota                   | Metoda párování                                                                                                                                                |
| ------------------- | ---------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `STOP_NAME`         | kontroly `STATION_STOP_NAME` | text, 57 hodnot           | přesný název → `silver_pid_stop_group_hist.name`; při víc uzlech se zúží podle `municipality = 'Praha'` (2.6), případně pásma `P` (2.8) a linek kontroly (2.9) |
| `STOP_ID`           | prodeje, podněty `STOP_ID`   | interní kód `STOP_xxxxxx` | přes podněty: `STOP_REPORTED` u řádků se `STOP_MATCH_STATUS = EXACT_MATCH` dává název zastávky, ten se páruje jako `STOP_NAME`                                 |

- **Sloupce:** `node_id`, `match_method` (`EXACT_NAME`, `EXACT_NAME_MUNICIPALITY`, `EXACT_NAME_ZONE_LINE`, `VIA_SUBMISSION_EXACT`),
  `match_status` (`matched` / `ambiguous` / `unmatched`), `stop_name_resolved`.
- **Ověřené:** Všech 57 názvů z kontrol je v seznamu zastávek PID (squad 1) i v GTFS `stop_name`. 56 patří jednomu
  uzlu, **Háje** dvěma (uzel `286` v Praze a `9658` v pásmu 7). Rozliší je `municipality = 'Praha'`, pásmo `P` a
  linky `C` a `136`.
- **Ověřené v datech:** Všech 122 `STOP_ID` z podnětů se vyskytuje i v prodejích. Prodeje mají po normalizaci 130
  různých `STOP_ID` (116 u automatů, 109 u terminálů). 109 z nich má v podnětech řádek `EXACT_MATCH` s jediným
  názvem (0 nejednoznačných). 21 `STOP_ID` (16 %) zůstane `unmatched`. Jeden `STOP_ID` může mít v podnětech víc
  variant názvu (`STOP_000007`: „Nádraí Veleslavín“ `FUZZY`, „Nádraží Veleslavín“ `EXACT`). Bereme jen `EXACT`.
  `FUZZY` a `MANUAL` nepoužíváme, protože standard (oddíl 4) nepřipouští odhad.
- Mapování `STOP_ID` obsahuje všech 130 kódů z prodejů. 122 kódů z podnětů je jejich podmnožina, takže podnět i
  prodej používají stejné řádky mapování.
- Zda 109 názvů získaných přes podněty najde uzel PID, ověří až běh Silver _(k ověření)_.
- Tím se propojí i kontrola s prodejem na úrovni zastávky: oba se mapují na stejný `node_id`.
- `STOP_ID` se před párováním ořízne a převede na velká písmena (171 prodejů má tvar `stop_000012`, squad 1).
- U terminálů ve voze má každé zařízení víc zastávek (1 860 z 1 860), to je očekávané. U automatů má víc zastávek
  9 z 351 zařízení. Automat stojí na místě, proto jde o kandidáta na DQ pravidlo `S03`.

### 2.15 `silver_podnet_cestujiciho` · optional (16)

- **Klíč:** `submission_sk`, byznys `submission_id`. 809 podnětů, podané 1. 1. – 31. 10. 2026.
- **FK:** `line_id` → `silver_ref_line` (vyplněno u 809 / 809), `stop_id` → `silver_map_internal_stop_to_gtfs_stop`,
  `transport_mode` → `silver_ref_transport_mode`, `subcategory` → `silver_ref_submission_subcategory`, `status`,
  `resolution_type`, `submission_type`, `submission_channel`, `stop_match_status` → číselníky.
- **Ze zdroje:** `line_reported`, `stop_reported` (volný text cestujícího, ponechán kvůli auditu párování),
  `submission_text` maskovaný podle standardu (`free_text_pii`).
- Bez `first_name`, `last_name`, `contact_email` (standard, oddíl 7). Místo e-mailu `email_key`.
- **Odvozené:** `submitted_at`, `resolved_at` (UTC z `Europe/Prague`), `submitted_local_date`, `incident_at` (UTC,
  složeno z `INCIDENT_DATE` + `INCIDENT_TIME` jako u kontroly, standard oddíl 3 bod 4), `incident_local_date`,
  `incident_local_hour`.
- **3NF poznámka:** `category` je odvoditelná ze `subcategory` (každá z 38 podkategorií patří právě jedné z 11
  kategorií), proto se v Silver bere přes `silver_ref_submission_subcategory.category_code` a soulad zdrojového
  sloupce hlídá pravidlo `P05`. Stejně tak `is_resolved` je v `silver_ref_submission_status.is_final` a
  `resolution_hours` (`resolved_at − submitted_at`) se počítá v dotazu / pohledu.
- Typy: `COMPLAINT` 532, `SUGGESTION` 154, `QUESTION` 64, `PRAISE` 59. Stavy: `RESOLVED` 650,
  `CLOSED_WITHOUT_ACTION` 55, `IN_REVIEW` 77, `RECEIVED` 27. `RESOLVED_AT` chybí právě u 104 nevyřízených
  (`IN_REVIEW` + `RECEIVED`).
- Párování zastávky ve zdroji (`STOP_MATCH_STATUS`): `EXACT_MATCH` 388, `FUZZY_MATCH` 194, `MANUAL_MATCH` 44,
  `UNMATCHED` 50, `NOT_PROVIDED` 133. `STOP_ID` je vyplněné jen u prvních tří.
- **169 podnětů má incident později než podání** (`INCIDENT_DATE + INCIDENT_TIME > SUBMITTED_AT`, obojí místní čas).
  Pravidlo `P01`, `incident_at` zůstává (nejde o budoucnost vůči běhu, jen o rozpor).
- Vazba na kontrolu nebo reklamaci ve zdroji není (žádné `CASE_ID` ani `INSPECTOR_SK`). Viz otázka 16.

### 2.16 `silver_openmeteo_weather` · optional (3)

- **Klíč:** `weather_at` (UTC, z `time`) + `latitude` (`decimal(9,6)`) + `longitude` (`decimal(9,6)`). **Odvozené:**
  `weather_local_date`, `weather_local_hour`.
- **Ze zdroje:** `temperature_2m`, `precipitation`, `rain`, `snowfall`, `wind_speed_10m`, `cloud_cover`,
  `weather_code` → `silver_ref_weather_code`.
- V Bronze je 8 064 hodin od `2026-01-01T00:00` do `2026-12-02T23:00` (text ISO bez zóny):
  - 8 016 řádků má `timezone = GMT` (historický archiv), každá hodina jednou.
  - 48 řádků (`2026-11-30T00:00` – `2026-12-01T23:00`) má `timezone` `NULL`. Nejspíš jde o denní načtení.
  - 8 016 + 48 = 8 064 = počet hodin v rozsahu. Rozsah je bez mezer, pokud se skupiny nepřekrývají _(překryv k
    ověření)_.
- **Převod:** `GMT = UTC`. U řádků s `NULL` zónou zónu nepředpokládáme. `weather_at` je součást klíče, bez zóny je
  nepřevoditelná povinná hodnota, a řádek proto jde do karantény (standard, oddíl 5, pravidlo `W02`). Do Silver se
  vrátí po doplnění zóny v `meta_source_config` (standard, oddíl 3: API, kde zónu určuje požadavek) _(parametr
  požadavku denního načítání k ověření u ingestu)_.
- Při dalších denních načteních může být tatáž hodina v Bronze víckrát. Deduplikace podle klíče, platí pozdější
  `_ingested_at` (standard, oddíl 4 bod 3). Pro otázku 3 stačí okno prodejů 1. 1. – 1. 8. 2026.
- Kategorie počasí (déšť > 1 mm/h, mráz < 0 °C, horko > 30 °C) jsou business definice (squad 4). Počítají se v
  dotazu nebo pohledu, prahy patří do konfigurace, ne do Silver tabulky.

### 2.17 `silver_ref_holiday` · optional (4)

- **Klíč:** `holiday_date`. **Sloupce:** `local_name`, `name`, `is_fixed`, `is_global`, `holiday_types`.
- `counties` a `types` jsou ve zdroji seznamy _(formát k ověření)_. Pro ČR očekáváme `counties` prázdné. Pokud
  `types` obsahuje víc hodnot, vznikne vazební tabulka (1NF).
- **Rozsah:** Bronze má roky 2026 a 2027 (po 13 svátcích). Prodeje (2026) jsou pokryté. Kontroly ale začínají 28. 10. 2024, takže pro kontroly z let 2024 a 2025 svátky **chybí**. Návrh: požádat ingest o jednorázové stažení
  Nager.Date pro 2024 a 2025, jinak otázku 4 nad kontrolami omezit na rok 2026 _(rozhodnutí k ověření)_.
- Víkend a pracovní den se nepočítají do tabulky. Jsou to funkce data (3NF). Kalendář s příznaky může vzniknout
  jako pohled.

### 2.18 `silver_csu_ubytovani_turismus` · optional (4)

- **Klíč:** `ukazatel` + `roky` + `cr_reg_soudrznosti_kraje` + `rezidence` (názvy zdroje beze změny, standard
  oddíl 2). `cr_reg_soudrznosti_kraje` obsahuje kraje i Česko, jde tedy o územní celek. **Sloupce:** `hodnota`
  (`decimal`). **FK:** `ukazatel` → `silver_ref_csu_indicator`.
- Hodnoty: `ukazatel` Počet hostů / Počet přenocování, `roky` **jen 2025**, `rezidence` Celkem / Rezidenti /
  Nerezidenti, `cr_reg_soudrznosti_kraje` 14 krajů + Česko.
- **Data jsou roční a za rok 2025.** Neodpovídají žádnému měsíci ani roku prodejů (2026). Měsíční korelace
  turistického indexu s ČSÚ, kterou předpokládá rozšíření otázky 4, **s tímto Bronze nejde**. Otázka se zúží, viz
  oddíl 4. Pro měsíční srovnání by ingest musel stáhnout jinou tabulku ČSÚ s měsíční řadou za 2026 _(existence
  takové řady a termín zveřejnění k ověření)_.
- Do Silver jde celá tabulka. Filtr na Hlavní město Praha patří do dotazu, srovnání s Českem je kontext.

### 2.18a `silver_ref_csu_indicator` · optional (4)

- **Klíč:** `code` (`ukazatel`). **Sloupce:** `mj_text`, `mj_symbol`, `poznamka`, `poznamka_text`.
- **3NF:** `mj_text`, `mj_symbol`, `poznamka` a `poznamka_text` závisí jen na ukazateli, proto jsou vyčleněny ze
  `silver_csu_ubytovani_turismus` _(závislost ověří DQ unikátnost kombinací po načtení)_.

### 2.19 `silver_csu_obyvatelstvo` · optional (2)

- **Klíč:** `city_district_code` + `rok`. **Sloupce:** `population`. **FK:** `city_district_code` →
  `silver_ref_city_district`.
- Zdroj je členěný podle pohlaví a pětiletých věkových skupin. Pro otázku 2 stačí součet za MČ. Řádek s prázdným
  pohlavím nebo věkovou skupinou neexistuje. Součet se proto počítá v Silver, nebo ze řádků s hodnotou typu „celkem“
  _(hodnoty `pohlavi` a `vekove_skupiny_petilete`, roky a kód MČ k ověření)_.
- **Použití:** druhý jmenovatel indexu pokrytí (kontroly na obyvatele MČ). Soubor otázek ho nepožaduje, je to
  nabídka.

### 2.20 Číselníky `silver_ref_*`

Sloupce podle standardu (`code`, `name`, `sort_order`) a navíc:

| Číselník                            | Core / optional | Doplňující sloupce | Hodnoty (ze zdroje)                                                                                                                                                                                                                            |
| ----------------------------------- | --------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `silver_ref_transport_mode`         | core            | `gtfs_route_type`  | `METRO`, `TRAM`, `TROLLEYBUS`, `BUS` (v interních datech), `RAIL`, `FERRY`, `FUNICULAR`… (GTFS). Vstupy: kontroly `Metro / Tramvaj / Trolejbus / Autobus`, podněty `METRO / TRAM / TROLLEYBUS / BUS`, GTFS `route_type` `0, 1, 2, 3, 4, 7, 11` |
| `silver_ref_tariff_zone`            | optional (2)    | `is_prague`        | `P`, `0`, `B`, `1`–… _(úplný seznam ze seznamu PID k ověření)_                                                                                                                                                                                 |
| `silver_ref_country`                | optional (4)    | `is_iso_valid`     | hodnoty `PERSON_REGISTRATION` v `CESTUJICI`: `CZ` 54 065, dál `SK`, `DE`, `RU`, `UA`… Mimo ISO 3166: `JG` (4), `JU` (1), 1× `NULL`                                                                                                             |
| `silver_ref_weather_code`           | optional (3)    | –                  | kódy WMO `0`–`99` _(použité hodnoty k ověření)_                                                                                                                                                                                                |
| `silver_ref_submission_category`    | optional (16)   | –                  | 11: `ACCESSIBILITY`, `CLEANLINESS`, `EMPLOYEE_BEHAVIOUR`, `FARE_INSPECTION`, `OTHER`, `PASSENGER_INFORMATION`, `SAFETY`, `SERVICE_OPERATION`, `STOP_STATION`, `TICKETING`, `VEHICLE_CONDITION`                                                 |
| `silver_ref_submission_subcategory` | optional (16)   | `category_code`    | 38, např. `INSPECTOR_BEHAVIOUR`, `DELAY`, `SERVICE_CANCELLED`, `MOBILE_TICKET`, `VALIDATOR`                                                                                                                                                    |
| `silver_ref_submission_type`        | optional (16)   | –                  | `COMPLAINT`, `SUGGESTION`, `QUESTION`, `PRAISE`                                                                                                                                                                                                |
| `silver_ref_submission_status`      | optional (16)   | `is_final`         | `RECEIVED`, `IN_REVIEW`, `RESOLVED`, `CLOSED_WITHOUT_ACTION`                                                                                                                                                                                   |
| `silver_ref_resolution_type`        | optional (16)   | –                  | `APOLOGY`, `CORRECTIVE_ACTION`, `DUPLICATE`, `EXPLAINED`, `FORWARDED_TO_OPERATION`, `INFORMATION_PROVIDED`, `INSUFFICIENT_INFORMATION`, `NO_ISSUE_FOUND`                                                                                       |
| `silver_ref_submission_channel`     | optional (16)   | –                  | _(hodnoty k ověření)_                                                                                                                                                                                                                          |
| `silver_ref_stop_match_status`      | optional (16)   | `has_stop_id`      | `EXACT_MATCH`, `FUZZY_MATCH`, `MANUAL_MATCH`, `UNMATCHED`, `NOT_PROVIDED`                                                                                                                                                                      |

## 3. Vazby

```mermaid
erDiagram
    silver_gtfs_agency_hist ||--o{ silver_gtfs_route_hist : "agency_id"
    silver_gtfs_route_hist ||--o{ silver_gtfs_route_sub_agency_hist : "route_id"
    silver_gtfs_sub_agency_hist ||--o{ silver_gtfs_route_sub_agency_hist : "sub_agency_id"
    silver_gtfs_route_hist ||--o{ silver_map_internal_line_to_gtfs_route : "route_id"
    silver_ref_line ||--o| silver_map_internal_line_to_gtfs_route : "line_code"
    silver_ref_line ||--o{ silver_podnet_cestujiciho : "line_id"
    silver_pid_stop_group_hist ||--|{ silver_pid_stop_hist : "node_id"
    silver_pid_stop_group_hist ||--o{ silver_gtfs_stop_hist : "asw_node_id"
    silver_pid_stop_group_hist ||--o| silver_map_stop_group_to_city_district : "node_id"
    silver_ref_city_district ||--o{ silver_map_stop_group_to_city_district : "city_district_code"
    silver_pid_stop_group_hist ||--o{ silver_map_internal_stop_to_gtfs_stop : "node_id"
    silver_pid_stop_hist ||--|{ silver_pid_stop_gtfs_id_hist : "pid_stop_id"
    silver_gtfs_stop_hist ||--o{ silver_pid_stop_gtfs_id_hist : "gtfs_stop_id"
    silver_pid_stop_hist ||--o{ silver_pid_stop_line_hist : "pid_stop_id"
    silver_pid_stop_hist ||--o{ silver_pid_stop_zone_hist : "pid_stop_id"
    silver_map_internal_stop_to_gtfs_stop ||--o{ silver_podnet_cestujiciho : "stop_id (STOP_ID)"

    silver_gtfs_agency_hist {
        string agency_id PK
        date _valid_from PK
    }
    silver_gtfs_route_hist {
        string route_id PK
        date _valid_from PK
        string route_short_name
        string transport_mode FK
    }
    silver_gtfs_sub_agency_hist {
        string sub_agency_id PK
        date _valid_from PK
    }
    silver_gtfs_route_sub_agency_hist {
        string route_id PK
        string sub_agency_id PK
        date _valid_from PK
    }
    silver_gtfs_stop_hist {
        string stop_id PK
        date _valid_from PK
        string asw_node_id FK
    }
    silver_pid_stop_group_hist {
        string node_id PK
        date _valid_from PK
        decimal avg_lat
        decimal avg_lon
    }
    silver_pid_stop_hist {
        string pid_stop_id PK
        date _valid_from PK
        string node_id FK
    }
    silver_pid_stop_gtfs_id_hist {
        string pid_stop_id PK
        string gtfs_stop_id PK
        date _valid_from PK
    }
    silver_pid_stop_line_hist {
        string pid_stop_id PK
        string line_code PK
        date _valid_from PK
    }
    silver_pid_stop_zone_hist {
        string pid_stop_id PK
        string zone_code PK
        date _valid_from PK
    }
    silver_ref_city_district {
        string code PK
        string name
    }
    silver_map_stop_group_to_city_district {
        string node_id PK
        string city_district_code FK
    }
    silver_ref_line {
        string code PK
        string transport_mode FK
    }
    silver_map_internal_line_to_gtfs_route {
        string line_code PK
        string route_id FK
        string match_status
    }
    silver_map_internal_stop_to_gtfs_stop {
        string internal_stop_key PK
        string internal_key_type PK
        string node_id FK
        string match_status
    }
    silver_podnet_cestujiciho {
        int submission_sk PK
        string submission_id
        string line_id FK
        string stop_id FK
    }
```

**Vazby na `_hist` tabulky** vedou přes byznys klíč (`route_id`, `node_id`, `stop_id`…) a platnost verze. Ke klíči se
doplní podmínka `_valid_from <= datum < _valid_to`, u současného stavu `_is_current`. Diagram ukazuje jen byznys
klíč.

Tabulky z cizích domén (`silver_prepravni_kontrola`, `silver_ticket_sale`, `silver_cestujici`) se na náš model
napojují stejně jako podnět: přes `silver_ref_line` a `silver_map_internal_stop_to_gtfs_stop`. V diagramu je kvůli
přehlednosti vynecháváme, stejně jako `silver_openmeteo_weather`, `silver_ref_holiday` a ČSÚ. Ty se nespojují
klíčem, ale časem: místní datum a hodina události = `weather_local_date` / `weather_local_hour`, resp.
`holiday_date`.

| Vazba                                      | Kardinalita                      | Ověřeno                                                                                 |
| ------------------------------------------ | -------------------------------- | --------------------------------------------------------------------------------------- |
| uzel → nástupiště PID                      | 1 : 1..N                         | struktura JSON (`stopGroups[].stops[]`)                                                 |
| nástupiště PID → zastávky GTFS (`gtfsIds`) | 1 : 1..N                         | pole v JSON, počet ID na nástupiště _(k ověření)_                                       |
| uzel → zastávky GTFS (`asw_node_id`)       | 1 : 1..N                         | ukázkově (`876` ↔ `U876Z1P`), plošně _(k ověření)_                                      |
| linka GTFS ↔ dopravce                      | M : N                            | ano, 52 linek s víc dopravci                                                            |
| interní linka → linka GTFS                 | N : 0..1                         | 15 z 16 linek, 119 chybí                                                                |
| název zastávky kontroly → uzel             | N : 0..1                         | 57 / 57 názvů existuje, 1 nejednoznačný (Háje)                                          |
| `STOP_ID` → název (přes podněty)           | N : 0..1                         | 109 ze 130 `STOP_ID` z prodejů, 0 nejednoznačných                                       |
| uzel → MČ                                  | N : 0..1                         | GeoJSON ve WGS84 s `kod_mc`; soubor zatím není v Bronze, výsledek průniku _(k ověření)_ |
| událost → hodina počasí                    | N : 1 přes místní datum a hodinu | _(k ověření: časová zóna Azure SQL, viz oddíl 4, otázka 3)_                             |

## 4. Jak model odpoví na otázky

**Společné časové okno:** Prodeje (Azure SQL) pokrývají 1. 1. – 1. 8. 2026. Kontroly 28. 10. 2024 – 1. 11. 2026
(squad 1), podněty 1. 1. – 31. 10. 2026. Otázky, které porovnávají kontroly s prodeji (1, 4), proto pracují jen v
okně **1. 1. – 31. 7. 2026 (7 celých měsíců)**. Výjimkou je srovnání s ČSÚ v otázce 4, které používá kontroly z
roku 2025. Rozšíření otázky 1 („4 z 8 měsíců“) je třeba upravit na **„4 ze 7“** _(k ověření s guildou)_.

### Otázka 1 – Hotspoty jízdy načerno · `core`

- **Tabulky:** [F] PREPRAVNI_KONTROLA · [A] TICKET_SALE · [G] routes, stops → `silver_prepravni_kontrola` (squad 1),
  `silver_ticket_sale` (squad 2), `silver_ref_line`, `silver_map_internal_line_to_gtfs_route`,
  `silver_gtfs_route_hist`, `silver_map_internal_stop_to_gtfs_stop`, `silver_pid_stop_group_hist`.
- **Čitatel:** počet kontrol podle `line_id` × `inspected_local_hour` (a × uzel).
- **Jmenovatel podle druhu dopravy** (lokace prodeje podle kanálu, shodně se squadem 1):

| Druh                 | Lokace prodeje                                                             | Jmenovatel                                 |
| -------------------- | -------------------------------------------------------------------------- | ------------------------------------------ |
| tram, trolejbus, bus | `VEHICLE_TERMINAL` má `LINE_ID` i `STOP_ID` (100 %)                        | prodeje terminálu na stejné lince × hodině |
| metro                | terminál ve voze není; `TICKET_MACHINE` má `STOP_ID` (99,5 %), `LINE_ID` 0 | prodeje automatů v uzlu × hodině           |
| celá síť             | `MOBILE_APP`, `SMS`, `SALES_POINT` nemají lokaci                           | prodeje za hodinu v celé síti              |

- **Překryv linek:** Kontroly i terminály mají linky 1, 2, 9, 17, 22, 58, 59, 119, 136, 177. Linky 26, 100 a 148
  mají prodeje, ale žádnou kontrolu (poměr 0). Metro A, B, C má kontroly, ale prodej jen přes automaty v uzlu.
- **Hotspot stabilní v čase:** stejná kombinace v top 5 % v ≥ 4 ze 7 měsíců. Pracovní den / víkend z místního data
  _(volitelně svátek ze `silver_ref_holiday`)_.
- **Dopravce linky:** `silver_gtfs_route_sub_agency_hist` (jen aktuální verze, viz omezení historie).
- **Pozor:**
  - Kontrola v datech = případ s přirážkou, ne počet zkontrolovaných cestujících. Poměr je „případy na prodanou
    jízdenku“ _(definice squad 4)_.
  - Kontrola je v místním čase Prahy. Časová zóna prodejů je nejistá (squad 1, bod 3). Nesoulad posune hodinu v
    létě o 1 _(k ověření)_.
  - Linka 119 nemá GTFS protějšek, výsledek ukážeme podle interního čísla linky.
  - Na úrovni uzlu: 21 ze 130 `STOP_ID` prodejů se na uzel nenapáruje. Jejich prodeje v jmenovateli chybí a podíl
    uvedeme ve výsledku.

### Otázka 2 – Index pokrytí kontrolami · `optional`

- **Tabulky:** [F] PREPRAVNI_KONTROLA · [P] seznam zastávek · [G] stops · [D] hranice MČ →
  `silver_prepravni_kontrola`, `silver_map_internal_stop_to_gtfs_stop`, `silver_pid_stop_group_hist`,
  `silver_pid_stop_hist`, `silver_pid_stop_zone_hist`, `silver_pid_stop_line_hist`,
  `silver_map_stop_group_to_city_district`, `silver_ref_city_district` (+ volitelně `silver_csu_obyvatelstvo`).
- **Pásmo kontroly:** kontrola → uzel → nástupiště → pásmo (pravidlo pro uzel s víc pásmy v 2.8).
- **MČ kontroly:** kontrola → uzel → `silver_map_stop_group_to_city_district`.
- **Index pokrytí:** kontroly v oblasti / počet uzlů v oblasti a / počet různých linek v oblasti
  (`silver_pid_stop_line_hist`). Varianta: / počet obyvatel MČ (ČSÚ).
- **Uzly bez kontroly:** uzly v pásmu `P` (nebo v MČ) mínus uzly z mapování kontrol. Kontroly jsou jen na 57 uzlech
  a 13 linkách, takže skoro všechny uzly vyjdou „bez kontroly“. Jmenovatel je proto rozumné omezit na uzly
  obsluhované linkami, na kterých se kontroluje _(definice squad 4)_.
- **Pozor:** Provoz měříme staticky (uzly, linky), ne počtem spojů (soubor otázek vylučuje `stop_times`).
- **Pozor:** Dokud nejsou hranice MČ v Bronze (2.10), jde odpovědět jen část o tarifních pásmech.

### Otázka 3 – Počasí a prodejní kanály · `optional`

- **Tabulky:** [A] TICKET_SALE · [W] Open-Meteo → `silver_ticket_sale`, `silver_ref_sales_channel` (squad 2),
  `silver_openmeteo_weather`, `silver_ref_weather_code`.
- **Spojení:** `sale_local_date` + `sale_local_hour` = `weather_local_date` + `weather_local_hour`. Hodinové
  zpoždění: spojení s hodinou počasí − 1.
- **Podíl kanálu:** počet prodejů kanálu / všechny prodeje v hodině. Kanály (řádky v Bronze před deduplikací):
  `MOBILE_APP` 428 277, `VEHICLE_TERMINAL` 261 596, `TICKET_MACHINE` 210 404, `SMS` 104 900, `SALES_POINT` 77 529.
- **Kategorie počasí:** prahy z definic (squad 4) nad `precipitation` / `rain`, `temperature_2m`.
- Počasí pokrývá celé okno prodejů hodinu po hodině z archivu (`timezone = GMT`). Řádky s chybějící zónou (`W02`)
  jsou až z 30. 11. – 1. 12. 2026, mimo okno prodejů, takže otázku 3 neovlivní.
- **Pozor:** Test „stejná hodina, nebo o hodinu později“ přímo závisí na časové zóně prodejů. Pokud jde o místní čas
  bez letního času (hypotéza squadu 1), je v létě posun o 1 h oproti počasí v UTC převedenému na pražský čas. Bez
  rozhodnutí lektorů je výsledek o zpoždění nespolehlivý _(k ověření, otevřený bod 3)_.
- Do analýzy jen `TRANSACTION_STATUS = SUCCESS` _(definice squad 4)_.

### Otázka 4 – Turistický index · `optional`

- **Tabulky:** [A] TICKET_SALE · [F] PREPRAVNI_KONTROLA, CESTUJICI · [H] Nager.Date · [C] ČSÚ →
  `silver_ticket_sale`, `silver_prepravni_kontrola`, `silver_cestujici`, `silver_ref_country`, `silver_ref_holiday`,
  `silver_csu_ubytovani_turismus`.
- **Podíl 24h a 72h jízdenek:** `TICKET_TYPE` `24_HOUR` / `72_HOUR` (validita 1 440 / 4 320 min). 61 prodejů má
  `TICKET_TYPE` `NULL`, ale vyplněné `VALIDITY_MINUTES`. Typ jde z validity jednoznačně odvodit _(pravidlo pro
  squad 2)_. Podíl 72h podle kanálu (před deduplikací): `SALES_POINT` 7 458 z 77 529 (9,6 %), `MOBILE_APP` 12 790 z 428 277 (3,0 %),
  `SMS` 770 z 104 900 (0,7 %).
- **Podíl zahraničních osob při kontrolách:** `silver_cestujici.registration_country ≠ CZ`. `PERSON_REGISTRATION` je
  podle standardu (oddíl 7 bod 5) **země adresy**, ne státní příslušnost. Ze 61 964 osob v CRM má `CZ` 54 065
  (87,3 %), mimo ISO 2 kódy (5 řádků) a 1 `NULL`.
- **Svátky vs. víkend:** místní datum události → `silver_ref_holiday`, den v týdnu z data. Svátky jsou jen pro 2026
  a 2027. Prodeje jsou pokryté celé, kontroly jen z roku 2026 (viz 2.17).
- **Ověření proti ČSÚ – zúžení:** ČSÚ v Bronze má jen roční údaj za rok 2025. Měsíční korelaci proto neděláme. Model
  umožní jen **kontext**: podíl nerezidentů na hostech v Praze za rok 2025 (ČSÚ) vedle podílu zahraničních osob při
  kontrolách za rok 2025 (kontroly 2025 existují). Turistický index za 2026 zůstává bez externího ověření. Důvod
  zapíšeme do `README` _(rozšíření otázky 4 upravit s guildou)_.
- **Pozor:** Turistická sezóna v okně dat (leden–červenec) nezachytí srpen a podzim.

### Otázka 16 (vlastní) – O čem si cestující stěžují · `optional`

- **Tabulky:** [F] PODNET_CESTUJICIHO (+ PREPRAVNI_KONTROLA, CLAIM_REKLAMACE_POKUTY) · [G] routes →
  `silver_podnet_cestujiciho` + číselníky podnětu, `silver_ref_line`, `silver_map_internal_line_to_gtfs_route`,
  `silver_map_internal_stop_to_gtfs_stop`.
- **Témata:** Zdroj má kategorii a podkategorii (11 / 38). Odvozování z klíčových slov, se kterým soubor otázek
  počítal, **není potřeba**.
- **Vývoj podílu po měsících:** `submitted_local_date` (případně `incident_local_date`) × `category_code` (přes
  `silver_ref_submission_subcategory`).
- **Rychlost odpovědi:** `resolved_at − submitted_at` (v hodinách) podle kategorie a linky. Nevyřízené (104) jako
  cenzurovaná pozorování (do dne načtení) _(definice squad 4)_.
- **Stížnosti na revizory vs. reklamace:** Podnět nemá `CASE_ID`, vazbu na konkrétní kontrolu proto model neumožní.
  Lze jen agregovaně: podíl podnětů `FARE_INSPECTION` + `EMPLOYEE_BEHAVIOUR / INSPECTOR_BEHAVIOUR` na lince × měsíci
  vs. podíl reklamací kontrol na stejné lince × měsíci. Párování podle linky, data a zastávky by bylo odhadem a
  standard (oddíl 4) odhady nepřipouští. Jde o omezení zdroje.
- **Propojení s otázkami 7 a 12:** podkategorie `INSPECTOR_BEHAVIOUR` (37), `MOBILE_TICKET` (21),
  `PURCHASE_PROBLEM` (23).

## 5. DQ pravidla navržená squadem 3

Pracovní kódy, jako u squadu 1. Kódy ve standardu přidělí guilda _(k ověření)_. Všechna pravidla kromě `W02` jsou
varování, řádek zůstává v Silver. `W02` přesouvá řádek do karantény (`meta_dq_quarantine`).

| Kód | Tabulka                                                | Podmínka                                                                                                                       |                                                   Případů |
| --- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------: |
| S01 | `silver_ticket_sale` (squad 2)                         | `LINE_ID` s úvodní nulou                                                                                                       |                                                     2 212 |
| S02 | `silver_ticket_sale` (squad 2)                         | `STOP_ID` s mezerou nebo malými písmeny                                                                                        |                                             171 (squad 1) |
| S03 | `silver_ticket_sale` (squad 2)                         | automat (`TICKET_MACHINE`) s víc než jednou zastávkou                                                                          |                                                9 zařízení |
| S04 | `silver_map_internal_line_to_gtfs_route`               | interní linka bez linky GTFS                                                                                                   |                                             1 (linka 119) |
| S05 | `silver_map_internal_stop_to_gtfs_stop`                | `match_status ≠ matched`                                                                                                       |                   21 `STOP_ID` (Háje se po zúžení párují) |
| P01 | `silver_podnet_cestujiciho`                            | `incident_at > submitted_at`                                                                                                   |                                                       169 |
| P02 | `silver_podnet_cestujiciho`                            | `status = CLOSED_WITHOUT_ACTION` a `resolution_type = CORRECTIVE_ACTION`                                                       |                                                         – |
| P03 | `silver_podnet_cestujiciho`                            | `submission_type = PRAISE` a `resolution_type` `APOLOGY` / `CORRECTIVE_ACTION` / `NO_ISSUE_FOUND` / `INSUFFICIENT_INFORMATION` |                                28 _(k ověření, zda vada)_ |
| P04 | `silver_podnet_cestujiciho`                            | nevyřízený stav s `resolved_at`, nebo vyřízený bez něj                                                                         |                                                         0 |
| P05 | `silver_podnet_cestujiciho`                            | `category` neodpovídá `subcategory` podle číselníku                                                                            |                                                         0 |
| C01 | `silver_cestujici` (squad 1)                           | `registration_country` mimo ISO 3166 nebo `NULL`                                                                               |                                 6 (5 mimo ISO + 1 `NULL`) |
| W01 | `silver_openmeteo_weather`                             | chybějící hodina v rozsahu, duplicitní hodina                                                                                  | chybějících 0 (8 064 hodin); překryv skupin _(k ověření)_ |
| W02 | `silver_openmeteo_weather`                             | `timezone` je `NULL` (karanténa)                                                                                               |                                                        48 |
| H01 | `silver_ref_holiday`                                   | rok s událostmi (kontroly, prodeje) bez svátků v Bronze                                                                        |                                       2 roky (2024, 2025) |
| G01 | `silver_pid_stop_group_hist` / `silver_gtfs_stop_hist` | `asw_node_id` bez uzlu v seznamu PID (`orphan_fk`)                                                                             |                                     _(po rozbalení JSON)_ |

## 6. Vstupy pro business definice (squad 4)

| Definice                       | Sloupce v našem modelu                                                                                                                                                                  |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| poměr jízdy načerno (otázka 1) | počet `silver_prepravni_kontrola` / počet `silver_ticket_sale` (`SUCCESS`) na `line_code` nebo `node_id` × `*_local_hour`; jmenovatel podle druhu dopravy (oddíl 4, otázka 1)           |
| hotspot                        | top 5 % poměru, stabilní v ≥ 4 ze 7 měsíců _(k ověření)_                                                                                                                                |
| pásmo kontroly                 | `silver_pid_stop_zone_hist.zone_code` uzlu kontroly, pravidlo pro uzel s víc pásmy (2.8)                                                                                                |
| index pokrytí                  | kontroly / `COUNT(node_id)` a / `COUNT(DISTINCT line_code)` v oblasti; volitelně / `population`                                                                                         |
| kategorie počasí               | `precipitation > 1 mm/h`, `temperature_2m < 0 °C`, `temperature_2m > 30 °C` (prahy ze souboru otázek)                                                                                   |
| víkend / svátek                | den v týdnu z `*_local_date`; `silver_ref_holiday.holiday_date`                                                                                                                         |
| turistický index               | podíl `ticket_type IN (24_HOUR, 72_HOUR)` na prodejích a podíl `registration_country ≠ CZ` na kontrolách, za měsíc; externí srovnání jen roční (ČSÚ 2025, podíl nerezidentů na hostech) |
| zahraniční osoba               | `registration_country ≠ CZ` (země adresy, ne občanství)                                                                                                                                 |
| doba odpovědi na podnět        | `resolved_at − submitted_at`; nevyřízené k `_ingested_at`                                                                                                                               |
| stížnost                       | `submission_type = COMPLAINT` (bez `PRAISE`, `QUESTION`, `SUGGESTION`) _(k ověření)_                                                                                                    |

## 7. Zjištění pro ostatní squady

### Squad 2 (prodeje), `bronze_ticket_sale`

- Všechny sloupce jsou `varchar`. Formát času `YYYY-MM-DD HH:MM:SS`. 1 řádek je celý `NULL` (kanál, typ i stav).
- Rozsah `SALE_TIMESTAMP` do 1. 8. 2026 23:56. Minimum je 1. 1. 1970 (čas bez data, standard `time_no_date`).
  U 5 řádků nesedí `SALE_DATE` s datem `SALE_TIMESTAMP`.
- `PRICE_AMOUNT`: každý typ jízdenky má dvě cenové hladiny (např. `30MIN ADULT` 46 a 42 Kč, `24_HOUR ADULT`
  170 / 150 / 120 Kč). Jestli jde o změnu tarifu v čase, nebo o slevu podle kanálu, je _(k ověření)_. Odlehlé ceny
  ×100 (4 200, 5 500, 15 000, 35 000 Kč…) a 45 prodejů za 1 Kč jsou kandidáti na DQ.
- `TRANSACTION_STATUS` (před deduplikací): `SUCCESS` 1 065 281, `CANCELLED` 11 261, `REFUNDED` 6 164. `CANCELLED` má nenulový
  `NET_REVENUE_AMOUNT` (10 068 Kč), `REFUNDED` má 0.
- Bronze obsahuje duplicitní prodeje: 5 673 shodných řádků a 800 znovu zaslaných prodejů.
  Pravidlo deduplikace určuje squad 2.
- `DEVICE_ID`: `MOBILE_APP` 2 zařízení, `SMS` 1. Jde spíš o systém než o zařízení.

### Squad 1

- Souřadnice pro nemožné přesuny (otázka 7) = `avg_lat`, `avg_lon` uzlu z `silver_pid_stop_group_hist` přes
  `silver_map_internal_stop_to_gtfs_stop` (odpověď na jejich otevřený bod 6).
- Podle `route_stops.txt` (lokální kopie GTFS 1. 12. 2026) neprojíždí zastávkou Nádraží Vršovice žádná z linek
  kontrol (vstup pro jejich pravidlo `X01`).
