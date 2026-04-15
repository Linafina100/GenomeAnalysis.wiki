## Structural Annotation

### 1. Repeat Masking
According to the article, 34.74% of the assembled genome consited of repeat sequences. Because structural annotation software might incorrectly identify these repetitive regions as protein-coding genes, it is important to mask these sequences. The goal of this step was to identify and soft-mask these repeats on Chromosome 3 to prepare for accurate gene prediction.

In this part, RepeatMasker was used to screen the polished Chromosome 3 assembly. Because the organism of interest is the *Niphotrichum japonicum*, `embryophyta` (land plants) repeat database was used in this script. Soft-masking (`-xsmall`) was applied to convert repetitive sequences into lowercase letters rather than replacing them with Ns, preserving the underlying sequence context for downstream tools. The execution script (`8_repeat_masking.sh`) is available in the code repository.

**Results:**
* **Total length processed:** 17,208,405 bp
* **Bases masked:** 193,709 bp (1.13%)
* **Repeat Types:** 100% of the masked regions were identified as Simple repeats (1.13%). No complex interspersed repeats (0.00%) were identified.

**Interpretation:** The masking of only 1.13% of the genome, consisting entirely of simple repeats, is a direct consequence of using the generalized `embryophyta` database rather than a *de novo* species-specific library (which would require RepeatModeler). Because the moss *Niphotrichum japonicum* is evolutionarily distant from the predominantly angiosperm genomes that make up the standard database, its specific transposable elements were not captured. However, the simple repeats have been successfully soft-masked, and the genome is prepared for structural annotation.