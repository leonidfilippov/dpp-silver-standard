# Business definice a význam dat – Squad 4

Guilda Silver · verze 1.0 (2. 12. 2026) · termín odevzdání 5. 12. 2026
Tým: 01 · Autoři: Jaroslav Křížek, Jan Lácha, Adam Simajchl, Adam Mácha, Damir Rakhimbekov



**Legenda.** Podle zadání guildy je každý neověřený klíč, sloupec, stav nebo předpoklad označen jako *(k ověření)*. Byznys pravidla, která z dat nevyplývají a která jsme zvolili my, jsou uvedena jako **Rozhodnutí k ověření** a je třeba je potvrdit. Přehled je v sekci „Otevřené body“. „Ověřeno na Bronze" znamená, že hodnoty a počty vyšly z dotazů nad našimi tabulkami `bronze\_\*` v lakehouse. Názvy sloupců u tabulek z Fabric SQL (POHLEDAVKA, PLATBA, REFUND, COLLECTION\_VYMAHANI, CLAIM\_REKLAMACE\_POKUTY, PREPRAVNI\_KONTROLA, CESTUJICI) vycházejí ze schématu v našem Bronze. Sloupce z Azure SQL (TICKET\_SALE, APP\_SESSION, APP\_USER) jsou ověřeny v Exploreru mirrorované databáze.

## Společné předpoklady

* Přirážka podle pid.cz (stav k 1. 1. 2026): 2 000 Kč základní, 1 500 Kč při zaplacení do 15 dnů, 1 200 Kč při zaplacení na místě. V Bronze má `surcharge\_original` u všech 5 000 pohledávek hodnotu 2 000,00 a `surcharge\_due` nabývá hodnot 1 200 (3 606×), 1 500 (673×), 2 000 (675×) a 0 (46×). Ověřeno: hodnotu 0 mají právě zrušené pohledávky (46 z 53 se stavem `CANCELLED`) a nesouvisí s uznanou reklamací.
* Vazby ve zdroji vedou přes technické klíče `\_sk`: `receivable\_sk`, `payment\_sk`, `claim\_sk`, `inspection\_case\_sk`.
* `PREPRAVNI\_KONTROLA.person\_id` odkazuje na `CESTUJICI.person\_sk`. Ověřeno na Bronze: všech 5 000 kontrol má `person\_id` vyplněné a každé má odpovídajícího cestujícího (0 sirotků).
* Data Azure SQL jsou dostupná v mirrored databázi (schéma `src`: APP\_CAMPAIGN, APP\_EVENT, APP\_SESSION, APP\_STORE\_REVIEW, APP\_USER, TICKET\_SALE). Počty řádků podle stavu replikace k 24. 11. 2026: TICKET\_SALE 1 082 707, APP\_EVENT 2 355 391, APP\_STORE\_REVIEW 3 152, APP\_CAMPAIGN 8. Názvy sloupců TICKET\_SALE, APP\_SESSION a APP\_USER jsou ověřeny z Exploreru mirroru (viz definice 8 a 9). V mirroru jsou časové údaje (`SALE\_TIMESTAMP`, `CREATED\_AT`, `UPDATED\_AT`, `SESSION\_START`, `SESSION\_END`, `REGISTERED\_AT`) uloženy jako text bez časové zóny. Zadání uvádí období dat 1. 1. – 1. 8. 2026 a možnost změn, skutečný rozsah je *(k ověření)*.
* Vazby mezi tabulkami Bronze (platba → pohledávka, vymáhání → pohledávka, pohledávka → kontrola, reklamace → kontrola, vratka → reklamace a platba) jsou ověřeny: záznamů bez nadřazeného záznamu je 0. Jedna kontrola má nejvýše jednu reklamaci (450 reklamací = 450 různých `inspection\_case\_sk`).
* Všechny definice se počítají ve Silver jednou (číselníky, příznaky). Dotazy je používají a nepočítají je znovu.

\---

## 1\. Čistý výnos z přirážek

**Význam.** Koruny z přirážek, které DPP skutečně zůstaly.

**Výpočet.** `čistý výnos = zaplaceno − vráceno`

* *Zaplaceno*: součet úspěšných plateb k pohledávce (`payment\_status = 'SUCCESS'`) – na místě, do 15 dnů i později, včetně plateb po vymáhání. Neúspěšné platby (`FAILED`) se nepočítají.
* *Vráceno*: součet dokončených vratek po uznané reklamaci (`refund\_status = 'COMPLETED'`). Vratky ve stavech `FAILED`, `REQUESTED` a `PROCESSING` se nepočítají.
* Výnos se přiřazuje k **měsíci kontroly**, ne k měsíci platby.
* Náklady vymáhání do výnosu nevstupují.

**Zdrojové sloupce a stavy.**

* PLATBA: `payment\_amount`, `payment\_status`, `receivable\_sk`
* REFUND: `refund\_amount`, `refund\_status`, `payment\_sk`, `claim\_sk`
* POHLEDAVKA: `receivable\_sk`, `inspection\_case\_sk`
* PREPRAVNI\_KONTROLA: `inspection\_case\_sk`, `inspection\_date`
* Řetěz propojení: platba → pohledávka → kontrola → měsíc kontroly.
* Stavy (ověřeno na Bronze): platby `SUCCESS` 4 555, `FAILED` 27; vratky `COMPLETED` 139, `FAILED` 6, `REQUESTED` 1, `PROCESSING` 1.

**Výjimky.**

* Platba vyšší než přirážka může obsahovat náklady vymáhání (náklady se berou z `additional\_cost`, ne z částky platby). Náklady vymáhání jsou evidovány v `additional\_cost` u kroků `COURT\_PROCEEDING` a `ENFORCEMENT` (viz definice 3). **Rozhodnutí k ověření:** náklady vymáhání se neodečítají od čistého výnosu a vykazují se samostatně.
* Platba bez pohledávky (sirotek) se do výnosu nezapočítá a vykáže se v DQ. Ověřeno na Bronze: sirotků je 0, všech 4 582 plateb má pohledávku.
* Ověřeno na Bronze: každá pohledávka má nejvýše jednu platbu (4 582 plateb = 4 582 různých `receivable\_sk`). Platí to i pro 27 neúspěšných plateb (`FAILED`), takže pohledávka s neúspěšnou platbou nemá žádnou úspěšnou. Pro výnos se tedy počítají jen platby `SUCCESS`. Zbývajících 418 pohledávek nemá platbu vůbec.

**Otevřené otázky.**

* Reklamace (`refund\_amount` v CLAIM\_REKLAMACE\_POKUTY) i vratka (`refund\_amount` v REFUND) obsahují částku vratky. Který údaj je pro výnos směrodatný? V Bronze je 165 uznaných reklamací (116 `ACCEPTED` + 49 `PARTIALLY\_ACCEPTED`) a 147 vratek (139 dokončených), takže ne každá uznaná reklamace má dokončenou vratku. **Rozhodnutí k ověření:** směrodatná je vratka z REFUND ve stavu `COMPLETED` (skutečně vyplaceno), částka v reklamaci je jen nárok.

\---

## 2\. Výtěžnost

**Význam.** Jaká část předepsaných přirážek se skutečně vybrala.

**Výpočet.** `výtěžnost = čistý výnos ÷ předepsáno`, kde *předepsáno* je součet přirážek všech pohledávek. Stejné období a stejná skupina pohledávek v čitateli i jmenovateli (měsíc kontroly).

**Zdrojové sloupce.** POHLEDAVKA: `surcharge\_original`, `surcharge\_due`, `status`, `receivable\_sk`. Čistý výnos viz definice 1.

**Výjimky.** Pohledávky ve stavu `CANCELLED` (53) a pohledávky se `surcharge\_due = 0.00` (46). Ověřeno na Bronze: 46 pohledávek se `surcharge\_due = 0.00` jsou všechno `CANCELLED`, zbylých 7 zrušených má 2 000,00. **Rozhodnutí k ověření:** zrušené pohledávky se do jmenovatele nezahrnují a vykazují se zvlášť.

**Otevřené otázky.**

* Je „předepsáno" `surcharge\_original`, nebo `surcharge\_due`? Ověřeno na Bronze: `surcharge\_original` je u všech 5 000 pohledávek 2 000,00, zatímco `surcharge\_due` odráží slevy při včasné úhradě a nulové částky (rozdělení viz Společné předpoklady). Volba závisí na metodice DPP (původní předpis, nebo reálně požadovaná částka). **Rozhodnutí k ověření:** „předepsáno“ je `surcharge\_due`.
* `surcharge\_due` na pohledávce se po uznané reklamaci nemění. Ověřeno na Bronze: u všech 450 reklamací je `surcharge\_before` rovno `surcharge\_due` (`ACCEPTED` 116, `PARTIALLY\_ACCEPTED` 49 a reklamace bez výsledku 14; u `REJECTED` 260 a `WITHDRAWN` 11 je rovno i `surcharge\_after`). Pokles přirážky je tedy jen v reklamaci. „Předepsáno“ podle `surcharge\_due` tak u uznaných reklamací zahrnuje i část, která už není požadovaná, a výtěžnost vychází o něco nižší. Zůstatek `outstanding\_amount` uznanou reklamaci zohledňuje *(k ověření, zda má jmenovatel používat `surcharge\_after` u uznaných reklamací)*.
* Jak se výtěžnost vykazuje při nulovém jmenovateli *(k ověření, návrh: `NULL`, ne 0 %)*.
* Výtěžnost podle cesty vymáhání (otázka 5) potřebuje přiřazení plateb ke kroku vymáhání. **Rozhodnutí k ověření:** platba patří poslednímu kroku vymáhání s `action\_date` před datem platby.

\---

## 3\. Nevymahatelná pohledávka

**Význam.** Pohledávka, u které vymáhání došlo do konečného kroku a která není plně uhrazená.

**Výpočet.**

* Počítá se: pohledávka, která došla až ke kroku `COURT\_PROCEEDING` nebo `ENFORCEMENT` a není plně uhrazená ani zrušená. U částečné úhrady jen neuhrazený zůstatek (`outstanding\_amount`). Za konečný krok se tedy považuje soud nebo exekuce *(předpoklad, k ověření)*.
* Nepočítá se: plně uhrazená pohledávka (`PAID`), zrušená pohledávka (`CANCELLED`), pohledávka ve lhůtě (`OPEN`) a pohledávka, která je ve vymáhání, ale konečného kroku ještě nedosáhla.
* Ve Silver vznikne číselník kroků vymáhání s příznakem „konečný ano / ne" (konečné jsou `COURT\_PROCEEDING` a `ENFORCEMENT`, *k ověření*).
* **Rozhodnutí k ověření:** nevymahatelnost se odvozuje z kroků vymáhání (soud nebo exekuce), ne ze stavu pohledávky. Stavy `OVERDUE` (193), `COLLECTION` (189) a `PARTIALLY\_PAID` (115) slouží jen jako kontrola. Exekuce má v datech jen stav `OPEN`, takže neúspěšné ukončení exekuce nelze poznat *(k ověření)*.

**Zdrojové sloupce a stavy.**

* COLLECTION\_VYMAHANI: `receivable\_sk`, `action\_type`, `action\_date`, `status`, `amount\_at\_action`, `additional\_cost`
* POHLEDAVKA: `status`, `surcharge\_due`, `outstanding\_amount`
* CLAIM\_REKLAMACE\_POKUTY: `claim\_status`, `resolution`, `inspection\_case\_sk`

**Výjimky.** Zrušená pohledávka po uznané reklamaci (stav `CANCELLED`). Ověřeno na Bronze: zrušení z uznané reklamace automaticky nevyplývá, zrušeno je jen 7 ze 116 uznaných reklamací (`ACCEPTED`). Všech 7 zrušených pohledávek s přirážkou 2 000 Kč má uznanou reklamaci (`ACCEPTED`, `surcharge\_after` 0). Zbylých 46 zrušených (přirážka 0) uznanou reklamaci nemá. Uznané reklamace jsou ve stavech `PAID` (150), `CANCELLED` (7), `OVERDUE` (4), `COLLECTION` (2), `OPEN` (1) a `PARTIALLY\_PAID` (1), takže většina z nich přišla až po zaplacení a řeší se vratkou.

**Otevřené otázky.**

* Které hodnoty `action\_type` jsou konečné kroky. Ověřeno na Bronze, kombinace v datech: `REMINDER` + `COMPLETED` (583), `LEGAL\_HANDOVER` + `COMPLETED` (190), `COURT\_PROCEEDING` + `COMPLETED` (117) a `OPEN` (17), `ENFORCEMENT` + `OPEN` (69). Soudní řízení a exekuce jsou podle posloupnosti zadání (upomínka → exekuce) nejpozdější kroky, ale **`ENFORCEMENT` má v datech jen stav `OPEN`** a žádný dokončený. Zda konečný krok znamená dokončený soudní krok, nebo samotné zahájení exekuce, je *(k ověření)*.
* Stavy pohledávky v Bronze (ověřeno): `PAID` 4 440, `OVERDUE` 193, `COLLECTION` 189, `PARTIALLY\_PAID` 115, `CANCELLED` 53, `OPEN` 10.
* Zůstatek pohledávky nese POHLEDAVKA v sloupci `outstanding\_amount` a ověřeno na Bronze, že odpovídá `surcharge\_due` minus zaplaceno (platby `SUCCESS`) u 4 975 z 5 000 pohledávek, včetně všech 115 `PARTIALLY\_PAID`. Všech 25 neshod má uznanou reklamaci a zůstatek odpovídá `surcharge\_after` z reklamace minus zaplaceno (nejméně 0): 7 `CANCELLED` s `ACCEPTED` (`surcharge\_after` 0), 11 `PAID` s `ACCEPTED` (`surcharge\_after` 0, zaplaceno 500, 750 nebo 1 000 Kč, zůstatek 0), 1 `PAID` s `PARTIALLY\_ACCEPTED` (`surcharge\_after` 1 000, zaplaceno 1 000) a 6 pohledávek `OVERDUE` a `COLLECTION` s `PARTIALLY\_ACCEPTED` (zůstatek 50, 200, 600 nebo 1 000 Kč, platba žádná). `outstanding\_amount` tedy zohledňuje uznanou reklamaci, zatímco `surcharge\_due` ne. Pro neuhrazený zůstatek ve vymáhání se proto používá `outstanding\_amount`. Sloupec `amount\_at\_action` ve vymáhání je naopak dluh v době kroku. Ověřeno na Bronze (976 kroků vymáhání, platby `SUCCESS`): `amount\_at\_action` je u všech kroků buď `surcharge\_due − zaplaceno` (777 kroků u pohledávek bez platby a 116 u částečně zaplacených), nebo celá částka `surcharge\_due` u pohledávek, které jsou částečně zaplacené (83 kroků). Jiná hodnota se nevyskytla. Ověřeno porovnáním `action\_date` a `payment\_timestamp`: `amount\_at\_action` je dluh v době kroku. Z 83 kroků s celou částkou je 80 před platbou a 3 ve stejný den. Z 116 kroků se zbývající částkou je 111 po platbě, 4 před platbou a 1 ve stejný den (5 výjimek není z dat vysvětleno *(k ověření)*). Platba, která přijde po kroku, se do `amount\_at\_action` nepropisuje. `additional\_cost` (ověřeno na Bronze): náklady mají jen kroky `COURT\_PROCEEDING` (87 ze 117 dokončených a 12 ze 17 otevřených, 0 až 1 500 Kč) a `ENFORCEMENT` (všech 69, 1 000 až 2 500 Kč). `REMINDER` a `LEGAL\_HANDOVER` mají vždy 0. **Rozhodnutí k ověření:** náklady vymáhání se neodečítají od čistého výnosu a vykazují se samostatně.

\---

## 4\. Recidivista

**Význam.** Osoba, která má aspoň dvě kontroly bez platné jízdenky během 12 po sobě jdoucích měsíců.

**Výpočet.**

* Počítá se každá kontrola téže osoby s prokázanou totožností (`identification\_provided = 'Y'`), spojená přes pseudonym. Zaplacené i nezaplacené kontroly.
* Nepočítá se kontrola s uznanou reklamací (`claim\_status = 'RESOLVED'` a `resolution = 'ACCEPTED'`).
* Kontrola bez prokázané totožnosti (`identification\_provided = 'N'`) se vykazuje zvlášť.
* Osoby se v interní databázi nikdy nespojují přes jméno ani e-mail. Propojení uživatele aplikace s cestujícím je samostatná otázka a způsob zatím není znám *(k ověření, viz definice 8)*.

**Zdrojové sloupce.**

* PREPRAVNI\_KONTROLA: `person\_id`, `inspection\_date`, `inspection\_case\_sk`, `identification\_provided`
* CESTUJICI: `person\_sk`, `person\_crm\_id`
* CLAIM\_REKLAMACE\_POKUTY: `inspection\_case\_sk`, `claim\_status`, `resolution`

**Výjimky.** Kontrola bez totožnosti, kontrola s uznanou reklamací.

**Otevřené otázky.**

* Počítá se kontrola s částečně uznanou reklamací (`PARTIALLY\_ACCEPTED`)? Definice 7 ji řadí mezi úspěšné reklamace, zde je vyloučena jen úplně uznaná. **Rozhodnutí k ověření:** kontrola s částečně uznanou reklamací se do recidivy počítá, protože pokuta zůstala (jen nižší). Vylučuje se pouze `ACCEPTED`. Definice 7 řadí `PARTIALLY\_ACCEPTED` mezi úspěšné reklamace, což se týká reklamace, ne přestupku.
* V Bronze jsou `person\_sk` i `person\_crm\_id` unikátní. Duplicity jiného typu (stejný člověk pod více klíči) jsme neověřovali *(k ověření)*.
* Pokrývají kontroly 12 měsíců? Ověřeno na Bronze: `MIN(inspection\_date)` je 2024-10-28 a `MAX(inspection\_date)` je 2026-11-01, takže 12měsíční okno lze použít.
* Hodnoty `identification\_provided` (ověřeno): `'Y'` 4 852×, `'N'` 148×.

\---

## 5\. Zvýhodněná úhrada

**Význam.** Nižší přirážka zaplacená na místě nebo do 15 dnů od kontroly.

**Výpočet.** Platba na místě (`paid\_on\_site = 'Y'`) nebo platba s `payment\_timestamp` nejpozději v `discount\_deadline`. Částka je nižší než základní přirážka (`surcharge\_due < surcharge\_original`). Ověřeno na Bronze: 0 Kč přirážka a uznaná reklamace spolu nesouvisejí (spojení přes `inspection\_case\_sk`: 0,00 mají jen 2 zamítnuté reklamace, žádná uznaná). Uznané reklamace jsou mezi 1 200 (80), 1 500 (13) a 2 000 (23) Kč. **Rozhodnutí k ověření:** uznaná reklamace zvýhodněnou úhradu nevylučuje, řídí se skutečnou sazbou `surcharge\_due`.

**Zdrojové sloupce.**

* POHLEDAVKA: `surcharge\_original`, `surcharge\_due`, `discount\_deadline`, `issue\_date`, `due\_date`
* PLATBA: `payment\_timestamp`, `payment\_amount`, `payment\_status`
* PREPRAVNI\_KONTROLA: `paid\_on\_site`, `inspection\_date`

**Výjimky.** Platba nižší než základní přirážka (1 200 Kč nebo 1 500 Kč) je běžný stav, ne chyba, a nesmí do karantény.

**Otevřené otázky.**

* `discount\_deadline` je datum kontroly + 15 dnů. Ověřeno na Bronze: rozdíl je u všech 5 000 pohledávek přesně 15 dnů.
* Sazby v Bronze (ověřeno): `surcharge\_original` je vždy 2 000,00, `surcharge\_due` je 1 200,00 (3 606×), 1 500,00 (673×), 2 000,00 (675×) a 0,00 (46×). Podle stavů: 1 200 Kč mají jen `PAID` (3 606), 1 500 Kč `PAID` (664), `PARTIALLY\_PAID` (6) a `OPEN` (3), 2 000 Kč mají všechny `OVERDUE` a `COLLECTION` a část `PAID` (170). Ověřeno na Bronze spojením s PLATBA (platby `SUCCESS`, porovnání `payment\_timestamp` s `discount\_deadline`): 1 200 Kč mají všechny zaplacené pohledávky platící v termínu (3 606), 1 500 Kč mají `PAID` (664) a `PARTIALLY\_PAID` (6) s platbou v termínu a 3 pohledávky `OPEN` bez platby. 2 000 Kč mají pohledávky bez platby (`OVERDUE` 193, `COLLECTION` 189, `OPEN` 7, `CANCELLED` 7) a platby po termínu (`PAID` 165, `PARTIALLY\_PAID` 60). Zvýhodnění tedy platí: 1 200 Kč na místě a 1 500 Kč při úhradě v termínu. Výjimky: 5 pohledávek `PAID` a 49 `PARTIALLY\_PAID` má platbu v termínu, ale přirážku 2 000 Kč. Ověřeno na Bronze: všech 54 plateb je nižších než 2 000 Kč (500, 750 nebo 1 000 Kč), šlo tedy o částečné úhrady a zvýhodněná sazba se při nich nepřiznala. Sazba 1 500 Kč se přiznává jen při úhradě v termínu. **Rozhodnutí k ověření:** sleva 1 200 Kč platí jen u platby na místě a 1 500 Kč jen při úhradě celé částky do 15 dnů. U 5 pohledávek `PAID` s platbou v termínu je zaplaceno jen 500 nebo 1 000 Kč z 2 000 Kč. Ověřeno na Bronze: nejde o vadu dat. Všech 12 takových pohledávek `PAID` (5 s platbou v termínu a 7 po termínu) má uznanou reklamaci (11 `ACCEPTED` se `surcharge\_after` 0, 1 `PARTIALLY\_ACCEPTED`) a zůstatek 0 odpovídá reklamaci.
* `paid\_on\_site` (ověřeno): `'Y'` 3 606× (vždy s `identification\_provided = 'Y'`), `'N'` 1 394×. Počet `paid\_on\_site = 'Y'` se shoduje s počtem pohledávek se `surcharge\_due = 1200.00` (oba 3 606). Ověřeno: shoda platí i na úrovni záznamů, protože platby na místě jsou v den kontroly (viz definice 6) a pohledávky s 1 200 Kč mají všechny stav `PAID` s platbou v termínu.

\---

## 6\. Doba úhrady

**Význam.** Počet dní od kontroly do plné úhrady pohledávky.

**Výpočet.** `datum plné úhrady − inspection\_date`. Plná úhrada nastává, když zaplaceno dosáhne požadované částky (`surcharge\_due`) *(předpoklad, k ověření: u 12 pohledávek `PAID` s uznanou reklamací je zaplaceno méně než `surcharge\_due`, protože požadovaná částka je podle reklamace nižší)*. U platby na místě (`paid\_on\_site = 'Y'`) je doba 0. Ověřeno na Bronze (platby `SUCCESS`, rozdíl kalendářních dnů mezi `inspection\_date` a `payment\_timestamp`): 3 591 z 3 606 plateb na místě je v den kontroly (0 dní), 15 následující den. U ostatních plateb (`'N'`, 949) je doba 1 až 75 dnů, přičemž 724 plateb je do 15 dnů (přibližně rovnoměrně, 42 až 55 denně) a 225 po 15 dnech (2 až 9 denně). Platba v den kontroly u `'N'` v datech není.

**Zdrojové sloupce.** PREPRAVNI\_KONTROLA: `inspection\_date`, `paid\_on\_site`. PLATBA: `payment\_timestamp`, `payment\_amount`, `payment\_status`. POHLEDAVKA: `surcharge\_due`, `status`.

**Výjimky.** Neuhrazená pohledávka má dobu úhrady `NULL`, ne nulu. 15 plateb na místě je zaznamenaných až následující den po kontrole. Vysvětlením může být platba po půlnoci nebo posun časové zóny *(k ověření)*. Časová zóna u `payment\_timestamp` je podle souboru business otázek (verze 1.0) Europe/Prague, protože Fabric SQL je v této zóně *(k ověření na datech)*. `INSPECTION\_TIME` je v Bronze uloženo jako datum 1970-01-01 plus čas, takže pro přesnější výpočet se musí `inspection\_date` a čas složit do jednoho časového údaje.

**Otevřené otázky.**

* Jak se doba počítá u částečných úhrad (datum poslední platby, nebo datum dosažení plné částky) *(k ověření)*. Každá pohledávka má nejvýše jednu platbu, takže „datum plné úhrady“ je zatím datum této platby *(předpoklad, k ověření)*.
* Jak se pracuje s pohledávkami, které se zaplatily po vymáhání *(k ověření)*.

\---

## 7\. Úspěšná reklamace

**Význam.** Reklamace uznaná zcela nebo zčásti.

**Výpočet.** Reklamace s `claim\_status = 'RESOLVED'` a `resolution` v `'ACCEPTED'` nebo `'PARTIALLY\_ACCEPTED'`. Ověřeno na Bronze: u všech 116 `ACCEPTED` a 49 `PARTIALLY\_ACCEPTED` je `surcharge\_after` nižší než `surcharge\_before`, u `REJECTED` (260) a `WITHDRAWN` (11) je beze změny. Pokles přirážky tedy lze použít jako kontrolu.

**Zdrojové sloupce.** CLAIM\_REKLAMACE\_POKUTY: `claim\_status`, `resolution`, `claim\_reason`, `submitted\_at`, `resolved\_at`, `surcharge\_before`, `surcharge\_after`, `refund\_amount`. Navíc je ve zdroji `submission\_channel`.

**Výjimky.** Nevyřízená reklamace (`resolved\_at` je `NULL`, stavy `OPEN` a `IN\_REVIEW`) a stažená reklamace (`CANCELLED` + `WITHDRAWN`) není ani úspěšná, ani neúspěšná.

**Otevřené otázky.**

* Hodnoty `claim\_status` a `resolution` v Bronze (ověřeno, celkem 450): `RESOLVED` + `ACCEPTED` 116, `RESOLVED` + `PARTIALLY\_ACCEPTED` 49, `RESOLVED` + `REJECTED` 260, `CANCELLED` + `WITHDRAWN` 11, `IN\_REVIEW` + `NULL` 9, `OPEN` + `NULL` 5.
* Uznání zčásti (49) vždy snižuje `surcharge\_after` (ověřeno na Bronze).

\---

## 8\. Aktivní uživatel

**Význam.** Uživatel aplikace s aspoň jednou relací za posledních 30 dní.

**Výpočet.** Počet uživatelů, kteří mají v daném okně 30 dní aspoň jednu relaci.

**Zdrojové sloupce (ověřeno v Exploreru mirroru).** APP\_SESSION: `session\_id`, `app\_user\_id`, `session\_start`, `session\_end`, `os`, `app\_version`, `entry\_point`, `campaign\_id`. APP\_USER: `app\_user\_id`, `registered\_at`, `first\_name`, `last\_name`, `birth\_date`, `email`, `person\_crm\_id`, `os`, `language`, `profile\_category`, `acquisition\_source`, `push\_opt\_in`. Aktivita se počítá z `session\_start` a uživatel se páruje přes `app\_user\_id`. Časové sloupce jsou v mirroru textové, před výpočtem se musí převést na datum a čas.

**Výjimky.** Relace bez přiřazeného uživatele *(k ověření, v mirroru bez dotazu nezjistíme, zda má každá relace uživatele v APP\_USER)*. V APP\_USER není vidět příznak testovacího účtu, takže testovací účty se podle sloupců nedají vyloučit *(k ověření)*. `session\_end` je v části relací prázdný (`NULL`), pro aktivního uživatele to nevadí, protože se používá `session\_start`. APP\_USER obsahuje osobní údaje (jméno, e-mail, datum narození), které se v Silver musí pseudonymizovat podle pravidel T13.

**Otevřené otázky.**

* Okno „posledních 30 dní" se musí vztahovat k referenčnímu datu (například konec měsíce), ne k dnešku, protože data mají omezený rozsah. Skutečný rozsah dat je *(k ověření; v náhledu 1 000 řádků jsou relace z června 2026)*.
* Časová zóna u `session\_start` není z typu poznat (text bez zóny) *(k ověření)*.
* Jak se `person\_crm\_id` vztahuje k `CESTUJICI.person\_sk`, zatím nevíme *(k ověření, relevantní pro propojení aplikace a pokut)*.

\---

## 9\. Zpoždění záznamu

**Význam.** O kolik později se prodej zapsal do databáze, než proběhl.

**Výpočet.** `čas zápisu prodeje do databáze − čas prodeje`, vyjádřeno v minutách.

**Zdrojové sloupce (ověřeno v Exploreru mirroru).** TICKET\_SALE: `ticket\_sale\_sk`, `ticket\_sale\_id`, `sale\_timestamp`, `sale\_date`, `channel`, `ticket\_type`, `passenger\_category`, `validity\_minutes`, `price\_amount`, `currency`, `payment\_method`, `device\_id`, `line\_id`, `stop\_id`, `transaction\_status`, `net\_revenue\_amount`, `created\_at`, `updated\_at`. Čas prodeje je `sale\_timestamp`, čas zápisu do databáze je `created\_at` *(předpoklad podle názvu a prvních řádků, k ověření)*. Sloupec `updated\_at` slouží k poznání změn řádku. Všechny časové sloupce jsou v mirroru textové.

**Výjimky.** Záporné zpoždění je vada dat. V náhledu prvních řádků je zpoždění kladné a vychází na minuty (například prodej 15:53:11, zápis 15:56:23), ale plná distribuce zatím ověřena není. Storna a změněné řádky mají více verzí *(k ověření)*.

**Otevřené otázky.**

* Je pro zpoždění správný `created\_at`, nebo `updated\_at`? **Rozhodnutí k ověření:** `created\_at`, protože `updated\_at` se při změně řádku mění *(předpoklad, že `created\_at` je čas zápisu do databáze, k ověření)*.
* Časová zóna u obou časů není z typu poznat *(k ověření)*.
* Jak počítat zpoždění u řádků, které se po prvním načtení změnily. **Rozhodnutí k ověření:** bere se první verze řádku.

\---

## Otevřené body

**Rozhodnutí k ověření (pravidla, která data neurčují a která jsme zvolili my).**

* Zrušené pohledávky (`CANCELLED`) se do jmenovatele výtěžnosti nezahrnují a vykazují se zvlášť.
* Náklady vymáhání (`additional\_cost`) se neodečítají od čistého výnosu, vykazují se samostatně.
* Směrodatná vratka je REFUND ve stavu `COMPLETED`.
* „Předepsáno“ je `surcharge\_due`.
* `PARTIALLY\_ACCEPTED` je úspěšná reklamace (definice 7), ale do recidivy se přestupek počítá.
* Sleva 1 200 Kč jen na místě, 1 500 Kč jen při úhradě celé částky do 15 dnů, uznaná reklamace slevu nevylučuje.
* Zpoždění záznamu se počítá z `created\_at`, u změněných řádků z první verze.
* Nevymahatelná je pohledávka, která došla k soudu nebo exekuci a není plně uhrazená ani zrušená. Platba se přiřazuje poslednímu kroku vymáhání před datem platby.

**K ověření (nejasnosti v datech).**

* ENFORCEMENT má jen stav `OPEN`, žádný dokončený.
* 5 kroků vymáhání s neobvyklou částkou (`amount\_at\_action`) a otázka, zda je záměrem, že `surcharge\_due` zůstává po uznané reklamaci beze změny, zatímco `outstanding\_amount` ji zohledňuje.
* 15 plateb na místě je až následující den po kontrole.
* Časové zóny u plateb, relací a prodejů (v mirroru jsou časy jako text).
* Testovací účty v APP\_USER, vztah `person\_crm\_id` k `CESTUJICI.person\_sk`, skutečný rozsah dat.

\---

## Souhrn

|Pojem|Business otázky|Hlavní zdroje|
|-|-|-|
|Čistý výnos|5, 6, 14|PLATBA, REFUND, POHLEDAVKA, PREPRAVNI\_KONTROLA|
|Výtěžnost|5|POHLEDAVKA + čistý výnos|
|Nevymahatelná pohledávka|5|COLLECTION\_VYMAHANI, POHLEDAVKA, CLAIM\_REKLAMACE\_POKUTY|
|Recidivista|8, 15|PREPRAVNI\_KONTROLA, CESTUJICI, CLAIM\_REKLAMACE\_POKUTY|
|Zvýhodněná úhrada|5, 8|POHLEDAVKA, PLATBA, PREPRAVNI\_KONTROLA|
|Doba úhrady|5|PREPRAVNI\_KONTROLA, PLATBA, POHLEDAVKA|
|Úspěšná reklamace|6, 11|CLAIM\_REKLAMACE\_POKUTY|
|Aktivní uživatel|13, 15|APP\_SESSION, APP\_USER (sloupce ověřeny)|
|Zpoždění záznamu|10, 14|TICKET\_SALE (sloupce ověřeny)|



