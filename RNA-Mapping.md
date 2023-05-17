**RNA Mapping**

RNA reads are mapped to the created bins. 

Program: BWA

**Questions**

* What percentage of your reads map back to your contigs? Why do you think that is?
     * A very low percentage of reads mapped back to the bins, ~1% for each bin. I believe this is due to the nature of a metagenomics project where there are many different types of bacteria present. Any given RNA sequence is probably not from the genome/bin it is trying to map to, so the numbers are likely to be much lower than in a traditional single-genome project.
* What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
     * There are several reasons why reads may not map properly. An incomplete or inaccurate reference genome can cause gaps or mismatches in the genome sequence, resulting in missed maps. Introns and non-coding regions can also cause mRNA to not properly map to genes. Both are naturally occurring in the genome but can sever genes into fragments, making mapping extremely difficult. This varies greatly in prokaryotic cells where there are no introns and nearly all of the genome contains genes, so non-coding regions are not a problem.
* What percentage of reads map to genes?
     * On average, less than 0.05% of reads mapped to genes.
* How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
     * Many more genes did not map to genes than those that did. Because we are working with metagenomics, reads that do not map could be from a novel genome that was not present in high enough quantities to create a genome/bin.
* What do you interpret from your read coverage differences across the genome?
     * Some bins have much higher read coverage than others. You can interpret higher read coverage to mean that certain bins are more abundant than others. Also, the regions were genes are mapped could indicate that certain metabolic pathways are more apparent than in other bins. This analysis would have to include HTSeq and Prokka results to see which genes and their respective pathways are more apparent in each bin. You could also look to see if there is differential gene expression, where certain genes are highly or lowly expressed. However, there does not seem to be enough reads mapped to do differential expression analysis on this data. 

**Results**


SRR4342137
Bin | Total reads | Reads mapped | % Mapped | Reads mapped to genes | Reads not mapped to genes | % Mapped to genes
-- | -- | -- | -- | -- | -- | --
Bin 1 | 1758906 | 1759 | 0.10 | 581 | 878538 | 0.03
Bin 2 | 1758908 | 7168 | 0.41 | 1990 | 875767 | 0.11
Bin 3 | 1758906 | 2270 | 0.13 | 740 | 878276 | 0.04
Bin 4 | 1758906 | 8526 | 0.48 | 34 | 873834 | 0.00
Bin 5 | 1758911 | 25156 | 1.43 | 7835 | 865915 | 0.45
Bin 6 | 1758906 | 3930 | 0.22 |   |   |  
Bin 7 | 1758907 | 3819 | 0.22 | 264 | 877422 | 0.02
Bin 8 | 1758907 | 11006 | 0.63 | 3287 | 873300 | 0.19
Bin 9 | 1758908 | 4768 | 0.27 | 510 | 876719 | 0.03
Bin 10 | 1758907 | 7859 | 0.45 | 1971 | 875429 | 0.11
Bin 11 | 1758909 | 1937 | 0.11 | 518 | 878446 | 0.03
Bin 12 | 1758906 | 946 | 0.05 | 181 | 878954 | 0.01
Bin 13 | 1758910 | 2568 | 0.15 | 691 | 878144 | 0.04
Bin 14 | 1758906 | 5002 | 0.28 | 411 | 876567 | 0.02
Bin 15 | 1758906 | 5679 | 0.32 | 246 | 876149 | 0.01
Bin 16 | 1758907 | 3514 | 0.20 | 413 | 877579 | 0.02
Bin 17 | 1758906 | 3088 | 0.18 | 712 | 877765 | 0.04
Bin 18 | 1758908 | 71000 | 4.04 | 969 | 843784 | 0.06
Bin 19 | 1758909 | 5193 | 0.30 | 1256 | 876691 | 0.07
Bin 20 | 1758912 | 4821 | 0.27 | 1085 | 876962 | 0.06
Bin 21 | 1758906 | 542 | 0.03 | 152 | 879172 | 0.01
Bin 22 | 1758908 | 17850 | 1.01 | 3634 | 869969 | 0.21
Bin 23 | 1758911 | 17602 | 1.00 | 1010 | 869250 | 0.06
Bin 24 | 1758907 | 3553 | 0.20 | 945 | 877637 | 0.05
Bin 25 | 1758909 | 14037 | 0.80 | 1373 | 870834 | 0.08
Bin 26 | 1758911 | 6389 | 0.36 | 1546 | 876193 | 0.09
Bin 27 | 1758996 | 27649 | 1.57 | 1813 | 863964 | 0.10
Bin 28 | 1758925 | 9928 | 0.56 | 3676 | 874214 | 0.21
Bin 29 | 1758911 | 3518 | 0.20 | 519 | 877574 | 0.03
Bin 30 | 1758906 | 2839 | 0.16 | 176 | 877931 | 0.01
Bin 31 | 1758907 | 22981 | 1.31 | 782 | 866570 | 0.04
Bin 32 | 1758906 | 47 | 0.00 | 10 | 879427 | 0.00
Bin 33 | 1758909 | 2539 | 0.14 | 752 | 878167 | 0.04
Bin 34 | 1758908 | 3736 | 0.21 | 517 | 877511 | 0.03
Bin 35 | 1758906 | 1992 | 0.11 | 593 | 878152 | 0.03
Bin 36 | 1758907 | 2490 | 0.14 | 593 | 878152 | 0.03
Bin 37 | 1758906 | 359 | 0.02 | 39 | 879262 | 0.00
Bin 38 | 1758908 | 12257 | 0.70 | 4363 | 873140 | 0.25
Bin 39 | 1758906 | 3026 | 0.17 | 714 | 877484 | 0.04
Bin 40 | 1759054 | 15596 | 0.89 | 4584 | 871247 | 0.26
Bin 41 | 1758936 | 26557 | 1.51 | 7628 | 865705 | 0.43
Bin 42 | 1758910 | 52526 | 2.99 | 2010 | 851579 | 0.11
Bin 43 | 1758907 | 17284 | 0.98 | 349 | 868793 | 0.02
Bin 44 | 1758913 | 6580 | 0.37 | 595 | 875937 | 0.03
Bin 45 | 1758906 | 1718 | 0.10 | 120 | 878540 | 0.01
Bin 46 | 1758906 | 7260 | 0.41 | 2381 | 875689 | 0.14
Bin 47 | 1758906 | 751 | 0.04 | 185 | 879054 | 0.01
Bin 48 | 1758912 | 4682 | 0.27 | 1249 | 877004 | 0.07
Bin 49 | 1758909 | 16644 | 0.95 | 4097 | 870815 | 0.23

SRR4342139
Bin | Total reads | Reads mapped | % Mapped | Reads mapped to genes | Reads not mapped to genes | % Mapped to genes
-- | -- | -- | -- | -- | -- | --
Bin 1 | 1448458 | 311 | 0.02 | 87 | 724059 | 0.01
Bin 2 | 1448458 | 4034 | 0.28 | 1262 | 722147 | 0.09
Bin 3 | 1448458 | 1322 | 0.09 | 378 | 723515 | 0.03
Bin 4 | 1448458 | 859 | 0.06 | 29 | 723691 | 0.00
Bin 5 | 1448461 | 27229 | 1.88 | 9822 | 709707 | 0.68
Bin 6 | 1448458 | 1217 | 0.08 |   |   |  
Bin 7 | 1448458 | 1533 | 0.11 | 318 | 723414 | 0.02
Bin 8 | 1448468 | 38156 | 2.63 | 13087 | 703477 | 0.90
Bin 9 | 1448458 | 4315 | 0.30 | 522 | 721959 | 0.04
Bin 10 | 1448461 | 4636 | 0.32 | 1421 | 721877 | 0.10
Bin 11 | 1448458 | 2566 | 0.18 | 763 | 722899 | 0.05
Bin 12 | 1448458 | 930 | 0.06 | 218 | 723736 | 0.02
Bin 13 | 1448462 | 664 | 0.05 | 143 | 723887 | 0.01
Bin 14 | 1448458 | 2328 | 0.16 | 525 | 722983 | 0.04
Bin 15 | 1448458 | 1444 | 0.10 | 252 | 723423 | 0.02
Bin 16 | 1448459 | 2198 | 0.15 | 406 | 723075 | 0.03
Bin 17 | 1448458 | 880 | 0.06 | 199 | 723759 | 0.01
Bin 18 | 1448458 | 25011 | 1.73 | 859 | 711656 | 0.06
Bin 19 | 1448460 | 9217 | 0.64 | 3082 | 719497 | 0.21
Bin 20 | 1448466 | 9356 | 0.65 | 3069 | 719459 | 0.21
Bin 21 | 1448458 | 943 | 0.07 | 268 | 723750 | 0.02
Bin 22 | 1448460 | 9598 | 0.66 | 2972 | 719318 | 0.21
Bin 23 | 1448459 | 9281 | 0.64 | 2733 | 719367 | 0.19
Bin 24 | 1448459 | 3274 | 0.23 | 1134 | 722579 | 0.08
Bin 25 | 1448460 | 7728 | 0.53 | 2274 | 720200 | 0.16
Bin 26 | 1448487 | 16393 | 1.13 | 5670 | 715921 | 0.39
Bin 27 | 1448467 | 4020 | 0.28 | 906 | 722101 | 0.06
Bin 28 | 1448499 | 19175 | 1.32 | 7562 | 714408 | 0.52
Bin 29 | 1448458 | 2637 | 0.18 | 667 | 722838 | 0.05
Bin 30 | 1448458 | 1618 | 0.11 | 263 | 723389 | 0.02
Bin 31 | 1448460 | 4707 | 0.32 | 1010 | 721748 | 0.07
Bin 32 | 1448458 | 8 | 0.00 | 1 | 724222 | 0.00
Bin 33 | 1448458 | 1025 | 0.07 | 279 | 723708 | 0.02
Bin 34 | 1448458 | 1281 | 0.09 | 258 | 723572 | 0.02
Bin 35 | 1448458 | 270 | 0.02 | 22 | 724086 | 0.00
Bin 36 | 1448458 | 3039 | 0.21 | 1176 | 722687 | 0.08
Bin 37 | 1448460 | 859 | 0.06 | 106 | 723797 | 0.01
Bin 38 | 1448458 | 2458 | 0.17 | 716 | 722938 | 0.05
Bin 39 | 1448459 | 5924 | 0.41 | 1718 | 720400 | 0.12
Bin 40 | 1449411 | 51064 | 3.52 | 15600 | 698111 | 1.08
Bin 41 | 1448648 | 55894 | 3.86 | 16838 | 695639 | 1.16
Bin 42 | 1448458 | 20166 | 1.39 | 1773 | 713944 | 0.12
Bin 43 | 1448459 | 7506 | 0.52 | 1724 | 720272 | 0.12
Bin 44 | 1448463 | 2442 | 0.17 | 400 | 722938 | 0.03
Bin 45 | 1448458 | 836 | 0.06 | 111 | 723786 | 0.01
Bin 46 | 1448458 | 2379 | 0.16 | 690 | 723001 | 0.05
Bin 47 | 1448458 | 1171 | 0.08 | 302 | 723629 | 0.02
Bin 48 | 1448458 | 2284 | 0.16 | 700 | 723041 | 0.05
Bin 49 | 1448460 | 9794 | 0.68 | 2769 | 719225 | 0.19

Mapping results are in line with what is expected for metagenome analysis. We can start to see here which bins are better mapped. This is an early indication of which bins might be more abundant.

Note: Bin 6 did not run through HTSeq, so I could not get the number of reads that mapped/did not map to genes. I am not positive as to why this happened, but I believe if I was apple to remap the bam file, reannoatate the bin, and run through HTSeq again I would get results as all other bins worked. Unfortunately, there was not enough time to rerun this analysis.



