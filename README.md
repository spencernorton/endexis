<h1 align="center">Endexis</h1>

<p align="center">
  <strong>Local SQL and CCL compiler and assistant for clinical reporting in Oracle Health (Cerner) Millennium and Discern Analytics 2.0.</strong><br>
  Compile Cerner CCL, Millennium SQL and DA2 reports locally.
</p>

<p align="center">
  <a href="https://norvitech.com"><img alt="NorviTech Suite" src="https://img.shields.io/badge/NorviTech-Suite-FD8024.svg"></a>
  <a href="https://github.com/spencernorton/endexis/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/spencernorton/endexis/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/spencernorton/endexis/tags"><img alt="Latest release" src="https://img.shields.io/github/v/tag/spencernorton/endexis?label=release&sort=semver"></a>
  <a href="#install"><img alt="Build from source" src="https://img.shields.io/badge/install-from%20source-2D2D2D.svg"></a>
  <a href="LICENSE"><img alt="Licence" src="https://img.shields.io/badge/licence-MIT-blue.svg"></a>
  <a href="https://buy.stripe.com/8x26oH2U44f65TRe574wM04"><img alt="Donate" src="https://img.shields.io/badge/donate-Stripe-635bff.svg?logo=stripe&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Diagram of the pipeline from a reporting request through forms resolution and CCL compilation to a DA2 report file." src="docs/da2_v1_forms_ccl_and_rptdesign_pipeline.png" width="900">
</p>

Endexis turns a plain-English reporting request into Cerner Command Language (CCL) programs, Millennium V500 SQL, Discern Analytics 2.0 (DA2) queries and Eclipse BIRT 4.4.2 `.rptdesign` reports. It is for report writers and analysts on Cerner Millennium, HealtheIntent (`millennium-ods/v1`) and Oracle Health EHI. It is tenant-agnostic: nothing in it is specific to one hospital, and generated files carry a placeholder owner group until you set yours.

```mermaid
flowchart LR
    Req[Natural-language request] --> Int[Interpreter]
    Cat[(V500, code set and DA2 catalogues)] --> Int
    Int --> Forms[Forms and output resolver]
    Forms --> Ccl[CCL compiler and static verifier]
    Forms --> Gen[DA2 and BIRT generator]
    Ccl --> Prg[CCL program]
    Gen --> Files[daquery, dareport and rptdesign files]
    Files --> DA2[Uploaded to DA2 by a person]
    Model[Optional local model endpoint] -.-> Plan[Proposed plan]
    Plan -.-> Ver{Deterministic verifiers}
    Ver -.->|passes| Ccl
    Ver -.->|fails: rules fallback| Int
```

## What it does

**Interprets the V500 data model.** `discern_intelligence.interpreter` maps a request to Millennium V500 tables and columns, gives each column its CCL type (`f8`, `dq8`, `i4`, `vc`) and semantic role, and resolves code sets and `CDF_MEANING` constants. It also scores HealtheIntent `millennium-ods/v1` parity and routes between the tenancies in its taxonomy.

**Resolves forms and output tables.** `discern_intelligence.forms_mapper` follows 13 documentation and financial architectures from definition tables through activity bridges to payload columns and DA2 elements: PowerForms, IView flowsheets, intake and output, PowerNotes and RTF/HTML blobs, order entry formats, scanned documents, MAR, therapy charges, patient accounting, tasks, scheduling, PowerPlans and diagnostic reports.

**Compiles and verifies CCL.** `discern_intelligence.ccl_compiler` writes a complete `.prg` with `DROP PROGRAM`/`CREATE PROGRAM`, a prompt for the output device, `uar_get_code_by` constants, `SELECT INTO $OUTDEV`, explicit `PLAN`/`JOIN` order and row-versioning predicates. `verify_ccl_source` then checks header and footer parity, that no `CODE_VALUE` literal is hard-coded, and that the row-versioning predicates and `uar_get_code_display()` projections are present.

**Generates DA2 and BIRT files.** `discern_intelligence.da2_generator` writes direct-upload `.rptdesign` files (BIRT 4.4.2 with the DA2 ODA data set metadata), `.daquery` and `.dareport` bundles, single-domain or joined on encounter id, with the script guards DA2's design-time validator needs. `read_da2_file` reads an exported file and `DA2Files` adds or removes columns and filters in place, refusing any change that would put a patient identifier in a filter.

**Checks its own SQL.** `endexis verify-sql` runs the generated V500 SQL against a synthetic SQLite copy of the schema, so no live system is touched. `endexis compile-neural` can ask a local model over HTTP for a plan, but every plan still passes the same verifiers and falls back to the rules when it fails.

## Install

### Build from source

There is no published package or image. Python 3.11 or newer is required.

```bash
git clone https://github.com/spencernorton/endexis.git
cd endexis
python -m pip install -e ".[dev]"
endexis interpret "Active inpatient encounters with FIN, MRN and nurse unit" --tenancy CommunityWorks
```

Other commands: `forms`, `compile-ccl`, `generate-query`, `generate-da2`, `compile-neural`, `evaluate`, `init`, `init-discover` and `verify-sql`; run `endexis <command> --help`.

```bash
endexis compile-ccl "Active inpatient encounters with charted fall-risk scores" \
  --name cust_r_fall_risk_v1 --out fall_risk.prg

endexis generate-da2 "Active inpatient encounter census with FIN, MRN, nurse unit and admit date" \
  --name "Active Inpatient Encounter Census" --out-dir census
```

## Configuration

Pass `--owner-group` and `--facility`, a `--tenant-config` JSON profile, or write a `.endexis.toml` with `endexis init` (or `endexis init-discover <code_set_220.csv>`, which builds one from an exported code set 220). The profile holds the DA2 owner group, the UTC timezone index and facility hierarchy overrides, and never patient data. See [docs/reference.md](docs/reference.md#tenant-agnostic-configuration---owner-group---facility---tenant-config).

## Documentation

- [Reference](docs/reference.md): the four capabilities in full, the bundled catalogues and training corpora, and tenant configuration.
- [CHANGELOG.md](CHANGELOG.md): every release.
- [MODEL_CARD.md](MODEL_CARD.md): the optional local model.
- [LEGAL.md](LEGAL.md): interoperability and trademark notices.

## Contributing and support

- Bugs and feature requests: [open an issue](https://github.com/spencernorton/endexis/issues/new/choose). Questions: [Discussions](https://github.com/spencernorton/endexis/discussions).
- Security reports: [private vulnerability reporting](https://github.com/spencernorton/endexis/security/advisories/new) — see [SECURITY.md](SECURITY.md). There is no e-mail address; that is deliberate.
- Pull requests are welcome; read [CONTRIBUTING.md](CONTRIBUTING.md) first.
- If Endexis saves you time, you can [support its development](https://buy.stripe.com/8x26oH2U44f65TRe574wM04).

## Development

```bash
python -m pytest -q      # what CI runs
python scripts/release_pipeline.py audit
```

## Licence

[MIT](LICENSE) © Spencer Norton

---

<p align="center">
  <a href="https://norvitech.com"><img alt="Part of the NorviTech Suite — open-source apps for the Linux desktop and the self-hosted stack" src="https://norvitech.com/assets/banner.svg" width="640"></a>
</p>

<p align="center">
  <a href="https://github.com/spencernorton/helios">Helios</a> ·
  <a href="https://github.com/spencernorton/apsis-messenger">Apsis Messenger</a> ·
  <a href="https://github.com/spencernorton/mailbox">Mailbox</a> ·
  <a href="https://github.com/spencernorton/DH-Waypoint">DH-Waypoint</a> ·
  <a href="https://github.com/spencernorton/armiger">Armiger</a> ·
  <a href="https://github.com/spencernorton/arrmes">Arrmes</a> ·
  <a href="https://github.com/spencernorton/endexis">Endexis</a> ·
  <a href="https://github.com/spencernorton/xnote">XNote</a> ·
  <a href="https://github.com/spencernorton/xnote-placement">XNote Placement</a> ·
  <a href="https://github.com/spencernorton/snipsnap">SnipSnap</a> ·
  <a href="https://github.com/spencernorton/conductor">Conductor</a> ·
  <a href="https://github.com/spencernorton/norvi-os">NorviOS</a> ·
  <a href="https://github.com/spencernorton/indigo">Indigo</a> ·
  <a href="https://github.com/spencernorton/roadtrack">Road Track</a> ·
  <a href="https://github.com/spencernorton/nighthawk-omada-shim">Nighthawk Omada Shim</a> ·
  <a href="https://github.com/spencernorton/netgear-rs700s-firmware">Netgear RS700S Firmware</a> ·
  <a href="https://norvitech.com">norvitech.com</a>
</p>
