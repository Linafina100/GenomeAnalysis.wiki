## Assembly Polishing and Assessment

### 1. Polishing with Pilon
**Aim:** Draft assemblies generated exclusively from long-read sequencing technologies (like Nanopore) often contain a high rate of small insertions and deletions (indels), particularly in homopolymer regions. The goal of this step was to correct these sequence errors to improve the overall accuracy of Chromosome 3 before downstream annotation. 

**Methods:** We used **Pilon** to polish the Flye draft assembly. Pilon utilizes highly accurate, short paired-end Illumina reads, mapping them back to the draft genome to identify and correct structural inconsistencies. The exact script used (`5_pilon_polishing_chr3.sh`) can be found in the repository's code directory.

### 2. Contiguity Assessment (QUAST)
To determine if the polishing step structurally improved the assembly, we compared the pre-polished and post-polished fasta files using **QUAST**.

| Metric | Flye Draft (Pre-Polished) | Pilon (Post-Polished) |
| :--- | :--- | :--- |
| **Total Length** | [Insert Draft Length] | [Insert Polished Length] |
| **Number of Contigs** | [Insert Draft Contigs] | [Insert Polished Contigs] |
| **N50** | [Insert Draft N50] | [Insert Polished N50] |
| **L50** | [Insert Draft L50] | [Insert Polished L50] |
| **GC %** | [Insert Draft GC] | [Insert Polished GC] |

**Interpretation:** [Write 1-2 sentences here about what the numbers mean. For example: "The total length increased by X kb, indicating that Pilon successfully filled in missing deletions. The L50 remained stable, meaning the polishing process did not break our contigs apart."]

### 3. Gene Completeness Assessment (BUSCO)
To assess the biological quality and gene completeness of our polished Chromosome 3, we ran **BUSCO** using the `embryophyta_odb10` dataset (which contains 1,614 highly conserved plant genes).

**Results:**
`C:9.4%[S:9.0%,D:0.4%],F:0.4%,M:90.1%,n:1614,E:3.9%`

**Interpretation:** While a score of 90.1% Missing (M) might initially seem alarming, it is the expected biological result for this specific analysis. The `embryophyta` database checks for universal core genes that belong to an *entire* plant genome. Because we are exclusively analyzing Chromosome 3, the vast majority of those 1,614 core genes are physically located on other chromosomes. Therefore, finding 152 complete core genes densely packed onto a single 17Mb chromosome indicates a high-quality, gene-rich assembly that is ready for downstream structural annotation.