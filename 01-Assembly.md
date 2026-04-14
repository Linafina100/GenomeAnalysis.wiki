### 1. Genome Assembly (Flye) - Nanopore

Genome assembly of chromosome 3 was performed using long-read Nanopore sequencing data. The assembly was performed with Flye, a de-novo genome assembler for long reads which can be used on any genome. It can handle noisy long-read data which 



The assembler Flye was used due to its suitability for handling noisy long-read data and its ability to produce contiguous assemblies.

Raw Nanopore reads were provided in FASTQ format and used directly as input without additional trimming, as the dataset had been pre-processed and long-read assemblers are designed to tolerate higher error rates. Assembly was executed using the --nano-raw option, which is optimized for raw Nanopore reads. The analysis was run on the UPPMAX cluster using 16 CPU cores and 64 GB of memory, with a maximum runtime of 5 hours.

The assembly output was written to a dedicated directory within the analyses folder (analyses/02_genome_assembly/flye_output) to maintain a clear separation between workflow steps. Flye performs multiple internal steps, including read error correction, construction of a repeat graph, contig generation, and an initial polishing step based on the input reads. The final assembled genome was obtained as assembly.fasta and used for downstream polishing and analysis 

#### 1.1 Initial Assembly Summary Statistics

Table 1. Statistics of initial assembly of nanopore reads with Flye.
| Metric | Value |
| :--- | :--- |
| **Total Contigs** | 60 |
| **Longest Contig** | 2,922,085 bp |
| **Average Coverage** | ~590x |

#### 1.2 Top 5 Largest Contigs
The bulk of the assembly is contained within a few massive contigs:

Table 2. Statistics of largest contigs.
| Contig Name | Length (bp) | Coverage | Circular |
| :--- | :--- | :--- | :---: |
| `contig_9` | 2,922,085 | 588x | N |
| `contig_92` | 2,296,776 | 610x | N |
| `contig_113` | 1,854,480 | 574x | N |
| `contig_26` | 1,724,286 | 590x | N |
| `contig_38` | 1,265,633 | 598x | N |

#### 1.3 Key Observations
* **Exceptional Depth:** The primary contigs exhibit an extremely high and consistent read coverage (approx. 590x), indicating high confidence in the overlap graph.
* **Circular Elements:** `contig_37` (104,708 bp) successfully assembled into a closed circular loop, likely representing an organelle genome (mitochondria/chloroplast) captured during sequencing.

