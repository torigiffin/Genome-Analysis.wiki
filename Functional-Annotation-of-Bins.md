**Functional Annotation of Bins**

The created bins are run against a database to annotate any known genes. 'Hypothetical genes' are also annotated.

Program: Prokka

**Questions**
* What types of features are detected by the software? Which ones are more reliable a priori?
     * CDS, CRISPRs, rRNAs, and tRNAs are detected by Prokka. CDS or Coding DNA Sequences are most reliable a priori because protein coding sequences are under strong selective pressure to retain functionality. Thus, I used CDS sequences to continue downstream processing in HTSeq. 
* How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
     * The number of features detected in each bin are listed below. I detected a majority of CDS features with many 'hypothetical protein' features found as well. It is not possible that I have detected the same number of features as the authors. First, I have only analyzed a small subset of data used in the paper, so by sheer volume, my number of detected features will be smaller. I also have 49 bins which is much more than the authors determined from their data.
* Why is it more difficult to do the functional annotation in eukaryotic genomes?
     * There are few genes in eukaryotic genomes compared to genome size so there are long sections in between genes. Also, there is the problem of introns, where genes can be interrupted in the middle of the sequence. 
* How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
     * There are many genes annotated as 'hypothetical proteins.' This is assigned to genes who have not been assigned to CDS, CRISPRs, rRNAs, or tRNAs. They are genes that appear to be proteins, but we do not yet know their functions as they do not exist in the database. You could potentially tackle this problem by BLASTing the sequence and comparing the function to proteins of similar sequence. 
* How can you evaluate the quality of the obtained functional annotation?
     * The first place you should look is at the Prokka statistics. Although further analysis is required, you will have an immediate reference point to see if your annotation "looks" normal. You should then compare your annotation results to reference databases to see if the annotated sequences match current reference genomes and sequences. Further, you can compare the annotated sequences to those of known biology--do closely related species have the same or similar genes? This is more likely to be useful in our project as metagenomics often deals with novel genomes--there is often no reference to compare to. Gene Ontology can also be extremely helpful. Over or underrepresented functional categories in the annotated genes can be identified and used to help identify if you have a well annotated genome. 
* How comparable are the results obtained from two different structural annotation
softwares?
     * You can compare the results obtained from two different structural annotation softwares; however, there are likely to be differences. The reference genome used, annotation methods included, and algorithmic usage of such methods all effect annotation results. In addition to the parameters that could be changed within a given annotation software. If you are comparing the results from two softwares it is helpful to read the manuals of both to understand where differences stem from. 

**Results**
Bin | tRNAs | rRNAs | CRISPRs | CDS | Hypothetical Proteins
-- | -- | -- | -- | -- | --
1 | 2 | 0 | 0 | 237 | 94
2 | 24 | 0 | 0 | 1367 | 601
3 | 11 | 0 | 0 | 488 | 312
4 | 18 | 1 | 0 | 278 | 164
5 | 15 | 1 | 0 | 602 | 371
6 | 4 | 0 | 0 | 327 | 99
7 | 12 | 0 | 0 | 1088 | 492
8 | 5 | 0 | 0 | 652 | 446
9 | 20 | 0 | 0 | 1456 | 702
10 | 15 | 0 | 0 | 720 | 273
11 | 15 | 0 | 0 | 975 | 448
12 | 10 | 0 | 0 | 1230 | 673
13 | 28 | 0 | 0 | 1445 | 586
14 | 44 | 0 | 0 | 2568 | 1203
15 | 27 | 0 | 0 | 1350 | 692
16 | 28 | 1 | 0 | 2120 | 1331
17 | 6 | 0 | 0 | 792 | 446
18 | 3 | 0 | 0 | 507 | 206
19 | 35 | 0 | 0 | 2287 | 881
20 | 22 | 0 | 0 | 1441 | 609
21 | 4 | 0 | 0 | 369 | 137
22 | 25 | 0 | 0 | 1076 | 436
23 | 44 | 1 | 0 | 1636 | 782
24 | 20 | 0 | 0 | 578 | 367
25 | 24 | 1 | 0 | 1140 | 506
26 | 42 | 0 | 2 | 2581 | 1229
27 | 32 | 1 | 0 | 1628 | 588
28 | 3 | 1 | 0 | 287 | 180
29 | 19 | 0 | 0 | 1534 | 553
30 | 15 | 0 | 0 | 1880 | 874
31 | 24 | 1 | 0 | 1951 | 1002
32 | 1 | 0 | 0 | 278 | 178
33 | 8 | 0 | 0 | 353 | 156
34 | 19 | 0 | 0 | 1330 | 841
35 | 4 | 0 | 0 | 586 | 403
36 | 23 | 1 | 0 | 571 | 344
37 | 15 | 0 | 0 | 659 | 450
38 | 13 | 0 | 0 | 679 | 270
39 | 0 | 0 | 0 | 272 | 162
40 | 10 | 0 | 0 | 662 | 438
41 | 12 | 1 | 0 | 750 | 467
42 | 31 | 1 | 0 | 1280 | 452
43 | 38 | 1 | 0 | 2432 | 931
44 | 49 | 2 | 0 | 2837 | 1582
45 | 10 | 0 | 0 | 575 | 364
46 | 14 | 0 | 0 | 493 | 138
47 | 2 | 0 | 0 | 361 | 138
48 | 6 | 0 | 0 | 1454 | 555
49 | 38 | 1 | 0 | 1894 | 869

The number of CDS detected is encouraging. It would be beneficial to due further analysis into what types of genes were annotated and what their function is. 



