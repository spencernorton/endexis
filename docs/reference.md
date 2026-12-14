# Reference

The four capabilities in full, a command walkthrough, changing an existing DA2 file, the bundled catalogues and corpora, the v2.3.0 qualification figures, and tenant configuration. The [README](../README.md) has the short version.

## The four capabilities

1. **Millennium V500 Data Model Interpreter (`discern_intelligence.interpreter`)**
   - Translates natural-language clinical, operational, and financial requests into exact **Cerner Millennium V500** tables and columns (`PERSON`, `ENCOUNTER`, `ENCNTR_ALIAS`, `CLINICAL_EVENT`, `ORDERS`, `ORDER_DETAIL`, `DCP_FORMS_ACTIVITY`, `CE_INTAKE_OUTPUT_RESULT`, `CE_BLOB_RESULT`, `CHARGE`, `PFT_ENCNTR`, etc.).
   - Classifies every resolved column by its physical **CCL data type** (`f8` numeric/surrogate key/code value, `dq8` timestamp, `i4` indicator/flag, `vc` variable character/RTF/HTML blob) and semantic role (`surrogate_primary_or_foreign_key`, `code_value_foreign_key`, `timestamp_utc_or_local`, `boolean_indicator`, `enumeration_flag`, `free_text_or_display_value`, `numeric_quantity_or_measurement`, `compressed_or_long_blob`).
   - Resolves exact **Code Sets (`CODE_SET`)** and `CDF_MEANING` constants (`Code Set 4` MRN, `Code Set 319` FINNbr, `Code Set 71` Encounter Type, `Code Set 8` Result Auth Status, `Code Set 6004` Order Status, `Code Set 72` Clinical Event Code, `Code Set 14003` Discrete Task Assay).
   - Evaluates **HealtheIntent `millennium-ods/v1` parity** and routes execution across **`CommunityWorks`**, **`Continuum`** and a standalone tenancy.

2. **Clinical Forms & Output Data Resolver (`discern_intelligence.forms_mapper`)**
   - Maps 13 distinct **Cerner Millennium** clinical and financial documentation architectures from their definition/reference tables through activity bridges to exact payload columns and **DA2** elements:
     - **PowerForms & Clinical Assessments**: `DCP_FORMS_REF` -> `DCP_FORMS_DEF` -> `DCP_SECTION_REF` -> `DCP_INPUT_REF` (`MERGE_UID` -> `DISCRETE_TASK_ASSAY.TASK_ASSAY_CD`), activity in `DCP_FORMS_ACTIVITY` -> `DCP_FORMS_ACTIVITY_COMP` (`PARENT_ENTITY_ID = EVENT_ID`), and 3-tier `CLINICAL_EVENT` hierarchy (`Form` -> `Section` -> `DTA`) with typed answers in `CLINICAL_EVENT.RESULT_VAL`, `CE_CODED_RESULT.NOMENCLATURE_ID`, `CE_DATE_RESULT.RESULT_DT_TM`, and `CE_STRING_RESULT.STRING_RESULT_TEXT`.
     - **Interactive View (IView) Flowsheets & Dynamic Groups**: `WORKING_VIEW` -> `WORKING_VIEW_SECTION` -> `WORKING_VIEW_ITEM`, dynamic instances (lines, drains, wounds) in `CE_DYNAMIC_LABEL`, and charted values in `CLINICAL_EVENT.RESULT_VAL`.
     - **Intake & Output (I&O 2G)**: `CE_INTAKE_OUTPUT_RESULT.IO_VOLUME` (mL), `IO_TYPE_FLAG` (`1` = Intake, `2` = Output), and `IO_START_DT_TM` / `IO_END_DT_TM`.
     - **Dynamic Documentation (PowerNotes) & Narrative RTF/HTML Blobs**: `SCD_STORY` -> `SCD_PARAGRAPH` -> `SCD_SENTENCE` -> `SCD_TERM` and `CE_BLOB_RESULT` -> `CE_BLOB.BLOB_CONTENTS` (handling `OCFCOMP` decompression via `uar_ocf_uncompress` when `COMPRESSION_CD` in Code Set 120 is compressed).
     - **Order Entry Formats (OEF) & Order Details**: `ORDER_ENTRY_FORMAT` -> `OE_FORMAT_FIELDS` -> `ORDER_ENTRY_FIELDS` (`OE_FIELD_ID`, `OE_FIELD_MEANING_ID`), clinician prompt responses in `ORDER_DETAIL.OE_FIELD_DISPLAY_VALUE` / `OE_FIELD_VALUE` / `OE_FIELD_DT_TM_VALUE`, and summary line in `ORDERS.CLINICAL_DISPLAY_LINE`.
     - **Additional Output Architectures**: CPDI Scanned Documents (`CDI_TRANS_LOG`, `CE_BLOB_RESULT`), MAR / BCMA (`CE_MED_RESULT`, `MED_ADMIN_EVENT`), Therapy Productivity & Charges (`CHARGE`, `CLINICAL_EVENT`), RevCycle / Patient Accounting (`PFT_ENCNTR`, `BO_HP_RELJN`, `ACCT_BALANCE`), Clinical Tasks (`TASK_ACTIVITY`), Scheduling (`SCH_APPT`, `SCH_EVENT`), PowerPlans (`PATHWAY`, `ACT_PW_COMP`), and Radiology/Pathology Diagnostic Reports (`RAD_REPORT`, `CE_BLOB`).

3. **Request-to-CCL Compiler (`discern_intelligence.ccl_compiler`)**
   - Compiles natural-language analytical specifications into complete, executable `.prg` **Cerner Command Language** programs (`DROP PROGRAM ... GO`, `CREATE PROGRAM ...`, `PROMPT "Output to File/Printer/MINE" = "MINE"`, `DECLARE c_*_cd = f8 WITH protect, constant(uar_get_code_by("MEANING", ...))`, `SELECT INTO $OUTDEV`, explicit `PLAN` / `JOIN` order, and row-versioning `ACTIVE_IND = 1` + `END_EFFECTIVE_DT_TM > cnvtdatetime(curdate, curtime3)`).
   - Includes a deterministic static verifier (`verify_ccl_source`) that checks header/footer parity, zero hardcoded `CODE_VALUE` literals, row-versioning predicates, and `uar_get_code_display()` projection.

4. **Direct-Upload DA2 Query & Eclipse BIRT 4.4.2 `.rptdesign` Generator (`discern_intelligence.da2_generator`)**
   - Produces complete, direct-upload **Eclipse BIRT 4.4.2** (`version="3.2.23"`) `.rptdesign` XML files paired with **Discern Analytics 2.0** ODA metadata (`extensionID="com.cerner.discern.connectivity.oda"` and `com.cerner.discern.connectivity.oda.dataSet`).
   - Populates `<property name="com.cerner.discern.da2.display.names.set">1</property>`, `<structure name="cachedMetaData">`, `<list-property name="resultSet">` with exact `DA_ELEMENT.ELEMENT_UUID` mappings, `<xml-property name="queryText">`, and `<ex-property><name>defaultRuntimePrompts</name>` XML.
   - Supports both single-domain ODA reports and multi-domain `<joint-data-set>` reports joined on `Enc Id` (`ENCNTR_ID`), with `try { ... } catch (e) {}` guards around `reportContext` calls inside `beforeOpen` and `onFetch` so DA2's design-time `__bm_beforeOpen()` validator accepts the upload without errors.

## Command walkthrough

These examples use a synthetic reporting request. The compiler writes local files, and `verify-sql` runs against a synthetic SQLite fixture.

```bash
# 1. Interpret a natural-language request into V500 TABLE.COLUMN items and DA2 elements
endexis interpret "Show active inpatient encounters with Morse Fall Scale score, FIN, MRN, and Nurse Unit" --tenancy CommunityWorks

# 2. Resolve clinical form or output storage (definition tables, activity tables, payload columns)
endexis forms "Where are PowerForm discrete assessment values and IView dynamic group flowsheet cells stored?"

# 3. Compile a Cerner Command Language program and check its source
request='List active inpatient encounters with their nurse unit'
endexis compile-ccl "$request" --name cust_r_census_demo --out inpatient_census.prg

# 4. Generate the BIRT report, DA2 packages and SQL in one directory
endexis generate-da2 "$request" --name inpatient_census_demo --out-dir ./inpatient_census_da2

# 5. Run the generated query against a synthetic Millennium V500 fixture
endexis verify-sql "$request"
```

The DA2 directory contains `inpatient_census_demo.rptdesign`, `inpatient_census_demo.dareport`, `inpatient_census_demo_Query.daquery`, `inpatient_census_demo_Query_ejs_v500.sql` and `inpatient_census_demo_bundle.json`, with the CCL program, the `<cclquery>` XML and a build card beside them. The synthetic check returns two rows with `executed`, `non_empty` and `fanout_safe` set to `true`. Review the output and validate the report in an authorized test tenant before use there.

## Changing an existing DA2 file

`read_da2_file` reads an exported `.dareport` or `.daquery`, and `DA2Files` adds or removes columns, sets IN-list and Is Like filters, removes filters and sets the owner group in place. Everything else in the files stays as it was, and a change the layout depends on is refused rather than half-made. The same changes always give the same files, with new ids so DA2 imports them as a new report. It refuses anything that isn't a DA2 definition, and any file or change with a filter whose values pick out a patient (a FIN, MRN, phone number, name and so on), naming the field but never the value.

This changes the report from step 4 of the walkthrough:

```python
from discern_intelligence import read_da2_file

path = "inpatient_census_da2/inpatient_census_demo.dareport"
files = read_da2_file(open(path, "rb").read(), "census.dareport")
print(files.summary())
files.add_column("Enc Admit Source")
files.only_values("Enc Type", ["Inpatient"])
open("census_v2.dareport", "wb").write(files.files()["census.dareport"])
```

## Catalogues and training corpora

- `src/discern_intelligence/data/v500_high_value_tables.json`: **232** curated **Cerner Millennium V500** clinical, financial, payer-authorization, form, output, event-set, and `DA_*`/`CCL_*`/`DO_*` internal metadata tables with full column definitions, CCL data types, `CODE_SET` foreign keys, and **HealtheIntent `millennium-ods/v1`** export flags (including all 24 backing V500 tables for the 48 `XCW_*` DA2 views plus `LOGICAL_DOMAIN` and `MLTM_NDC_MAIN_DRUG_CODE`).
- `src/discern_intelligence/data/da2_view_alias_join_catalog.json`: **48** direct **Discern Analytics 2.0** `XCW_*` view/alias/join-key mappings (`24 ENCOUNTER_ID`, `23 PERSON_ID`, `1 ORG_ID`) + **9** `(via ...)` relational-path variants (`57` rows total, kept strictly separate from raw `V500` table names, with `XCW_PHONE (via Organization)` validated and corrected to `ORG_ID`), plus **Discern SQL Engine (EJS v3.15.1)** `CWC_*` aliases, scalar helper functions (`omf_get_cv_display`, `cclsql_utc_cnvt`, `PM_GET_ALIAS`, `PM_GET_ENCNTR_PRSNL_ID`, `SQL_GET_NAME_DISPLAY`, `RCRGETFINNBR`), and Combined Query `<SubqueryAlias>:<ElementName>` ODA result-set conventions.
- `src/discern_intelligence/data/event_set_hierarchy_and_crosswalks.json`: Validated 10-level `MD_D_EVENT_SET_HIERARCHY` SQL (`V500_EVENT_SET_CANON` `A..I` + `V500_EVENT_SET_CODE` + `V500_EVENT_SET_EXPLODE` rooted at `ALL OCF EVENT SETS`, plus the corrected 24-column orphan-event query), `MD_D_EVENT_SET_SEARCH` 10-way `UNION ALL` flattened search view (Vertica/Snowflake, Oracle RDB, and CCL), **229** Code Set 36 (`Language` / HL7 `PID-15` / Press Ganey code) mappings, **10** UB-04 FL-15 Admission Source (Code Set 2) HCAHPS mappings, **39** UB-04 FL-17 Discharge Status (Code Set 19) HCAHPS mappings, **13** regulatory IP/OP -> DA2 field mappings, **20** Hospital Bed Capacity extract elements, and the historical reference audit ledger (`added`, `already_covered`, `rejected`).
- `src/discern_intelligence/data/da2_element_catalog.json`: **2,606** sanitized **Discern Analytics 2.0** `DA_ELEMENT` entries with `ELEMENT_UUID`s across all 10 DA2 domains, V500 `TABLE.COLUMN` targets, and join-explosion guardrails.
- `src/discern_intelligence/data/da2_canonical_reports_and_queries_catalog.json`: **58** Business View (`<BV>` XML) Logical View schemas (`148` Categories), **36** canonical production DA2 queries (`<cclquery version="1.0">` XML + **EJS v3.17.3** Oracle V500 SQL) and Eclipse BIRT 4.4.2 (`.rptdesign`) reports.
- `src/discern_intelligence/data/da2_filter_value_catalog.json`: **61** priority-domain Qualification Filter Lists and **6,678** sanitized `DISPLAY` <-> `CODE_VALUE` pairs across **90** DA2 fields (including **1,546** `CE Event` Code Set 72 and **1,004** `Order Catalog` Code Set 200 mappings).
- `src/discern_intelligence/data/forms_and_outputs_catalog.json`: **13** end-to-end clinical form and financial output architectures.
- `src/discern_intelligence/data/codeset_catalog.json`: **363** Millennium Code Sets (`CODE_SET`) with `CDF_MEANING` and `DISPLAY_KEY` constants (enriched with Code Sets `2`, `19`, `27`, `36`, and `282`).
- `src/discern_intelligence/data/oracle_som_summary.json`: **177** Oracle Health EHI / Semantic Object Model (`v2026.4.01`) entities.
- `data/sft_train_v1.jsonl`, `data/dpo_contrastive_v1.jsonl`, `data/eval_frozen_v1.jsonl`, `data/eval_holdout_filter_values_v1.jsonl`, and `data/eval_holdout_queries_v1.jsonl`: Reproducible zero-leakage 80/20 multi-task SFT (**5,277** examples), DPO contrastive (**648** pairs), sealed zero-overlap post-freeze V3 holdout (**640** scenarios in `data/eval_postfreeze_v3.jsonl`), frozen benchmark (**14** scenarios), held-out V1 evaluation (**144** filter values + **4** production queries), and zero-leakage V2 adversarial evaluation (**20** trap scenarios + **5** SQLite edge cases) corpora generated via `python3 scripts/build_training_corpus.py --verify` and verified via `python3 scripts/evaluate_corpus_and_verifiers.py --verify`.

## v2.3.0 qualification figures

The numbers behind these charts are in the 2.3.0 entry of [CHANGELOG.md](../CHANGELOG.md).

![Endexis v2.3.0 sealed post-freeze holdout qualification](figures/endexis_v2_3_postfreeze_ablation.png)

![Endexis v2.3.0 5-fold GroupKFold out-of-fold results and GGUF parity](figures/endexis_v2_3_oof_and_parity.png)

![Endexis v2.3.0 compared with GPT and Claude on zero-leakage compilation](figures/discern_iq_vs_gpt_claude_comparison.png)

## Tenant-Agnostic Configuration (`--owner-group`, `--facility`, `--tenant-config`)

Endexis accepts profiles for `communityworks`, `continuum` and `standalone_rho` (a standalone or remote-hosted single-tenant domain). By default, generated `.daquery` (`xmlversion="2"`) and `.dareport` (`.rpt` + `.rptdesign`) packages use `TENANT_OWNER_GROUP` as the owner group and contain no hardcoded `Logical Domain ID` or tenant-specific facility filters. Supply the display values for your authorized test tenant when preparing a package for it.

You can set the DA2 owner group and facility with flags or pass a TOML or JSON profile.

```bash
# Pass placeholder display values as flags
endexis generate-da2 'List active inpatient encounters with their nurse unit' \
  --tenancy communityworks --owner-group EXAMPLE_DA2_OWNER_GROUP \
  --facility EXAMPLE_FACILITY --name inpatient_census_demo --out-dir ./tenant_example

# Or generate and pass a reusable TOML profile with the same values
endexis init --out ./example.endexis.toml --tenancy communityworks \
  --owner-group EXAMPLE_DA2_OWNER_GROUP --facility EXAMPLE_FACILITY
endexis generate-da2 'List active inpatient encounters with their nurse unit' \
  --tenant-config ./example.endexis.toml --name inpatient_census_demo --out-dir ./profile_example
```

See [LEGAL.md](../LEGAL.md) for interoperability and trademark notices.
