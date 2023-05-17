**Functional Annotation of Bins**

Program: Prokka
* What types of features are detected by the software? Which ones are more reliable a priori?
     * CDS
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