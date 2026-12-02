# FinnGen, MVP and UK Biobank GWAS resources

Checked 2 December 2026. This note describes public GWAS summary statistics from FinnGen, MVP, Pan-UKB and UKB-TOPMed, with links to manifests, selected datasets and sample sizes.

## Manifests and downloads

### FinnGen

- [R13 phenotype manifest](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_manifest.tsv): phenotype names, case/control counts and HTTPS download URLs. R13 has up to 500,186 participants; counts are phenotype-specific.
- [R13 results browser](https://r13.finngen.fi/) and [access instructions](https://www.finngen.fi/en/access_results).
- [FinnGen 2025 data release notes](https://docs.finngen.fi/release-notes/data-releases-2025), including internal R13 release information.
- Example: [height, inverse-rank normalized](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_HEIGHT_IRN.gz) and its [tabix index](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_HEIGHT_IRN.gz.tbi).
- Example: [type 2 diabetes](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_T2D.gz) and its [tabix index](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_T2D.gz.tbi).
- The [older GitHub download page](https://github.com/FINNGEN/finngen-documentation/blob/master/data-download.md) references the R2 manifest; use the R13 manifest above for R13.
- **Laboratory values are a separate release**, not entries to assume are in the R13 manifest. See the [lab GWAS browser](https://labvalues.finngen.fi/), [lab-test index](https://risteys.finngen.fi/lab-tests/) and [release description](https://www.finngen.fi/en/laboratory-values). I have not verified a public bulk manifest or direct per-lab sumstats URL for this release; browser availability alone should not be assumed to establish a bulk download route.

### Million Veteran Program (MVP)

- [dbGaP study phs002453 public GIA directory](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/): MVP R4 GWAS organized into archives by phenotype category. These summary results do not require dbGaP authorized-access approval, according to [dbGaP](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/analysis.cgi?pha=11389&study_id=phs002453.v1.p1).
- [MVP data dictionary and counts](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/document.cgi?phd=8759&study_id=phs002453.v1.p1) describes phenotypes and reports EUR, AFR, AMR, EAS and meta-analysis sample sizes. Each archive also has a small `.table_of_contents.txt` listing its files.
- Example: [height, BMI and blood-pressure archive contents](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/phs002453.MVP_R4.1000G_AGR.GIA.Surveys_Vitals_Quantitative.analysis-PI.MULTI.tar.table_of_contents.txt). The full [vitals archive](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/phs002453.MVP_R4.1000G_AGR.GIA.Surveys_Vitals_Quantitative.analysis-PI.MULTI.tar) is listed as 63 GB and contains `MVP_R4.1000G_AGR.Height_Mean_INT.EUR.GIA.dbGaP.txt.gz` (487 MB), plus metadata. An individually downloadable height file has not been verified.
- Example of an individually downloadable GWAS: [LDL cholesterol, EUR](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/MVP_R4.1000G_AGR.GIA.Labs_batch2.tar_expanded/Labs/MVP_R4.1000G_AGR.LDLC_Mean_INT.EUR.GIA.dbGaP.txt.gz), in the [expanded lab batch](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/MVP_R4.1000G_AGR.GIA.Labs_batch2.tar_expanded/Labs/). Three lab batches and one circulatory batch are expanded; check other categories individually before planning a large download.
- Analyses are ancestry-specific, with some cross-ancestry `META` results. The public files below are MVP-only, not FinnGen–MVP–UKB meta-analysis results. The [MVP data dictionary](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/document.cgi?phd=8759&study_id=phs002453.v1.p1) is the best starting point for phenotype definitions and ancestry-specific counts.

### Pan-UKB

- [Pan-UKB downloads and documentation](https://pan.ukbb.broadinstitute.org/downloads/); [phenotype manifest](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_release/phenotype_manifest.tsv.bgz), including per-phenotype file paths and ancestry-specific counts.
- Example: [inverse-normalized standing height](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files/continuous-50-both_sexes-irnt.tsv.bgz), approximately 2.05 GB compressed, and its [tabix index](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files_tabix/continuous-50-both_sexes-irnt.tsv.bgz.tbi). Per-phenotype files contain ancestry-specific results.
- Example: [hypertension phecode 401](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files/phecode-401-both_sexes.tsv.bgz).
- Pan-UKB is a later, multi-ancestry UK Biobank GWAS resource. Its EUR analysis includes up to 420,531 participants, versus 361,194 in the 2018 Neale Lab imputed-v3 analysis. Pan-UKB used SAIGE; phenotype definitions and analysis methods differ from Neale Lab. The datasets share UKB participants. See the [Pan-UKB technical overview](https://pan.ukbb.broadinstitute.org/docs/technical-overview/) and [Neale Lab FAQ](https://www.nealelab.is/uk-biobank/faq).


### UKB-TOPMed PheWeb

- [UKB-TOPMed phenotype table](https://pheweb.org/UKB-TOPMed/download/phenotypes.tsv): 1,419 disease phecodes, including descriptions and case/control counts. The [phenotype browser](https://pheweb.org/UKB-TOPMed/phenotypes) provides the same table interactively.
- Full GWAS results are available per phecode using `https://pheweb.org/UKB-TOPMed/download/<phenocode>`. Example: [hypertension, phecode 401](https://pheweb.org/UKB-TOPMed/download/401), with 77,714 cases and 328,796 controls, is approximately 1.33 GB compressed. The phenotype table does not itself contain the per-phecode URLs.
- TOPMed-imputed UKB data, approximately 400,000 White British participants, approximately 57 million variants after the stated allele-frequency filter, and GRCh38 coordinates. [PheWeb description](https://pheweb.org/UKB-TOPMed/about); [download instructions](https://groups.google.com/g/pheweb-umich/c/RJn-CP3KaMw).
- The TOPMed reference panel makes this a potentially useful alternative to Pan-UKB for variants better captured by TOPMed, including indels and low-frequency variants; actual coverage and imputation quality depend on the variant. **Phenotype limitation:** UKB-TOPMed PheWeb covers case/control disease phecodes; it does not include quantitative height, BMI or LDL measurements. Pan-UKB includes quantitative traits and multiple ancestry groups.

### Example: hypertension in all four resources

These four direct summary-statistics URLs returned HTTP 200 on 2 December 2026; no full files were downloaded for this check. Counts are cases / controls and file sizes are approximate decimal GB. Phenotype definitions and participants differ between studies.

| Resource | Phenotype | Cases / controls | Direct summary statistics | Size |
|---|---|---:|---|---:|
| FinnGen R13 | `I9_HYPTENS` | 162,639 / 337,464 | [Download](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_I9_HYPTENS.gz) | 0.81 GB |
| MVP EUR | `Phe_401` | 322,448 / 105,690 | [Download](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/MVP_R4.1000G_AGR.GIA.PheCodes_CirculatorySystem_batch1.tar_expanded/MVP_R4.1000G_AGR.GIA.PheCodes_CirculatorySystem_batch1/MVP_R4.1000G_AGR.Phe_401.EUR.GIA.dbGaP.txt.gz) | 0.58 GB |
| Pan-UKB EUR | `401` | 94,311 / 325,488 | [Download](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files/phecode-401-both_sexes.tsv.bgz) | 2.74 GB |
| UKB-TOPMed White British | `401` | 77,714 / 328,796 | [Download](https://pheweb.org/UKB-TOPMed/download/401) | 1.33 GB |

The Pan-UKB file contains multiple ancestry-specific results; its count above refers to EUR. Height is available for FinnGen and Pan-UKB, and appears in an MVP archive, but UKB-TOPMed PheWeb is a disease-phecode resource rather than a height GWAS.


### Height and LDL cholesterol: available summary statistics

| Trait | Resource | Phenotype and sample size | Download / access |
|---|---|---|---|
| Height | FinnGen R13 | `HEIGHT_IRN`; N = 364,515 | [Summary statistics](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_HEIGHT_IRN.gz), [tabix index](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_HEIGHT_IRN.gz.tbi) |
| Height | MVP EUR | `Height_Mean_INT`; N = 424,305 | In the [63 GB vitals archive](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/phs002453.MVP_R4.1000G_AGR.GIA.Surveys_Vitals_Quantitative.analysis-PI.MULTI.tar); see its [table of contents](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/phs002453.MVP_R4.1000G_AGR.GIA.Surveys_Vitals_Quantitative.analysis-PI.MULTI.tar.table_of_contents.txt). A standalone download has not been verified. |
| Height | Pan-UKB EUR | `continuous-50-both_sexes-irnt`; N = 419,596 | [Summary statistics](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files/continuous-50-both_sexes-irnt.tsv.bgz), [tabix index](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files_tabix/continuous-50-both_sexes-irnt.tsv.bgz.tbi) |
| LDL cholesterol | FinnGen Kanta | OMOP `3001308`, per-person median; N = 368,976 | [GWAS browser](https://labvalues.finngen.fi/pheno/3001308); a public full-file URL has not been verified. The [2025 release notes](https://docs.finngen.fi/release-notes/data-releases-2025) list full v2 files in the FinnGen green library at `gs://finngen-production-library-green/lab_values/gwas_release_2025_3_10/` (access-controlled). |
| LDL cholesterol | MVP EUR | `LDLC_Mean_INT`; N = 404,741 | [Summary statistics](https://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs002453/phs002453.v1.p1/analyses/GIA/MVP_R4.1000G_AGR.GIA.Labs_batch2.tar_expanded/Labs/MVP_R4.1000G_AGR.LDLC_Mean_INT.EUR.GIA.dbGaP.txt.gz) |
| LDL cholesterol | Pan-UKB EUR | `biomarkers-30780-both_sexes-irnt`; N = 400,223 | [Summary statistics](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files/biomarkers-30780-both_sexes-irnt.tsv.bgz), [tabix index](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_flat_files_tabix/biomarkers-30780-both_sexes-irnt.tsv.bgz.tbi) |

UKB-TOPMed has neither quantitative phenotype; its related [hypercholesterolaemia GWAS](https://pheweb.org/UKB-TOPMed/download/272.11) is a case/control phenotype, not an LDL measurement. Individual full LDL URLs for MVP and Pan-UKB returned HTTP 200 on 2 December 2026. The FinnGen browser path identifies a phenotype page, not a confirmed file download.

## Selected continuous traits

Counts are total participants, not cases. FinnGen entries marked **Kanta** come from the separate FinnGen lab-value release; other FinnGen entries are from R13. MVP counts are the **EUR GWAS described by the dbGaP R4 GIA data dictionary**; Pan-UKB counts are the **EUR subset of the indicated public phenotype**. Phenotype processing differs across sources.

| Trait | FinnGen phenotype; N | MVP phenotype, EUR; N | Pan-UKB phenotype, EUR; N |
|---|---|---|---|
| Height | `HEIGHT_IRN`; 364,515 | `Height_Mean_INT`; 424,305 | `continuous-50-irnt`; 419,596 |
| BMI | `BMI_IRN`; 362,216 | `BMI_Mean_INT`; 424,221 | `continuous-21001-irnt`; 419,163 |
| Haemoglobin | Kanta `3000963`; 447,271 | `Hemoglobin_Mean_INT`; 407,894 | `continuous-30020-irnt`; 407,994 |
| LDL cholesterol | Kanta `3001308`; 368,976 | `LDLC_Mean_INT`; 404,741 | `biomarkers-30780-irnt`; 400,223 |
| HDL cholesterol | Kanta `3023602`; 361,195 | `HDLC_Mean_INT`; 404,121 | `biomarkers-30760-irnt`; 367,021 |

FinnGen Kanta labs use a **per-person median**; MVP examples use a **per-person mean** and inverse-normal transformation; Pan-UKB examples are inverse-normalized UKB measurements. Timing, clinical ascertainment, treatment and units can also differ. Additional options include weight, MCV, red/white blood cell and platelet counts, triglycerides, creatinine and HbA1c; MVP also provides systolic and diastolic blood pressure. Do not label the FinnGen triglyceride phenotype fasting without checking the actual lab-test definition.

Sources: [FinnGen R13 manifest](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_manifest.tsv), [FinnGen lab browser](https://labvalues.finngen.fi/), [MVP dictionary and counts](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/document.cgi?phd=8759&study_id=phs002453.v1.p1), [MVP LDL record](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/analysis.cgi?pha=11827&study_id=phs002453.v1.p1), and [Pan-UKB phenotype manifest](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_release/phenotype_manifest.tsv.bgz).

## Selected case/control traits

Counts are **cases / controls**. FinnGen is R13; MVP is the publicly downloadable dbGaP R4 GIA **EUR** analysis; Pan-UKB is the public **EUR** phecode analysis. Case and control definitions can differ across sources.

| Trait | FinnGen endpoint; cases / controls | MVP phecode, EUR; cases / controls | Pan-UKB phecode, EUR; cases / controls |
|---|---|---|---|
| Hypertension | `I9_HYPTENS`; 162,639 / 337,464 | `401`; 322,448 / 105,690 | `401`; 94,311 / 325,488 |
| Type 2 diabetes | `T2D`; 89,727 / 396,292 | `250.2`; 154,194 / 278,454 | `250.2`; 22,768 / 396,181 |
| Ischaemic heart disease | `I9_IHD`; 88,476 / 411,710 | `411`; 141,465 / 275,809 | `411`; 37,672 / 382,052 |
| Myocardial infarction | `I9_MI_STRICT`; 33,297 / 396,043 | `411.2`; 39,074 / 392,979 | `411.2`; 15,065 / 382,052 |
| Atrial fibrillation and flutter | `I9_AF`; 67,783 / 241,269 | `427.2`; 74,152 / 363,596 | `427.2`; 19,233 / 384,657 |
| Arthrosis / osteoarthritis | `M13_ARTHROSIS`; 106,674 / 308,847 | `740`; 184,084 / 216,083 | `740`; 36,073 / 384,458 |

Other FinnGen endpoints include asthma, depression, sleep apnoea, hypothyroidism, migraine and COPD.

Sources: [FinnGen R13 manifest](https://storage.googleapis.com/finngen-public-data-r13/summary_stats/finngen_R13_manifest.tsv), [MVP data dictionary](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/document.cgi?phd=8759&study_id=phs002453.v1.p1), [MVP T2D example](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/analysis.cgi?pha=6861&study_id=phs002453.v1.p1), [MVP IHD example](https://www.ncbi.nlm.nih.gov/projects/gap/cgi-bin/analysis.cgi?pha=5576&study_id=phs002453.v1.p1), and [Pan-UKB phenotype manifest](https://pan-ukb-us-east-1.s3.amazonaws.com/sumstats_release/phenotype_manifest.tsv.bgz).

## Additional dataset details

- **Release-specific sample counts.** The [FinnGen–MVP–UKB meta-analysis browser](https://mvp-ukbb.finngen.fi/about) reports constituent sample sizes for its own inputs, which do not always equal those in the separately downloadable MVP dbGaP release. For example, it reports 431,043 MVP EUR participants for height; the public dbGaP `Height_Mean_INT.EUR` record reports 424,305. The reason for the difference is not established here. Some UKB phenotypes in the FinnGen meta-analysis are custom defined and have different counts from the public Pan-UKB phecodes above. See the [FinnGen matching documentation](https://docs.finngen.fi/finngen-data-specifics/green-library-data-aggregate-data/other-analyses-available/meta-analyses).
- **Genome builds.** FinnGen R13 uses GRCh38; the public Pan-UKB files use GRCh37. The build for MVP GIA files has not been verified here.
- **Indels and chromosome X.** FinnGen R13 includes chromosome X and indels. In our earlier scan of the R13 height file, we counted 872,660 insertions and 1,071,494 deletions; classified by ALT versus REF length, so they include complex length-changing alleles; these are file-specific counts, not numbers guaranteed for every phenotype. [FinnGen describes](https://docs.finngen.fi/finngen-data-specifics/red-library-data-individual-level-data/genotype-data/imputation-panel/sisu-v4.2-reference-panel) the Finnish-specific SISu v4.2 panel as containing 8,554 samples and chr1–22 and X SNVs/indels.
