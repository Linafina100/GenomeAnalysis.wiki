## Annotation

### 1. Repeat Masking
According to the article, 34.74% of the assembled genome consisted of repeat sequences, with transbosable elements being the dominant component. Although we cannot be sure of the portion of repeats on this chromosome, because structural annotation software might incorrectly identify these repetitive regions as protein-coding genes, it is important to mask these sequences. The aim of masking is therefore to identify and soft-mask these repeats on Chromosome 3 to prepare for accurate gene prediction.

In this part, RepeatMasker was used to screen the polished Chromosome 3 assembly. Because the organism of interest is the Niphotrichum japonicum, the embryophyta repeat database was used in this process. Soft-masking (`-xsmall`) was applied to convert repetitive sequences into lowercase letters rather than replacing them with Ns, preserving the underlying sequence context for annotation tools. The execution script (8_repeat_masking.sh) is available in the code repository.

**Results:**
* **Total length processed:** 17,208,405 bp
* **Bases masked:** 193,709 bp (1.13%)
* **Repeat Types:** 100% of the masked regions were identified as Simple repeats (1.13%). No complex interspersed repeats (0.00%) were identified.

**Interpretation:** The masking of only 1.13% of the genome, consisting entirely of simple repeats, is a direct consequence of using the generalized embryophyta database rather than a de novo library masker. Because the moss Niphotrichum japonicum is evolutionarily distant from the predominantly angiosperm genomes that make up the standard database, its specific transposable elements were probably not masked. However, the simple repeats have been successfully soft-masked, and the genome is prepared for structural annotation.

### 2. Structural Annotation
Structural annotation of the repeat-masked N. japonicum genome assembly was performed using the BRAKER3 pipeline via a Singularity container. Both transcriptomic and homologous protein data was integrated into the pipeline to ensure high accuracy. First, paired-end RNA-Seq reads from control and heat-treated samples were mapped to the masked genome to provide empirical evidence for splice sites. This mapping was performed using STAR (v2.7.11b), and the resulting alignments were coordinate-sorted and converted into a BAM file using SAMtools (v1.22.1) to optimize downstream processing. These transcriptomic reads, together with a homologous protein sequence database from the related moss Ceratodon purpureus, were used to automatically train GeneMark-ETP and AUGUSTUS. The pipeline was executed with the --softmasking parameter to ensure repetitive elements were properly handled during gene prediction, and a unique species identifier (--species=niphotrichum_japonicum_lisa) was defined to store to the AUGUSTUS training parameters.