**Functional Annotation of Bins**

Program: Prokka
* What types of features are detected by the software? Which ones are more reliable a priori?
     * CDS, CRISPRs, rRNAs, and tRNAs
* How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
* Why is it more difficult to do the functional annotation in eukaryotic genomes?
     * There are few genes in eukaryotic genomes compared to genome size so there are long sections in between genes. Also, there is the problem of introns, where genes can be interrupted in the middle of the sequence. 
* How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
     * There are 
* How can you evaluate the quality of the obtained functional annotation?
     * The first place you should look is at the Prokka statistics. Although further analysis is required, you will have an immediate reference point to see if your annotation "looks" normal. You should then compare your annotation results to reference databases to see if the annotated sequences match current reference genomes and sequences. Further, you can compare the annotated sequences to those of known biology--do closely related species have the same or similar genes? This is more likely to be useful in our project as metagenomics often deals with novel genomes--there is often no reference to compare to. Gene Ontology can also be extremely helpful. Over or underrepresented functional categories in the annotated genes can be identified and used to help identify if you have a well annotated genome. 
* How comparable are the results obtained from two different structural annotation
softwares?
     * You can compare the results obtained from two different structural annotation softwares; however, there are likely to be differences. The reference genome used, annotation methods included, and algorithmic usage of such methods all effect annotation results. In addition to the parameters that could be changed within a given annotation software. If you are comparing the results from two softwares it is helpful to read the manuals of both to understand where differences stem from. 

Bin | tRNAs | rRNAs | CRISPRs | CDS
-- | -- | -- | -- | --
1 | 2 | 0 | 0 | 237
2 | 24 | 0 | 0 | 1367
3 | 11 | 0 | 0 | 488
4 | 18 | 1 | 0 | 278
5 | 15 | 1 | 0 | 602
6 | 4 | 0 | 0 | 327
7 | 12 | 0 | 0 | 1088
8 | 5 | 0 | 0 | 652
9 | 20 | 0 | 0 | 1456
10 | 15 | 0 | 0 | 720
11 | 15 | 0 | 0 | 975
12 | 10 | 0 | 0 | 1230
13 | 28 | 0 | 0 | 1445
14 | 44 | 0 | 0 | 2568
15 | 27 | 0 | 0 | 1350
16 | 28 | 1 | 0 | 2120
17 | 6 | 0 | 0 | 792
18 | 3 | 0 | 0 | 507
19 | 35 | 0 | 0 | 2287
20 | 22 | 0 | 0 | 1441
21 | 4 | 0 | 0 | 369
22 | 25 | 0 | 0 | 1076
23 | 44 | 1 | 0 | 1636
24 | 20 | 0 | 0 | 578
25 | 24 | 1 | 0 | 1140
26 | 42 | 0 | 2 | 2581
27 | 32 | 1 | 0 | 1628
28 | 3 | 1 | 0 | 287
29 | 19 | 0 | 0 | 1534
30 | 15 | 0 | 0 | 1880
31 | 24 | 1 | 0 | 1951
32 | 1 | 0 | 0 | 278
33 | 8 | 0 | 0 | 353
34 | 19 | 0 | 0 | 1330
35 | 4 | 0 | 0 | 586
36 | 23 | 1 | 0 | 571
37 | 15 | 0 | 0 | 659
38 | 13 | 0 | 0 | 679
39 | 0 | 0 | 0 | 272
40 | 10 | 0 | 0 | 662
41 | 12 | 1 | 0 | 750
42 | 31 | 1 | 0 | 1280
43 | 38 | 1 | 0 | 2432
44 | 49 | 2 | 0 | 2837
45 | 10 | 0 | 0 | 575
46 | 14 | 0 | 0 | 493
47 | 2 | 0 | 0 | 361
48 | 6 | 0 | 0 | 1454
49 | 38 | 1 | 0 | 1894

