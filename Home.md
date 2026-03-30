# **Project Plan**

## 1. Project Aim and Research Questions:

The aim of this project is to produce a chromosome-level genome assembly of the moss Niphotrichum japonicum to study genetic basis of stress resilience, primarily heat resistance. This can provide valuable insights into the evolution of resilient plants and the mechanisms behind stress tolerance. 

### Research Questions:
Primary Question: What specific genomic features and gene expression patterns allow N. japonicum to survive environmental heat stress? 

Grade 5 Objective: How does the chloroplast genome and the presence of duplicated genes contribute to the evolutionary adaptation of this species? 

## Overview of the Project

| Data | Tissue | Stage / Condition | Tool |
| :--- | :--- | :--- | :--- |
| **DNA (WGS)** | *N. japonicum* moss | Standard / Control | Nanopore |
| **DNA (WGS)** | *N. japonicum* moss | Standard / Control | Illumina |
| **Hi-C** | *N. japonicum* moss | Chromatin Interaction | Illumina |
| **RNA-seq** | *N. japonicum* moss | Heat stress (various time spans) | Illumina |


## Workflow
A. Data Preprocessing and AssemblyQuality Control: Assess raw Nanopore, Illumina, and RNA-seq reads using FastQC.Preprocessing: Remove adapters and low-quality bases with Trimmomatic.De Novo Assembly: Assemble Nanopore long reads using Flye or Canu.Polishing: Improve the draft assembly accuracy using Illumina short reads with Pilon.Extra (Grade 5): Perform a separate assembly of the chloroplast genome using GetOrganelle.
