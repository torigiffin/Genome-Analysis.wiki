**Abundance of Different Organisms/Bins**
Extra Analysis

I determined the abundance of different organisms/bins by aligning the DNA samples back to each bin. RPKM (reads per kilobase per million) Normalization is normally done, but for the sake of this analysis we will consider that the more DNA that aligns to each bin, the more abundant those bins/organisms are. 

Program: BWA

**Results**
 
Bin | SRR4342129 | SRR4342133
-- | -- | --
1 | 54771 | 241235
2 | 166845 |  
3 | 152774 | 117577
4 | 7891 | 38058
5 | 216300 |  
6 | 52794 | 22409
7 | 211781 | 263890
8 | 267645 | 2414119
9 | 208360 | 495198
10 | 210841 | 329929
11 |   | 139578
12 | 68463 |  
13 |   |  
14 | 163074 |  
15 |   | 193732
16 | 480081 |  
17 | 80180 | 625540
18 | 148225 |  
19 | 283139 | 931676
20 | 61862 | 246413
21 | 85254 | 302203
22 |   |  
23 | 48783 |  
24 | 228285 |  
25 | 134999 |  
26 | 52505 |  
27 | 334144 |  
28 |   |  
29 | 127153 |  
30 | 45304 |  
31 | 38853 |  
32 | 24846 |  
33 | 39937 |  
34 |   |  
35 | 57637 |  
36 |   |  
37 | 18157 |  
38 | 252844 |  
39 |   |  
40 |   |  
41 | 408444 |  
42 |   |  
43 | 67811 |  
44 |   |  
45 |   |  
46 |   |  
47 |   |  
48 |   |  
49 |   |  

Some bins seem to be more abundant than others. For example, bin 8 is clearly highly abundant. It seems that more reads map to bins from the SRR4342133 DNA samples. It would be interesting to look at what could cause this. One possible explanation is that more known species were in this sample. When comparing to the HTSeq results it seems that those bins which had high gene expression are more abundant. This can be seen in bins 8, 19, and 41. I would like to know if this is traceable through all the bins. 

Note: Many of the files failed to produce idxstat files from which I could produce contig alignment counts. I piped the bam file directly to the idxstat analysis to save space, so unfortunately I could not rerun the idxstat analysis without rerunning bwa. Due to time constraints and processing times I was unable to rerun failed files. 