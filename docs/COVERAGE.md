# Coverage

Snapshot of first-batch insurers currently in this repository: Nationale-Nederlanden Vida (C0736), Nationale-Nederlanden Generales (C0737), Mutua Madrileña (M0083), Mapfre España (C0058), Mapfre Vida (C0511), VidaCaixa (C0611) and Occident GCO (C0468).

This document records what is in `data/` today, including known gaps and data-quality issues. It is not a completeness claim for the Spanish market.

## Nationale-Nederlanden Vida (C0736) and Nationale-Nederlanden Generales (C0737)

Expansion batch fetched on 24 December 2026 from the official `www.nnespana.es` product pages. All document links on the batch product pages were re-checked against the live pages on the same day and were unchanged since the 1 December 2026 inventory. NN Vida (C0736) is a new company folder.

| Company | Products in folder | Batch products | Source docs fetched | Usable markdown | Batch analyses |
|---------|--------------------|----------------|---------------------|-----------------|----------------|
| NN Vida (C0736) | 7 | 7 (2 migrated from C0737, 5 new) | 28 | 28 | 7 of 7 |
| NN Generales (C0737) | 10 | 7 (3 refreshed, 4 new) | 29 | 28 | 7 of 7 |
| **Total** | **17** | **14** | **57** | **56** | **14 of 14** |

- Company folders: `nationale_nederlanden_vida_compañia_de_seguros_y_reaseguros_sociedad_anonima_española` and `nationale_nederlanden_generales_compañia_de_seguros_y_reaseguros_sociedad_anonima_española`.
- Analyses were produced with Mistral `mistral-small-latest`. The first pass ran products back to back and hit Mistral rate limits (HTTP 429); `hogar_esencial` also returned an invalid output once. The affected products were re-run with pauses between products, and all 14 succeeded (33 logged Mistral attempts in total, including failed, rate-limited and one interrupted attempt).
- **Robots.** The NN `robots.txt` allows PDFs, so the documents were fetched without `--ignore-robots`. Requests were spaced by about 4.5 seconds and used the project's honest user agent. There was no technical block: every response was HTTP 200 and every cached file starts with `%PDF-`.
- **Migrations.** `seguro_vida_familia` (`urn:C0737-00`) moved to NN Vida as `contigo_familia` (`urn:C0736-01`), and `contigo_autonomo` (`urn:C0737-02`) moved to NN Vida as `urn:C0736-02`. Both live general conditions define "Compañía" as Nationale-Nederlanden Vida (CIF A-81946485). The page footers list both NN Vida and NN Generales, but no co-insurance clause was found. The old C0737 product entries, document rows and Gemini analyses were removed.
- **Refreshes in C0737.** `seguro_hogar` was renamed `mi_hogar_seguro` (same `urn:C0737-01`), `seguro_salud_completo` was renamed `salud_completo` (same `urn:C0737-07`), and `salud_completo_autonomos` (`urn:C0737-04`) was re-analysed. Their old Gemini analyses were replaced.
- **Issuer check.** The C0736 documents name Nationale-Nederlanden Vida. The C0737 documents name Nationale-Nederlanden Generales; the home and accident IPIDs print `C0737` / `C-0737`. The three Salud Completo IPIDs name both NN Generales (`C-0737`) and Sanitas (`C-320`), and the copay general conditions include a co-insurance clause ("Cláusula de coaseguro"). Contigo Senior is issued by NN Generales, with the medical network provided by Sanitas. The health products stay under C0737.
- **Branches.** Branch codes match `data/insurance_branches.jsonl` and the products. Corrected in this batch: `salud_completo_autonomos` from `00` to `02`, and `salud_completo` from `05`, `06` to `02`. Home products are `08`, `09`; `contigo_autonomo` is `00`, `01` (life with optional accident covers); `contigo_senior` is `01`, `02`.
- **`administrative_code`.** Mistral returned wrong or inconsistently formatted codes (`C-00`, `C-0000`, `C-0737` for NN Vida products, `C-0737` for NN Generales, and a combined NN/Sanitas string for two health products). All 14 batch analyses were normalised to the bare DGSFP key of their company folder, `C0736` or `C0737`, as in the Occident data.
- `index.json` for both companies was generated from the source manifest and `documents.jsonl`, because no pipeline script creates it. The processing summary of C0736 reports 0 files because the fetcher had already converted the PDFs before `process_pdfs --source cache` ran; all 28 markdown files exist and are usable.

### Legacy C0737 products kept pending a decision

These three products were not re-fetched or re-analysed. Their old Gemini analyses remain, still with the deprecated `product_branch` field and without `metadata.quality_flags` (baselined in `data/quality/known_data_issues.jsonl`). Their cached documents are no longer on the processing machine.

- `seguro_auto` (`urn:C0737-05`): issued by Mutua Madrileña (M0083), not by NN. Its analysis records `administrative_code` `M0083`. Left in place until it is decided whether to move or remove it.
- `seguro_para_negocios` (`urn:C0737-06`): issued by Caser (C0031); the only document is a Caser brochure. It is coded `04` (railway vehicles). Left in place until it is decided whether to move or remove it.
- `contigo_pyme` (`urn:C0737-03`): collective life and accident product for SMEs. Its analysis records `C-0737 / C-0736`, so the issuing entity is not settled. Left in place and not part of this batch.

### Fetch and processing gaps

- `salud_completo_cg` (C0737, 6.5 MB, 56 pages) is a real PDF, but its fonts have no Unicode mapping, so both the pipeline converter and `pdftotext` return `(cid:...)` sequences. It is listed in `data/sources/C0737.jsonl` but was left out of `documents.jsonl` and `index.json`. `salud_completo` was analysed from its IPID, condiciones limitativas, brochure and guide, and its analysis has `metadata.quality_flags.incomplete_inputs` set to `true`. It is a candidate for OCR.
- The 5 MB Hogar Esencial IPID converted correctly (about 9,400 characters of usable text).

### Known gaps (not in this batch)

- Protección Plus (NN Vida) has no public product documents on its page, so it is not included.
- Contigo Pyme was not refreshed (see above).
- Fund fact sheets for the unit-linked savings products were skipped.

### Spot-check notes (Mistral Small)

Three analyses were reviewed against their source markdown:

- **`hogar_esencial`.** Coverages and limits match the IPID and the coverage table in the general conditions. The product has two modalities, Básico and Completo. The model marked the Básico guarantees as `basic` and the Completo-only guarantees as `optional`, and said so in their descriptions and conditions (for example "Solo aplicable en modalidad Completo"). This is consistent, but `optional` here means "included only in the Completo modality", not "available as an add-on". The model also split the Completo limits of civil liability (EUR 200,000) and legal defence (EUR 3,000) into separate `optional` entries.
- **`mi_hogar_seguro`.** Matches the IPID and the general conditions: the basic guarantees, including rental costs for uninhabitability, garden damage, removal and storage, and document replacement, are `basic`, and the additional covers (Plus Vivienda, extensions, pets, travel assistance, employment assistance, appliance repair) are `optional`. The IPID restrictions section prints civil liability as EUR 200,000, while the basic cover list and the general conditions give EUR 100,000, extendable to EUR 200,000; the analysis follows the basic figure.
- **`liderplus_accidentes`.** Matches the IPID: accidental death, total permanent disability and partial permanent disability, options A (EUR 90,000) and B (EUR 50,000), worldwide cover, and the listed exclusions. All three guarantees are `basic`.

These quality observations are not recorded as `has_known_quality_issues` in the analysis files (the analyser left that flag `false`).

## Mutua Madrileña (M0083)

Current state on `main`. This change does not modify Mutua data.

- Company folder: `mutua_madrileña_automovilista_sociedad_de_seguros_a_prima_fija`
- 8 products, 23 document rows, all with `analysis_path` set
- Analyses were produced with Gemini `gemini-2.5-flash-preview-05-20` (February 2026)

Known issues, already baselined in `data/quality/known_data_issues.jsonl` and `data/quality/known_block_page_hashes.jsonl`:

- 19 document rows are legacy Cloudflare block pages (hash `9c2fcc5d899fb2a6196360ee14dfbff58676911c57fda1b59578702c341b0ff4`). They remain in `documents.jsonl` on purpose; they must not be deleted until Data Ops replaces them with real documents. New, unbaselined block-page hashes still fail CI. See [GENERATING_PRODUCT_POOL.md](GENERATING_PRODUCT_POOL.md).
- All 8 analyses still use deprecated `product_branch` and are missing `metadata.quality_flags`
- `decesos_completo` (`urn:M0083-07`) uses invalid branch code `21` (not in `data/insurance_branches.jsonl`) in both `index.json` and the analysis file

Likely misassigned branch codes in `index.json` (valid DGS codes, but they do not match the product):

- `moto_terceros_plus` (`urn:M0083-02`) is coded `06` (marine) rather than land vehicles (`03`)
- `salud_enfermedad` (`urn:M0083-04`) is coded `05` (aircraft) rather than illness (`02`)
- `ahorro_garantia` (`urn:M0083-08`) is coded `13` (general liability) rather than life (`00`)

These assignments have not been corrected in this change. Mutua documents were not re-fetched (the public site is still behind Imperva).

## Mapfre España (C0058) and Mapfre Vida (C0511)

First batch, fetched on 26 November 2026 from the public [documentación precontractual](https://www.mapfre.es/documentacion-precontractual/) portal (Mapfre España = entidad `001`, Mapfre Vida = entidad `003`).

| Company | Products | Unique source docs | Fetched | Analyses |
|---------|----------|--------------------|---------|----------|
| Mapfre España (C0058) | 11 | 30 | 29 | 11 of 11 |
| Mapfre Vida (C0511) | 6 | 11 | 11 | 6 of 6 |
| **Total** | **17** | **41** | **40** | **17 of 17** |

The 17 analyses were produced on 27 November 2026 with `--provider mistral` and `MISTRAL_MODEL=mistral-small-latest`. Gemini (`gemini-3.8-flash`) was the intended primary, but it returned `503 UNAVAILABLE` (high demand) on repeated test calls, so the batch used Mistral Small. Each analysis records provider and model under `metadata.analysis_provenance`.

Branch codes for this batch look consistent with the products (life `00`, accidents `01`, illness `02`, motor `03`+`10`, household `08`+`09`, death `19`).

### Fetch and processing gaps

- **Moto general conditions, `source_error`.** Docprecon document `0900ab44c3920abc` (`moto_cg_0900ab44c3920abc`, listed as the motorcycle CG and shared by `seguro_moto_terceros_ampliado`) was not retrieved. The portal returned a body of `Error` rather than a PDF. This is recorded in the C0058 source manifest and in `data/runs.jsonl`. The motorcycle analysis therefore ran on the IPID and prior note only. The pipeline did not set `incomplete_inputs` because the missing file never reached the analysis stage.
- **PIAS KID broken text layer.** `pias_ahorro_inversion_kid_0900ab44c361ea6c` is a real 3-page PDF (~2.8 MB) whose extracted markdown is unusable (`(cid:…)` glyphs, 118 characters). The prior note (`pias_ahorro_inversion_nota_0900ab44c69164db`) is usable and was the main analysis input. The KID was still passed to the model; its `extraction_confidence` in `source_documents` is `0.5`. Official length validation still accepted the markdown (threshold is 100 characters).

### Spot-check notes (Mistral Small)

Three analyses were reviewed against their source markdown:

- **`seguro_v80`** (C0511, prior note only). Coherent term-life product: one coverage (death from any cause), standard exclusions, annual tacit renewal until age 57. Minor extraction nits: `administrative_code` is `C-0000` (should be C0511 / C-0511), and `cancellation_notice_days_*` looks like notice periods in months stored in a days field.
- **`seguro_terceros`** (C0058, shared car CG + IPID + note). The IPID states that damage to the insured vehicle is not covered except for optional guarantees. The analysis nevertheless lists own-vehicle damage, theft, fire, glass, atmospheric phenomena and substitute vehicle among the 17 coverages — almost the same list as `seguro_terceros_ampliado` and `seguro_todo_riesgo`. Those products share `coche_cg_0900ab44c391e066`; the model appears to have promoted CG modules to included coverages. Treat the motor analyses as a first pass, not as a faithful product-to-product comparison.
- **`pias_ahorro_inversion`** (C0511). Survival and death coverages, single-premium PIAS with extraordinary contributions, no partial surrenders, and tax/mobilisation rules match the prior note. Some contractual features (for example “no partial surrenders”) are listed under `exclusions`. The broken KID did not obviously contaminate the summary, which is grounded in the note.

These quality observations are not recorded as `has_known_quality_issues` in the analysis files (the analyser left that flag `false`).


## VidaCaixa (C0611)

First batch, fetched on 30 November 2026 from the public [información previa a la contratación](https://www.vidacaixa.es/atencion-al-cliente/informacion-previa-a-la-contratacion) page (PRIIPs KIDs hosted on `www.caixabank.es/docs/kid/` and portfolio factsheets on `www.vidacaixa.es/documents/…`). Product pages on CaixaBank were used as `product_page_url` where they exist. All 70 listed documents were direct PDF URLs (`source.type=url`); all were retrieved as real `%PDF-` files. There were no fetch gaps and no bot-protection blocks.

| Company | Products | Unique source docs | Fetched | Analyses |
|---------|----------|--------------------|---------|----------|
| VidaCaixa (C0611) | 12 | 70 | 70 | 12 of 12 |

The 12 analyses were produced on 30 November 2026 with `--provider mistral` and `MISTRAL_MODEL=mistral-small-latest`. Three products (`valor_activo_unit_linked`, `generacion_futuro_unit_linked`, `renta_vitalicia_capital_reservado_flexible`) first hit a Mistral `429 Rate limit exceeded`; after a short wait they were retried with `--product` and succeeded on the first retry. Each analysis records provider and model under `metadata.analysis_provenance`. All 12 analyses validate against the product schema. Branch codes are `00` (life) throughout, which matches these savings, unit-linked and annuity products.

Age-band KIDs and portfolio factsheets were grouped into one commercial product each. Vintage KIDs labelled “contratados hasta/entre…” were left out of this batch. The three current KIDs for Renta Vitalicia Tranquilidad (ages 60–64, 65–74 and 75–89) are distinct PDFs with identical extracted text; this is recorded in `data/quality/known_data_issues.jsonl` as a `duplicate_markdown_hash` (not a block page).

VidaCaixa’s [aviso legal](https://www.vidacaixa.es/aviso-legal) and CaixaBank’s [aviso legal](https://www.caixabank.es/particular/general/avisolegal_es.html) prohibit reproduction, distribution, public communication and transformation of site content without prior express authorisation, and they restrict deep links to pages other than the homepage. Personal-use download is allowed if the files are not altered. `robots.txt` on both hosts allows this crawl (VidaCaixa has no `Disallow`; CaixaBank only disallows `*?loce=*`). The repository follows the same rule as for Mutua and Mapfre: documents are processed for analysis and comparison only; PDFs and markdown stay in the gitignored cache; git holds the source manifest, `documents.jsonl` provenance, analyses and metadata, including the public source URLs.

### Known gaps (not in this batch)

- **Life-risk products (MyBox Vida, Vida Familiar, SEVIAM, and the life leg of MyBox Jubilación).** Product pages say the nota informativa is available in a CaixaBank office or in the contract. No current IPID, general conditions or prior note is linked from the public pages. The precontractual page still offers a 2012 SEVIAM nota, which is stale relative to the product now sold. An unlinked MyBox Vida commercial sheet dated October 2024 is still reachable but was not used.
- **CABK Ahorro Futuro, CABK Ahorro Garantizado and Renta Vitalicia Capital Cedido** are currently marketed, but no public KID (or equivalent) was found on the precontractual page.
- **Pension plans** (CABK Destino individual plans, PPES ATA, EPSV) are out of scope: they are not insurance products. VidaCaixa’s DGSFP pension-manager code `G0021` appears in some factsheet footers and should not be confused with the insurer key `C0611`.
- Documented but not featured on current retail hubs, and left out of this batch: CABK Ahorro Proyecto / Flexible, and older PIAS portfolio factsheets (Destino 2022, Selección, Oportunidad, Equilibrio, Crecimiento).

### Spot-check notes (Mistral Small)

Three analyses were reviewed against their source markdown:

- **`cabk_destino_pias`.** Correctly described as a unit-linked PIAS in which the policyholder bears investment risk, with target-date portfolios 2030/2040/2050, death benefit equal to the market value plus 3% capped at €600, legal PIAS contribution limits of €8,000 a year and €240,000 in total, and surrender at market value with the option to convert into a life annuity. Some contractual features (surrender, ESG policy) are listed under `coverages`, and market risks under `exclusions`. `administrative_code` is `G0021` (VidaCaixa’s DGSFP code as pension-fund manager, taken from the factsheet footer) rather than `C-0611`.
- **`renta_vitalicia_tranquilidad`.** Matches the KIDs: single-premium lifelong monthly annuity, death capital that decreases over time to a minimum of 16% of the premium, possible surrender below the premium paid, and no expiry date. `administrative_code` is `00` (the branch code) instead of `C-0611`.
- **`valor_futuro_10_unit_linked`.** Coherent unit-linked retirement-savings product with the three portfolios (Tranquilidad, Patrimonio, Inversión), periodic contributions from €50 a month and a €10,000 annual cap, death and total permanent disability cover, a 1% supplement capped at €100, and penalty-free surrender at market value. The KID also says that if the contract is taken out from age 57 the minimum guaranteed capital runs until age 67; the analysis simplifies this to 66. Tax features are listed under `coverages`. `administrative_code` is `C0611` (the company key, missing the hyphen).

These quality observations are not recorded as `has_known_quality_issues` in the analysis files (the analyser left that flag `false`).

## Occident GCO (C0468)

First batch, fetched on 1 December 2026 from the public product pages on [occident.com](https://www.occident.com/). Document URLs were taken from each page’s “Consulta la documentación” block on that day (`source.type=url`, paths under `/doc/es/…pdf`). Filenames are versioned; a November 2025 decesos IPID URL already 404s, so the live links must be used at fetch time. All 19 listed documents were retrieved as real `%PDF-1.7` files. There was no bot-protection block (the site is fronted by Zenedge). `robots.txt` allows the product paths and `/doc/es/` (it only disallows `/*.file$`, `/blog/wp-admin/` and `*?q=*`).

| Company | Products | Unique source docs | Fetched as PDF | Usable markdown | Analyses |
|---------|----------|--------------------|----------------|-----------------|----------|
| Occident GCO (C0468) | 14 | 19 | 19 | 13 | 12 of 14 |

The 12 analyses were produced on 1 December 2026 with `--provider mistral` and `MISTRAL_MODEL=mistral-small-latest`. One product (`salud_reembolso`) needed a second Mistral attempt after a schema-validation failure; there were no `429` rate limits. Each analysis records provider and model under `metadata.analysis_provenance`. All 12 analyses validate against the product schema. Branch codes match the products: motor `03`+`10`, household `08`+`09`, health (including subsidio hospitalización) `02`, death `19`, accidents `01`. The subsidio IPID is titled “Seguro de Salud / Salud subsidio por hospitalización”, so `02` is the right branch rather than miscellaneous financial loss (`16`).

Occident’s [aviso legal](https://www.occident.com/aviso-legal) says that free access to the general contents of the site does not grant a licence to reproduce or distribute them without express authorisation. Unlike Mapfre, VidaCaixa and Santalucía, it has **no explicit personal-use exception**. The repository follows the same rule as for those insurers: documents are processed for analysis and comparison only; PDFs and markdown stay in the gitignored cache; git holds the source manifest, `documents.jsonl` provenance, analyses and metadata, including the public source URLs.

This batch is almost IPID-only. The only public prior note is for Salud asistencia sanitaria. No general conditions were found on the product pages or in the `/doc/es/` library. CCS (Consorcio de Compensación de Seguros) leaflets are linked on many pages; they were fetched as real PDFs but have no usable text layer (0–2 characters), so they are recorded as `validation_failed` fetch gaps and were not passed to the model.

The four car products share a single Automóviles IPID, which lists coverages that “pueden asegurarse… según modalidad elegida”. The motorcycle product has its own IPID. Treat the motor analyses as a first pass, not as a faithful product-to-product comparison.

### Fetch and processing gaps

- **Hogar multirriesgo (`hogar_multirriesgo`, `urn:C0468-06`).** The household IPID and the CCS bienes leaflet are real PDFs, but both have an unusable text layer (12 and 0 characters). Conversion failed the 100-character check. No analysis was run, as planned. Recorded in `metadata/fetch_gaps.json` and `metadata/analysis_gaps.json` (both gitignored).
- **Accidentes (`accidentes`, `urn:C0468-14`).** The esencial and individual IPIDs, and the CCS personas leaflet, are real PDFs with unusable text layers (15, 18 and 2 characters). No analysis was run. Same gap files as above.
- **CCS leaflets** (`ccs_combinadas`, `ccs_personas`, `ccs_bienes`) failed conversion for every product that links them. They do not block analysis of products that also have a usable IPID or note.

### Known gaps (not in this batch, or not analysable)

- **Life-risk products** (Vida temporal, Vida amortización, Vida Sénior / mayores 60). Marketed on occident.com; the product pages have no public IPID, prior note, KID or general conditions.
- **Savings and annuities** (PIAS, SIALP, Ahorro creciente, Ahorro capital, Inversión multifondos, Renta vitalicia, Hipoteca inversa vitalicia). No public insurance KID was found. A tax “declaración consideración PIAS” PDF exists in the document library but is not a KID.
- **General conditions** for every ramo, and prior notes other than Salud asistencia sanitaria.
- **Tail retail** (mascotas, viaje, comunidades, VMP, RC, ciberriesgo, objetos personales, caravanas and similar), autónomos and empresas products, all also issued by C0468.
- **Pension plans, EPSV and investment funds** are out of scope (Occident Pensiones / GCO asset management, not C0468 insurance).
- **Atradius Crédito y Caución (C0046)** is a separate group entity (credit and surety only) and is not part of this batch.

### Spot-check notes (Mistral Small)

Three analyses were reviewed against their source markdown:

- **`automovil_terceros_basico`.** The model correctly treated the shared Automóviles IPID as a modular product and marked own-vehicle guarantees (windscreen, fire, theft, own damage) as `optional`, with compulsory and voluntary motor third-party liability as `basic`. `administrative_code` is `C0468`. The `key_benefits` list still advertises vehicle protection as if it were part of the basic offer. The other three car analyses, which share this IPID, are not a reliable modality comparison: `automovil_terceros_completo` marks own damage and related covers as `basic`, while both todo-riesgo analyses mark “Daños propios” as `optional`.
- **`salud_asistencia_sanitaria`.** Matches the IPID and prior note: comprehensive health-care product with access to a large medical network, copayment options, reimbursement of non-network gynaecology and paediatrics at 80% up to €50 per visit (max. three visits per speciality), pharmaceutical reimbursement at 50% up to €100 a year, hospitalisation limited to 60 days a year (30 for psychiatric), newborn hospitalisation up to €6,000, and a six-month waiting period for diagnostics, hospitalisation and surgery. `administrative_code` is `C0468`.
- **`decesos_familiar`.** Matches the two IPIDs on the product page: funeral-service benefit, national transfer, international repatriation, additional capitals for accidental death and accidental total permanent disability, a daily hospitalisation indemnity, telephone legal and medical advice, and death paperwork. `administrative_code` is `C0468`.

These quality observations are not recorded as `has_known_quality_issues` in the analysis files (the analyser left that flag `false`).
