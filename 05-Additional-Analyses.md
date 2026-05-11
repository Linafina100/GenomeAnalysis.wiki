## Hi-C Scaffolding

Long Nanopore reads were important for the assembly because they can span repetitive regions that are difficult to resolve using short reads alone, resulting in more continuous contigs. Hi-C based scaffolding was performed to further improve the contiguity of the polished chromosome 3 assembly and enable additional analysis of how spatial relationship can affect stress respons. The polished assembly generated after Pilon correction was used as the reference genome. Hi-C paired-end reads were aligned to the assembly using BWA with the -5SP option. This treats every read completely independently, does not assume mates are physically close to each other, and if a read is split, always to prioritize the 5' end. This improves the handling of chimeric read pairs originating from chromatin interactions. The alignment output was converted to BAM format using SAMtools.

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
| **N90** | 228474 | 6871876 |
| **auN** | 1494535.9 | 7646401.4 |
| **L50** | 4 | 1 |
| **L90** | 16 | 2 |
| **# N's per 100 kbp** | 0.00 | 11.62 |

The quality of the scaffold was analysed through QUAST and results can be seen in Table 1. Hi-C scaffolding improved the contiguity of the chromosome 3 assembly. The number of contigs decreased from 60 to 41, while the largest contig increased from 2.93 Mbp to 9.18 Mbp. This large increase in maximum contig size demonstrates that Hi-C data successfully linked smaller contigs into much larger scaffold structures. The total assembly length remained nearly unchanged at ~17.2 Mbp, indicating that existing contigs were mainly reorganized and connected rather than new sequence being added. Assembly statistics also improved substantially after scaffolding. The N50 increased from 1.73 Mbp to 9.18 Mbp, and the L50 decreased from 4 to 1. Similar improvements were observed for the N90 and auN values. A small number of gaps were introduced during scaffolding, resulting in 11.62 N’s per 100 kbp in the scaffolded assembly.  

The improved assembly statistics demonstrate that Hi-C data successfully linked fragmented contigs into larger scaffold structures. The large increase in N50 and reduction in contig number suggest improved long-range assembly continuity and chromosome-scale organization. The small number of introduced N’s is expected during scaffolding, as gaps are inserted where contigs can be linked by Hi-C interactions but the exact intervening sequence is unknown. Despite these gaps, the scaffolded assembly is likely a more accurate representation of the chromosome structure than the fragmented assembly alone.

<img src="https://raw.githubusercontent.com/Linafina100/GenomeAnalysis/main/figures/QUAST/HiC.png" width="800">

Figure 1. Plot of the cumulative length of the contigs in the Hi-C assembly vs Polished sequence assembly. 

The cumulative length plot in Figure 1 shows again a clear difference in contiguity between the polished and Hi-C scaffolded assemblies. The Hi-C scaffolded assembly reaches the total genome length with fewer and larger sequences, visible as the steeper initial increase in the curve. In contrast, the polished assembly consists of more fragmented contigs, requiring a larger number of sequences to reach the same cumulative genome size. This confirms that Hi-C scaffolding successfully improved long-range assembly continuity.

## Chloroplast
Before the chloroplast was assembled, the quality of the whole genome Illumina reads were checked with FastQC. Because Phred scores remained >34 and adapter content was 0%, reads were not trimmed to save computational hours. Assembly of the chloroplast genome was performed using GetOrganelle. Paired-end Illumina whole genome sequencing reads were used as input for the assembly. The chloroplast genome was specifically targeted using the -F embplant_pt option, which is adapted for embryophyte plastid genomes.

GetOrganelle assembled the chloroplast genome through an iterative graph based approach using multiple k-mer sizes (21, 45, 65, 85, and 105). Smaller k-mers, such as 21, are better at detecting overlaps in low coverage or error-prone regions, while larger k-mers, such as 85 and 105, help resolve repetitive regions and produce more accurate and continuous assemblies. By combining several k-mer sizes, the assembler can improve both assembly completeness and contiguity. A maximum extension round value of 15 (-R 15) was used to improve assembly completeness. Increasing this value allows GetOrganelle to iteratively extend and refine the assembly graph more thoroughly, which can improve the recovery of complete circular chloroplast genomes, especially in regions with uneven coverage or complex repeatsThe resulting assembly graph and output sequences were written to the chloroplast assembly output directory for downstream analysis and visualization.

<img src="https://github.com/Linafina100/GenomeAnalysis/blob/main/figures/ChloroplastPlot.jpg" width="600">
Figure 2. 

