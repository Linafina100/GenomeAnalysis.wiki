### 1. Genome Assembly (Flye) - Nanopore

The initial draft assembly of Chromosome 3 was performed using Flye (v.X.X.X) with Nanopore long-read data. 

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

