**Basic phylogenetic placement of bins (Taxonomic ID)**

The annotated bins are run against a database to identify their most likely taxonomic ID. A tree is also created to visualize and understand relations within the metagenome. 

Program: PhyloPhlan

**Questions**
* How precise are the taxonomic IDs you got?
     * I received the following taxonomic IDs from phylophlan. All 49 bins received the same top 10 closest related IDs. They are specific to species. 
* How could you improve them?
     * All of the suggested species are within 1% mash distance suggesting they are relatively good guesses and that taxonomic IDs are closely related to the bins. However, all bins received the same taxonomic IDs and these IDs are not closely related to each other. The results of this analysis indicate that all bins are exactly the same. This does not align with our previous results where CheckM, HTSeq, and Prokka indicate that the bins are different. You could improve this by running the analysis again with an updated database or with another taxomic identification software. I would not feel comfortable moving forward to further processes with these taxonomic IDs.
* What are the implications of erroneous IDs to the analyses?
     * Any erroneous IDs assigned to the genomes would effect downstream analysis. Our understanding of the species present in the northern Gulf of Mexico "dead zone" would be wrong and any biological interpretation drawn from that would be misguided.

**Results**
```
kSGB_15850:Species:k__Bacteria\|p__Actinobacteria\|c__Actinobacteria\|o__Corynebacteriales\|f__Nocardiaceae\|g__Nocardia\|s__Nocardia_salmonicida\|t__SGB15850:1.0 
kSGB_32490:Species:k__Bacteria\|p__Proteobacteria\|c__Gammaproteobacteria\|o__Chromatiales\|f__Ectothiorhodospiraceae\|g__Arhodomonas\|s__Arhodomonas_aquaeolei\|t__SGB32490:1.0 
uSGB_39757:Other:k__Bacteria\|p__Candidatus_Saccharibacteria\|c__CFGB7365\|o__OFGB7365\|f__FGB7365\|g__GGB27469\|s__GGB27469_SGB39757\|t__SGB39757:1.0 
uSGB_37530:Other:k__Bacteria\|p__Firmicutes\|c__CFGB8350\|o__OFGB8350\|f__FGB8350\|g__GGB25565\|s__GGB25565_SGB37530\|t__SGB37530:1.0 
uSGB_67386:Other:k__Bacteria\|p__Proteobacteria\|c__CFGB31956\|o__OFGB31956\|f__FGB31956\|g__GGB48885\|s__GGB48885_SGB67386\|t__SGB67386:1.0 
uSGB_55349:Other:k__Bacteria\|p__Proteobacteria\|c__CFGB14808\|o__OFGB14808\|f__FGB14808\|g__GGB40848\|s__GGB40848_SGB55349\|t__SGB55349:1.0 
uSGB_48859:Other:k__Bacteria\|p__Firmicutes\|c__CFGB13280\|o__OFGB13280\|f__FGB13280\|g__GGB36983\|s__GGB36983_SGB48859\|t__SGB48859:1.0
kSGB_7852:Species:k__Bacteria\|p__Firmicutes\|c__Bacilli\|o__Bacillales\|f__Staphylococcaceae\|g__Staphylococcus\|s__Staphylococcus_aureus\|t__SGB7852:1.0 
uSGB_47524:Family:k__Bacteria\|p__Proteobacteria\|c__Alphaproteobacteria\|o__Rhodobacterales\|f__Rhodobacteraceae\|g__GGB40334\|s__GGB40334_SGB47524\|t__SGB47524:1.0 
uSGB_8608:Family:k__Bacteria\|p__Candidatus_Melainabacteria\|c__Candidatus_Melainabacteria_unclassified\|o__Candidatus_Gastranaerophilales\|f__Candidatus_Gastranaerophilales_unclassified\|g__GGB5988\|s__GGB5988_SGB8608\|t__SGB8608:1.0
```
<img width="431" alt="Screen Shot 2023-05-17 at 9 39 14 AM" src="https://github.com/torigiffin/Genome-Analysis/assets/128710633/f2c1804d-2e59-4c61-8bfa-9df6d0b7cfd8">

These phylogenetic results do not seem real. Previous analyses indicate that bins contained different genetic content, but these results suggest all bins contain the same species. Even more, the top 10 suggested species are not closely related. From this I would conclude that each bin contains several distantly related bacterioplankton. I would investigate more into these results before continuing any analyses with the taxonomic IDs given by phylophlan.