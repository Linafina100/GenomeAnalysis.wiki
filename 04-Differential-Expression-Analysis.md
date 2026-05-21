The goal of this analysis was to identify which genes in Niphotrichum japonicum are significantly up-regulated or down-regulated in response to extreme heat stress compared to normal control conditions. Before expression analysis was performed, individual mapping with STAR was performed, reading compressed paired-end fastq files (--readFilesCommand zcat) with coordinate-sorted BAM files (--outSAMtype BAM SortedByCoordinate) as the output. Differential expression analysis was first performed using featureCounts to quantify mapped reads against the structural genome annotation. The resulting count data were then processed with DESeq2, which normalizes the counts and carries out statistical testing. This approach was used to reliably identify the genes activated by the moss in response to heat stress.

### 1. FeatureCounts
Read quantification was performed using featureCounts. The tool was configured for paired-end reads and instructed to only count reads that mapped directly to exons from previous annotation. The counts were grouped by their respective gene identifiers using the BRAKER GTF annotation file. The raw output matrix was then cleaned using sed and cut to remove unnecessary coordinate columns, creating a clean count matrix for Dseq R script to normalize.

Across all samples, approximately 65–69% of aligned reads were successfully assigned to annotated genes, corresponding to ~2.7–3.1 million reads per sample. The assignment rate was steady between replicates and conditions, indicating stable quantification across samples.

A proportion of reads were not assigned to genes, primarily due to:

* Multi-mapping reads (~0.7–1.0 million per sample), which align to multiple genomic locations.
* Reads with no annotated features (~0.5–0.6 million per sample), likely from intergenic or unannotated regions.
* A small number of ambiguous reads, overlapping multiple features.

Full results can be seen in code repository. 

The relatively high assignment rate (~65–69%) indicates that the majority of mapped reads overlap annotated gene regions, supporting the quality of both the RNA-seq data and the BRAKER3 annotation. The consistency across the replicates further indicate a reliable and reproducible quantification. The presence of multi-mapping reads is expected, particularly in repetitive regions or gene families with similar sequences. These reads are excluded from counting to avoid inflating expression estimates. Similarly, reads assigned to “no features” likely come from transcription in unannotated genomic regions, which is expected since the assembly still contains regions without annotation. Overall, the results can be used to do differential expression analysis. However, some genes may still be underrepresented due to incomplete annotation or low expression levels under the sampled conditions.

<p align="center">
  <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/DESeq/Histogram_Read_Counts_LightBlue.png" width="70%" title="Read Count Histogram">
  <br>
  <em><b>Figure 1: Read count distribution per gene.</b> Log10-scaled distribution of total gene counts across all Control and Heat samples, both including (left) and excluding (right) zero-count genes. The dashed line marks a 10-count threshold.</em>
</p>

Figure 1 shows that a large majority of the genes have zero counts (left). After removing zero-count genes (right), the distribution becomes more spread out, showing a typical expression pattern with many moderately expressed genes and fewer highly expressed ones. A common threshold to consider a gene as expressed is around 10 total counts, as indicated in the plot. Genes below this threshold are often considered lowly expressed or background noise, while genes above this level are more reliably detected and suitable for further analysis.

### 2. DEseq

When the amount of reads mapped against each gene is counted, gene expression can be compared. The difference in mapped RNA reads were determined by the R package DESeq2, which estimates the variance–mean dependence in the counted reads against gene features under different conditions. This can then be used to test for differential expression under these varying conditions. Using a variance–mean dependence means that the software performs a normalization step automatically. Instead of relying on a single reference gene, this approach normalizes against the overall distribution of all genes in the dataset by calculating scaling factors for each sample. This ensures that differences in observed counts reflect true biological variation rather than technical effects. Normalization is important in expression analysis to account for differences in sequencing depth and RNA composition between samples. Without normalization, comparisons of gene expression levels would be biased.

The Zhou et al. study (2023) instead uses Transcripts Per Million (TPM) which normalizes for both sequence depth and gene length to compare expression levels of different genes within the same sample. This may contribute to differences between the results in this project and the published findings.

#### 2.1 Transcriptomic Response to Heat Stress

Figure 2 clearly shows that tehre is a difference in gene expression when the organism is put under heat stress. The samples cluster according to biological condition. The PCA plot, Figure 2a, shows a clear separation between control and heat-treated samples along PC1, indicating that heat treatment is the main cause of variation in the dataset. Replicates within each condition cluster closely, suggesting good reproducibility, although one control sample deviates slightly along PC2. Overall, the results show clear subsets and indicate strong and consistent transcriptional response to heat treatment. In Figure 2b, it is clear that there are a number of genes that are significantly up- or down-regulated. However, there are genes that have a large fold change but with very low statistical significance. There are also a lot of genes that seem to vary a lot in both treated and control samples, coloured in grey. In the article, there is no volcano plot to compare the significance of the differential expression to. 


<p align="center">
  <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/DESeq/DESeq2_PCA_Plot.png" width="48%" title="PCA Plot">
  <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/DESeq/DESeq2_Volcano_Plot.png" width="48%" title="Volcano Plot">
  <br>
  <em><b>Figure 2:</b> <b>(a)</b> PCA plot showing difference in expression between conditions. <b>(b)</b> Volcano plot highlighting significantly up-regulated (red) and down-regulated (blue) genes.</em>
</p>

As can be seen in Figure 2, some of the most statistically significant differentially expressed genes do not have a clear hit in the annotation database. Genes that did not have a annotation match are assigned to known protein families, marked as [PFAM]. Others remain uncharacterized and are labeled as hypothetical proteins [hypo]. Zhou et. al (2023) also found a massive number of "unique genes" responding to the heat treatment. Specifically, they noted that 42% of all upregulated genes and 24% of downregulated genes were unique to N. japonicum and lacking standard annotations. This supports the conclusion that this moss relies on novel, species-specific evolutionary adaptations to survive heat.

Among the upregulated genes, several belong to conserved protein domains such as RVT_1 and RVT_2, which are associated with reverse transcriptase activity, as well as Zinc finger-like domain FYVE and HSA (Helicase-SANT-associated) domain, a conserved region involved in protein-protein or protein-DNA interactions. This can indicate these genes potential roles in stress response although full functional annotation is lacking. Zhou et al. found a upregulation of Heat Shock Proteins (especially the HSP20 subfamily), Late Embryogenesis Abundant (LEA) proteins, and Reactive Oxygen Species (ROS) scavenging genes. They also noted a unique expansion of the Self-incomp_S1 gene family driving the stress response.

On the downregulated side, genes have a lower statistical significance. The annotated genes are involved in mitochondrial function and cellular metabolism. Overall, the results highlight that a significant proportion of the most responsive genes under heat treatment are either poorly annotated or only partially characterized, suggesting that important stress-related functions may still be unknown in this organism. The authors of the original study also found that energy metabolism pathways were strongly inhibited under heat stress. They noted that downregulated genes were significantly enriched in GO terms like "ATP synthesis," "photosynthesis," and "transmembrane transport" among others.

#### 2.2 Top Differentially Expressed Genes

To identify the primary genes of this stress response, Figure 3 below shows the top 20 genes that have the highest statistical signficance (p-value) of being differently expressed. The figure shows a clear contrast in expression profiles between the Heat and Control conditions for these specific targets. These contrast are also clear when looking at the dendrograms which split into two distinct branches. The differential expression results were sorted based on the adjusted p-value (padj) in ascending order. This approach prioritizes genes with the strongest statistical support for differential expression. By focusing on adjusted p-values rather than fold change alone, the analysis emphasizes reliability and reduces the risk of false positives due to multiple testing. Specifically, DESeq2 uses the Benjamini-Hochberg (BH) procedure to calculate these adjusted p-values. Because we are testing thousands of genes simultaneously across the chromosome, using a standard raw p-value (e.g. p < 0.05) would result in a massive number of false positive genes being identified purely by random chance. The BH method corrects this by ranking the raw p-values from smallest to largest, multiplying each p-value by the total number of tested genes, and dividing by its specific rank, so that the significance threshold is dynamically adjusted to strictly control the overall proportion of false positives among the final list of significant genes.

<p align="center">
  <img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/DESeq/DESeq2_Heatmap.png" width="50%" title="Top 20 Genes Heatmap">
  <br>
  <em><b>Figure 3:</b> Heatmap of the top 20 most significantly differentially expressed genes.</em>
</p>

Statistical power could be improved in several ways. One important step would be to keep and combine transcript isoforms rather than removing them. Summing counts across isoforms increases the total read counts per gene, which improves the confidence of differential expression estimates. Additionally, filtering out genes with zero or very low counts before analysis would reduce noise and improve the effectiveness of multiple testing correction. This allows the analysis to focus on genes with strong signal, leading to more robust and reliable results.

### 3. Why might the results differ from the published article?

There are several reasons why the results of this analysis differ from those reported in the Niphotrichum japonicum study. First, this analysis was limited to chromosome 3 rather than the whole genome, which reduces the number of genes included in the study and may exclude important expression patterns present on other chromosomes. The scope in this project was also narrowed in regards to analysing heat treatment. In this project, only a single time point (12-hour heat treatment versus control) was analyzed, whereas the published study performed a time-course experiment including multiple time points (1, 3, 6, and 12 hours). This allows the authors to capture dynamic changes in gene expression that are not visible at a simgle time point.

Second, the visualization strategy differs. In this analysis, the focus was on the top 20 most significantly differentially expressed genes across the dataset. In contrast, the authors of the study examined specific functional groups, such as heat shock proteins and co-expression modules, which provides a more targeted biological interpretation.

Finally, differences in data processing may also contribute. In this analysis, alternative transcript isoforms were filtered out prior to differential expression analysis. This reduces the total read counts per gene and can affect statistical power, leading to differences compared to analyses where isoforms are kept or aggregated at the gene level.


