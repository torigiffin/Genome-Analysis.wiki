**Expression Analysis of Bins**

The number of annotated genes which mapped to bins during RNA mapping are counted. The counts are specified per gene, so you can extrapolate which specific genes are highly expressed. 

Program: HTSeq

**Questions**
* What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
     * The distribution of the counts are displayed below. In any given bin, most genes are not expressed. The number of counts that indicates a gene is expressed varies between projects, between ~1-10 counts is usually used to indicate expression. For this analysis I would say 1 or 2 counts indicate expression.
* In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?
     * Sample size is very important when calculating differential expression. Because of the manner in which the samples for metagenome projects are collected, you do not know how much of each species you are obtaining and sequencing. Consequently, you cannot effectively calculate differential expression. However, you can use read counts to an extent to determine if genes are expressed or not. 

**Results**


Distribution of counts on log scale
<img width="1512" alt="Screen Shot 2023-05-17 at 9 30 10 AM" src="https://github.com/torigiffin/Genome-Analysis/assets/128710633/43d4b1dd-6792-464d-a453-f8ace7ccc04b">
There is varying expression of different genes in each bin, indicating the bins contain different genomes. It would be helpful to do future analyses to identify the gene groups to see if bacteria are aerobic or in aerobic and what metabolic pathways are present. Bins 49, 26 and 19 seem to have certain genes very highly expressed whereas bins 41 and 8 seem to have medium expression from a lot of genes. 