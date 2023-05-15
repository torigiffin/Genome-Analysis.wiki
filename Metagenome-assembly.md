**Metagenome assembly**

DNA from the two sample sites were co-assembled into one contig.

**DNA Assembly**

Program: Megahit 

* What information can you get from the plots and reports given by the assembler (if you get any)?
     * 
* What intermediate steps generate informative output about the assembly?
     * You can view the intermediate contig files which show you information about which size k-mer is most effective for your analysis. 
* How many contigs do you expect? How many do you obtain?
     * I obtained 453,770 contigs. 
* What is the difference between a ‘contig’ and a ‘unitig’?
     * Contig: A contig is a continuous sequence assembled from several reads so that there is no gaps.
     * Unitig: A unitig is a specific type of contig with high confidence. It is fully consistent with the data in reads, overlaps, and mate constraints. Contigs often contain many unitigs.
* What is the difference between a ‘contig’ and a ‘scaffold’?
     * A scaffold is an assembled portion of the genome consisting of contigs which are chained together. It is similar to a contig where it assembles smaller portions of sequences together, but a scaffold is on a larger scale than contigs. 
* What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
     * K-mers are a nucleotide sequence of a certain length. For example, a nucleotide sequence of two would be k=2. What k-mer you should use depends on the length of your reads. A general guide to follow is that a k-mer should be ~2/3 the length of your reads. 
     * Small k-mers result in many short sequences. This is helpful as it has an extremely high sensitivity; however, if the k-mer is too small you could have many unrelated sequences. A large k-mer will result in longer sequences, but you can sacrifice the sensitivity that comes with a small k-mer. Thus, finding the right k-mer is a balance between the two. One often tests out multiple k-mers and then chooses the best one. In my analysis, I tested k-mers of size 59, 79, and 99.


**DNA Assembly Evaluation**

Program: QUAST

* What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
     * N50: the contig length such that using equal or longer contigs sum up to 50% of the bases in the assembly
     * N90: 
* How does your assembly compare with the reference assembly? What can have caused the differences?
     * Less than 1% of my genome aligned to the reference assembly. Metagenomes are unique in that they contain sequences for many different organisms. My assembly probably contains different sequences than the reference genome because different organisms were sequenced. 
* Why do you think your assembly is better/worse than the public one?
     * I don't think my assembly is neccesarily better or worse than the public one. The low genome-fraction would indicate mine is worse than the public assembly, but because of its metagenome status I do not rely to heavily on this statistic. 
* When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected?
     * Metagenomes are created from many genomes collected in a single environment sample. It is not entirely surprising if few contigs map back to the reference genome because it could be your metagenome has different individual genomes than the reference genome. In this case only the contigs in both the reference and your metagenome would map. 
* Does that mean your assembly is bad? Why?
     * This does not necessarily mean your assembly is bad because your metagenome could actually be different than the reference rather than there being an assembly or sequencing error. 