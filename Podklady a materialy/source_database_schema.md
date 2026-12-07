# Zdrojové databázové schéma – SQL_4IT433

**Projekt:** Data Engineering – Pražská doprava  
**Microsoft Fabric:** workspace `4IT433_SQL`, položka typu SQL database `SQL_4IT433`, schéma `dbo`  
**Ověřeno:** 27. 11. 2026

Dokument zachycuje fyzické schéma původní databáze. Podkladem jsou metadata systémového katalogu získaná dvěma dotazy `SELECT` ve webovém SQL editoru Fabricu. Příslušnost položky k workspace `4IT433_SQL` byla ověřena v OneLake Catalogu. Datové řádky aplikačních tabulek nebyly čteny ani exportovány.

## Přehled tabulek a primárních klíčů

Katalog vrátil **9 tabulek, 113 sloupců, 9 primárních klíčů a 8 cizích klíčů**.

| Tabulka | Počet sloupců | Primární klíč | Název omezení |
|---|---:|---|---|
| `dbo.CESTUJICI` | 11 | `PERSON_SK` | `PK_CESTUJICI` |
| `dbo.CLAIM_REKLAMACE_POKUTY` | 13 | `CLAIM_SK` | `PK_CLAIM_REKLAMACE_POKUTY` |
| `dbo.COLLECTION_VYMAHANI` | 11 | `COLLECTION_ACTION_SK` | `PK_COLLECTION_VYMAHANI` |
| `dbo.PLATBA` | 11 | `PAYMENT_SK` | `PK_PLATBA` |
| `dbo.PODNET_CESTUJICIHO` | 23 | `SUBMISSION_SK` | `PK_PODNET_CESTUJICIHO` |
| `dbo.POHLEDAVKA` | 11 | `RECEIVABLE_SK` | `PK_POHLEDAVKA` |
| `dbo.PREPRAVNI_KONTROLA` | 15 | `INSPECTION_CASE_SK` | `PK_PREPRAVNI_KONTROLA` |
| `dbo.REFUND` | 10 | `REFUND_SK` | `PK_REFUND` |
| `dbo.REVIZOR` | 8 | `INSPECTOR_SK` | `PK_REVIZOR` |

## Datový slovník

Sloupec **Max. bajtů** uvádí hodnotu `sys.columns.max_length`. U typu `nvarchar` je parametr SQL deklarace polovina této hodnoty. **Přesnost** a **Scale** jsou hodnoty systémového katalogu. Například `decimal(p,s)` používá obě, zatímco `datetime2(s)` a `time(s)` používají jako parametr počet desetinných míst sekund. Nuly ve sloupcích katalogové přesnosti u textových typů nevyjadřují délku. Číslo ve sloupci **ID sloupce** odpovídá `sys.columns.column_id`.

### `dbo.CESTUJICI`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `PERSON_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `PERSON_CRM_ID` | `bigint` | `NOT NULL` | 8 | 19 | 0 | — |
| 3 | `PERSON_FULL_NAME` | `nvarchar(100)` | `NULL` | 200 | 0 | 0 | — |
| 4 | `PERSON_FIRSTNAME` | `nvarchar(50)` | `NULL` | 100 | 0 | 0 | — |
| 5 | `PERSON_SURNAME` | `nvarchar(50)` | `NULL` | 100 | 0 | 0 | — |
| 6 | `PERSON_BIRTHDATE` | `date` | `NULL` | 3 | 10 | 0 | — |
| 7 | `PERSON_REGISTRATION` | `char(2)` | `NULL` | 2 | 0 | 0 | — |
| 8 | `PERSON_ADDRESS` | `nvarchar(200)` | `NULL` | 400 | 0 | 0 | — |
| 9 | `DOCUMENT_TYPE` | `varchar(50)` | `NULL` | 50 | 0 | 0 | — |
| 10 | `DOCUMENT_ID` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 11 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.CLAIM_REKLAMACE_POKUTY`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `CLAIM_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `CLAIM_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `INSPECTION_CASE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 4 | `SUBMITTED_AT` | `datetime2(3)` | `NOT NULL` | 7 | 23 | 3 | — |
| 5 | `SUBMISSION_CHANNEL` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 6 | `CLAIM_REASON` | `varchar(40)` | `NOT NULL` | 40 | 0 | 0 | — |
| 7 | `CLAIM_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 8 | `RESOLVED_AT` | `datetime2(3)` | `NULL` | 7 | 23 | 3 | — |
| 9 | `RESOLUTION` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 10 | `SURCHARGE_BEFORE` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 11 | `SURCHARGE_AFTER` | `decimal(10,2)` | `NULL` | 9 | 10 | 2 | — |
| 12 | `REFUND_AMOUNT` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 13 | `CREATED_AT` | `datetime2(3)` | `NOT NULL` | 7 | 23 | 3 | — |

### `dbo.COLLECTION_VYMAHANI`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `COLLECTION_ACTION_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `COLLECTION_ACTION_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `RECEIVABLE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 4 | `ACTION_TYPE` | `varchar(30)` | `NOT NULL` | 30 | 0 | 0 | — |
| 5 | `ACTION_DATE` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 6 | `AMOUNT_AT_ACTION` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 7 | `ADDITIONAL_COST` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 8 | `EXTERNAL_PARTY_ID` | `varchar(20)` | `NULL` | 20 | 0 | 0 | — |
| 9 | `REFERENCE_NO` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 10 | `STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 11 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.PLATBA`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `PAYMENT_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `PAYMENT_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `RECEIVABLE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 4 | `PAYMENT_TIMESTAMP` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |
| 5 | `PAYMENT_AMOUNT` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 6 | `PAYMENT_METHOD` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 7 | `PAYMENT_CHANNEL` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 8 | `VARIABLE_SYMBOL` | `varchar(20)` | `NULL` | 20 | 0 | 0 | — |
| 9 | `PAYMENT_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 10 | `TRANSACTION_REFERENCE` | `varchar(30)` | `NOT NULL` | 30 | 0 | 0 | — |
| 11 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.PODNET_CESTUJICIHO`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `SUBMISSION_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `SUBMISSION_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `FIRST_NAME` | `nvarchar(50)` | `NOT NULL` | 100 | 0 | 0 | — |
| 4 | `LAST_NAME` | `nvarchar(80)` | `NOT NULL` | 160 | 0 | 0 | — |
| 5 | `CONTACT_EMAIL` | `varchar(150)` | `NOT NULL` | 150 | 0 | 0 | — |
| 6 | `SUBMISSION_TYPE` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 7 | `SUBMITTED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |
| 8 | `SUBMISSION_CHANNEL` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 9 | `INCIDENT_DATE` | `date` | `NULL` | 3 | 10 | 0 | — |
| 10 | `INCIDENT_TIME` | `time(0)` | `NULL` | 3 | 8 | 0 | — |
| 11 | `TRANSPORT_MODE` | `varchar(20)` | `NULL` | 20 | 0 | 0 | — |
| 12 | `LINE_REPORTED` | `nvarchar(30)` | `NULL` | 60 | 0 | 0 | — |
| 13 | `LINE_ID` | `varchar(20)` | `NULL` | 20 | 0 | 0 | — |
| 14 | `STOP_REPORTED` | `nvarchar(150)` | `NULL` | 300 | 0 | 0 | — |
| 15 | `STOP_ID` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 16 | `STOP_MATCH_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 17 | `CATEGORY` | `varchar(40)` | `NOT NULL` | 40 | 0 | 0 | — |
| 18 | `SUBCATEGORY` | `varchar(50)` | `NULL` | 50 | 0 | 0 | — |
| 19 | `SUBMISSION_TEXT` | `nvarchar(2000)` | `NOT NULL` | 4000 | 0 | 0 | — |
| 20 | `STATUS` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 21 | `RESOLVED_AT` | `datetime2(0)` | `NULL` | 6 | 19 | 0 | — |
| 22 | `RESOLUTION_TYPE` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 23 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.POHLEDAVKA`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `RECEIVABLE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `RECEIVABLE_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `INSPECTION_CASE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 4 | `SURCHARGE_ORIGINAL` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 5 | `SURCHARGE_DUE` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 6 | `ISSUE_DATE` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 7 | `DISCOUNT_DEADLINE` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 8 | `DUE_DATE` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 9 | `STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 10 | `OUTSTANDING_AMOUNT` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 11 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.PREPRAVNI_KONTROLA`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `INSPECTION_CASE_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `CASE_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `ZOPPK_NUMBER` | `varchar(20)` | `NULL` | 20 | 0 | 0 | — |
| 4 | `INSPECTION_DATE` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 5 | `INSPECTION_TIME` | `time(0)` | `NOT NULL` | 3 | 8 | 0 | — |
| 6 | `INSPECTOR_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 7 | `PERSON_ID` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 8 | `TRANSPORT_MODE` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 9 | `LINE_ID` | `varchar(10)` | `NOT NULL` | 10 | 0 | 0 | — |
| 10 | `STATION_STOP_NAME` | `nvarchar(100)` | `NOT NULL` | 200 | 0 | 0 | — |
| 11 | `IDENTIFICATION_PROVIDED` | `char(1)` | `NOT NULL` | 1 | 0 | 0 | — |
| 12 | `POLICE_ASSISTANCE` | `char(1)` | `NOT NULL` | 1 | 0 | 0 | — |
| 13 | `PAID_ON_SITE` | `char(1)` | `NOT NULL` | 1 | 0 | 0 | — |
| 14 | `CASE_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 15 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.REFUND`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `REFUND_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `REFUND_ID` | `varchar(25)` | `NOT NULL` | 25 | 0 | 0 | — |
| 3 | `CLAIM_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 4 | `PAYMENT_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | FK |
| 5 | `REFUND_AMOUNT` | `decimal(10,2)` | `NOT NULL` | 9 | 10 | 2 | — |
| 6 | `REFUND_METHOD` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 7 | `REFUND_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 8 | `REFUND_TIMESTAMP` | `datetime2(0)` | `NULL` | 6 | 19 | 0 | — |
| 9 | `TRANSACTION_REFERENCE` | `varchar(30)` | `NULL` | 30 | 0 | 0 | — |
| 10 | `CREATED_AT` | `datetime2(0)` | `NOT NULL` | 6 | 19 | 0 | — |

### `dbo.REVIZOR`

| ID sloupce | Sloupec | SQL typ | Nullabilita | Max. bajtů | Přesnost | Scale | Klíč |
|---:|---|---|---|---:|---:|---:|---|
| 1 | `INSPECTOR_SK` | `bigint` | `NOT NULL` | 8 | 19 | 0 | PK |
| 2 | `BADGE_NO` | `varchar(10)` | `NOT NULL` | 10 | 0 | 0 | — |
| 3 | `EMPLOYEE_NO` | `varchar(10)` | `NOT NULL` | 10 | 0 | 0 | — |
| 4 | `VALID_FROM` | `date` | `NOT NULL` | 3 | 10 | 0 | — |
| 5 | `VALID_TO` | `date` | `NULL` | 3 | 10 | 0 | — |
| 6 | `ORGANISATIONAL_UNIT` | `varchar(50)` | `NOT NULL` | 50 | 0 | 0 | — |
| 7 | `EMPLOYMENT_STATUS` | `varchar(20)` | `NOT NULL` | 20 | 0 | 0 | — |
| 8 | `IS_CURRENT` | `char(1)` | `NOT NULL` | 1 | 0 | 0 | — |

## Deklarované cizí klíče

| Omezení | Odkazující tabulka a sloupec | Referencovaná tabulka a sloupec |
|---|---|---|
| `FK_CLAIM_REKLAMACE_POKUTY_PREPRAVNI_KONTROLA` | `dbo.CLAIM_REKLAMACE_POKUTY.INSPECTION_CASE_SK` | `dbo.PREPRAVNI_KONTROLA.INSPECTION_CASE_SK` |
| `FK_COLLECTION_VYMAHANI_POHLEDAVKA` | `dbo.COLLECTION_VYMAHANI.RECEIVABLE_SK` | `dbo.POHLEDAVKA.RECEIVABLE_SK` |
| `FK_PLATBA_POHLEDAVKA` | `dbo.PLATBA.RECEIVABLE_SK` | `dbo.POHLEDAVKA.RECEIVABLE_SK` |
| `FK_POHLEDAVKA_PREPRAVNI_KONTROLA` | `dbo.POHLEDAVKA.INSPECTION_CASE_SK` | `dbo.PREPRAVNI_KONTROLA.INSPECTION_CASE_SK` |
| `FK_PREPRAVNI_KONTROLA_CESTUJICI` | `dbo.PREPRAVNI_KONTROLA.PERSON_ID` | `dbo.CESTUJICI.PERSON_SK` |
| `FK_PREPRAVNI_KONTROLA_REVIZOR` | `dbo.PREPRAVNI_KONTROLA.INSPECTOR_SK` | `dbo.REVIZOR.INSPECTOR_SK` |
| `FK_REFUND_CLAIM_REKLAMACE_POKUTY` | `dbo.REFUND.CLAIM_SK` | `dbo.CLAIM_REKLAMACE_POKUTY.CLAIM_SK` |
| `FK_REFUND_PLATBA` | `dbo.REFUND.PAYMENT_SK` | `dbo.PLATBA.PAYMENT_SK` |

Ověřena byla deklarace PK/FK v katalogu. Shoda dat s omezeními, kardinality záznamů a další druhy omezení nebyly součástí kontroly.

## Získání metadat

Seznam tabulek a typy sloupců pocházejí z `sys.tables`, `sys.schemas`, `sys.columns` a `sys.types`. Primární klíče byly načteny z `sys.key_constraints` a `sys.index_columns`, cizí klíče z `sys.foreign_keys` a `sys.foreign_key_columns`. Rozsah dotazů byl omezen na tabulky schématu `dbo`.

<details>
<summary>SQL dotazy použité k exportu</summary>

```sql
SELECT t.name AS table_name, c.column_id, c.name AS column_name, ty.name AS data_type, c.max_length, c.precision, c.scale, c.is_nullable
FROM sys.tables t JOIN sys.schemas s ON s.schema_id=t.schema_id
JOIN sys.columns c ON c.object_id=t.object_id
JOIN sys.types ty ON ty.user_type_id=c.user_type_id
WHERE s.name='dbo'
ORDER BY t.name,c.column_id;

SELECT 'PK' AS kind, s.name AS table_schema, t.name AS table_name, k.name AS constraint_name, ic.key_ordinal AS ordinal, c.name AS column_name, '-' AS referenced_schema, '-' AS referenced_table, '-' AS referenced_column
FROM sys.key_constraints k
JOIN sys.tables t ON t.object_id=k.parent_object_id
JOIN sys.schemas s ON s.schema_id=t.schema_id
JOIN sys.index_columns ic ON ic.object_id=t.object_id AND ic.index_id=k.unique_index_id AND ic.key_ordinal>0
JOIN sys.columns c ON c.object_id=t.object_id AND c.column_id=ic.column_id
WHERE s.name='dbo' AND k.type='PK'
UNION ALL
SELECT 'FK', s.name, t.name, f.name, fc.constraint_column_id, c.name, rs.name, rt.name, rc.name
FROM sys.foreign_keys f
JOIN sys.foreign_key_columns fc ON fc.constraint_object_id=f.object_id
JOIN sys.tables t ON t.object_id=fc.parent_object_id
JOIN sys.schemas s ON s.schema_id=t.schema_id
JOIN sys.columns c ON c.object_id=t.object_id AND c.column_id=fc.parent_column_id
JOIN sys.tables rt ON rt.object_id=fc.referenced_object_id
JOIN sys.schemas rs ON rs.schema_id=rt.schema_id
JOIN sys.columns rc ON rc.object_id=rt.object_id AND rc.column_id=fc.referenced_column_id
WHERE s.name='dbo'
ORDER BY table_name,kind,constraint_name,ordinal;
```

</details>
