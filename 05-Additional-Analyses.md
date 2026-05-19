## Hi-C Scaffolding

Long Nanopore reads were important for the assembly because they can span repetitive regions that are difficult to resolve using short reads alone, resulting in more continuous contigs. Hi-C based scaffolding was performed to further improve the contiguity of the polished chromosome 3 assembly. Hi-C scaffolding can enable additional analysis of how spatial relationship can affect stress respons. The polished assembly generated after Pilon correction was used as the reference genome. Hi-C paired-end reads were aligned to the assembly using BWA with the -5SP option. This treats every read completely independently, does not assume mates are physically close to each other, and if a read is split, always to prioritize the 5' end. This improves the handling of chimeric read pairs originating from chromatin interactions. The alignment output was converted to BAM format using SAMtools.

To prepare the alignments for scaffolding, the BAM file was processed using SAMtools by sorting reads by name, fixing mate pair information, coordinate sorting, and removing duplicate reads with markdup -r. This filtering step reduces technical artifacts originating from PCR amplification and improves the reliability of long-range interaction signals. The filtered Hi-C alignments were then used by YaHS to scaffold the polished assembly. YaHS uses Hi-C contact frequencies between contigs to draw conclusions about their relative order and orientation, thereby producing larger scaffolded sequences representing chromosome-scale genome structure. Regions with strong Hi-C interaction frequencies are likely physically close on the chromosome and can therefore be joined together during scaffolding. However, Hi-C data alone cannot generate a full genome assembly, since it only provides information about physical proximity and not the underlying DNA sequence itself.

Table 1. Results of Hi-C scaffolding from QUAST analysis.
| Assembly | Polished_Pilon | HiC_Scaffolded |
| :--- | :--- | :--- |
| **# contigs (>= 0 bp)** | 60 | 41 |
| **# contigs (>= 1000 bp)** | 59 | 40 |
| **# contigs (>= 5000 bp)** | 54 | 35 |
| **# contigs (>= 10000 bp)** | 52 | 33 |
| **# contigs (>= 25000 bp)** | 39 | 21 |
| **# contigs (>= 50000 bp)** | 26 | 9 |
| **Total length (>= 0 bp)** | 17208405 | 17210405 |
| **Total length (>= 1000 bp)** | 17207763 | 17209763 |
| **Total length (>= 5000 bp)** | 17192381 | 17194381 |
| **Total length (>= 10000 bp)** | 17177846 | 17179846 |
| **Total length (>= 25000 bp)** | 16957269 | 16983645 |
| **Total length (>= 50000 bp)** | 16504562 | 16573886 |
| **# contigs** | 60 | 41 |
| **Largest contig** | 2927688 | 9182344 |
| **Total length** | 17208405 | 17210405 |
| **GC (%)** | 41.79 | 41.79 |
| **N50** | 1727450 | 9182344 |
| **L50** | 4 | 1 |
| **# N's per 100 kbp** | 0.00 | 11.62 |

The quality of the scaffold was analysed through QUAST and results can be seen in Table 1. Hi-C scaffolding improved the contiguity of the chromosome 3 assembly. The number of contigs decreased from 60 to 41, while the largest contig increased from 2.93 Mbp to 9.18 Mbp. This large increase in maximum contig size demonstrates that Hi-C data successfully linked smaller contigs into much larger scaffold structures. The total assembly length remained nearly unchanged at ~17.2 Mbp, indicating that existing contigs were mainly reorganized and connected rather than new sequence being added. Assembly statistics also improved substantially after scaffolding. The N50 increased from 1.73 Mbp to 9.18 Mbp, and the L50 decreased from 4 to 1. A small number of gaps were introduced during scaffolding, resulting in 11.62 N’s per 100 kbp in the scaffolded assembly.  

The improved assembly statistics demonstrate that Hi-C data successfully linked fragmented contigs into larger scaffold structures. The large increase in N50 and reduction in contig number suggest improved long-range assembly continuity and chromosome-scale organization. The small number of introduced N’s is expected during scaffolding, as gaps are inserted where contigs can be linked by Hi-C interactions but the exact intervening sequence is unknown. Despite these gaps, the scaffolded assembly is likely a more accurate representation of the chromosome structure than the fragmented assembly alone.

<img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/QUAST/HiC.png" width="800">

Figure 1. Plot of the cumulative length of the contigs in the Hi-C assembly vs Polished sequence assembly. 

The cumulative length plot in Figure 1 shows again a clear difference in contiguity between the polished and Hi-C scaffolded assemblies. The Hi-C scaffolded assembly reaches the total genome length with fewer and larger sequences, visible as the steeper initial increase in the curve. In contrast, the polished assembly consists of more fragmented contigs, requiring a larger number of sequences to reach the same cumulative genome size. This confirms that Hi-C scaffolding successfully improved long-range assembly continuity.

To visually validate the quality of the chromosome scaffolding, a Hi-C contact map was generated. Hi-C data are produced by sequencing pairs of DNA fragments that were physically close to each other in the nucleus. After alignment of these paired end reads to the draft assembly, artefacts such as PCR duplicates and invalid ligation products are filtered out to reduce bias. The resulting contact matrix represents the frequency with which pairs of chromosome interact in three dimensional space. 

<img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/extra_analyses/HiCJuiceBoxPlot.png" width="600">

Figure 2. Shows the Hi-C contact map for scaffolded chromosome 3, generated using Juicer Tools and visualized in Juicebox. The x and y axes represent genomic coordinates across the approximately 17.2 Mbp assembled scaffold, and the color intensity reflects interaction frequency between loci.

The map displays a strong, continuous diagonal signal spanning the full length of the scaffold. This pattern is expected because genomic regions that are adjacent along the linear chromosome interact more frequently than distant regions. The uninterrupted diagonal therefore supports that YaHS successfully produced a highly contiguous and correctly ordered pseudomolecule without major misjoins or structural errors. In addition to the strong main diagonal, weaker off diagonal interaction signals are visible throughout the map. Although some local interaction irregularities and variable signal intensity are present, these patterns are relatively minor and are likely attributable to repetitive regions, uneven coverage, or inherent properties of chromatin organization rather than major scaffolding errors.

## Chloroplast
Before the chloroplast was assembled, the quality of the whole genome Illumina reads were checked with FastQC. Because Phred scores remained >34 and adapter content was 0%, reads were not trimmed to save computational hours. Assembly of the chloroplast genome was performed using GetOrganelle. Paired-end Illumina whole genome sequencing reads were used as input for the assembly. The chloroplast genome was specifically targeted using the -F embplant_pt option, which is adapted for embryophyte plastid genomes.

GetOrganelle assembled the chloroplast genome through an iterative graph based approach using multiple k-mer sizes (21, 45, 65, 85, and 105). Smaller k-mers, such as 21, are better at detecting overlaps in low coverage or error-prone regions, while larger k-mers, such as 85 and 105, help resolve repetitive regions and produce more accurate and continuous assemblies. By combining several k-mer sizes, the assembler can improve both assembly completeness and contiguity. A maximum extension round value of 15 (-R 15) was used to improve assembly completeness. Increasing this value allows GetOrganelle to iteratively extend and refine the assembly graph more thoroughly, which can improve the recovery of complete circular chloroplast genomes, especially in regions with uneven coverage or complex repeatsThe resulting assembly graph and output sequences were written to the chloroplast assembly output directory for downstream analysis and visualization.

<img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/extra_analyses/ChloroplastPlot.jpg" width="600">

Figure 3. Circular map of the assembled Niphotrichum japonicum chloroplast genome.

The structural and functional annotation in Figure 3 was performed using GeSeq and visualized with OGDRAW. Genes drawn on the outside of the main circle are transcribed in the clockwise direction, while genes on the inside are transcribed counter-clockwise. The functional categories of the genes are color-coded according to the legend. The inner gray ring represents the local GC content across the genome.

Table 2. Chloroplast genome assembly QUAST statistics.

| Assembly | Chloroplast_GetOrganelle |
| :--- | :--- |
| **# contigs (>= 0 bp)** | 1 |
| **# contigs (>= 1000 bp)** | 1 |
| **# contigs (>= 5000 bp)** | 1 |
| **# contigs (>= 10000 bp)** | 1 |
| **# contigs (>= 25000 bp)** | 1 |
| **# contigs (>= 50000 bp)** | 1 |
| **Total length (>= 0 bp)** | 123,717 |
| **Total length (>= 1000 bp)** | 123,717 |
| **Total length (>= 5000 bp)** | 123,717 |
| **Total length (>= 10000 bp)** | 123,717 |
| **Total length (>= 25000 bp)** | 123,717 |
| **Total length (>= 50000 bp)** | 123,717 |
| **# contigs** | 1 |
| **Largest contig** | 123,717 |
| **Total length** | 123,717 |
| **GC (%)** | 28.27 |
| **N50** | 123,717 |
| **L50** | 1 |
| **# N's per 100 kbp** | 0.00 |

The de novo assembly of the chloroplast genome using GetOrganelle resulted in a single, complete circular sequence with a total length of 123,717 bp, see Table 2. Visual mapping and annotation of the sequence confirmed the successful resolution of the classic quadripartite structure characteristic of land plant plastids. This highly conserved structure is visible as a Large Single Copy (LSC) region and a Small Single Copy (SSC) region, distinctly separated by two identical Inverted Repeat regions (IRA and IRB). The annotation successfully identified and localized the expected core functional elements, including dense clusters of photosynthetic machinery (Photosystem I and II, cytochrome b/f complex), ATP synthase components, and critical structural RNAs (rRNAs and tRNAs) properly duplicated within the inverted repeats. The completeness of the gene annotations and the contiguous structural profile confirm a high-quality reconstruction of the organelle genome.

To compare gene density of the chloroplast and chromosome 3 assembly, following commands were run in the terminal on GESeq out put for chloroplast assembly and braker3 chromosome 3 assembly. Gene density was then calculated by dividing on assembly size. Commands and results can be seen in Table 2.

Table 2. Commands and results of comparing gene density between chromosome 3 and chloroplast assembly.
| Assembly | Command Used | Assembly Size (bp) | Gene/CDS Count |  Density (genes/Mb) |
| :--- | :--- | :--- | :--- | :--- |
| **Chromosome 3** | `awk '$3 == "gene"' braker.gtf &#124; wc -l` | 17,208,405 | 3,296 | 191.5 |
| **Chloroplast** | `awk '$3 == "CDS"' GeSeq.gff3 &#124; wc -l` | 123,717 | 174 | 1,406.4 |

The gene density differs significantly between the two assemblies. The chloroplast genome assembly is highly compact, containing 1,406 genes per Megabase (Mb). In contrast, the chromosome assembly is sparsely populated, containing only 191.5 genes per Mb. This means the chloroplast has more than 7 times the gene density of the nuclear chromosome. This massive difference can be explained by the endosymbiotic theory where chloroplasts originated from bacteria that became incorporated into eukaryotic cells. As a result, chloroplast genomes have retained a compact, bacteria-like circular organization with short intergenic regions and relatively little non-coding DNA, whereas nuclear genomes contain large amounts of repetitive and non-coding sequences.

Figure 4 shows that when read mapping the whole genome Illumina reads back to the chloroplast assembly with bowtie2, there was a uniform coverage depth of approximately 15,000x across the entire 123 kb sequence. There was no spikes in coverage, indicating that the GetOrganelle assembly successfully resolved the complete structure of the chloroplast genome, correctly separating the two identical Inverted Repeat (IR) regions rather than collapsing them. The uniform coverage also means that depth is uniform across both the Large Single Copy (LSC) and Small Single Copy (SSC) regions.

<img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/extra_analyses/Coverage_plot.png" width="600">

Figure 4. Coverage of the chloroplast genome.

To further evaluate the chloroplast genome, the assembly was compared to a closely related chloroplast genome. This genome was found by searching in BLAST within the Grimmiaceae moss family with query: Grimmiaceae[Organism] AND chloroplast[Title] AND complete genome[Title]. The found Schistidium chloroplast genome was then aligned to the assembled chloroplast genome and used to create a MUMmer plot to find structural arrangements such as inversions, rearrangements, missing regions. 

<img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/extra_analyses/cp_comp_plot.png" width="600">

Figure 5. Reference based comparison to Schistidium genome showed as dot-plot.

The reference-based comparison using MUMmer, showed in Figure 5, reveals that while the N. japonicum assembly is largely syntenic with the reference, there are distinct structural differences. Specifically, a major inversion of approximately 30 kb is visible (indicated by the negative slope in the dot-plot). Small inversions like this one are common in plant chloroplast genomes. When checking what genes are present in this inversion, there are a lot of ndh, ycf and rps genes which are all present in the short single copty region of the chloroplast. This specific chloroplastic region also fits the size of this inversion of ~ 30 kbp. Furthermore, the assembly shows a coordinate shift relative to the reference, resulting in a split diagonal line which is probably a technical artifact of the arbitrary starting positions assigned during circular assembly. Finally, small gaps at the genome boundaries suggest regions of sequence divergence or missing data in the assembly compared to the reference.
