## Hi-C Scaffolding

Hi-C based scaffolding was performed to improve the contiguity of the polished chromosome 3 assembly. The polished assembly generated after Pilon correction was used as the reference genome. Hi-C paired-end reads were aligned to the assembly using BWA with the -5SP option. This treats every read completely independently, does not assume mates are physically close to each other, and if a read is split, always to prioritize the 5' end. This improves the handling of chimeric read pairs originating from chromatin interactions. The alignment output was converted to BAM format using SAMtools.

To prepare the alignments for scaffolding, the BAM file was processed using SAMtools by sorting reads by name, fixing mate pair information, coordinate sorting, and removing duplicate reads with markdup -r. This filtering step reduces technical artifacts originating from PCR amplification and improves the reliability of long-range interaction signals. The filtered Hi-C alignments were then used by YaHS to scaffold the polished assembly. YaHS uses Hi-C contact frequencies between contigs to infer their relative order and orientation, thereby producing larger scaffolded sequences representing chromosome-scale genome structure.

Hi-C scaffolding improved the contiguity of the chromosome 3 assembly (Table 1). The number of contigs decreased from 60 to 41, while the largest contig increased from 2.93 Mbp to 9.18 Mbp. The total assembly length remained nearly unchanged at ~17.2 Mbp, indicating that existing contigs were mainly reorganized and connected rather than new sequence being added.

Assembly statistics also improved substantially after scaffolding. The N50 increased from 1.73 Mbp to 9.18 Mbp, and the L50 decreased from 4 to 1. Similar improvements were observed for the N90 and auN values. A small number of gaps were introduced during scaffolding, resulting in 11.62 N’s per 100 kbp in the scaffolded assembly.

The cumulative length plot (Figure X) shows that the Hi-C scaffolded assembly reaches the total genome length using fewer and larger sequences compared to the polished assembly.

The improved assembly statistics demonstrate that Hi-C data successfully linked fragmented contigs into larger scaffold structures. The large increase in N50 and reduction in contig number suggest improved long-range assembly continuity and chromosome-scale organization.

The small number of introduced N’s is expected during scaffolding, as gaps are inserted where contigs can be linked by Hi-C interactions but the exact intervening sequence is unknown. Despite these gaps, the scaffolded assembly is likely a more accurate representation of the chromosome structure than the fragmented assembly alone.