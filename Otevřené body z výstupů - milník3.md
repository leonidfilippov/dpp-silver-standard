# Definice

Podklad k vyjasnění business definic před jejich převzetím do standardu Silver V2. Vychází z výstupu Squadu 4 (`business_definice.md`, v1.0, 2. 12. 2026) a prezentace vyučujících *Co data znamenají pro dopravní podnik*.

## 1. Čistý výnos z přirážek

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Částka, která DPP skutečně zůstala z přirážek. | Součet úspěšných plateb (`SUCCESS`) minus dokončené vratky (`COMPLETED`). Výnos se přiřazuje k měsíci kontroly. Náklady vymáhání (`additional_cost`) se vykazují samostatně a neodečítají se od výnosu. | Samotný vzorec odpovídá zadání vyučujících. Skupina ale současně uvádí, že platba vyšší než přirážka může obsahovat náklady vymáhání. Pokud ano, součet celých plateb nemusí představovat pouze výnos z přirážek. Samotná existence `additional_cost` neprokazuje, že byl tento náklad uhrazen v rámci platby. | Ověřit, zda `payment_amount` zahrnuje i uhrazené náklady vymáhání a zda je lze oddělit. Pro vratky potvrdit použití `REFUND.refund_amount` ve stavu `COMPLETED`, nikoliv částky přiznané v reklamaci (to odpovídá zadání). Platby a vratky agregovat samostatně podle pohledávky, aby nevznikaly násobné částky při spojování tabulek. |

## 2. Výtěžnost

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Podíl předepsaných přirážek, který se skutečně podařilo vybrat. | Čistý výnos dělený součtem `surcharge_due`. Zrušené pohledávky (`CANCELLED`) skupina navrhuje z jmenovatele vyloučit. | Není jednoznačné, co znamená „předepsáno“. `surcharge_original` představuje původní přirážku, `surcharge_due` zohledňuje zvýhodněné sazby, ale nezohledňuje snížení částky po uznané reklamaci. To je uvedeno v `surcharge_after`. Volba významně ovlivní výslednou výtěžnost. Vyloučení zrušených pohledávek navíc není výslovně stanoveno v definici vyučujících. | Potvrdit jmenovatel (`surcharge_original`, `surcharge_due`, případně částka upravená po reklamaci), zacházení se zrušenými pohledávkami a nulovým jmenovatelem (návrh: `NULL`). Čitatel i jmenovatel musí vycházet ze stejné skupiny pohledávek. Pro výtěžnost podle kroků vymáhání dořešit přiřazení platby ke kroku, zejména pokud nastaly ve stejný den. |

## 3. Nevymahatelná pohledávka

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Pohledávka, u které vymáhání skončilo a zůstal neuhrazený dluh. | Pohledávka, která dosáhla kroku `COURT_PROCEEDING` nebo `ENFORCEMENT` a není plně uhrazená ani zrušená. Neuhrazená částka se přebírá z `outstanding_amount`. | Dosažení soudního řízení nebo exekuce neznamená ukončení vymáhání. Podle profilování má všech 69 záznamů `ENFORCEMENT` stav `OPEN`. Označení těchto pohledávek za nevymahatelné by mohlo zaměnit probíhající vymáhání za neúspěšně ukončené. | Potvrdit, které kombinace `action_type` a `status` představují skutečně konečný krok. Pokud ukončení vymáhání nelze ze zdrojových dat určit, vykázat toto omezení a nechat případnou aproximační definici schválit vyučujícími. Prověřit také pět nevysvětlených časových nesrovnalostí u `amount_at_action`, pokud se tento údaj použije pro analýzu výtěžnosti jednotlivých kroků. |

## 4. Recidivista

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Osoba s alespoň dvěma kontrolami bez platné jízdenky během 12 po sobě jdoucích měsíců. | Kontroly se spojují přes pseudonym cestujícího, započítávají se pouze osoby s `identification_provided = 'Y'`. Plně uznané reklamace (`ACCEPTED`) se vylučují, částečně uznané (`PARTIALLY_ACCEPTED`) skupina navrhuje započítávat. | Není určeno referenční datum 12měsíčního okna ani to, které kontroly představují skutečný přestupek. Snížení přirážky při částečně uznané reklamaci samo o sobě neprokazuje, že přestupek zůstává v platnosti. Unikátní zdrojové klíče navíc nezaručují, že stejná osoba není evidována vícekrát. | Stanovit časové okno a jeho referenční datum, ověřit význam `case_status` a potvrdit pravidlo pro částečně uznané reklamace. Prověřit duplicitní identity před pseudonymizací. Příznak recidivy nesmí být bez časového kontextu. |

## 5. Zvýhodněná úhrada

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Nižší přirážka skutečně uhrazená na místě nebo do 15 dnů od kontroly. | Platba na místě (`paid_on_site = 'Y'`) nebo do `discount_deadline`, přičemž `surcharge_due < surcharge_original`. Skupina navrhuje sazbu 1 200 Kč na místě a 1 500 Kč při plné úhradě do 15 dnů. | Přiznaná zvýhodněná sazba není totéž co provedená zvýhodněná úhrada. Skupina nalezla tři otevřené pohledávky se sazbou 1 500 Kč bez platby a šest částečně uhrazených se stejnou sazbou. Základní výpočet výslovně nevyžaduje úspěšnou a úplnou platbu. | Oddělit přiznanou sazbu od skutečné úhrady. Potvrdit podmínku úspěšné plné úhrady, zacházení se zrušenými pohledávkami a vliv reklamací. Termín porovnávat podle místního kalendářního data, aby se započítal i poslední den lhůty. |

## 6. Doba úhrady

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Počet dní od kontroly do plné úhrady pohledávky. | Rozdíl mezi datem plné úhrady a `inspection_date`. Plná úhrada nastává při dosažení `surcharge_due`. Platba na místě má dobu 0, neuhrazená pohledávka `NULL`. | U 12 pohledávek se stavem `PAID` je podle skupiny zaplaceno méně než `surcharge_due`, protože došlo k uznané reklamaci. Nulový zůstatek nemusí znamenat skutečnou plnou úhradu. Dokument také uvádí, že 15 plateb na místě má datum platby až následující den, což je v rozporu s tvrzením v definici zvýhodněné úhrady. | Rozlišit plnou úhradu od snížení nebo zrušení dluhu reklamací. Stanovit rozhodný okamžik u částečných plateb a reklamací; při více platbách zohlednit kumulované úspěšné úhrady. Potvrdit zahrnutí plateb po vymáhání a vyjasnit časovou zónu i pravidlo pro 15 plateb na místě evidovaných následující den. |

## 8. Aktivní uživatel

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Uživatel aplikace s alespoň jednou relací za posledních 30 dní. | Počet uživatelů s alespoň jednou relací podle `APP_SESSION.session_start` v 30denním okně. Propojení s `APP_USER` přes `app_user_id`. | Vzorec je správný, ale bez pevného referenčního data a ověřené časové zóny nemusí být výsledky jednotlivých týmů stejné. Data mají omezené historické pokrytí. Skupina ověřila sloupce v mirroru, nikoliv všechny hodnoty a vazby. | Stanovit referenční datum, hranice 30denního okna, časovou zónu a skutečné pokrytí dat. Ověřit relace bez odpovídajícího uživatele a možnost vyloučení testovacích účtů. Pro související analýzy aplikace a kontrol ověřit shody `APP_USER.person_crm_id` s `CESTUJICI.person_crm_id`, nikoliv s `person_sk`. |

## 9. Zpoždění záznamu

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Časový rozdíl mezi uskutečněním prodeje a jeho zápisem do databáze. | `created_at - sale_timestamp` v minutách, u změněných záznamů se navrhuje použít první verzi. Záporné hodnoty skupina považuje za vadu dat. | Význam `created_at` jako okamžiku zápisu nebyl potvrzen. Oba časy jsou v mirroru bez uvedené časové zóny a zatím nebyla ověřena jejich úplná distribuce. Záporná hodnota může vzniknout také nesprávnou interpretací časových zón. | Ověřit význam a časové zóny obou sloupců, profilovat záporné a chybějící hodnoty a potvrdit dostupnost první verze u změněných záznamů. Stanovit DQ reakci až po tomto ověření. |

---

Definice č. 7 (Úspěšná reklamace) není uvedena jako otevřený bod, protože její klasifikace odpovídá zadání vyučujících. Částečně uznané reklamace je však nutné dořešit v kontextu recidivy.

*Poznámka: Počty a zjištění z Bronze jsou převzaty z výstupu Squadu 4; nebyly nezávisle přepočítány. Navržené úpravy jsou podkladem k rozhodnutí, nikoliv schválenou změnou standardu.*

# Datový model

Podklad k integraci tří návrhů před Silver II. Názvy tabulek v AS-IS ponecháváme podle výstupů squadů; změny na schémata a vypuštění generovaného `_is_current` jsou návrhy V2 k potvrzení.

**Zdroje:** S1 – `squad1_kontroly_pohledavky_FINAL.md` (v0.2, 7. 12. 2026); S2 – `squad 2 - mobilní aplikace a prodej jízdenek_V1.md` (v1.0, 5. 12. 2026); S3 – `squad3_doprava_FINAL .md` (v0.3, 7. 12. 2026). S4 – `business_definice.md` (v1.0, 2. 12. 2026). Odkazy § a Q v tabulkách odkazují na oddíly a otázky příslušných návrhů.

**Priorita k uzavření:** body 1–6, 8–9, 13–17, 19–21 a 26 mají dopad na společný model nebo core otázky; ostatní řešit podle potvrzeného rozsahu a DQ standardu.

**Aktualizace části Definice:** Nové modely dokládají párování přes `person_crm_id` (S1 §6, S2 §2.3), osiřelé relace (S2 §2.4), profilaci opakovaných prodejů (S1 Q14, S2 §2.1) a kandidátní duplicity osob (S1 §2.9). Nejde již o zcela neprozkoumané vazby; zbývá potvrdit pravidla, pokrytí a implementaci. Původní část Definice ponecháváme jako záznam review Squadu 4.

## Společné konvence a vazby

### 1. Sjednocení identit cestujících a uživatelů (S1 + S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jednotná pseudonymní identita pro kontroly, recidivu a aplikaci. | S1 §2.1, 2.9: `person_sk`, `person_crm_id`, HMAC `passenger_key` z `person_sk`, volitelná mapa na kanonickou osobu. S2 §2.3: mapa `app_user_id` × `person_sk`, CRM ID pouze v Bronze. Ověřeno 10 746 shod přes CRM ID a 1 přes jméno a datum narození; 63 osob má po dvou účtech. | Rozpor v uchování CRM ID a v používání původního versus kanonického klíče. HMAC jednotlivého `person_sk` sám nesloučí duplicity. S1 našel 3 dvojice osob se stejným jménem a narozením, ale různým dokladem. Mapa je optional, přesto recidiva a propojení aplikace jsou core. | Stanovit společnou kanonickou identitu před HMAC, jednotné klíče a jejich použití ve FK, zachovat vztah osoba–více účtů. CRM ID a další přímo propojitelné identifikátory ponechat v omezeném prostoru, pokud nejsou v analytické Silver nezbytné. Nejednoznačné osoby neslučovat bez důkazu; rozhodnout povinnost mapy pro core. |

### 2. Nejednoznačné a nenalezené mapování (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Bezpečné propojování zdrojů bez násobení řádků. | S2 §2.3 má pouze `matched` a `ambiguous`, nespárovaný uživatel nemá řádek; nejednoznačný má více kandidátů. S1 §2.9 a S3 §2.13–2.14 používají i `unmatched`. | Přímý JOIN přes všechny kandidáty zdvojí kontroly nebo prodeje. Absence mapovacího řádku nerozlišuje nepárovaný účet od nezpracovaného. Více účtů jedné osoby není totéž co nejednoznačná identita. | Sjednotit `match_status` a `match_method`, grain map a evidenci nepárovaných vstupů. Pro business výpočty použít pouze potvrzené shody, kandidáty evidovat odděleně; stanovit DQ a pokrytí map. |

### 3. Časová zóna a společná časová osa (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Porovnání kontrol, prodejů, aktivací a počasí v čase. | S1 §6: v Azure existuje 02:xx při jarní změně času, ranní špička je v 7 h v zimě i létě. S2 §2 přesto pracovně převádí z `Europe/Prague`; S3 §4 upozorňuje na posun vůči počasí. | Test podle chybějící hodiny nerozhoduje mezi UTC a syntetickým lokálním časem. Převod neexistujících časů není jednoznačný. Chyba o hodinu zásadně ovlivní core otázku 11 i otázky 1, 3 a 15. | Potvrdit skutečnou časovou zónu každého zdroje s vyučujícími/ingestem. Definovat převod neexistujících a nejednoznačných časů, uchovat původní hodnotu a DQ příznak. Bez potvrzení označit časově citlivé výsledky jako nejisté. |

### 4. Klíče a vazby na historizované tabulky (S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jednoznačné propojení entity se správnou verzí. | S2 §2.2–2.4 a S3 §2, 3: PK je identifikátor + `_valid_from`, FK v diagramech používají samotný `app_user_id`, `route_id`, `node_id` či `stop_id`. S3 navrhuje časovou podmínku. | Samotný identifikátor není unikátní ve verzované tabulce. Běžný JOIN může násobit záznamy; datum mapy nebo vazby nemusí odpovídat začátku verze cílové entity. | V katalogu oddělit business klíč entity od klíče verze. Definovat časový JOIN podle okamžiku události (nebo stabilní tabulku entit a explicitní klíče verzí), kontrolu nepřekryvu a nejvýše jedné odpovídající verze. U vztahů historizovat i změnu či zánik vazby. |

### 5. Konvence V2, katalog a sdílené DQ (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jednotný implementační kontrakt pro všechny týmy. | Všechny návrhy vycházejí z v0.1, používají `silver_*`, `meta_dq_*`, společnou karanténu; S3 §2–3 používá `_is_current`. S1 navrhuje `dq_rules.toml`, dřívější dohoda s Governance řeší YAML a schémata. | Modely je třeba sladit s novými návrhy V2; pracovní kódy DQ se překrývají (např. C01, H01, P01). Katalogy neuvádějí všechny atributy a úplné datové kontrakty. | Po potvrzení zavést schémata `bronze`, `silver`, `meta`, `quarantine` (ověřit požadavek Milníku 1 a podporu Lakehouse), odstranit generovaný `_is_current`, sjednotit názvy/metadatové formáty a kódy pravidel. Doplnit úplné sloupce, typy, nullabilitu, vlastníky, frekvenci, SLO a DQ reakce; zdrojový `REVIZOR.IS_CURRENT` posoudit zvlášť. |

### 6. Core vs. optional a společné číselníky (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Zajištění funkčnosti všech core otázek a jejich závislostí. | S1 má revizory a kanonickou mapu optional; S3 dopravce a vazby na dopravce optional (1), přesto Q1 je core. S2 má `ref_os` optional, používá jej u core relací a uživatelů. S1 a S2 sdílejí `ref_payment_method` (CARD/CASH/BANK_TRANSFER versus Hotovost/Karta/Mobil). | Povinná tabulka nesmí záviset na neexistující optional tabulce. Význam hodnoty Mobil nemusí odpovídat kartě. Není jasný vlastník a závazná normalizace některých sdílených číselníků. | Uzavřít tranzitivní závislosti core otázek podle dohodnutého rozsahu; buď povýšit potřebné číselníky/mapy na core, nebo označit konkrétní rozšíření a nullable vazby. Sjednotit vlastníky, hodnoty a mapování platebních metod, dopravy, linek, zastávek a kanálů. |

### 7. Osobní údaje a textová pole (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Minimalizace osobních údajů při zachování analytických vazeb. | S1 §2.2 ponechání `badge_no` a `employee_no` k ověření; S2 §2.2 email_key a ID uživatele, §2.7 text recenze; S3 §2.15 maskuje `submission_text`, ponechává `line_reported` a `stop_reported` kvůli auditu. | I interní ID zaměstnance či uživatele může identifikovat osobu. Osobní údaje mohou být v každém volném textu, nejen v hlavním textu podnětu. HMAC bez jednotného klíče neumožní stabilní propojení. | S Governance potvrdit klasifikaci a nutnost všech identifikátorů, pseudonymizaci HMAC a správu tajného klíče. Maskovat či omezit také recenze a volná lokální pole, pokud obsahují PII. Ověřit přístup analytika ke Silver, mapám, karanténě a raw hodnotám. |

## Squad 1 – přepravní kontroly a pohledávky

### 8. Kardinality kontroly, pohledávky, platby a reklamace (S1)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Vazby a zrnitost finančních událostí. | S1 §2.4–2.7, 3: kontrola–pohledávka 1:1, pohledávka–platba 1:0..1, kontrola–reklamace 1:0..1, omezení UNIQUE; max. 4 kroky vymáhání a 2 vratky. | Profilování potvrzuje aktuální snapshot, ne nutně trvalou business kardinalitu. Dostupné fyzické schéma uvádí FK a PK, nikoli potvrzené UNIQUE omezení těchto FK. Pozdější úspěšný pokus po neúspěšné platbě není v datech vidět. | Ověřit skutečná omezení u zdroje/vyučujících. Do té doby neodmítat další platbu nebo reklamaci jen kvůli pozorované kardinalitě; odlišit stav zdroje od pravidla modelu. Po karanténě počítat s chybějícími protějšky. |

### 9. Pohledávka, odvozené částky a tarif (S1)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Konzistentní finanční atributy v 3NF. | S1 §2.4: `surcharge_effective_amount` podle reklamace, `outstanding_calc_amount` = efektivní částka − zaplaceno; `CANCELLED_0` jako tarif; `first_paid_at` a `days_to_payment`. §5 uvádí výtěžnost jako zaplaceno / přirážka. | Výpočet zůstatku bez dolní meze může být záporný u přeplatků po reklamaci. Zrušení je stav, ne tarif. Výtěžnost podle S4 používá čistý výnos (po vratkách), ne jen zaplaceno. První platba nemusí být plná úhrada. Odvozené atributy mohou být redundantní. | Sjednotit se S4 výpočty a výjimky (viz Definice 1, 2, 5, 6), oddělit tarif od zrušení, potvrdit časovou platnost tarifu a příznak zvýhodněné úhrady. U zůstatku rozlišit dluh a přeplatek. Určit, které odvozeniny jsou uložené a které v jednotném pohledu. |

### 10. Čas plateb na místě a historie revizorů (S1)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Zachování zdrojových časů a platnosti revizora. | S1 §2.2–2.5: `payment_effective_at` u platby na místě nahrazuje čas platby časem kontroly (u 72 % rozdíl, až ±22 h); revizor má jeden řádek na `inspector_sk`, grain revizor × období, `is_current` ze zdroje. | Odvozený čas není skutečný čas platby. Může ovlivnit přiřazení plateb a DQ událostí. Při více obdobích by `inspector_sk` nebyl unikátní na deklarovaném grainu. Redundance stavů revizora není totéž jako jejich ověřený business význam. | Zachovat skutečný `payment_at` a zvlášť metodický čas pro platbu na místě; potvrdit použití v metrikách a časovou zónu. U revizorů určit klíč období, hranice platnosti, časový JOIN a zachování zdrojového `is_current` v souladu s V2. |

### 11. Historie vymáhání a mezní výnos (S1)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Posouzení přínosu kroků vymáhání a rekonstruovatelné historie. | S1 §3–4 Q5: časová osa z událostí; porovnání skupin podle posledního kroku, platby po `action_date` minus `additional_cost`. Po LEGAL_HANDOVER a dalších krocích není pozorována úspěšná platba. | Absence zaznamenaných plateb nemusí znamenat nulový výnos. Porovnání různých skupin nepředstavuje kauzální mezní efekt. `action_date` nemá čas a stejná platba může být po více krocích. Aktuální stav není úplná historie. | Ověřit pokrytí plateb po vymáhání, přiřazení platby k jednomu kroku, interpretaci nákladů a zralost kohort. Výsledek označit jako popisný, ne kauzální. Potvrdit `as_of` snapshotu a nedovozovat nepozorované změny stavů. |

### 12. DQ detail, finanční dopad a karanténa (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Dohledatelnost vad po jednotlivých záznamech a bězích (Q14). | S1 §2.11, Q14: `meta_dq_issue`, `impact_amount_expr`, dohledání dimenzí přes `record_key` v Silver; `_dq_issues` jen odvozený. Všechny tři modely používají starou společnou karanténu. | Join na aktuální Silver selže u karantény či později změněného záznamu. Součet dotčených částek přes více pravidel může zdvojit dopad; dotčená částka není nutně skutečná finanční ztráta. S1 označuje i budoucí povinné časy za NULL, což může porušit cílové schéma. | Schválit detail DQ, identitu řádku i verze a vazbu na běh/Bronze nebo karanténu; rozlišit počet vad, řádků a finanční expozici. Definovat jednotné závažnosti a reakce, karanténu po tabulkách, jednoznačné vlastníky pravidel (doménový squad) a pravidla pro neplatné povinné hodnoty. |

## Squad 2 – aplikace a prodej jízdenek

### 13. Deduplikace prodejů a původ hodnot (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jeden řádek na skutečný prodej bez ztráty informace o prvním zápisu. | S2 §2.1: `ticket_sale_id` jako klíč, 5 673 totožných řádků a 800 opakovaných zaslání; první `created_at`, ostatní verze dle `updated_at` a standardu. S1 Q14: T16 po deduplikaci s prvním zápisem. S3 Q3 používá počty před deduplikací jako profilaci. | Není výslovně řečeno, ze které verze zůstává SK, stav a ostatní atributy při opakovaném zaslání. První zápis je jiná informace než metadata poslední verze; použití první verze celého řádku by mohlo potlačit storno či opravu. | Stanovit deterministický výběr posledního obchodního stavu, první pozorovaný `created_at` jako samostatnou odvozeninu a lineage obou. Sjednotit filtry a výchozí grain všech otázek; ověřit identitu prodejů bez business ID a reprodukovatelnost mezi dávkami. |

### 14. DQ opravy cen, typu a stavu jízdenek (S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Bezpečná oprava prodejů bez zkreslení tržeb. | S2 §2.1: 89 cen dělit 100, 45 testovacích transakcí do karantény, 25 časů 1970 → NULL, 122 storen s tržbou a 91 úspěšných s nulou. S3 §4, 7: více cenových hladin, 61 chybějících typů s validitou, odlehlé ceny. | Samotná odlehlá cena neprokazuje chybnou jednotku; oprava ceny nemusí opravovat `net_revenue_amount`. Tvrzení S2 o 100% shodě typu a validity neřeší chybějící typy. Záznam s chybějícím povinným časem nemusí být použitelný v core otázkách. | Ověřit ceník/jednotky a pravidla pro bezpečnou opravu, jinak flag bez automatické změny; potvrdit identifikaci testovacích prodejů a reakci na 1970. Typ doplnit z validity jen při jednoznačné shodě. Se S4 sjednotit význam čistých tržeb a stavů; zachovat raw hodnoty a audit opravy. |

### 15. Platnost jízdenky v okamžiku kontroly (S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Core otázka 11: rekonstruovat stav jízdenky v čase kontroly. | S2 §2.1, 4 Q11: první `TICKET_ACTIVATED`, vypršení podle validity, CANCELLED nikdy platná, REFUNDED podle `REFUND_REQUESTED`, bez události neznámý čas; prodej drží jen poslední verzi. | Čas storna není znám a žádost o vratku není potvrzená vratka. Poslední stav neprokazuje, zda byla jízdenka platná dříve. První aktivace nebo dnešní délka validity nemusí vystihnout původní stav. Chybí hranice hledání prošlých/neaktivovaných jízdenek. | Rozhodnout s vyučujícími o historii stavů, skutečném významu žádosti a případech neznámého času (samostatná kategorie místo tvrzení o platnosti). Zachovat validitu platnou při prodeji, časovou návaznost koupě a aktivace; určit okno výběru a pořadí kategorií. Zohlednit neověřenou časovou zónu. |

### 16. Prodej–uživatel a aplikační události (S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Správné přiřazení nákupu konkrétnímu účtu. | S2 §2.1, 2.4–2.5: `ticket_sale_id` → event → session → app_user; odvozený `app_user_id` v prodeji, 1 140 relací 104 uživatelů mimo APP_USER. Podle dokumentu má 425 664 prodejů v aplikaci právě jednoho uživatele; uvedené počty aktivací a neaktivovaných prodejů mají jiný součet. | Při více událostech může vzniknout násobení; vazba z libovolné události nemusí být autoritativní při konfliktním účtu. Odvozený FK není v diagramu zakreslen. Chybějící účet nesmí znamenat neexistující jízdenku. | Ověřit počty na jednotné deduplikované množině prodejů, definovat autoritativní událost nákupu a řešení konfliktů. Doplnit FK/odvozeninu do katalogu, DQ pro osiřelé a nejednoznačné případy. Ostatní kanály zůstanou anonymní; výstup Q11 výslovně omezen na jízdenky z aplikace. |

### 17. APP_USER SCD2 a inkrementální ingest (S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Rekonstrukce pozorovaných změn uživatele a prodejů. | S2 §2.2, 8–9: APP_USER nemá UPDATED_AT, SCD2 jen při plném načtení obou snapshotů; překryv TICKET_SALE aspoň 7 dní (změny až 7 dní po CREATED_AT). | Dva snapshoty neukážou změny mezi nimi ani stav před prvním snapshotem. Překryv podle vytvoření nemusí pokrýt aktualizace starších prodejů; sedm dní není automaticky zaručený limit. | S Bronze potvrdit plné načtení APP_USER a zachování obou dávek, SCD2 od okamžiku pozorování a postup pro zmizelé účty. U prodejů potvrdit watermark podle UPDATED_AT, překryv a úplnost druhého načtení, nikoli vycházet jen z CREATED_AT. |

### 18. Kampaně, trychtýř a chování po pokutě (S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Možnost správně vyhodnotit optional otázky 12, 13 a 15. | S2 §4: trychtýř z událostí v relaci, opuštěné nákupy × cena; příjemci push odhadováni z APP_USER historie; otevření = uživatelé / počet zařízení; Q15 vyžaduje alespoň 30 dní po kontrole i pro 90denní okno. | Relace může obsahovat více nákupních pokusů, chybí vazba na konkrétní cenu opuštěného nákupu. Seznam příjemců není dostupný a zařízení nejsou uživatelé. 30denní pokrytí nestačí pro 90denní metriku. | Ověřit grain pokusu a dostupnost ceny, případně deklarovat odhad. Kampaně vykazovat v kompatibilních jednotkách a oddělit pozorovanou atribuci od odhadované expozice. Pro Q15 kontrolovat 30/90denní pokrytí zvlášť a srovnat pravidelné nákupy se S4. |

## Squad 3 – doprava a prostorové souvislosti

### 19. GTFS/PID historie a skuteční dopravci (S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Propojení historických kontrol a prodejů s dopravní sítí. | S3 §1, 2.1–2.4, 2.13: první GTFS 1. 12. 2026, všechny kontroly a prodeje starší; fallback na první verzi. Agency je organizátor, dopravci v route_sub_agencies; 52 linek má více dopravců, linka 119 nenalezena. | První dostupný snímek není historický stav k události. Více dopravců linky neumožňuje přiřadit konkrétního provozovatele kontroly a přímý JOIN násobí počty. Předpoklad stabilního route_id a nehistorizované mapy nemusí po změně GTFS platit. | Označit fallback jako aproximaci (ne zpětně posouvat `_valid_from`), evidovat verzi a pokrytí. Rozlišit organizátora od dopravce; u M:N nezdvojovat ukazatele a nevydávat kandidáta za skutečného dopravce. Prověřit druhý GTFS snímek, stabilitu ID, historizaci map a dostupnost route_sub_agencies v Bronze. |

### 20. Společný model linek a normalizace lokace (S1 + S2 + S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Propojitelné interní linky, zastávky a GTFS. | S1 §1 uvádí vazbu `line_id` přes route_id; S3 §2.12–2.13 mapuje normalizované číslo linky a druh dopravy na route_short_name. S2 §2.1 ponechává line_id beze změny, S3 našel 2 212 prodejů s úvodní nulou. `pid_stop_line_hist.line_code` není FK na omezený interní číselník. | Interní číslo linky není GTFS route_id; přímé spojení nefunguje. Číslo linky samo nemusí být globálně unikátní. Join PID linek jen přes kód může zaměnit druh dopravy. Nepoužívaná čísla linek ve zdrojích nejsou nutně vady. | Sjednotit normalizaci line_id/stop_id ve všech doménách a společné klíče včetně druhu dopravy nebo namespace tam, kde je potřeba. Určit referenční tabulku pro úplnou síť a interní podmnožinu; zachovat raw hodnoty a sjednotit DQ pro mapování. |

### 21. Mapování zastávek na uzly a tarifní pásma (S3 + S1 + S2)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Společná prostorová úroveň kontrol, prodejů a podnětů. | S3 §2.7–2.9, 2.14: uzel `node_id`, průměrné souřadnice, STOP_NAME/STOP_ID, STOP_ID přes EXACT_MATCH podnětů; 109 ze 130 kódů má jednoznačný název, skutečné přiřazení uzlu ještě neověřeno. Pásmo dle druhu dopravy, jinak návrh P. | Název mapy `map_internal_stop_to_gtfs_stop` neodpovídá cíli uzel PID. Klíč mapy neobsahuje kontext linky/obce potřebný k rozlišení jmen (Háje). 21 kódů bez názvu není totéž co 21 % prodejů. Uzel může mít více pásem; fallback P může být chybný. | Potvrdit grain mapy a cílový klíč `node_id`, případně zpřesnit název. Zahrnout kontext do mapování nebo nejednoznačný případ nechat unmatched/ambiguous. Ověřit 109 názvů, referenční pokrytí GTFS/PID a podíl dotčených transakcí. Pásmo bez jednoznačné shody nevymýšlet; souřadnice uzlu výslovně označit jako aproximaci. |

### 22. Hotspoty a pokrytí kontrolami (S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Měřitelné otázky 1 a 2 bez neplatných jmenovatelů. | S3 §4 Q1–2: případy na prodej podle kanálu a druhu dopravy, stabilita top 5 % ve 4 ze 7 měsíců, uzly bez kontroly případně omezit na obsluhované kontrolované linky. | Zdroj obsahuje kontroly s přirážkou, ne všechny kontroly/cestující. Jmenovatele metra a ostatní dopravy nelze přímo srovnávat. Zúžení sítě pouze na kontrolované linky mění význam pokrytí. Nulový jmenovatel a nepárovaná lokace mohou vytvářet falešné hotspoty. | Se S4 schválit název proxy metriky, kohortu, filtry SUCCESS/deduplikace, prahovou četnost a nulový jmenovatel. Potvrdit změnu 4 z 8 na 4 ze 7 a rozsah sítě pro Q2; odlišit celou síť od pokrytí kontrolovaných linek. |

### 23. Počasí, časové klíče a ingest (S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jedna odpovídající hodina počasí k prodeji. | S3 §2.16, Q3: grain čas × latitude × longitude, 8 016 GMT a 48 s NULL zónou, celkem 8 064 hodin; spojení přes místní datum a hodinu. W02 navrhuje karanténu. | Počet řádků rovný počtu hodin neprokazuje úplnost (mohou existovat překryvy a mezery). Lokální hodina se při změně času může opakovat; při více bodech se JOIN násobí. Neznámá zóna může být doložena konfigurací API. | Ověřit unikátnost, mezery a překryv na skutečném klíči, parametr časové zóny denního ingestu a pravidlo náhrady archivu. Spojovat přes UTC hodinu a určený bod po potvrzení zóny prodejů. Pokud zónu nelze doložit, zachovat karanténu. |

### 24. Chybějící externí data a rozsah otázek (S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Dostupnost dimenzí pro prostorové a turistické analýzy. | S3 §2.10, 2.17–2.19, Q2/Q4: hranice MČ nejsou v Bronze; svátky jen 2026–2027; ČSÚ ubytování jen roční 2025, prodeje 2026. U obyvatelstva nejsou ověřeny kódy ani členění celkem. | Bez hranic nelze přiřadit MČ; chybí svátky pro kontroly 2024–2025. Roční ČSÚ 2025 neumožní měsíční korelaci roku 2026. Součet věkových a pohlavních skupin může zahrnovat i agregované řádky. | S Bronze domluvit GeoJSON včetně licence a identifikátoru, svátky 2024–2025 a případně měsíční ČSÚ za relevantní období; pokud nejsou dostupné, schválit zúžení otázek. Ověřit územní klíč a nepřekrývající se grain obyvatelstva. Zemi registrace nezaměňovat za občanství/turistu. |

### 25. Podněty cestujících a návaznost na reklamace (S3)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Jednotný model témat, času a výsledku podnětů. | S3 §2.15, Q16: 38 podkategorií mapovaných na 11 kategorií; 169 incidentů po podání; `resolved_at` chybí u 104 otevřených. Podnět nemá CASE_ID ani INSPECTOR_SK; porovnání reklamací jen podle linky × měsíce. | Zjištěná závislost podkategorie → kategorie vyžaduje validaci i pro další verze číselníku. Agregované porovnání neprokazuje vazbu konkrétního podnětu na kontrolu. Záměna času incidentu a času podání může posunout měsíc a podíly. | Potvrdit grain číselníku, referenční čas výpočtu a pravidla pro nevyřízené podněty. Zachovat pouze agregovanou vazbu na reklamace, vymezit relevantní typ COMPLAINT a jmenovatel. DQ u časových a významových nesrovnalostí posoudit před opravou. |

## Integrace výstupů

### 26. Rozsah a jednotný Silver model (všechny squady)

| Význam | AS-IS | Připomínka | Nutné vyřešit |
| --- | --- | --- | --- |
| Integrovaný model a uzavření závislostí na Bronze a business definicích. | S1 pokrývá Q5/6/7/8/14, S2 Q10/11/12/13/15, S3 Q1/2/3/4/16. S3 staví na GTFS/PID bez stop_times; žádný z těchto návrhů nemodeluje Q9/Golemio. S4 má zatím devět definic. | Z modelů nelze dovodit schválené vypuštění Q9 ani úplnou implementační připravenost. Část optional i core metrik (např. platnost jízdenky, hotspot, kampaně, mezní výnos) nemá definitivní jednotnou definici. | Potvrdit rozsah s vyučujícími/Bronze, sjednotit jeden ERD a katalog a doplnit S4 definice pro všechny schválené otázky. Otevřené body řešit v existujících issues #10 (model), #13 (definice), #1 (katalog/DQ), #3 (Bronze/Governance) a #5 (V2); nevytvářet paralelní standard. |

---

*Poznámka: Jde o kontrolu návrhů a jejich vzájemné konzistence, nikoli o nezávislé přepočítání profilace nad Bronze nebo schválení nových pravidel. Aktuální GitHub stav ani konfigurace Lakehouse nebyly v tomto review znovu ověřeny. Zjištění vycházejí z dodaných verzí modelů, dosavadních projektových dohod a dostupného zdrojového schématu. Návrhy řešení vyžadují potvrzení odpovědnými guildami nebo vyučujícími.*
