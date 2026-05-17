The first phase of this project focused on establishing a reproducible and well structured directory organization to manage the computational demands of genome assembly. By using symbolic links for the raw data, the integrity of the original files was preserved while avoiding exceeding the 32 GB home directory limit on UPPMAX. Informative and consistent naming conventions were applied to all generated files, while original filenames were retained for raw data to ensure traceability.

Version control was implemented using Git, with a .gitignore file to separate source code and analysis outputs from large genomic datasets. This approach ensures a clean repository and aligns with best practices for managing bioinformatics workflows.
 
# 1 Initial Quality Control

Quality assessment of raw sequencing data was performed using FastQC. Analyses were done on chromosome 3 and whole genome datasets (used for later analysis). The FastQC reports for chromosome 3 Illumina reads indicated high overall sequence quality as seen in the Figure 1 below. The Per base sequence quality (Figure 1a and 1b) remains well within the "green" zone (Phred score >28) for the majority of the read length, though a slight decay is visible at the 3' ends of the R2 reads, as is typical for Illumina technology. Subfigures c and d show no evidence of adapter contamination, indicating that a negligible proportion of DNA fragments are shorter than 150 bp, which corresponds to the read length reported in the study. This suggests that the sequencing data are of high quality and that only minimal preprocessing is required prior to assembly. It is important that Illumina data has a good quality so that it can improve the long read assembly for subsequent analysis.

| Forward Read (R1) | Reverse Read (R2) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/illumina/01_initial_qc/quality_r1_initial.png" width="300"> | <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/illumina/01_initial_qc/quality_r2_initial.png" width="300"> |
| **a) Per base sequence quality (R1)** | **b) Per base sequence quality (R2)** |
| <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/illumina/01_initial_qc/adapter_r1_initial.png" width="300"> | <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/illumina/01_initial_qc/adapter_r2_initial.png" width="300"> |
| **c) Adapter contamination (R1)** | **d) Adapter contamination (R2)** |

Figure 1. Initial FastQC report results for illumina reads. a-b show Per base sequence quality for read 1 and read 2, and c-d adapter contamination for R1 and R2.

The FastQC reports for the Nanopore reads indicated lower and more variable sequence quality compared to the Illumina data. As shown in Figure 2a, the per base sequence quality is generally lower, with median Phred scores predominantly in the lower range (<20) and increased variability across read positions, which caused a fail for "Per base sequence quality". This is expected for Nanopore sequencing, which is known to have higher error rates than short read technologies. The FastQC reports for the Nanopore reads showed multiple “FAIL” flags across several modules, including per base quality, GC content, and sequence duplication. However, these deviations are expected for long-read Nanopore sequencing data, which has a higher error rates and variable read lengths compared to Illumina data. Since FastQC is optimized for short-read technologies, these warnings do not necessarily indicate poor data quality. The reads are still fit for genome assembly, as long-read assemblers such as Flye are designed to handle these characteristics. Long read assembly can then also be improved with Illumina short reads of higher quality. If Illumina had showed similar quality failures, it would have been problematic as the assembly design relies on the high accuracy of these reads to correct the inherent errors of the Nanopore reads during the final polishing phase.

The sequence length distribution (Figure 2b) shows a broad range of read lengths between 40 - 142,299 bp, with a large proportion of shorter reads and a long tail extending to reads above 100 kb. These longer reads can span repetitive regions and improve contiguity when doing an assembly. Additionally, the the FastQC report also indicates a high coverage, as the total number of bases is 10 Gbp which divided by the estimated genome size from the 2023 study by Zhou et. al of around 16 Mb, gives over 600x coverage. Therefore, the nanopore data is ready for assembly despite the lower base level accuracy, due to the sequence length and coverage. No additional trimming was performed, as long read assembly tools are designed to handle the error profile of Nanopore sequencing.

|  | |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/nanopore/Per_Base_Seq_Quality.png" width="300"> | <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/nanopore/Seq_Length_Distribution.png" width="300"> |
| **a) Per base sequence quality** | **b) Sequence length distribution** |

Figure 2. FastQC results for nanopore reads. Figure a shows the per base sequence quality and b shows the sequence length distribution.


# 2 Trimming
Preprocessing of Illumina reads was done by trimming reads by removing lower quality bases using Trimmomatic. Because of the high quality of the reads found in the FastQC reports, trimming was done using the conservative parameters. A sliding window approach of 4:15 was used, meaning that reads were trimmed when the average Phred quality score within a window of 4 bases dropped below 15. Leading and trailing bases with quality scores below 3 were removed to discard only very low-quality bases at the ends of reads. Additionally, a minimum read length threshold of 36 bp was used to eliminate very short reads. These relatively tolerant thresholds were chosen to preserve as much data as possible while still removing potentially error-prone bases, balancing accuracy with data size.

An initial trimming run was interrupted due to loss of SSH connection, and no log file was generated. To obtain trimming statistics, the trimming step was repeated with output logging. Trimmomatic output statistics seen below in Table 1. indicate that 20,979,851 read pairs were processed, of which 98.85% survived as properly paired reads. A small proportion of reads survived as singletons (0.70% forward only and 0.42% reverse only), while only 0.03% (6766) of reads were dropped. In total this means that out of the 41,475,984 reads, 248,625 reads were discarded. Because this is such a small share of low-quality reads, it is unlikely to affect future analyses. Dropping these reads improves the overall data quality by eliminating sequences that could otherwise introduce errors during read mapping, genome assembly and annotation.

Table 1. Trimmomatic output statistics.
| Category | Read Count / Pairs | Percentage | Description |
| :--- | :--- | :--- | :--- |
| **Both Surviving** | 20,737,992 | 98.85% | Both R1 and R2 passed quality/length filters. |
| **Forward Only** | 147,044 | 0.70% | Only the R1 read passed; R2 was dropped. |
| **Reverse Only** | 88,049 | 0.42% | Only the R2 read passed; R1 was dropped. |
| **Dropped** | 6,766 | 0.03% | Both reads in the pair failed quality/length filters. |

These results confirm that the input data were of high quality and required only minimal trimming, consistent with the initial FastQC analysis.

# 3 Post-trimming FastQC Quality Control
A second quality assessment was performed using FastQC on the trimmed paired end reads. This step was conducted to verify that sequence quality remained high after trimming and that the reads were ready for genome assembly.

The post-trimming FastQC analysis, seen in Figure 3 a-d confirms that the sequencing data remained of high quality after preprocessing. Both forward and reverse reads show consistently high per-base quality scores across the read length, with only a slight decline toward the ends, which is expected for Illumina data. No adapter contamination was detected, indicating that trimming was appropriately conservative and did not introduce artifacts. Overall, the results validate that the dataset was already of high quality and required only minimal trimming, and the processed reads are ready for genome assembly.


| Forward Read (R1) | Reverse Read (R2) |
| :---: | :---: |
| <img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/illumina/02_post_trim_qc/quality_r1_post_trim.png" width="300"> | <img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/illumina/02_post_trim_qc/quality_r2_post_trim.png" width="300"> |
| **a) Per base sequence quality (R1)** | **b) Per base sequence quality (R2)** |
| <img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/illumina/02_post_trim_qc/adapter_r1_post_trim.png" width="300"> | <img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/illumina/02_post_trim_qc/adapter_r2_post_trim.png" width="300"> |
| **c) Adapter contamination (R1)** | **d) Adapter contamination (R2)** |

Figure 3. FastQC report results after trimming. a-b show Per base sequence quality for read 1 and read 2, and c-d adapter contamination for R1 and R2.
