# CardioConnect
### A single-nucleus transcriptomic analysis of predicted cell–cell communication in healthy and dilated cardiomyopathy human hearts

## Overview

CardioConnect is a bioinformatics research project investigating how the predicted intercellular communication landscape differs between non-diseased and dilated cardiomyopathy (DCM) human cardiac tissue.

Using publicly available human heart single-nucleus RNA sequencing data, the project integrates cell-type annotation, cellular composition analysis, donor-level pseudobulk aggregation, ligand–receptor inference, interaction network analysis, and pathway enrichment.

The primary objective is to identify candidate communication patterns and molecular interactions that may help characterize cellular changes associated with DCM.

**Research question:** How does the predicted cell–cell communication landscape differ between non-diseased and dilated cardiomyopathy human cardiac tissue?

## Dataset

The primary dataset is **GSE183852 — Cellular Atlas of Human Heart Failure**, obtained from the NCBI Gene Expression Omnibus (GEO).

- **Study:** GSE183852
- **Tissue:** Human left ventricular cardiac tissue
- **Primary analysis:** Single-nucleus RNA sequencing (snRNA-seq)
- **Cohort:** 38 samples
- **Non-diseased:** 25 samples
- **Dilated cardiomyopathy:** 13 samples

The donor/sample is treated as the primary biological unit for group-level comparisons rather than treating individual nuclei as independent biological replicates.

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE183852

## Analysis workflow

The project is organized into nine Jupyter notebooks.

| Notebook | Analysis |
|---|---|
| 01 | Dataset exploration and metadata assessment |
| 02 | Data acquisition and sample mapping |
| 03 | Quality control |
| 04 | Cell-type annotation |
| 05 | Cell composition analysis |
| 06 | Donor-level pseudobulk aggregation |
| 07 | Ligand–receptor communication inference |
| 08 | Interaction network analysis |
| 09 | Pathway enrichment analysis |

### 1. Data preparation and quality control

The analysis begins with dataset exploration, sample metadata organization, and mapping of expression matrix columns to their corresponding samples.

Quality control was performed using the following thresholds:

- Detected genes ≥ 500
- Total counts ≥ 1,000
- Mitochondrial percentage ≤ 5%

A total of 220,752 nuclei entered the QC assessment, with 220,718 retained after filtering.

### 2. Cell-type annotation

Cell populations were annotated using curated cardiac cell-type marker panels.

The resulting annotations cover 14 labels, including an unassigned category. Annotation confidence was also assessed to distinguish provisional assignments from ambiguous or low-support labels.

### 3. Cell composition analysis

Cell population proportions were compared between non-diseased and DCM samples.

Notable descriptive differences included:

- Higher fibroblast representation in DCM (28.36%) compared with non-diseased samples (16.39%).
- Lower cardiomyocyte representation in DCM (18.83%) compared with non-diseased samples (37.52%).

Group comparisons were performed using sample-level summaries rather than treating individual nuclei as independent replicates.

### 4. Pseudobulk aggregation

Nucleus-level expression counts were aggregated by sample and cell population to support donor-level downstream analyses.

Aggregation outputs were validated against the original count data.

**Important:** Pseudobulk aggregation was completed, but this project does not present a validated genome-wide differential expression analysis.

### 5. Ligand–receptor communication inference

LIANA+ was used to investigate candidate ligand–receptor interactions across cardiac cell populations.

The analysis focuses on five major populations:

- Cardiomyocytes
- Endothelial cells
- Fibroblasts
- Macrophages / myeloid cells
- Pericytes

Particular attention was given to fibroblast–cardiomyocyte, macrophage–fibroblast, and endothelial–cardiomyocyte relationships.

### 6. Interaction network analysis

Inferred interaction records were organized into directed sender–receiver relationships to examine the distribution of candidate communication patterns across disease groups.

The analysis distinguishes shared interaction records from records represented in only one group's analysis output.

### 7. Pathway enrichment

Pathway and annotation enrichment analyses were conducted to explore the biological context of selected candidate genes.

The analyses used explicitly defined gene backgrounds and multiple-testing correction.

## Selected findings

The analyses produced several observations worth further investigation:

- Fibroblasts represented a larger proportion of the analyzed nuclei in DCM, while cardiomyocytes represented a smaller proportion.
- The DCM interaction analysis contained 99 significant LIANA export records across 19 directed sender–receiver routes.
- The non-diseased analysis contained 270 significant export records across 25 routes.
- Nineteen significant interaction records were shared between the two groups.
- Fibroblasts were prominent receiver populations in both groups, with 72 incoming significant records in DCM and 76 in non-diseased samples.
- Seventeen selected candidate interactions showed directionally consistent patterns in LIANA export-record prevalence and donor-level expression-detection comparisons.

These observations describe computationally inferred patterns and are intended to generate hypotheses for further investigation.

## Pathway enrichment results

The pathway enrichment analyses tested 4,198 annotation terms.

No terms passed the applied false-discovery-rate significance threshold.

This is an important result: the analysis did not identify statistically significant enrichment under the selected methodology and thresholds. The significance criteria were not relaxed to produce positive findings.

## Limitations and interpretation

CardioConnect is an exploratory computational study. Its results should be interpreted within the following limitations:

- Ligand–receptor inference from transcriptomic data does not demonstrate actual molecular binding, physical cell–cell interaction, or functional signaling.
- LIANA export-record counts are not measurements of signaling strength.
- An interaction missing from an analysis export should not automatically be interpreted as biologically absent.
- Cell composition differences describe the analyzed nuclei and should not be interpreted as direct measurements of absolute tissue cell abundance.
- Pseudobulk aggregation does not, by itself, establish differential gene expression.
- Age-restricted sensitivity analyses do not constitute full age adjustment.
- Enrichment analyses did not produce FDR-significant terms under the selected criteria.
- Experimental validation and independent replication are needed to establish the biological relevance of candidate interactions.

## Repository structure

```text
CardioConnect/
│
├── data/
│   ├── metadata/
│   ├── processed/
│   └── raw/
│
├── figures/
│
├── notebooks/
│   ├── 01_Dataset_Exploration.ipynb
│   ├── 02_Data_Acquisition.ipynb
│   ├── 03_Quality_Control.ipynb
│   ├── 04_Cell_Annotation.ipynb
│   ├── 05_Cell_Composition.ipynb
│   ├── 06_Pseudobulk_Analysis.ipynb
│   ├── 07_Cell_Cell_Communication.ipynb
│   ├── 08_Interaction_Network_Analysis.ipynb
│   └── 09_Pathway_Enrichment.ipynb
│
├── results/
│   ├── figures/
│   ├── objects/
│   └── tables/
│
├── .gitignore
└── README.md
```

## Data availability and reproducibility

The original expression dataset is publicly available through [GEO accession GSE183852](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE183852).

Large raw expression matrices, intermediate HDF5/H5AD objects, and selected large intermediate exports are excluded from the GitHub repository to keep the repository manageable.

These files are retained separately and are not deleted from the original project storage.

The nine notebooks document the analysis workflow and its outputs. Reproducing the complete workflow requires obtaining the original dataset and regenerating the excluded intermediate files.

The project was developed primarily in Google Colab using Google Drive for data storage.

Exact package versions and a fully automated environment setup are not yet provided; users should consult the notebook imports and installation cells when reproducing individual steps.

## Tools and technologies

- Python
- Jupyter Notebook
- Google Colab
- pandas
- NumPy
- SciPy
- Scanpy / AnnData
- LIANA+
- PyDESeq2-related pseudobulk workflow components
- NetworkX
- GSEApy
- Matplotlib
- Seaborn

## Project status

The nine analysis notebooks and their associated research outputs have been prepared for portfolio publication.

The project is exploratory and computational. Further reproducibility improvements, independent validation, and experimental follow-up would strengthen its conclusions.

## Acknowledgements

This project uses publicly available data from the study associated with GEO accession GSE183852.

All original data producers and method developers are acknowledged for making their work available to the research community.

## License

The original code in CardioConnect is released under the MIT License. See the [LICENSE](LICENSE) file for details.

The original dataset and third-party resources remain subject to their respective terms and licenses.
