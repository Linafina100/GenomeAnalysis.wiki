## Annotation

### 1. Repeat Masking
According to the article, 34.74% of the assembled genome consisted of repeat sequences, with transbosable elements being the dominant component. Although we cannot be sure of the portion of repeats on this chromosome, because structural annotation software might incorrectly identify these repetitive regions as protein-coding genes, it is important to mask these sequences. The aim of masking is therefore to identify and soft-mask these repeats on Chromosome 3 to prepare for accurate gene prediction.

In this part, RepeatMasker was used to screen the polished Chromosome 3 assembly. Because the organism of interest is the Niphotrichum japonicum, the embryophyta repeat database was used in this process. Soft-masking (`-xsmall`) was applied to convert repetitive sequences into lowercase letters rather than replacing them with Ns, preserving the underlying sequence context for annotation tools. The execution script (8_repeat_masking.sh) is available in the code repository.

**Results:**
* **Total length processed:** 17,208,405 bp
* **Bases masked:** 193,709 bp (1.13%)
* **Repeat Types:** 100% of the masked regions were identified as Simple repeats. No complex interspersed repeats (0.00%) were identified.

The masking of only 1.13% of the genome, consisting entirely of simple repeats, is a direct consequence of using the generalized embryophyta database rather than a de novo library masker. Because the moss Niphotrichum japonicum is evolutionarily distant from the predominantly angiosperm genomes that make up the standard database, its specific transposable elements were probably not masked. However, the simple repeats have been successfully soft-masked, and the genome is prepared for structural annotation.

### 2. Mapping

RNA-seq reads were aligned to the repeat-masked chromosome 3 assembly to provide transcriptional evidence for gene prediction with BRAKER3. Read alignment was performed using STAR. First, a genome index was generated from the repeat-masked assembly. This indexing step enables efficient alignment by organizing the genome into searchable data structures. Paired-end RNA-seq reads from both control and heat-treated samples (six samples in total) were then mapped to the indexed genome. The input reads were provided in compressed FASTQ format and decompressed using zcat. The output was generated as a coordinate-sorted BAM file using the --outSAMtype BAM SortedByCoordinate option. The resulting alignment file (mapped_RNA_Aligned.sortedByCoord.out.bam) contains sorted splice-aware mappings of RNA-seq reads. This bam-file was used as input evidence for gene prediction.

Table 1. Summary of RNA-seq mapping to the chromosome 3 assembly.

| Metric | Value |
| :--- | :--- |
| **Number of input reads** | 132,702,385 |
| **Uniquely mapped reads number** | 10,577,067 |
| **Uniquely mapped reads %** | 7.97% |
| **Number of splices: Total** | 6,977,343 |
| **Number of splices: GT/AG** | 6,909,035 |
| **Mismatch rate per base, %** | 0.32% |
| **Number of reads unmapped: too short** | 121,163,750 |
| **% of reads unmapped: too short** | 91.30% |

Only 7.97% of reads mapped uniquely, which is expected since RNA-seq data from the whole genome was aligned to chromosome 3 only. Most reads (91.30%) were classified as unmapped by STAR, reflecting lack of matching regions rather than poor quality. The mapped reads show high quality, with a low mismatch rate (0.32%) and mostly standard splice junctions (GT/AG), supporting biologically meaningful alignments. The large number of detected splice sites provides useful evidence for gene structure prediction with BRAKER3. Overall, despite the low mapping rate, the alignment quality is high and well suited for annotation.

To inspect the quality of the alignments and the relationship between read coverage and gene structure, the CRAM files and BRAKER annotation (GTF) were loaded into the Integrative Genomics Viewer (IGV). 

<table>
  <tr>
    <td align="center" width="50%"><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/g810.png?raw=true" alt="Coverage of gene g810.t1" width="90%"/></td>
    <td align="center" width="50%"><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/g822.png?raw=true" alt="Coverage of gene g822.t1" width="90%"/></td>
  </tr>
  <tr>
    <td align="center"><b>Figure 1A:</b> Read coverage and splice junctions mapped across the exons of gene <i>g810.t1</i>.</td>
    <td align="center"><b>Figure 1B:</b> Read coverage and splice junctions mapped across the exons of gene <i>g822.t1</i>.</td>
  </tr>
  <tr>
    <td align="center" colspan="2"><br><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/Intergenetic.png?raw=true" alt="Lack of coverage in intergenic regions" width="50%"/></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Figure 1C:</b> Read coverage drops completely to zero in the intergenic regions. </td>
  </tr>
</table> 

Figure 1. IGV visualization of RNA-seq alignments.

In Figure 1, the read coverage across the genome is highly uneven. Since RNA-seq reads come from mature mRNA, they map to coding regions (exons) of the chromosome 3 sequence, which are shown as blue blocks in the annotation track. As a result, intergenic regions display little to no coverage (Figure 1C), and intronic regions are largely absent due to splicing (Figure 1A–B). The varying heights of the coverage peaks across genes reflect differences in gene expression levels, where highly expressed genes show higher read depth. The curved lines between exons show splice junctions, meaning the introns have been removed from the RNA. These patterns are consistent across the different replicate tracks in the figure, where similar coverage profiles and splice junctions are observed. This indicates that no major differences are present between replicates and that the mapping results are reproducible.


### 3. Structural Annotation
Structural annotation of the repeat-masked N. japonicum genome assembly was performed using the BRAKER3 pipeline via a Singularity container.  First, paired-end RNA-Seq reads from control and heat-treated samples were mapped to the masked genome as described above, to give empirical evidence for splice sites. These transcriptomic reads were then used to automatically train GeneMark-ETP and AUGUSTUS. The script was executed with the --softmasking parameter to ensure repetitive elements were properly handled during gene prediction, and a new, unique species identifier was defined to store to the AUGUSTUS training parameters.

When using BRAKER3 with RNA-seq data only, the software predicts protein-coding genes, including features such as exons, introns, splice sites, start and stop codons, and complete gene structures. These predictions are guided by RNA-seq alignments, which provide evidence of transcription and exon–intron boundaries. Features that are directly supported by RNA-seq data, such as exon–intron boundaries and splice sites, are generally more reliable because they are based on actual transcription evidence. In contrast, predictions of full gene models, untranslated regions (UTRs), or lowly expressed genes may be less reliable, as they depend on coverage and expression levels in the RNA-seq data. Therefore, highly expressed genes with strong read support can be trusted more than genes with weak or no RNA evidence.

Table 2. Summary of predicted gene models.

| Feature | Count |
| :--- | :--- |
| **CDS** | 22,056 |
| **exon** | 22,056 |
| **gene** | 3,296 |
| **intron** | 18,274 |
| **start_codon** | 3,782 |
| **stop_codon** | 3,781 |
| **transcript** | 3,792 |

A total of 3296 genes and 3792 transcripts were predicted on chromosome 3. Additionally, the structural annotation pipeline identified 22,056 exons and corresponding coding sequences (CDS), along with 18,274 introns and approximately 3,780 start and stop codons. The higher number of transcripts compared to genes indicates alternative splicing, where one gene can produce multiple transcript variants, which is expected in eukaryotes. Compared to the authors, fewer features were detected in this analysis. For instance, Zhou et al. (2023) reported a total of 26,898 protein-coding genes across their assembly. This massive numerical difference is mainly because only chromosome 3 was analyzed here, while the authors annotated the whole genome, which naturally results in higher numbers. Given that the N. japonicum genome consists of 14 chromosomes, finding roughly 12% of the total published genes is reasonable.

The relatively low RNA-seq mapping rate is expected since reads from the whole genome were aligned to a single chromosome. This does not indicate poor data quality, however, gene prediction may still be limited by expression levels, as genes that are not expressed under the sampled conditions may lack RNA-seq support and could be missed or incompletely predicted. Additionally, the authors used a combination of broad homology-based evidence (using multiple plant databases) alongside their transcriptome data, whereas this study relied entirely on provided RNA-seq reads, which limits the detection of silent genes.

### 4. Functional Annotation

Functional annotation of predicted protein sequences was performed using eggNOG-mapper. This annotation provides insights into the functions of the predicted genes on chromosome 3, including potential roles in heat stress response.The input consisted of protein sequences (braker.aa) generated from the structural annotation step with BRAKER3. The eggNOG database was used as a reference for orthology-based functional annotation. The tool assigns presumed functions to proteins based on sequence similarity to orthologous groups, to predict gene ontology (GO) terms, functional categories, and metabolic pathways. The command emapper.py was run with protein input type to directly annotate the predicted protein sequences generated in the previous step. The --data_dir parameter was specified to point to the locally installed eggNOG database on the system.

Table 3. Summary of Functional Annotation (eggNOG-mapper).

| Feature | Count | Percentage
| :--- | :--- | :--- |
| Total Transcripts Input | 3792 | 100 % |
| Transcripts with Functional Hits | 2025 | 53.4 % |
| Transcripts with GO Terms | 899 | 49.1 % |
| Transcripts with Descriptions | 1861 | 23.7 % |

The quality of the obtained functional annotation can be evaluated by examining the proportion of transcripts that successfully received functional assignments. Out of 3792 transcripts, 53.4% (2025) received functional hits, and nearly half received specific descriptions. This represents a solid annotation rate for a non-model plant species, indicating that the eggNOG database contained sufficient orthology data to classify the majority of the predicted proteins.

The 1931 transcripts that did not receive description are annotated as 'hypothetical proteins'. This subset consists of two distinct categories. The first category includes genes that did get a hit in the database, meaning their exact protein sequence exists in other organisms in nature. . However, because it didn't get a description, it has still not been established what they do. These are labeled by eggNOG as "DUF" (Domain of Unknown Function). The second category includes genes that received no database hits at all. This occurs because these predicted protein sequences lack significant homology to any experimentally characterized proteins in the reference databases. This high number of uncharacterized proteins is expected in non-model mosses, as they often contain novel, lineage-specific genes or sequences that have diverged so far from their ancestors that standard alignment tools can no longer recognize the similarity.

To tackle the problem of hypothetical proteins, several advanced approaches could be applied. Computationally, one could use deep-learning structural prediction tools (such as AlphaFold) combined with structural aligners (like Foldseek) to identify distant homologs based on 3D protein folding rather than raw sequence text. Additionally, running tools like InterProScan could identify isolated functional domains or motifs within the unknown proteins. Biologically, the function of these genes could be inferred through transcriptomics by observing if their expression significantly changes under specific conditions, such as the heat-stress treatments performed in this study.