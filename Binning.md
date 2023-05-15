**Binning**

**Binning**

Program: Metabat
* Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?
* Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.
* Do the numbers add up? Is this expected? What does it mean?

**Binning Evaluation**

Program: CheckM
* How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?
     * CheckM estimates completeness of genomes and contamination by using collocated sets of genes within a phylogenetic lineage. All the genes are ubiquitous and single copy. CheckM then compares the genomes to the sets of genes, seeing if genes all genes are covered or if they are outside this set of genes. 
* What is the difference between the estimates of “contamination” and “heterogeneity”?
     *
* How precise are the taxonomic ID’s you initially got?
* Is it useful to have a rough ID of your assembled genome? Why?