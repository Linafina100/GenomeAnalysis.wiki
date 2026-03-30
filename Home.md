# **Project Plan**

## 1. Project Aim and Research Questions:

The aim of this project is to produce a chromosome-level genome assembly of the moss Niphotrichum japonicum to study genetic basis of stress resilience, primarily heat resistance. This can provide valuable insights into the evolution of resilient plants and the mechanisms behind stress tolerance. 

### Research Questions:
Primary Question: Which genes and gene expression patterns allow N. japonicum to survive environmental heat stress? 

Extra Analysis: 
* How does the chloroplast genome affect this ability to tolerate heat?
* presence of duplicated genes contribute to the evolutionary adaptation of this species? 

## Overview of the Project

| Data | Tissue | Stage / Condition | Tool |
| :--- | :--- | :--- | :--- |
| **DNA (WGS)** | *N. japonicum* moss | Standard / Control | Nanopore |
| **DNA (WGS)** | *N. japonicum* moss | Standard / Control | Illumina |
| **Hi-C** | *N. japonicum* moss | Chromatin Interaction | Illumina |
| **RNA-seq** | *N. japonicum* moss | Heat stress (various time spans) | Illumina |


## Workflow
A. Data Preprocessing and AssemblyQuality Control: Assess raw Nanopore, Illumina, and RNA-seq reads using FastQC.Preprocessing: Remove adapters and low-quality bases with Trimmomatic.De Novo Assembly: Assemble Nanopore long reads using Flye or Canu.Polishing: Improve the draft assembly accuracy using Illumina short reads with Pilon.Extra (Grade 5): Perform a separate assembly of the chloroplast genome using GetOrganelle.

## 2. Project Workflow Overview
This table outlines the core pipeline and specific tools used for the analysis.

| Step | Task | Software / Tools |
| :--- | :--- | :--- |
| **1. Preprocessing** | Quality control and trimming of adapters/low-quality bases. | **FastQC** & **Trimmomatic** |
| **2. Assembly** | De novo genome assembly using long Nanopore reads. | **Flye** or **Canu** |
| **3. Polishing** | Improving draft assembly accuracy using Illumina short reads. | **Pilon** |
| **4. Assessment** | Evaluating assembly completeness and quality metrics. | **BUSCO** & **QUAST** |
| **5. Annotation** | Structural gene prediction and functional biological assignment. | **BRAKER3** & **eggNOG-mapper** |
| **6. Expression** | Differential expression analysis across heat stress conditions. | **STAR**, **featureCounts**, & **DESeq2** |

---

## 3. Grade 5: Additional Analyses
To fulfill the requirements for a Grade 5, the following extra analyses are integrated into the workflow:

* **Hi-C Scaffolding:** Using Hi-C data and **Yahs** to organize contigs into chromosome-level pseudomolecules.
* **Organelle Genomics:** Targeted assembly and annotation of the **chloroplast genome**.
* **Enrichment Analysis:** Performing **Gene Enrichment** on DEGs to identify active biological pathways under stress.
* **Consensus Evaluation:** Using **Merqury** for k-mer based assembly assessment to ensure accuracy.
* **Comparative Genomics:** Plotting **synteny** with a related genome to visualize evolutionary conservation.

---

## 4. Data Management and Organization
* **Storage:** I will monitor the **32 Gb** UPPMAX home directory limit. 
* **Large Files:** I will use symbolic links (`ln -s`) to access raw data instead of copying files.
* **Structure:** My working directory will be organized into `analyses/`, `code/`, and `data/` folders with numerical prefixes for clarity.
* **Metadata:** I will maintain a structured CSV/TSV table to track sample variables and SRA identifiers.

---

## 5. Timeframe and Bottlenecks
I have accounted for the following long-running tasks to meet the May 22nd deadline:

| Analysis | Software | Estimated Running Time |
| :--- | :--- | :--- |
| **Long Read Assembly** | **Canu** | ~17 hours (4 cores) |
| **Assembly Polishing** | **Pilon** | ~12 hours (2 cores) |
| **Annotation** | **BRAKER3** | ~3–4 hours (16 cores) |
| **RNA Mapping** | **STAR** | ~12 hours for 6 samples |

**Key Checkpoints:**
* **April 15:** Genome assembly completed.
* **April 28:** Structural and functional annotation completed.
* **May 19:** Differential Expression (DE) analysis finalized.
* **May 22:** Wiki and extra analyses fully documented.