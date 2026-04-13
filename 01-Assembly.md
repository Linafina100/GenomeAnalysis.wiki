### Genome Assembly (Flye) - Nanopore

The initial draft assembly of Chromosome 3 was performed using Flye (v.X.X.X) with Nanopore long-read data. 

#### Assembly Summary Statistics
*Note: Final N50 and Total Length to be confirmed via QUAST.*

| Metric | Value |
| :--- | :--- |
| **Total Contigs** | 60 |
| **Longest Contig** | 2,922,085 bp |
| **Average Coverage** | ~590x |
| **Estimated Total Length** | *[Insert QUAST result here]* |
| **N50** | *[Insert QUAST result here]* |

#### Top 5 Largest Contigs
The bulk of the assembly is contained within a few massive contigs:

| Contig Name | Length (bp) | Coverage | Circular |
| :--- | :--- | :--- | :---: |
| `contig_9` | 2,922,085 | 588x | N |
| `contig_92` | 2,296,776 | 610x | N |
| `contig_113` | 1,854,480 | 574x | N |
| `contig_26` | 1,724,286 | 590x | N |
| `contig_38` | 1,265,633 | 598x | N |

#### Key Observations
* **Exceptional Depth:** The primary contigs exhibit an extremely high and consistent read coverage (approx. 590x), indicating high confidence in the overlap graph.
* **Circular Elements:** `contig_37` (104,708 bp) successfully assembled into a closed circular loop, likely representing an organelle genome (mitochondria/chloroplast) captured during sequencing.