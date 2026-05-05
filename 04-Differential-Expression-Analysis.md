The goal of this analysis was to identify which genes in Niphotrichum japonicum are significantly up-regulated or down-regulated in response to extreme heat stress compared to normal control conditions. Before expression analysis was performed, individual mapping with STAR was performed with settings utilizing 8 cores (--runThreadN 8), reading compressed paired-end fastq files (--readFilesCommand zcat), and directly outputting coordinate-sorted BAM files (--outSAMtype BAM SortedByCoordinate). The analysis was first done with featureCounts which quantified the mapped reads against the structural genome annotation, and then DESeq2 which normalized those counts and performed statistical testing. This was to confidently identify the specific genetic pathways the moss activates to survive heat stress.

### 1. FeatureCounts
Read summarization was performed using featureCounts. The tool was run using 2 threads and configured for paired-end reads. To ensure accuracy, the program was instructed to only count reads that mapped directly to exons from previous annotation. The counts were grouped by their respective gene identifiers using the BRAKER GTF annotation file. The raw output matrix was then cleaned using sed and cut to remove unnecessary coordinate columns, creating a clean count matrix for Dseq R script to normalize.

Across all samples, approximately 65–69% of aligned reads were successfully assigned to genes, corresponding to ~2.7–3.1 million reads per sample. The assignment rate was consistent between replicates and conditions, indicating stable quantification across samples.

A proportion of reads were not assigned to genes, primarily due to:

* Multi-mapping reads (~0.7–1.0 million per sample), which align to multiple genomic locations
* Reads with no annotated features (~0.5–0.6 million per sample), likely originating from intergenic or unannotated regions
* A small number of ambiguous reads, overlapping multiple features

Full results can be seen in code repository. No reads were discarded due to low mapping quality, duplication, or fragment issues, suggesting overall high-quality alignments.

The relatively high assignment rate (~65–69%) indicates that the majority of mapped reads overlap annotated gene regions, supporting the quality of both the RNA-seq data and the BRAKER3 annotation. The consistency across biological replicates further suggests reliable and reproducible quantification. The presence of multi-mapping reads is expected, particularly in repetitive regions or gene families with similar sequences. These reads are excluded from counting to avoid inflating expression estimates. Similarly, reads assigned to “no features” likely represent transcription from unannotated regions or incomplete gene models, which is expected given that the analysis is limited to a single chromosome and relies on predicted annotations. Overall, the results demonstrate that the dataset is suitable for downstream differential expression analysis. However, some genes may still be underrepresented due to incomplete annotation or low expression levels under the sampled conditions.

### 2. DEseq

When the amount of reads mapped against each gene is counted, gene expression can be compared. The difference in mapped RNA reads were determined by the R package Dseq which estimates the varaince-mean dependence in the counted reads against gene features under different conditions. This can then be used to test for differential expression under these varying conditions. 



https://github.com/Linafina100/GenomeAnalysis/blob/main/analyses/06_expression/Dseq/DESeq2_PCA_Plot.pdf
