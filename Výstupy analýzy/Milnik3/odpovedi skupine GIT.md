# Odpovědi Silver guildy pro Git a Governance

Odpovědi vycházejí ze stávajícího standardu Silver a plánovaných změn pro verzi V2. Nová technická rozhodnutí uvádíme jako návrhy k odsouhlasení.

## 1. Klíče a technické sloupce

Existující zdrojové klíče `_sk` a `_id` zachováme. Nově vytvářené technické klíče navrhujeme generovat deterministickým hashováním business klíčů pomocí SHA-256. Díky tomu zůstanou stejné i po kompletním přepočtu Silver vrstvy.

| Sloupec | Význam |
|---|---|
| `_source` | Zdroj dat |
| `_run_id` | ID běhu načtení do Bronze |
| `_ingested_at` | Čas načtení do Bronze v UTC |
| `_silver_run_id` | ID transformačního běhu Silver |
| `_dq_issues` | Kódy porušených DQ pravidel |
| `_hash` | Hash obchodních atributů pro detekci změn |
| `_updated_at` | Čas poslední změny v Silver (volitelný) |

Pro identifikaci běhu navrhujeme UUID. ID vytvoří nebo poskytne pipeline a předá jej notebookům. Při samostatném spuštění si notebook vytvoří vlastní UUID.

## 2. Historie změn

SCD2 budeme využívat pouze tam, kde je historie potřebná pro zodpovězení business otázek.

| Data | Historizace |
|---|---|
| GTFS – linky, dopravci, zastávky | SCD2 |
| Vazby linek a dopravců | SCD2 |
| Uživatelé mobilní aplikace | SCD2 |
| Revizoři | Převzetí platnosti ze zdroje |
| Pohledávky | Rekonstrukce historie z událostí |
| Ostatní tabulky Fabric SQL | Jednorázové zpracování |
| Prodeje jízdenek | Aktuální stav, potřeba historie v Silver k ověření |
| Události aplikace | Zachování jednotlivých událostí |

Pro SCD2 navrhujeme používat `_valid_from`, `_valid_to` a `_is_current`. Aktuální záznam bude mít `_valid_to = NULL` a `_is_current = true`. Interval platnosti bude zprava otevřený.

Definitivní seznam historizovaných tabulek bude součástí Silver Table Catalogu.

## 3. Šablona notebooku

Navržená struktura notebooku nám vyhovuje. Mezi transformaci a zápis bychom doplnili vyhodnocení DQ pravidel a zpracování karantény.

**Parametry notebooku:** `run_id`, `run_date`, `full_load`, případně `source_table`, `target_table`, `watermark_from` a `watermark_to`.

Ve společném notebooku `nb_common` bychom uvítali funkce pro:

- `write_silver()` – zápis do Delta tabulek, kontrolu schématu a režim zápisu.
- `log_run()` – evidenci běhu, počtů řádků a chyb.
- Generování klíčů, hashování řádků a pseudonymizaci.
- Převod časových okamžiků do UTC.
- SCD2, vyhodnocování DQ pravidel a zápis do karantény.

| Režim zápisu | Použití |
|---|---|
| `append` | Nové neměnné události a logy |
| `overwrite` | Jednorázové zpracování a kompletní přepočet |
| `merge` | Aktualizace existujících a vkládání nových záznamů |
| SCD2 | Uzavření předchozí a vložení nové verze |

Všechny režimy musí zajistit idempotenci, tedy opakované zpracování bez vzniku duplicit.

## 4. Log běhů

Navržená struktura `meta.run_log` nám vyhovuje. Doplnili bychom ještě čas začátku a konce běhu, režim zápisu, identifikaci vstupních Bronze dávek a následující metriky:

| Metrika | Význam |
|---|---|
| `rows_read` | Načtené řádky |
| `rows_inserted` | Vložené řádky |
| `rows_updated` | Aktualizované řádky |
| `rows_unchanged` | Nezměněné řádky |
| `rows_deduplicated` | Odstraněné duplicity |
| `rows_quarantined` | Řádky v karanténě |
| `rows_with_warnings` | Řádky s DQ varováním |

Detailní výsledky jednotlivých DQ pravidel budou evidovány samostatně v `meta.dq_results`.

## 5. Kvalita dat a karanténa

DQ pravidla budou evidována v metadatové tabulce a vyhodnocována v Python notebooku. Pro jejich verzování v GitHubu navrhujeme YAML.

| Situace | Reakce |
|---|---|
| Chybějící povinný klíč | Karanténa |
| Nepřevoditelná povinná hodnota | Karanténa |
| Neplatná nepovinná hodnota | NULL + varování |
| Osiřelý cizí klíč | Varování |
| Neznámá hodnota číselníku | Varování |
| Kontrola mimo platnost revizora | Varování a příznak |
| Závažná anomálie objemu | Zastavení zápisu |

Sloupec `_dq_issues` bude obsahovat kódy porušených pravidel oddělené středníkem. Karanténa bude mít podobu `quarantine_<tabulka>` a bude obsahovat původní hodnoty záznamu, důvod vyřazení, identifikátor běhu a čas vyřazení.

**Příklad DQ výsledku:** Ze 1 000 plateb nemají tři odpovídající pohledávku.

| Položka | Hodnota |
|---|---|
| Tabulka | `silver_platba` |
| Pravidlo | `orphan_fk` |
| Zkontrolováno | 1 000 |
| Porušení | 3 |
| Úspěšnost | 99,7 % |
| Závažnost | WARNING |

Všechny tři záznamy zůstanou v Silver s příznakem `orphan_fk` ve sloupci `_dq_issues`. Čísla jsou pouze ilustrační.

## 6. Osobní údaje

Pro pseudonymizaci použijeme HMAC-SHA256 s tajným klíčem namísto běžného hashe se solí.

| Údaj | Zpracování |
|---|---|
| Identita cestujícího | HMAC – `passenger_key` |
| Číslo dokladu | HMAC – `document_key` |
| E-mail | HMAC – `email_key` |
| Telefon | HMAC – `phone_key` |
| Datum narození | Zachování roku |
| Adresa | Zobecnění na městskou část |
| Jméno a příjmení | Odstranění po spárování |
| Volný text | Maskování osobních údajů |

Musíme zachovat vazby mezi cestujícími, kontrolami, pohledávkami, platbami, reklamacemi a uživateli mobilní aplikace. Párování identit proběhne před pseudonymizací.

Tajný klíč navrhujeme uložit do Azure Key Vault pod správou Governance. Oprávnění ověříme pomocí samostatné identity analytika, která nebude mít přístup k nepseudonymizovaným údajům v Bronze ani v karanténě.

## 7. Přehled tabulek a datový slovník

Konkrétní seznam tabulek právě připravují squady ve třech business doménách:

| Doména | Hlavní entity |
|---|---|
| Přepravní kontroly a pohledávky | Cestující, revizoři, kontroly, pohledávky, platby, reklamace, vratky, vymáhání |
| Mobilní aplikace a prodej | Prodeje, uživatelé, relace, události, kampaně, recenze |
| Doprava a časové souvislosti | Linky, zastávky, dopravci, počasí, svátky, městské části, podněty |

**Frekvence aktualizace a čerstvost:**

| Zdroj | Aktualizace |
|---|---|
| Fabric SQL | Jednorázově |
| Azure SQL | Dvakrát za kurz |
| GTFS | Dvakrát za kurz |
| Počasí | Podle harmonogramu ingestu, u denních dat navrhujeme zpracování do 24 hodin |
| Statická otevřená data | Podle dostupnosti a harmonogramu |

Úplnost budeme posuzovat podle zpracování očekávaných Bronze dávek, pokrytí klíčů, povinných atributů a evidence vyřazených záznamů.

Popisy tabulek a sloupců by měly připravit squady odpovědné za jednotlivé domény. Vedení Silver guildy zajistí jejich sjednocení. Pro datový slovník a datové kontrakty preferujeme **YAML**.

Definitivní seznam tabulek, odpovědnosti, datové kontrakty a konkrétní SLO budou upřesněny v rámci Silver Table Catalogu do **14. 12. 2026**.

---

**Poznámka:** Formát nových klíčů, UUID, rozšíření technických sloupců, konvence SCD2, rozhraní `nb_common`, struktura logů a využití YAML jsou návrhy ke společnému odsouhlasení. Rovněž potřebujeme sjednotit pojmenování metadatových tabulek mezi Silver a Governance standardem.
