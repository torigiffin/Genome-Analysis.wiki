**Binning**

The assembled metagenome was put into bins with the intent that one bin contains one genome. Bins are calculated using contig coverage and tetranucleotide frequency to discern if contigs come from the same genome. 

Program: Metabat

**Questions**
* Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?
     * A tetranucleotide is a sequence of 4 nucleotides. There are 256 possible tetranucleotides (eg. AAAA, AAAC). Tetranucleotide frequency is scanning a sequence on both strands and counting how many times each tetranucleotide appears. Individual genomes have been found to have unique patterns of tetra-nucleotide frequency, so metabat uses a tetranucleotide frequency distance probability to compare each contig pair and discern if it is from the same organism or not. 
     * Contigs from the same genome are expected to have similar sequence coverage; however, sequencing techniques can affect contig coverage. Thus, Metabat calculates the abundance distance which is defined as the non-shared area of two normal distributions with given coverage mean and variance. In addition, the more contigs involved, the more weight is put on abundance distance compared to tetranucleotide frequency when creating bins. 
     * The Abundance distance probability and the tetranucleotide distance probability are then used to calculate a pairwise distance matrix which is then used to form bins. 
* Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.
     * Results can be seen below
* Do the numbers add up? Is this expected? What does it mean?
     * The numbers do not add up. The number of contigs inside the bins is far smaller than the number of contigs in the metagenome assembly. This is due to several reasons. Extremely short contigs will not be assigned to bins. In my analysis anything less than 1,500bp was not binned. 31,783 contigs were longer than 1,500bp. This greatly reduces the number of contigs that can be used. Then, only ~1/3 of the long contigs were found to be similar/different enough to create bins. 

**Binning Results**
|Bin|# of contigs|
-- | --|
|Bin 1 | 68 |
|Bin 2 | 329|
|Bin 3 | 111|
|Bin 4 | 44|
|Bin 5 | 107|
|Bin 6 | 87|
|Bin 7 | 262|
|Bin 8 | 127|
|Bin 9 | 292|
|Bin 10 | 133|
|Bin 11 | 242|
|Bin 12 | 331|
|Bin 13 | 282|
|Bin 14 | 226|
|Bin 15 | 263|
|Bin 16 | 480|
|Bin 17 | 153|
|Bin 18 | 120|
|Bin 19 | 312|
|Bin 20 | 296|
|Bin 21 | 85|
|Bin 22 | 248|
|Bin 23 | 41|
|Bin 24 | 36|
|Bin 25 | 197|
|Bin 26 | 275|
|Bin 27 | 178|
|Bin 28 | 49|
|Bin 29 | 291|
|Bin 30 | 362|
|Bin 31 | 278|
|Bin 32 | 88|
|Bin 33 | 106|
|Bin 34 | 425|
|Bin 35 | 202|
|Bin 36 | 28|
|Bin 37 | 180|
|Bin 38 | 137|
|Bin 39 | 58|
|Bin 40 | 101|
|Bin 41 | 91|
|Bin 42 | 234|
|Bin 43 | 52|
|Bin 44 | 247|
|Bin 45 | 170|
|Bin 46 | 103|
|Bin 47 | 68|
|Bin 48 | 337|
|Bin 49 | 398|
|Total | 9330 |

**Binning Evaluation**

Program: CheckM
* How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?
     * CheckM estimates completeness of genomes and contamination by using collocated sets of genes within a phylogenetic lineage. All the genes are ubiquitous and single copy. CheckM then compares the genomes to the sets of genes, seeing if genes all genes are covered or if they are outside this set of genes. 
* What is the difference between the estimates of “contamination” and “heterogeneity”?
     * Contamination is the percentage of estimated contamination of each bin. It is determined by counting the presence of multi-copy marker genes and the expected collocalization of these genes. A result of more than 100% is possible, but this indicates the contamination is from several different species. 
     * Heterogeneity is an index from 0 to 100 that indicates the proportion of the contamination that comes from one or more closely related organisms. This is determined from the number of multi-copy marker pairs which exceed a specified amino acid identity threshold. 
     * These two statistics are used to determine where the contamination comes from. 
* How precise are the taxonomic ID’s you initially got?
     * Most of the taxonomic IDs are identified by kingdom Bacteria. However, several bins are identified by phylum, class, order, and family. One bin is identified by the species algicola.
* Is it useful to have a rough ID of your assembled genome? Why?
     * It is useful because you have an idea of the organisms that make up your metagenome. 

**CheckM Results**
```
  Bin Id            Marker lineage            # genomes   # markers   # marker sets    0     1     2    3    4   5+   Completeness   Contamination   Strain heterogeneity
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  23            k__Bacteria (UID2495)            2993        147            91         1    146    0    0    0   0	 98.90            0.00               0.00
  43	   c__Gammaproteobacteria (UID4274)	 112         577           287         56   516    5    0    0   0	 98.42            0.97               0.00
  44            k__Bacteria (UID2565)            2921        142            87         3    139    0    0    0   0	 97.63            0.00               0.00
  14            k__Bacteria (UID1453)            901         171           117         7    148    16   0    0   0	 95.58            4.08              81.25
  27            k__Bacteria (UID1453)            901         171           117         10   159    2    0    0   0	 91.88            1.28               0.00
  26            k__Bacteria (UID3187)            2258        188           117         14   170    4    0    0   0	 90.50            2.56               0.00
  19             k__Bacteria (UID203)            5449        104            58         11    75    18   0    0   0	 84.48            9.09              100.00
  20            k__Bacteria (UID3187)            2258        188           117         35   146    7    0    0   0	 79.79            2.03              28.57
  31            k__Bacteria (UID2495)            2993        147            91         32   114    1    0    0   0	 79.76            0.55              100.00
  25            k__Bacteria (UID2495)            2993        147            91         38   107    2    0    0   0	 71.36            2.20              100.00
  15         p__Actinobacteria (UID1454)         732         199           116         54   140    5    0    0   0	 70.53            1.06              80.00
  22            k__Bacteria (UID2566)            525         208           136         62   112    26   8    0   0	 67.36           24.86               4.00
  49            s__algicola (UID2846)             47         571           303        167   280   100   18   3   3	 66.79           25.53               2.97
  42	   c__Gammaproteobacteria (UID4201)	 1164        275           174        109   156    9    1    0   0	 64.97            5.17              16.67
  29         p__Proteobacteria (UID3882)         1493        261           164         83   174    4    0    0   0	 64.93            1.98              25.00
  2          p__Proteobacteria (UID3214)         2231        190           119         78    81    27   3    1   0	 63.64           23.65               2.38
  9          o__Actinomycetales (UID1663)        488         310           185        106   200    4    0    0   0	 63.49            0.72              100.00
  30	   c__Gammaproteobacteria (UID4267)	 119         544           284        225   318    1    0    0   0	 62.36            0.12              100.00
  5               k__Archaea (UID2)              207         145           103         51    94    0    0    0   0	 60.23            0.00               0.00
  13            k__Bacteria (UID1453)            901         171           117         66   104    1    0    0   0	 55.07            0.85              100.00
  16            k__Bacteria (UID2565)            2921        142            87         69    70    3    0    0   0	 54.71            3.45              100.00
  11            k__Bacteria (UID3187)            2258        188           117         93    95    0    0    0   0	 54.69            0.00               0.00
  48        f__Rhodobacteraceae (UID3340)         84         568           330        292   273    3    0    0   0	 49.20            0.51              100.00
  38            k__Bacteria (UID1453)            901         171           117         93    70    7    1    0   0	 43.05            6.84               0.00
  7        c__Gammaproteobacteria (UID4444)	 263         498           228        295   190    13   0    0   0	 41.99            2.45              84.62
  12            k__Bacteria (UID1453)            901         171           117         97    73    1    0    0   0	 37.77            0.85               0.00
  24              k__Archaea (UID2)              207         149           107        104    44    1    0    0   0	 37.38            0.93               0.00
  36           p__Euryarchaeota (UID3)           148         188           125        103    85    0    0    0   0	 34.40            0.00               0.00
  34            k__Bacteria (UID2565)            2921        140            85         96    44    0    0    0   0	 33.69            0.00               0.00
  46	   c__Gammaproteobacteria (UID4201)	 1164        275           174        192    80    3    0    0   0	 33.57            1.44              33.33
  10             k__Bacteria (UID203)            5449        104            58         85    18    1    0    0   0	 30.17            1.72              100.00
  17          p__Cyanobacteria (UID2143)         129         472           368        333   139    0    0    0   0	 27.99            0.00               0.00
  3            p__Euryarchaeota (UID3)           148         188           125        118    69    1    0    0   0	 27.67            0.06              100.00
  37           p__Euryarchaeota (UID3)           148         188           125        135    53    0    0    0   0	 27.37            0.00               0.00
  47             k__Bacteria (UID203)            5449        104            58         88    14    2    0    0   0	 24.14            1.72              100.00
  41              k__Archaea (UID2)              207         145           103        115    23    7    0    0   0	 23.30            5.18              85.71
  4             k__Bacteria (UID1452)            924         151           101        117    33    1    0    0   0	 20.30            0.11               0.00
  33             k__Bacteria (UID203)            5449        104            58         89    15    0    0    0   0	 20.00            0.00               0.00
  40              k__Archaea (UID2)              207         145           103        122    20    3    0    0   0	 17.48            1.94              100.00
  28              k__Archaea (UID2)              207         145           103        123    21    1    0    0   0	 17.31            0.97               0.00
  8               k__Archaea (UID2)              207         145           103        125    18    2    0    0   0	 15.93            1.94              50.00
  21             k__Bacteria (UID203)            5449        104            58         91    13    0    0    0   0	 15.52            0.00               0.00
  18             k__Bacteria (UID203)            5449        102            58         88    14    0    0    0   0	 15.28            0.00               0.00
  45             k__Bacteria (UID203)            5449        103            57         96    7     0    0    0   0	 10.53            0.00               0.00
  1              k__Bacteria (UID203)            5449        104            58         97    7     0    0    0   0	 10.34            0.00               0.00
  35             k__Bacteria (UID203)            5449        103            57         98    5     0    0    0   0        7.02            0.00               0.00
  6                  root (UID1)                 5656         56            24         56    0     0    0    0   0        0.00            0.00               0.00
  39                 root (UID1)                 5656         56            24         56    0     0    0    0   0        0.00            0.00               0.00
  32                 root (UID1)                 5656         56            24         56    0     0    0    0   0        0.00            0.00               0.00
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
49 bins were created. They have varying marker lineages signaling that each bin contains a distinct genome. Completeness varies between bins, but analysis can continue. 