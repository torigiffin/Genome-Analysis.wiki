**Project Plan**

**Aim:**
Assemble genomes of becterioplankton using metagenomics and asses the metabolic activity of the data collected in *Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico “dead zone”* by Thrash et al. 

| Analysis | Program | Output | Expected Run Time | Expected Deadline | Completed
| ---         |     ---      |          --- |     ---      | ---      | ---      |
| Reads Quality Control | FastQC    | .html |   ~15 min    | April 7th    | Yes    |
| RNA Trimming   | Trimmomatic   | fastq |   ~30 min    | April 7th    | Yes    |
| DNA Assembly   | Megahit  | <ul><li>./megahit_out with output directory</li><li>.contigs.fa with contigs</li></ul>  | ~6 h     | April 7th   | Yes |
| Assembly Evaluation   | QUAST  | <ul><li>.txt</li><li>.pdf</li></ul>  | ~ 45 min    | April 14th   | Yes |
| DNA Alignment  | BWA    | .sam | ~ 4-6 h    | April 21st    | Yes |
| Binning | Metabat  |  .fasta for each bin | <30 min    | April 21st    | Yes |
| Binning Evaluation  | CheckM |  output report | ~2 h    | April 21st   | Yes |
| RNA Alignment  | BWA    | .sam | ~ 4-6 h    | April 21st    | Yes |
| Annotation   | Prokka  | <ul><li>GFF file with annotations</li><li>GenBank file with sequences</li></ul> | ~ 1 h   | April 28th    |  Yes |
| Phylogenetic Placement   | PhyloPhlan |  <ul><li>top SGBs</li><li>closest SGB, GGB, FGB</li><li>reference genomes, and "all vs. all" matrix of all pairwise Mash distances</li></ul>  | ~6 h  | April 28th    |
| Expression Analysis   | HTseq  |  .txt with read count table   | ~6 h    | April 28th   | Yes |
| Extra Analysis: Abundance of Organisms | BWA | .sam | ~ 4-6 h | May 12th |. 


**Data Management System**
<pre>
├── genome_analyses
    ├── 01_reads_quality_control  
    │   ├── fastqc_scripts_slurms 
    │       └── fastqc_DNA_script
    │       └── fastqc_RNA_script
    │   ├── fastqc_DNA_results
    │       └── SRR4342129_1.paired.trimmed_fastqc.html
    │       └── SRR4342129_1.paired.trimmed_fastqc.zip
    │   ├── fastqc_RNA_pre_trim_results
    │       └── fastqc_report.html 
    ├── 02_RNA_trimming
    │   ├── trimmomatic_software  
    │       └── trimmomatic_software_file  
    │   ├── trimmed_RNA
    │       └── 
    ├── 03_DNA_assembly
    │   ├── megahit_software  
    │       └── megahit_software_file 
    │   ├── megahit_output
    │       └── directory./megahit_out 
    │       └── contigs.contigs.fa
    ├── 04_assembly_evaluation
    │   ├── quast_software  
    │       └── quast_software_file  
    │   ├── quast_output
    │       └── quast_output_file.txt
    │       └── quast_output_file.pdf
    ├── 05_alignment
    │   ├── bwa_software  
    │       └── bwa_software_file  
    │   ├── bwa_output
    │       └── bwa_output_file.sam
    ├── 06_binning
    │   ├── metabat_software  
    │       └── metabat_software_file 
    │   ├── metabat_output
    │       └── metabat_bin1.fasta 
    │       └── metabat_bin2.fasta 
    ├── 07_binning_evaluation
    │   ├── checkM_software  
    │       └── checkM_software_file  
    ├── 08_annotation
    │   ├── prokka_software  
    │       └── prokka_software_file  
    │   ├── prokka_output
    │       └── prokka_gff_file
    │       └── prokka_gbk_file
    ├── 09_phylogenetic_placement
    │   ├── phylophlan_software  
    │       └── phylophlan_software_file  
    │   ├── phylophlan_output
    │       └── phylophlan_output_file
    ├── 10_expression_analysis
    │   ├── htseq_software  
    │       └── htseq_software_file  
    │   ├── htseq_output
    │       └── htseq_output_file.txt
├── code
    ├── 01_reads_quality_control.sh   
    ├── 02_RNA_trimming.sh
    ├── 03_DNA_assembly.sh
    ├── 04_assembly_evaluation.sh
    ├── 05_alignment.sh
    ├── 06_binning.sh
    ├── 07_binning_evaluation.sh
    ├── 08_annotation.sh
    ├── 09_phylogenetic_placement.sh
    ├── 10_expression_analysis.sh
├── data
</pre>



