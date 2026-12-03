# Harmonogram úkolů

## Projektové milníky

| Termín | Bronze | Silver | GitHub |
| --- | --- | --- | --- |
| Po 7. 12. 2026 · Milník 4 | Matice ingestu v2. Interní data z Fabric SQL už mají všichni, doplní se Azure SQL a další data, která Silver prokazatelně potřebuje. | **Silver I.** Soubor business otázek se zdroji dat u každé otázky, datový model pro vybranou podmnožinu a definice významu dat v této podmnožině. | **GitHub I.** Repo propojené s DEV workspace. Šablony, `CODEOWNERS`, workflow a dodržené konvence. Bronze notebooky a pipeline v repozitáři. |
| Po 14. 12. 2026 · Milník 5 | Matice ingestu v3 se všemi zdroji, které potřebuje Silver. Ingest dat pro vybranou business oblast. | **Silver II.** Datový model a definice významu dat pro všechny otázky DPP, Silver Table Catalog a návrh pravidel datové kvality pro každou tabulku v modelu. | **GitHub II.** Repo, šablony a pravidla pro Silver. |
| Po 21. 12. 2026 · Kontrolní bod bez lekce | Bronze dokončený podle matice ingestu v3. Druhé stažení Azure SQL. | **Silver III.** Implementace Silver pro vybranou business oblast. Typy, deduplikace, klíče, číselníky, časy v UTC, pseudonymizace a karanténa. | **GitHub III.** Veškerý kód pro Bronze v `main`. |

## Interní termíny a návaznosti

| Termín | Co má být hotovo | Odpovědnost |
| --- | --- | --- |
| 5. 12. 2026 | Převzít výstupy od čtyř squadů a zkontrolovat úplnost podkladů. | Silver guilda |
| 6. 12. 2026 | Ověřit vazby, částky a stavy nad Bronze, zapsat mapování definic do README, nahlásit nedostatky dat a připomínky ke standardům. | Squady |
| 7. 12. 2026 | Rozdělit otázky do tří domén, sjednotit model pro vybranou podmnožinu a potvrdit nezbytné vstupy z Bronze. | Silver guilda |
| 7. 12. 2026 | První stažení GTFS. | Squady |
| 8. 12. 2026 | Vypořádat připomínky a odprezentovat Silver I, nedostatky dat a otevřené otázky. Prezentace trvá 10–15 minut. | Silver guilda |
| 14. 12. 2026 | Dokončit sjednocený model a business definice pro všechny otázky DPP, vydat katalog s pravidly kvality a aktualizovat standard Silver V2. | Silver guilda |
| 14.–20. 12. 2026 | Druhé stažení GTFS. | Squady |
| Průběžně | Denní načítání počasí a přírůstkové zpracování počasí a centrálního Golemia v dohodnutém rozsahu. | Squady |
| 11. 1. 2027, 23:59 | Finální odevzdání datové platformy a dokumentace. | Squady |
| 12. 1. 2027 | Obhajoba projektu. | Squady |
