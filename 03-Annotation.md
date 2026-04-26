## Annotation

### 1. Repeat Masking
According to the article, 34.74% of the assembled genome consisted of repeat sequences, with transbosable elements being the dominant component. Although we cannot be sure of the portion of repeats on this chromosome, because structural annotation software might incorrectly identify these repetitive regions as protein-coding genes, it is important to mask these sequences. The aim of masking is therefore to identify and soft-mask these repeats on Chromosome 3 to prepare for accurate gene prediction.

In this part, RepeatMasker was used to screen the polished Chromosome 3 assembly. Because the organism of interest is the Niphotrichum japonicum, the embryophyta repeat database was used in this process. Soft-masking (`-xsmall`) was applied to convert repetitive sequences into lowercase letters rather than replacing them with Ns, preserving the underlying sequence context for annotation tools. The execution script (8_repeat_masking.sh) is available in the code repository.

**Results:**
* **Total length processed:** 17,208,405 bp
* **Bases masked:** 193,709 bp (1.13%)
* **Repeat Types:** 100% of the masked regions were identified as Simple repeats (1.13%). No complex interspersed repeats (0.00%) were identified.

**Interpretation:** The masking of only 1.13% of the genome, consisting entirely of simple repeats, is a direct consequence of using the generalized embryophyta database rather than a de novo library masker. Because the moss Niphotrichum japonicum is evolutionarily distant from the predominantly angiosperm genomes that make up the standard database, its specific transposable elements were probably not masked. However, the simple repeats have been successfully soft-masked, and the genome is prepared for structural annotation.

### 2. Mapping

RNA-seq reads were aligned to the repeat-masked chromosome 3 assembly to provide transcriptional evidence for gene prediction with BRAKER3. Read alignment was performed using STAR. First, a genome index was generated from the repeat-masked assembly. This indexing step enables efficient alignment by organizing the genome into searchable data structures. Paired-end RNA-seq reads from both control and heat-treated samples (six samples in total) were then mapped to the indexed genome. The input reads were provided in compressed FASTQ format and decompressed on-the-fly using zcat. The output was generated as a coordinate-sorted BAM file using the --outSAMtype BAM SortedByCoordinate option. The resulting alignment file (mapped_RNA_Aligned.sortedByCoord.out.bam) contains splice-aware mappings of RNA-seq reads and was used as input evidence for downstream gene prediction.

Table 1. Summary of RNA-seq mapping to the chromosome 3 assembly.

| Metric | Value |
| :--- | :--- |
| **Number of input reads** | 132702385 |
| **Average input read length** | 300 |
| **Uniquely mapped reads number** | 10577067 |
| **Uniquely mapped reads %** | 7.97% |
| **Average mapped length** | 297.88 |
| **Number of splices: Total** | 6977343 |
| **Number of splices: Annotated (sjdb)** | 0 |
| **Number of splices: GT/AG** | 6909035 |
| **Number of splices: GC/AG** | 42368 |
| **Number of splices: AT/AC** | 4946 |
| **Number of splices: Non-canonical** | 20994 |
| **Mismatch rate per base, %** | 0.32% |
| **Deletion rate per base** | 0.01% |
| **Deletion average length** | 1.53 |
| **Insertion rate per base** | 0.01% |
| **Insertion average length** | 1.62 |
| **Number of reads mapped to multiple loci** | 899126 |
| **% of reads mapped to multiple loci** | 0.68% |
| **Number of reads mapped to too many loci** | 24146 |
| **% of reads mapped to too many loci** | 0.02% |
| **Number of reads unmapped: too many mismatches** | 0 |
| **% of reads unmapped: too many mismatches** | 0.00% |
| **Number of reads unmapped: too short** | 121163750 |
| **% of reads unmapped: too short** | 91.30% |
| **Number of reads unmapped: other** | 38296 |
| **% of reads unmapped: other** | 0.03% |
| **Number of chimeric reads** | 0 |
| **% of chimeric reads** | 0.00% |

Only 7.97% of reads mapped uniquely, which is expected since RNA-seq data from the whole genome was aligned to chromosome 3 only. Most reads (91.30%) were classified as unmapped by STAR, reflecting lack of matching regions rather than poor quality. The mapped reads show high quality, with a low mismatch rate (0.32%) and predominantly canonical splice junctions (GT/AG), supporting biologically meaningful alignments. The large number of detected splice sites provides useful evidence for gene structure prediction with BRAKER3. Overall, despite the low mapping rate, the alignment quality is high and suitable for annotation.

To inspect the quality of the alignments and the relationship between read coverage and gene structure, the CRAM files and BRAKER annotation (GTF) were loaded into the Integrative Genomics Viewer (IGV). 

<table>
  <tr>
    <td align="center" width="30%"><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/g810.png?raw=true" alt="Coverage of gene g810.t1" width="60%"/></td>
    <td align="center" width="30%"><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/g822.png?raw=true" alt="Coverage of gene g822.t1" width="60%"/></td>
  </tr>
  <tr>
    <td align="center"><b>Figure 1A:</b> Read coverage and splice junctions mapped across the exons of gene <i>g810.t1</i>.</td>
    <td align="center"><b>Figure 1B:</b> Read coverage and splice junctions mapped across the exons of gene <i>g822.t1</i>.</td>
  </tr>
  <tr>
    <td align="center" colspan="2"><br><img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/IGV/Intergenetic.png?raw=true" alt="Lack of coverage in intergenic regions" width="60%"/></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Figure 1C:</b> An isolated highly expressed gene demonstrates that read coverage drops completely to zero in the surrounding intergenic regions. This confirms the absence of non-coding RNA or genomic DNA contamination.</td>
  </tr>
</table>

As seen in Figure 1 above, the read coverage across the genome is very uneven. Because RNA-reads are mature RNA, they only map to coding parts of the chromosome 3 sequence. This is represented by



Because RNA-sequencing targets mature mRNA, the reads pile up almost exclusively into massive peaks over the coding exons (represented by the blue blocks in the annotation track). On the other hand, the coverage drops to near zero over intronic and intergenic regions, as these were spliced out or not transcribed. The varying heights of these coverage peaks across different genes represents differences in biological expression levels. Additionally, the curved lines connect the exons and jump over the empty spaces, giving us visual proof that the introns were spliced out.


### 3. Structural Annotation
Structural annotation of the repeat-masked N. japonicum genome assembly was performed using the BRAKER3 pipeline via a Singularity container. Both transcriptomic and homologous protein data was integrated into the pipeline to ensure high accuracy. First, paired-end RNA-Seq reads from control and heat-treated samples were mapped to the masked genome to provide empirical evidence for splice sites. This mapping was performed using STAR (v2.7.11b), and the resulting alignments were coordinate-sorted and converted into a BAM file using SAMtools (v1.22.1) to optimize downstream processing. These transcriptomic reads were then used to automatically train GeneMark-ETP and AUGUSTUS. The pipeline was executed with the --softmasking parameter to ensure repetitive elements were properly handled during gene prediction, and a unique species identifier (--species=lisa2) was defined to store to the AUGUSTUS training parameters.

When using BRAKER3 with RNA-seq data only, the software predicts protein-coding genes, including features such as exons, introns, splice sites, start and stop codons, and complete gene structures. These predictions are guided by RNA-seq alignments, which provide evidence of transcription and exon–intron boundaries.

Features that are directly supported by RNA-seq data, such as exon–intron boundaries and splice sites, are generally more reliable because they are based on actual transcription evidence. In contrast, predictions of full gene models, untranslated regions (UTRs), or lowly expressed genes may be less reliable, as they depend on coverage and expression levels in the RNA-seq data. Therefore, highly expressed genes with strong read support can be trusted more than genes with weak or no RNA evidence.

**Table 2. Summary of predicted gene models.**

| Feature | Count |
| :--- | :--- |
| Genes | 3296 |
| Transcripts | 3792 |

A total of 3296 genes and 3792 transcripts were predicted on chromosome 3. The higher number of transcripts compared to genes indicates the presence of alternative splicing, where a single gene can produce multiple transcript isoforms. This is expected in eukaryotic genomes and suggests that the RNA-seq data provided sufficient evidence for identifying exon–intron structures.

The number of predicted genes is reasonable given that the analysis is limited to a single chromosome, rather than the full genome. However, gene predictions may still be influenced by the relatively low RNA-seq mapping rate (~8%), which limits the amount of transcriptional evidence available for annotation.

Overall, the results indicate that the combination of RNA-seq data and ab initio prediction enabled the identification of biologically plausible gene models, although some genes may be missing or fragmented due to limited coverage of chromosome-specific expression.

### 4. Functional Annotation

Functional annotation of predicted protein sequences was performed using eggNOG-mapper. The input consisted of protein sequences (braker.aa) generated from the structural annotation step with BRAKER3. The eggNOG database was used as a reference for orthology-based functional annotation. The tool assigns presumed functions to proteins based on sequence similarity to orthologous groups, to predict gene ontology (GO) terms, functional categories, and metabolic pathways. The command emapper.py was run with protein input type. The --data_dir parameter was specified to point to the locally installed eggNOG database on the system. This step provides functional insights into the predicted genes on chromosome 3 to interpret biological processes, including potential roles in heat stress response.

**Table 3. Summary of Functional Annotation (eggNOG-mapper)**

| Feature | Count |
| :--- | :--- |
| Total Transcripts Input | 3792 |
| Transcripts with Functional Hits | 2025 |
| Transcripts with GO Terms | 899 |
| Transcripts with Descriptions | 1861 |
