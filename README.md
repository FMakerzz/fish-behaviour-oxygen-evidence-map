# Fish-behaviour sensing and oxygen-related evidence in intensive aquaculture

This repository provides the evidence dataset and statistical reproducibility resources accompanying the review **Digital fish-behaviour sensing in intensive aquaculture: A thematic review with systematic mapping of oxygen-related evidence**.

The dataset includes 4,987 deduplicated literature records and 476 core evidence records: 107 studies directly linking fish behaviour to oxygen risk (R1) and 369 mechanistic-support records (R2). It includes screening decisions, extracted evidence, methodological classifications, quantitative performance measures and the numerical inputs used in the evidence synthesis.

## Download

**[Supplementary_Data_Package.zip](Supplementary_Data_Package.zip)** — complete dataset, documentation and statistical analysis code.

The archive contains:

| File | Contents |
| --- | --- |
| Supplementary_Data_Guide.pdf | Data guide and reproduction instructions |
| Evidence_Classification_Manual.pdf | Eligibility, evidence-role and classification criteria |
| Literature_Screening_Dataset.xlsx | Literature records and screening decisions |
| Core_Evidence_Dataset.xlsx | Core evidence and extracted study characteristics |
| Data_Dictionary.xlsx | Worksheet and variable definitions |
| Evidence_Synthesis_Statistics.xlsx | Evidence synthesis summaries |
| Independent_Screening_Audit.xlsx | Independent screening assessment |
| Quantitative_Performance_Evidence.xlsx | Study-level quantitative evidence and source locations |
| Retrospective_Model_Evaluation.xlsx | Retrospective classification evaluation |
| Screening_and_Classification_Amendments.xlsx | Record-level screening and classification changes |
| Sensitivity_Analysis.xlsx | Sensitivity analyses |
| Stratified_Evidence_Analysis.xlsx | Evidence stratified by species, life stage, setting and exposure |
| Statistical_Analysis_Code.zip | Statistical verification scripts and numerical inputs |

## Statistical reproducibility

Extract both archives and run the supplied Python program:

```bash
python -m zipfile -e Supplementary_Data_Package.zip supplementary_data
python -m zipfile -e supplementary_data/Statistical_Analysis_Code.zip statistical_code
python -m pip install -r statistical_code/requirements.txt
python statistical_code/reproduce_public.py supplementary_data
```

The program reconstructs the evidence summaries, verifies the joint operational and validation maturity distributions, tests the 15 sensitivity scenarios, and checks the numerical inputs underlying Figs. 2, 5–7 and Fig. S1. See the data guide for details.

**Archive SHA-256:** `e7714176e49a5215c4bd5e770b81382e1be8c7759b270f0ed91623532f258382`

## Citation

Fan, H., Lei, X., Song, R., Wan, P., Zhu, M., Guo, C., & Wang, D. (2026). *Evidence dataset for digital fish-behaviour sensing in intensive aquaculture*. Version 1.0.0. GitHub. https://github.com/FMakerzz/fish-behaviour-oxygen-evidence-map

Machine-readable citation metadata is provided in [CITATION.cff](CITATION.cff). Please also cite the relevant original studies when using study-level evidence. Rights in the source publications remain with their respective rights holders.
