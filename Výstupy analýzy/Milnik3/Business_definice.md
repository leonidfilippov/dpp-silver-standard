# Business definice a význam dat – Squad 4

Guilda Silver · Tým: 01 · Autor: Jaroslav Křížek, Jan Lácha, Adam Simajchl, Adam Mácha, Damir Rakhimbekov

Podklad: prezentace „Co data znamenají pro dopravní podnik" a soubor business otázek (verze 1.0).

**Legenda.** Podle zadání guildy je každý neověřený klíč, sloupec, stav nebo předpoklad označen jako *(k ověření)*. Byznys pravidla, která z dat nevyplývají a která jsme zvolili my, jsou uvedena jako **Rozhodnutí k ověření** a je třeba je potvrdit. Přehled je v sekci „Otevřené body“. „Ověřeno na Bronze" znamená, že hodnoty a počty vyšly z dotazů nad našimi tabulkami `bronze_*` v lakehouse. Názvy sloupců u tabulek z Fabric SQL (POHLEDAVKA, PLATBA, REFUND, COLLECTION_VYMAHANI, CLAIM_REKLAMACE_POKUTY, PREPRAVNI_KONTROLA, CESTUJICI) vycházejí ze schématu v našem Bronze. Sloupce z Azure SQL (TICKET_SALE, APP_SESSION, APP_USER) jsou ověřeny v Exploreru mirrorované databáze.

## Společné předpoklady

- Přirážka podle pid.cz (stav k 1. 1. 2026): 2 000 Kč základní, 1 500 Kč při zaplacení do 15 dnů, 1 200 Kč při zaplacení na místě. V Bronze má `surcharge_original` u všech 5 000 pohledávek hodnotu 2 000,00 a `surcharge_due` nabývá hodnot 1 200 (3 606×), 1 500 (673×), 2 000 (675×) a 0 (46×). Ověřeno: hodnotu 0 mají právě zrušené pohledávky (46 z 53 se stavem `CANCELLED`) a nesouvisí s uznanou reklamací.
- Vazby ve zdroji vedou přes technické klíče `_sk`: `receivable_sk`, `payment_sk`, `claim_sk`, `inspection_case_sk`.
- `PREPRAVNI_KONTROLA.person_id` odkazuje na `CESTUJICI.person_sk`. Ověřeno na Bronze: všech 5 000 kontrol má `person_id` vyplněné a každé má odpovídajícího cestujícího (0 sirotků).
- Data Azure SQL jsou dostupná v mirrored databázi (schéma `src`: APP_CAMPAIGN, APP_EVENT, APP_SESSION, APP_STORE_REVIEW, APP_USER, TICKET_SALE). Počty řádků podle stavu replikace k 24. 11. 2026: TICKET_SALE 1 082 707, APP_EVENT 2 355 391, APP_STORE_REVIEW 3 152, APP_CAMPAIGN 8. Názvy sloupců TICKET_SALE, APP_SESSION a APP_USER jsou ověřeny z Exploreru mirroru (viz definice 8 a 9). V mirroru jsou časové údaje (`SALE_TIMESTAMP`, `CREATED_AT`, `UPDATED_AT`, `SESSION_START`, `SESSION_END`, `REGISTERED_AT`) uloženy jako text bez časové zóny. Zadání uvádí období dat 1. 1. – 1. 8. 2026 a možnost změn, skutečný rozsah je *(k ověření)*.
- Vazby mezi tabulkami Bronze (platba → pohledávka, vymáhání → pohledávka, pohledávka → kontrola, reklamace → kontrola, vratka → reklamace a platba) jsou ověřeny: záznamů bez nadřazeného záznamu je 0. Jedna kontrola má nejvýše jednu reklamaci (450 reklamací = 450 různých `inspection_case_sk`).
- Všechny definice se počítají ve Silver jednou (číselníky, příznaky). Dotazy je používají a nepočítají je znovu.

---

## 1. Čistý výnos z přirážek

**Význam.** Koruny z přirážek, které DPP skutečně zůstaly.

**Výpočet.** `čistý výnos = zaplaceno − vráceno`
- *Zaplaceno*: součet úspěšných plateb k pohledávce (`payment_status = 'SUCCESS'`) – na místě, do 15 dnů i později, včetně plateb po vymáhání. Neúspěšné platby (`FAILED`) se nepočítají.
- *Vráceno*: součet dokončených vratek po uznané reklamaci (`refund_status = 'COMPLETED'`). Vratky ve stavech `FAILED`, `REQUESTED` a `PROCESSING` se nepočítají.
- Výnos se přiřazuje k **měsíci kontroly**, ne k měsíci platby.
- Náklady vymáhání do výnosu nevstupují.

**Zdrojové sloupce a stavy.**
- PLATBA: `payment_amount`, `payment_status`, `receivable_sk`
- REFUND: `refund_amount`, `refund_status`, `payment_sk`, `claim_sk`
- POHLEDAVKA: `receivable_sk`, `inspection_case_sk`
- PREPRAVNI_KONTROLA: `inspection_case_sk`, `inspection_date`
- Řetěz propojení: platba → pohledávka → kontrola → měsíc kontroly.
- Stavy (ověřeno na Bronze): platby `SUCCESS` 4 555, `FAILED` 27; vratky `COMPLETED` 139, `FAILED` 6, `REQUESTED` 1, `PROCESSING` 1.

**Výjimky.**
- Platba vyšší než přirážka může obsahovat náklady vymáhání (náklady se berou z `additional_cost`, ne z částky platby). Náklady vymáhání jsou evidovány v `additional_cost` u kroků `COURT_PROCEEDING` a `ENFORCEMENT` (viz definice 3). **Rozhodnutí k ověření:** náklady vymáhání se neodečítají od čistého výnosu a vykazují se samostatně.
- Platba bez pohledávky (sirotek) se do výnosu nezapočítá a vykáže se v DQ. Ověřeno na Bronze: sirotků je 0, všech 4 582 plateb má pohledávku.
- Ověřeno na Bronze: každá pohledávka má nejvýše jednu platbu (4 582 plateb = 4 582 různých `receivable_sk`). Platí to i pro 27 neúspěšných plateb (`FAILED`), takže pohledávka s neúspěšnou platbou nemá žádnou úspěšnou. Pro výnos se tedy počítají jen platby `SUCCESS`. Zbývajících 418 pohledávek nemá platbu vůbec.

**Otevřené otázky.**
- Reklamace (`refund_amount` v CLAIM_REKLAMACE_POKUTY) i vratka (`refund_amount` v REFUND) obsahují částku vratky. Který údaj je pro výnos směrodatný? V Bronze je 165 uznaných reklamací (116 `ACCEPTED` + 49 `PARTIALLY_ACCEPTED`) a 147 vratek (139 dokončených), takže ne každá uznaná reklamace má dokončenou vratku. **Rozhodnutí k ověření:** směrodatná je vratka z REFUND ve stavu `COMPLETED` (skutečně vyplaceno), částka v reklamaci je jen nárok.

---

## 2. Výtěžnost

**Význam.** Jaká část předepsaných přirážek se skutečně vybrala.

**Výpočet.** `výtěžnost = čistý výnos ÷ předepsáno`, kde *předepsáno* je součet přirážek všech pohledávek. Stejné období a stejná skupina pohledávek v čitateli i jmenovateli (měsíc kontroly).

**Zdrojové sloupce.** POHLEDAVKA: `surcharge_original`, `surcharge_due`, `status`, `receivable_sk`. Čistý výnos viz definice 1.

**Výjimky.** Pohledávky ve stavu `CANCELLED` (53) a pohledávky se `surcharge_due = 0.00` (46). Ověřeno na Bronze: 46 pohledávek se `surcharge_due = 0.00` jsou všechno `CANCELLED`, zbylých 7 zrušených má 2 000,00. **Rozhodnutí k ověření:** zrušené pohledávky se do jmenovatele nezahrnují a vykazují se zvlášť.

**Otevřené otázky.**
- Je „předepsáno" `surcharge_original`, nebo `surcharge_due`? Ověřeno na Bronze: `surcharge_original` je u všech 5 000 pohledávek 2 000,00, zatímco `surcharge_due` odráží slevy při včasné úhradě a nulové částky (rozdělení viz Společné předpoklady). Volba závisí na metodice DPP (původní předpis, nebo reálně požadovaná částka). **Rozhodnutí k ověření:** „předepsáno“ je `surcharge_due`.
- `surcharge_due` na pohledávce se po uznané reklamaci nemění. Ověřeno na Bronze: u všech 450 reklamací je `surcharge_before` rovno `surcharge_due` (`ACCEPTED` 116, `PARTIALLY_ACCEPTED` 49 a reklamace bez výsledku 14; u `REJECTED` 260 a `WITHDRAWN` 11 je rovno i `surcharge_after`). Pokles přirážky je tedy jen v reklamaci. „Předepsáno“ podle `surcharge_due` tak u uznaných reklamací zahrnuje i část, která už není požadovaná, a výtěžnost vychází o něco nižší. Zůstatek `outstanding_amount` uznanou reklamaci zohledňuje *(k ověření, zda má jmenovatel používat `surcharge_after` u uznaných reklamací)*.
- Jak se výtěžnost vykazuje při nulovém jmenovateli *(k ověření, návrh: `NULL`, ne 0 %)*.
- Výtěžnost podle cesty vymáhání (otázka 5) potřebuje přiřazení plateb ke kroku vymáhání. **Rozhodnutí k ověření:** platba patří poslednímu kroku vymáhání s `action_date` před datem platby.

---

## 3. Nevymahatelná pohledávka

**Význam.** Pohledávka, u které vymáhání došlo do konečného kroku a která není plně uhrazená.

**Výpočet.**
- Počítá se: pohledávka, která došla až ke kroku `COURT_PROCEEDING` nebo `ENFORCEMENT` a není plně uhrazená ani zrušená. U částečné úhrady jen neuhrazený zůstatek (`outstanding_amount`). Za konečný krok se tedy považuje soud nebo exekuce *(předpoklad, k ověření)*.
- Nepočítá se: plně uhrazená pohledávka (`PAID`), zrušená pohledávka (`CANCELLED`), pohledávka ve lhůtě (`OPEN`) a pohledávka, která je ve vymáhání, ale konečného kroku ještě nedosáhla.
- Ve Silver vznikne číselník kroků vymáhání s příznakem „konečný ano / ne" (konečné jsou `COURT_PROCEEDING` a `ENFORCEMENT`, *k ověření*).
- **Rozhodnutí k ověření:** nevymahatelnost se odvozuje z kroků vymáhání (soud nebo exekuce), ne ze stavu pohledávky. Stavy `OVERDUE` (193), `COLLECTION` (189) a `PARTIALLY_PAID` (115) slouží jen jako kontrola. Exekuce má v datech jen stav `OPEN`, takže neúspěšné ukončení exekuce nelze poznat *(k ověření)*.

**Zdrojové sloupce a stavy.**
- COLLECTION_VYMAHANI: `receivable_sk`, `action_type`, `action_date`, `status`, `amount_at_action`, `additional_cost`
- POHLEDAVKA: `status`, `surcharge_due`, `outstanding_amount`
- CLAIM_REKLAMACE_POKUTY: `claim_status`, `resolution`, `inspection_case_sk`

**Výjimky.** Zrušená pohledávka po uznané reklamaci (stav `CANCELLED`). Ověřeno na Bronze: zrušení z uznané reklamace automaticky nevyplývá, zrušeno je jen 7 ze 116 uznaných reklamací (`ACCEPTED`). Všech 7 zrušených pohledávek s přirážkou 2 000 Kč má uznanou reklamaci (`ACCEPTED`, `surcharge_after` 0). Zbylých 46 zrušených (přirážka 0) uznanou reklamaci nemá. Uznané reklamace jsou ve stavech `PAID` (150), `CANCELLED` (7), `OVERDUE` (4), `COLLECTION` (2), `OPEN` (1) a `PARTIALLY_PAID` (1), takže většina z nich přišla až po zaplacení a řeší se vratkou.

**Otevřené otázky.**
- Které hodnoty `action_type` jsou konečné kroky. Ověřeno na Bronze, kombinace v datech: `REMINDER` + `COMPLETED` (583), `LEGAL_HANDOVER` + `COMPLETED` (190), `COURT_PROCEEDING` + `COMPLETED` (117) a `OPEN` (17), `ENFORCEMENT` + `OPEN` (69). Soudní řízení a exekuce jsou podle posloupnosti zadání (upomínka → exekuce) nejpozdější kroky, ale **`ENFORCEMENT` má v datech jen stav `OPEN`** a žádný dokončený. Zda konečný krok znamená dokončený soudní krok, nebo samotné zahájení exekuce, je *(k ověření)*.
- Stavy pohledávky v Bronze (ověřeno): `PAID` 4 440, `OVERDUE` 193, `COLLECTION` 189, `PARTIALLY_PAID` 115, `CANCELLED` 53, `OPEN` 10.
- Zůstatek pohledávky nese POHLEDAVKA v sloupci `outstanding_amount` a ověřeno na Bronze, že odpovídá `surcharge_due` minus zaplaceno (platby `SUCCESS`) u 4 975 z 5 000 pohledávek, včetně všech 115 `PARTIALLY_PAID`. Všech 25 neshod má uznanou reklamaci a zůstatek odpovídá `surcharge_after` z reklamace minus zaplaceno (nejméně 0): 7 `CANCELLED` s `ACCEPTED` (`surcharge_after` 0), 11 `PAID` s `ACCEPTED` (`surcharge_after` 0, zaplaceno 500, 750 nebo 1 000 Kč, zůstatek 0), 1 `PAID` s `PARTIALLY_ACCEPTED` (`surcharge_after` 1 000, zaplaceno 1 000) a 6 pohledávek `OVERDUE` a `COLLECTION` s `PARTIALLY_ACCEPTED` (zůstatek 50, 200, 600 nebo 1 000 Kč, platba žádná). `outstanding_amount` tedy zohledňuje uznanou reklamaci, zatímco `surcharge_due` ne. Pro neuhrazený zůstatek ve vymáhání se proto používá `outstanding_amount`. Sloupec `amount_at_action` ve vymáhání je naopak dluh v době kroku. Ověřeno na Bronze (976 kroků vymáhání, platby `SUCCESS`): `amount_at_action` je u všech kroků buď `surcharge_due − zaplaceno` (777 kroků u pohledávek bez platby a 116 u částečně zaplacených), nebo celá částka `surcharge_due` u pohledávek, které jsou částečně zaplacené (83 kroků). Jiná hodnota se nevyskytla. Ověřeno porovnáním `action_date` a `payment_timestamp`: `amount_at_action` je dluh v době kroku. Z 83 kroků s celou částkou je 80 před platbou a 3 ve stejný den. Z 116 kroků se zbývající částkou je 111 po platbě, 4 před platbou a 1 ve stejný den (5 výjimek není z dat vysvětleno *(k ověření)*). Platba, která přijde po kroku, se do `amount_at_action` nepropisuje. `additional_cost` (ověřeno na Bronze): náklady mají jen kroky `COURT_PROCEEDING` (87 ze 117 dokončených a 12 ze 17 otevřených, 0 až 1 500 Kč) a `ENFORCEMENT` (všech 69, 1 000 až 2 500 Kč). `REMINDER` a `LEGAL_HANDOVER` mají vždy 0. **Rozhodnutí k ověření:** náklady vymáhání se neodečítají od čistého výnosu a vykazují se samostatně.

---

## 4. Recidivista

**Význam.** Osoba, která má aspoň dvě kontroly bez platné jízdenky během 12 po sobě jdoucích měsíců.

**Výpočet.**
- Počítá se každá kontrola téže osoby s prokázanou totožností (`identification_provided = 'Y'`), spojená přes pseudonym. Zaplacené i nezaplacené kontroly.
- Nepočítá se kontrola s uznanou reklamací (`claim_status = 'RESOLVED'` a `resolution = 'ACCEPTED'`).
- Kontrola bez prokázané totožnosti (`identification_provided = 'N'`) se vykazuje zvlášť.
- Osoby se nikdy nespojují přes jméno ani e-mail. Uživatele aplikace lze s cestujícím propojit přes `person_crm_id` (viz definice 8).

**Zdrojové sloupce.**
- PREPRAVNI_KONTROLA: `person_id`, `inspection_date`, `inspection_case_sk`, `identification_provided`
- CESTUJICI: `person_sk`, `person_crm_id`
- CLAIM_REKLAMACE_POKUTY: `inspection_case_sk`, `claim_status`, `resolution`

**Výjimky.** Kontrola bez totožnosti, kontrola s uznanou reklamací.

**Otevřené otázky.**
- Počítá se kontrola s částečně uznanou reklamací (`PARTIALLY_ACCEPTED`)? Definice 7 ji řadí mezi úspěšné reklamace, zde je vyloučena jen úplně uznaná. **Rozhodnutí k ověření:** kontrola s částečně uznanou reklamací se do recidivy počítá, protože pokuta zůstala (jen nižší). Vylučuje se pouze `ACCEPTED`. Definice 7 řadí `PARTIALLY_ACCEPTED` mezi úspěšné reklamace, což se týká reklamace, ne přestupku.
- V Bronze jsou `person_sk` i `person_crm_id` unikátní. Duplicity jiného typu (stejný člověk pod více klíči) jsme neověřovali *(k ověření)*.
- Pokrývají kontroly 12 měsíců? Ověřeno na Bronze: `MIN(inspection_date)` je 2024-10-28 a `MAX(inspection_date)` je 2026-11-01, takže 12měsíční okno lze použít.
- Kontrolu lze propojit s účtem v aplikaci přes `person_crm_id` (vazba je ověřená squady 1 a 2, viz definice 8). Pro určení recidivy se nepoužívá, využívá se při otázkách 11 a 15.
- Hodnoty `identification_provided` (ověřeno): `'Y'` 4 852×, `'N'` 148×.

---

## 5. Zvýhodněná úhrada

**Význam.** Nižší přirážka zaplacená na místě nebo do 15 dnů od kontroly.

**Výpočet.** Platba na místě (`paid_on_site = 'Y'`) nebo platba s `payment_timestamp` nejpozději v `discount_deadline`. Částka je nižší než základní přirážka (`surcharge_due < surcharge_original`). Ověřeno na Bronze: 0 Kč přirážka a uznaná reklamace spolu nesouvisejí (spojení přes `inspection_case_sk`: 0,00 mají jen 2 zamítnuté reklamace, žádná uznaná). Uznané reklamace jsou mezi 1 200 (80), 1 500 (13) a 2 000 (23) Kč. **Rozhodnutí k ověření:** uznaná reklamace zvýhodněnou úhradu nevylučuje, řídí se skutečnou sazbou `surcharge_due`.

**Zdrojové sloupce.**
- POHLEDAVKA: `surcharge_original`, `surcharge_due`, `discount_deadline`, `issue_date`, `due_date`
- PLATBA: `payment_timestamp`, `payment_amount`, `payment_status`
- PREPRAVNI_KONTROLA: `paid_on_site`, `inspection_date`

**Výjimky.** Platba nižší než základní přirážka (1 200 Kč nebo 1 500 Kč) je běžný stav, ne chyba, a nesmí do karantény.

**Otevřené otázky.**
- `discount_deadline` je datum kontroly + 15 dnů. Ověřeno na Bronze: rozdíl je u všech 5 000 pohledávek přesně 15 dnů.
- Sazby v Bronze (ověřeno): `surcharge_original` je vždy 2 000,00, `surcharge_due` je 1 200,00 (3 606×), 1 500,00 (673×), 2 000,00 (675×) a 0,00 (46×). Podle stavů: 1 200 Kč mají jen `PAID` (3 606), 1 500 Kč `PAID` (664), `PARTIALLY_PAID` (6) a `OPEN` (3), 2 000 Kč mají všechny `OVERDUE` a `COLLECTION` a část `PAID` (170). Ověřeno na Bronze spojením s PLATBA (platby `SUCCESS`, porovnání `payment_timestamp` s `discount_deadline`): 1 200 Kč mají všechny zaplacené pohledávky platící v termínu (3 606), 1 500 Kč mají `PAID` (664) a `PARTIALLY_PAID` (6) s platbou v termínu a 3 pohledávky `OPEN` bez platby. 2 000 Kč mají pohledávky bez platby (`OVERDUE` 193, `COLLECTION` 189, `OPEN` 7, `CANCELLED` 7) a platby po termínu (`PAID` 165, `PARTIALLY_PAID` 60). Zvýhodnění tedy platí: 1 200 Kč na místě a 1 500 Kč při úhradě v termínu. Výjimky: 5 pohledávek `PAID` a 49 `PARTIALLY_PAID` má platbu v termínu, ale přirážku 2 000 Kč. Ověřeno na Bronze: všech 54 plateb je nižších než 2 000 Kč (500, 750 nebo 1 000 Kč), šlo tedy o částečné úhrady a zvýhodněná sazba se při nich nepřiznala. Sazba 1 500 Kč se přiznává jen při úhradě v termínu. **Rozhodnutí k ověření:** sleva 1 200 Kč platí jen u platby na místě a 1 500 Kč jen při úhradě celé částky do 15 dnů. U 5 pohledávek `PAID` s platbou v termínu je zaplaceno jen 500 nebo 1 000 Kč z 2 000 Kč. Ověřeno na Bronze: nejde o vadu dat. Všech 12 takových pohledávek `PAID` (5 s platbou v termínu a 7 po termínu) má uznanou reklamaci (11 `ACCEPTED` se `surcharge_after` 0, 1 `PARTIALLY_ACCEPTED`) a zůstatek 0 odpovídá reklamaci.
- `paid_on_site` (ověřeno): `'Y'` 3 606× (vždy s `identification_provided = 'Y'`), `'N'` 1 394×. Počet `paid_on_site = 'Y'` se shoduje s počtem pohledávek se `surcharge_due = 1200.00` (oba 3 606). Ověřeno: shoda platí i na úrovni záznamů, protože platby na místě jsou v den kontroly (viz definice 6) a pohledávky s 1 200 Kč mají všechny stav `PAID` s platbou v termínu.

---

## 6. Doba úhrady

**Význam.** Počet dní od kontroly do plné úhrady pohledávky.

**Výpočet.** `datum plné úhrady − inspection_date`. Plná úhrada nastává, když zaplaceno dosáhne požadované částky (`surcharge_due`) *(předpoklad, k ověření: u 12 pohledávek `PAID` s uznanou reklamací je zaplaceno méně než `surcharge_due`, protože požadovaná částka je podle reklamace nižší)*. U platby na místě (`paid_on_site = 'Y'`) je doba 0. Ověřeno na Bronze (platby `SUCCESS`, rozdíl kalendářních dnů mezi `inspection_date` a `payment_timestamp`): 3 591 z 3 606 plateb na místě je v den kontroly (0 dní), 15 následující den. U ostatních plateb (`'N'`, 949) je doba 1 až 75 dnů, přičemž 724 plateb je do 15 dnů (přibližně rovnoměrně, 42 až 55 denně) a 225 po 15 dnech (2 až 9 denně). Platba v den kontroly u `'N'` v datech není.

**Zdrojové sloupce.** PREPRAVNI_KONTROLA: `inspection_date`, `paid_on_site`. PLATBA: `payment_timestamp`, `payment_amount`, `payment_status`. POHLEDAVKA: `surcharge_due`, `status`.

**Výjimky.** Neuhrazená pohledávka má dobu úhrady `NULL`, ne nulu. 15 plateb na místě je zaznamenaných až následující den po kontrole. Vysvětlením může být platba po půlnoci nebo posun časové zóny *(k ověření)*. Časová zóna u `payment_timestamp` je podle souboru business otázek (verze 1.0) Europe/Prague, protože Fabric SQL je v této zóně *(k ověření na datech)*. `INSPECTION_TIME` je v Bronze uloženo jako datum 1970-01-01 plus čas, takže pro přesnější výpočet se musí `inspection_date` a čas složit do jednoho časového údaje.

**Otevřené otázky.**
- Jak se doba počítá u částečných úhrad (datum poslední platby, nebo datum dosažení plné částky) *(k ověření)*. Každá pohledávka má nejvýše jednu platbu, takže „datum plné úhrady“ je zatím datum této platby *(předpoklad, k ověření)*.
- Jak se pracuje s pohledávkami, které se zaplatily po vymáhání *(k ověření)*.

---

## 7. Úspěšná reklamace

**Význam.** Reklamace uznaná zcela nebo zčásti.

**Výpočet.** Reklamace s `claim_status = 'RESOLVED'` a `resolution` v `'ACCEPTED'` nebo `'PARTIALLY_ACCEPTED'`. Ověřeno na Bronze: u všech 116 `ACCEPTED` a 49 `PARTIALLY_ACCEPTED` je `surcharge_after` nižší než `surcharge_before`, u `REJECTED` (260) a `WITHDRAWN` (11) je beze změny. Pokles přirážky tedy lze použít jako kontrolu.

**Zdrojové sloupce.** CLAIM_REKLAMACE_POKUTY: `claim_status`, `resolution`, `claim_reason`, `submitted_at`, `resolved_at`, `surcharge_before`, `surcharge_after`, `refund_amount`. Navíc je ve zdroji `submission_channel`.

**Výjimky.** Nevyřízená reklamace (`resolved_at` je `NULL`, stavy `OPEN` a `IN_REVIEW`) a stažená reklamace (`CANCELLED` + `WITHDRAWN`) není ani úspěšná, ani neúspěšná.

**Otevřené otázky.**
- Hodnoty `claim_status` a `resolution` v Bronze (ověřeno, celkem 450): `RESOLVED` + `ACCEPTED` 116, `RESOLVED` + `PARTIALLY_ACCEPTED` 49, `RESOLVED` + `REJECTED` 260, `CANCELLED` + `WITHDRAWN` 11, `IN_REVIEW` + `NULL` 9, `OPEN` + `NULL` 5.
- Uznání zčásti (49) vždy snižuje `surcharge_after` (ověřeno na Bronze).

---

## 8. Aktivní uživatel

**Význam.** Uživatel aplikace s aspoň jednou relací za posledních 30 dní.

**Výpočet.** Počet uživatelů, kteří mají v daném okně 30 dní aspoň jednu relaci.

**Zdrojové sloupce (ověřeno v Exploreru mirroru).** APP_SESSION: `session_id`, `app_user_id`, `session_start`, `session_end`, `os`, `app_version`, `entry_point`, `campaign_id`. APP_USER: `app_user_id`, `registered_at`, `first_name`, `last_name`, `birth_date`, `email`, `person_crm_id`, `os`, `language`, `profile_category`, `acquisition_source`, `push_opt_in`. Aktivita se počítá z `session_start` a uživatel se páruje přes `app_user_id`. Časové sloupce jsou v mirroru textové, před výpočtem se musí převést na datum a čas.

**Výjimky.** Relace bez přiřazeného uživatele *(k ověření, v mirroru bez dotazu nezjistíme, zda má každá relace uživatele v APP_USER)*. V APP_USER není vidět příznak testovacího účtu, takže testovací účty se podle sloupců nedají vyloučit *(k ověření)*. `session_end` je v části relací prázdný (`NULL`), pro aktivního uživatele to nevadí, protože se používá `session_start`. APP_USER obsahuje osobní údaje (jméno, e-mail, datum narození), které se v Silver musí pseudonymizovat podle pravidel T13.

**Otevřené otázky.**
- Okno „posledních 30 dní" se musí vztahovat k referenčnímu datu (například konec měsíce), ne k dnešku, protože data mají omezený rozsah. Skutečný rozsah dat je *(k ověření; v náhledu 1 000 řádků jsou relace z června 2026)*.
- Časová zóna u `session_start` není z typu poznat (text bez zóny) *(k ověření)*.
- Vazba `APP_USER.person_crm_id` na CESTUJICI je ověřená: podle zpětné vazby guildy ji potvrdily squady 1 a 2 (10 746 uživatelů aplikace). Slouží k propojení aplikace s kontrolami a pokutami. Ověření jsme sami neprováděli.

---

## 9. Zpoždění záznamu

**Význam.** O kolik později se prodej zapsal do databáze, než proběhl.

**Výpočet.** `čas zápisu prodeje do databáze − čas prodeje`, vyjádřeno v minutách.

**Zdrojové sloupce (ověřeno v Exploreru mirroru).** TICKET_SALE: `ticket_sale_sk`, `ticket_sale_id`, `sale_timestamp`, `sale_date`, `channel`, `ticket_type`, `passenger_category`, `validity_minutes`, `price_amount`, `currency`, `payment_method`, `device_id`, `line_id`, `stop_id`, `transaction_status`, `net_revenue_amount`, `created_at`, `updated_at`. Čas prodeje je `sale_timestamp`, čas zápisu do databáze je `created_at` *(předpoklad podle názvu a prvních řádků, k ověření)*. Sloupec `updated_at` slouží k poznání změn řádku. Všechny časové sloupce jsou v mirroru textové.

**Výjimky.** Záporné zpoždění je vada dat. V náhledu prvních řádků je zpoždění kladné a vychází na minuty (například prodej 15:53:11, zápis 15:56:23), ale plná distribuce zatím ověřena není. Storna a změněné řádky mají více verzí *(k ověření)*.

**Otevřené otázky.**
- Je pro zpoždění správný `created_at`, nebo `updated_at`? **Rozhodnutí k ověření:** `created_at`, protože `updated_at` se při změně řádku mění *(předpoklad, že `created_at` je čas zápisu do databáze, k ověření)*.
- Časová zóna u obou časů není z typu poznat *(k ověření)*.
- Jak počítat zpoždění u řádků, které se po prvním načtení změnily. **Rozhodnutí k ověření:** bere se první verze řádku.

---

## Otevřené body

**Rozhodnutí k ověření (pravidla, která data neurčují a která jsme zvolili my).**
- Zrušené pohledávky (`CANCELLED`) se do jmenovatele výtěžnosti nezahrnují a vykazují se zvlášť.
- Náklady vymáhání (`additional_cost`) se neodečítají od čistého výnosu, vykazují se samostatně.
- Směrodatná vratka je REFUND ve stavu `COMPLETED`.
- „Předepsáno“ je `surcharge_due`.
- `PARTIALLY_ACCEPTED` je úspěšná reklamace (definice 7), ale do recidivy se přestupek počítá.
- Sleva 1 200 Kč jen na místě, 1 500 Kč jen při úhradě celé částky do 15 dnů, uznaná reklamace slevu nevylučuje.
- Zpoždění záznamu se počítá z `created_at`, u změněných řádků z první verze.
- Nevymahatelná je pohledávka, která došla k soudu nebo exekuci a není plně uhrazená ani zrušená. Platba se přiřazuje poslednímu kroku vymáhání před datem platby.

**K ověření (nejasnosti v datech).**
- ENFORCEMENT má jen stav `OPEN`, žádný dokončený.
- 5 kroků vymáhání s neobvyklou částkou (`amount_at_action`) a otázka, zda je záměrem, že `surcharge_due` zůstává po uznané reklamaci beze změny, zatímco `outstanding_amount` ji zohledňuje.
- 15 plateb na místě je až následující den po kontrole.
- Časové zóny u plateb, relací a prodejů (v mirroru jsou časy jako text).
- Testovací účty v APP_USER a skutečný rozsah dat.

---

## Souhrn

| Pojem | Business otázky | Hlavní zdroje |
|---|---|---|
| Čistý výnos | 5, 6, 14 | PLATBA, REFUND, POHLEDAVKA, PREPRAVNI_KONTROLA |
| Výtěžnost | 5 | POHLEDAVKA + čistý výnos |
| Nevymahatelná pohledávka | 5 | COLLECTION_VYMAHANI, POHLEDAVKA, CLAIM_REKLAMACE_POKUTY |
| Recidivista | 8, 15 | PREPRAVNI_KONTROLA, CESTUJICI, CLAIM_REKLAMACE_POKUTY |
| Zvýhodněná úhrada | 5, 8 | POHLEDAVKA, PLATBA, PREPRAVNI_KONTROLA |
| Doba úhrady | 5 | PREPRAVNI_KONTROLA, PLATBA, POHLEDAVKA |
| Úspěšná reklamace | 6, 11 | CLAIM_REKLAMACE_POKUTY |
| Aktivní uživatel | 13, 15 | APP_SESSION, APP_USER (sloupce ověřeny) |
| Zpoždění záznamu | 10, 14 | TICKET_SALE (sloupce ověřeny) |
