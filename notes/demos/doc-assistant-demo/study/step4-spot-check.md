# Step 4 · Sub-step 6 — spot-check

Created 2026-11-30. Samples drawn with a fixed seed (42) from `data/chunking_report.csv` / `data/chunks/chunks.jsonl`.
PDFs: `data/raw/<brand>/<doc_id>.pdf` (brand folders: `grundfos`, `xylem-lowara`, `wilo`, `ksb`). Page = PDF page index.

**Rule:** fix now if a finding loses real English content or produces a wrong citation; otherwise document it in
`docs/chunking.md` as a known limitation.

Result column: ✅ OK · ❌ problem (write what) · ➖ not checked

## A1 — Dropped pages: no real English technical content?

| Doc                     | Page | Reason      | Result                                                                |
| ----------------------- | ---- | ----------- | --------------------------------------------------------------------- |
| lowara_smart_pump_range | 34   | language:de |                                                                       |
| lowara_smart_pump_range | 108  | language:et |                                                                       |
| lowara_smart_pump_range | 123  | language:lt |                                                                       |
| lowara_smart_pump_range | 133  | language:pl |                                                                       |
| lowara_smart_pump_range | 163  | language:ro |                                                                       |
| lowara_smart_pump_range | 256  | language:it | address but in italia (does have English text but it's not important) |
| wilo_star_rs_rsd        | 46   | language:es |                                                                       |
| wilo_star_rs_rsd        | 77   | language:ru | maybe polish                                                          |
| wilo_stratos_maxo_d_z   | 161  | language:fr |                                                                       |
| wilo_stratos_maxo_d_z   | 289  | language:fr |                                                                       |
| grundfos_ch             | 4    | declaration |                                                                       |
| grundfos_cm             | 21   | declaration |                                                                       |
| lowara_cea_cie_ca       | 43   | declaration |                                                                       |
| lowara_e_sv             | 51   | declaration |                                                                       |
| grundfos_hydro_mpc      | 41   | address     |                                                                       |
| grundfos_sl1_slv        | 39   | address     |                                                                       |
| wilo_stratos_pico_z     | 36   | address     |                                                                       |
| grundfos_sl1_slv        | 2    | blank       |                                                                       |
| ksb_iln_ilnc_ilnr       | 54   | blank       |                                                                       |
| lowara_cea_cie_ca       | 49   | blank       |                                                                       |

## A2 — Unsure pages: worth keeping?

| Doc                        | Page | Reason         | Result                           |
| -------------------------- | ---- | -------------- | -------------------------------- |
| grundfos_cm                | 1    | low_confidence | Drop - reason: cover             |
| ksb_etaline_dl_pumpdrive2  | 1    | low_confidence | Drop - reason: cover             |
| ksb_iln_ilnc_ilnr          | 1    | low_confidence | Drop - reason: cover             |
| ksb_iln_ilnc_ilnr          | 19   | low_confidence | Keep - reason: charts            |
| ksb_iln_ilnc_ilnr          | 23   | low_confidence | Keep - reason: charts            |
| lowara_e_she_shs_hydrovarx | 36   | low_confidence | Keep - reason: tables            |
| lowara_e_sv                | 42   | low_confidence | Keep - reason: tables            |
| lowara_smart_pump_range    | 251  | low_confidence | Keep - reason: diagrams          |
| lowara_smart_pump_range    | 252  | low_confidence | Keep - reason: diagrams          |
| wilo_star_rs_rsd           | 4    | low_confidence | Keep - reason: diagrams          |
| ksb_etaline_dl_pumpdrive2  | 25   | few_words      | Keep - reason: charts            |
| wilo_star_rs_rsd           | 137  | few_words      | Drop - reason: diagrams lang: ar |
| wilo_star_rs_rsd           | 139  | few_words      | Drop - reason: diagrams lang: ar |
| wilo_stratos_d_z           | 3    | few_words      | Keep - reason: images + diagrams |
| wilo_stratos_d_z           | 118  | few_words      | Drop - reason: tables lang: es   |

## A3 — Known wrong language

| Doc         | Page | Now                                    | Result            |
| ----------- | ---- | -------------------------------------- | ----------------- |
| grundfos_ch | 3    | drop · language:es (table of contents) | table of contents |

## A4 — Fragmented tables

Script (tables on one page, vertical gap < 15 pt, same width): 88 pairs, all in KSB/Lowara/Wilo docs, typical gap
5.8 pt (KSB layout). The known case `grundfos_ch` p.12 isn't caught by this rule. Check whether these are one table
split in pieces (each piece then has no column header):

| Doc               | Page | Result                                                                                                                                                                                                               |
| ----------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| grundfos_ch       | 12   | In said page there is only one table. The table has headings. The problem might be that the rows are not as simple as in normal tables. For example, one row has multiple rows inside apart for the first 2 columns. |
| ksb_ama_drainer_n | 14   | Correct                                                                                                                                                                                                              |
| ksb_ama_drainer_n | 19   | 2 Danger and 2 Warning boxes stacked. Then a small text separates from another third warning box                                                                                                                     |
| ksb_ixo_n         | 11   | Correct                                                                                                                                                                                                              |
| ksb_ixo_n         | 16   | Issue is the table, which doesn't have headings and the table is a 2 column table made into a 4 column table to fit the page, meaning a row in the table should be in markdown: 1 \| Pressure gauge                  |

## A5 — Hidden page area (CropBox ≠ MediaBox)

Script: 45 pages differ (all of `grundfos_ch`, all of `grundfos_cue`, `wilo_efc` p.91). Grundfos: rounding-level
difference, 0 characters outside the visible area. `wilo_efc` p.91: page 1,223 pt wide, visible 593 pt; 79 characters
outside the visible area, and the page text is unreadable glyph codes `(cid:51)(cid:76)…`. Kept as
`unsure / low_confidence` → 1 junk text chunk.

| Doc      | Page | Result                                                                                                                   |
| -------- | ---- | ------------------------------------------------------------------------------------------------------------------------ |
| wilo_efc | 91   | ✅ Leaked text was only `(cid:NN)` codes; fixed by the A9 glyph filter. Page now `130R0820 *MG21L102*` (back-cover codes) |

## A6 — Wilo docs with no footer removed

Script (no PDF check needed): footers are present but differ between odd and even pages, e.g. `6 WILO SE 12/2024`
vs `Installation and operating instructions Wilo-Yonos PICO 7`; in `wilo_stratos_d_z` the printed page number
differs from the PDF page. Each version is on fewer than 40% of pages, so neither is removed.

| Doc                 | Result                                    |
| ------------------- | ----------------------------------------- |
| wilo_yonos_pico     | Footers present, odd/even differ (script) |
| wilo_stratos_pico_z | Footers present, odd/even differ (script) |
| wilo_stratos_d_z    | Footers present, odd/even differ (script) |

## A7 — Caption between two tables (edge case g, 10 Wilo tables)

The caption below table N is also above table N+1, so it's given to N+1. Check whether it really belongs to N:

| Doc                   | Page | Table | Caption                                                      | Result                                                     |
| --------------------- | ---- | ----- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| wilo_efc              | 38   | 2     | Table 7.1 Operating Mode                                     | Not sure I follow, but table 2 is Table 7.2 Reference Site |
| wilo_efc              | 52   | 1     | Table 8.2 Mains Supply 3x200–240 V AC, PK25–PK75             | it does say that                                           |
| wilo_stratos_maxo_d_z | 12   | 1     | Table 3: Technical data for heating/air conditioning/cooling | it does say that                                           |

(All 10: wilo_efc p.38 t2+t3, p.52, p.74, p.76, p.78; wilo_stratos_maxo_d_z p.12, p.51, p.95, p.103.)

## A8 — Table context quality

Does the context (after the brand/model line) describe the table?

| Chunk                              | Context                                                                                          | Result                                                                                                                                                                                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| grundfos_cu300:p36:table1          | `CU300 software.` · `Fig. 38`                                                                    | first part is leftover from previous sentence. Second part is correct, but doesn't provide that much context since that's the entire caption of the image above the table. I would say, a more correct context would be the section header |
| ksb_ama_drainer_n:p11:table2       | `wash water.` · `Table 3: Particle size for slightly contaminated w…`                            | it's waste water more than wash water                                                                                                                                                                                                      |
| ksb_ixo_n:p18:table4               | `2. Lower the pump set into the tank…` · `5.3 Electrical connection`                             | no, the table is a danger of electrical connection.                                                                                                                                                                                        |
| ksb_multitec:p50:table4            | `guarantee a stable operating behaviour.` · `Table 18: Flow rate`                                | first part is a left over sentence. Second part is correct                                                                                                                                                                                 |
| ksb_multitec:p98:table2            | `8 Trouble-shooting`                                                                             | correct                                                                                                                                                                                                                                    |
| lowara_cea_cie_ca:p25:table1       | `Indicative values of the suction level difference`                                              | I think so                                                                                                                                                                                                                                 |
| lowara_cea_cie_ca:p35:table2       | `9.2 Little or no hydraulic performance`                                                         | correct                                                                                                                                                                                                                                    |
| lowara_cea_cie_ca:p37:table3       | `The motor thermal overload protection triggers occ…` · `running for a few minutes.`             | both are parts of a previous sentence. If the sentence was full it would make the context correct. However, the section name is probably the better context                                                                                |
| lowara_e_hm:p28:table1             | `If a fault cannot be corrected or is not mentioned…` · `7.2 The unit does not start`            | first part is leftover from previous sentence. Not related to the table.                                                                                                                                                                   |
| lowara_smart_pump_range:p17:table1 | `en – Original Instructions` · `I/O terminals (versions 3~) 5 Operation`                         | First part is page heading not context. Second part is partially right. The page has 2 columns. Until the closing ')' is correct, the rest is not.                                                                                         |
| wilo_efc:p22:table1                | `Electrical Installation Operating Guide` · `Table 4.2 Terminal Description`                     | first part incorrect, page heading.                                                                                                                                                                                                        |
| wilo_efc:p35:table2                | `Table 6.5 Analog Speed Reference (Current)`                                                     | correct                                                                                                                                                                                                                                    |
| wilo_efc:p45:table2                | `Maintenance, Diagnostics, a... Wilo EFC, 0.25–90 k…`                                            | No. There is only a single table. The page is set to 2 columns and what it says is table 2 is actually just the header row and a single row from the same table so the context should be the tables caption, not the page heading.         |
| wilo_stratos_maxo_d_z:p13:table2   | `Minimum inlet pressure…` · `noises at fluid temperature:` · `Table 5: Minimum inlet pressure`   | First 2 are leftovers from a sentence. Third one is correct                                                                                                                                                                                |
| wilo_stratos_maxo_d_z:p151:table1  | `The "Hall temperature control" function requires a…` · `specified or not correctly configured.` | Leftovers from previous sentence. Use caption on page 152 or section header on page 150                                                                                                                                                    |

## A9 — New: unreadable text (glyph codes)

Found while checking A5. 50 chunks contain `(cid:NN)` codes: text in a font the PDF doesn't map to letters, so
pdfplumber can't read it. 44 of them are mostly junk.

| Doc                   | Chunks with `(cid:` | Result                                                                                                                                                                                     |
| --------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| grundfos_ns_pf        | 43                  | ✅ p.12–19 are Arabic (Ricardo). Fixed: `parse_page()` drops `(cid:NN)` glyphs → pages now `drop / language:ar`; p.3 keeps its English part. 0 chunks with `(cid:` left; 2,456 chunks total |
| wilo_stratos_pico_z   | 2                   | Figure callouts only (`(cid:68) (cid:70)`)                                                                                                                                                 |
| wilo_stratos_d_z      | 2                   |                                                                                                                                                                                            |
| grundfos_cm           | 1                   |                                                                                                                                                                                            |
| wilo_efc              | 1                   | p.91 (see A5)                                                                                                                                                                              |
| wilo_stratos_maxo_d_z | 1                   |                                                                                                                                                                                            |
