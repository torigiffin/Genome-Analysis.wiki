**Preprocessing**

A quality check was ran on both the RNA and DNA. The RNA was then trimmed and quality checked again. 

**Quality check**

Program: FastQC
* What is the structure of a FASTQ file?
     * A FASTQ file has four line-separated fields per sequence:
          * Field 1: starts with '@' and is followed by a sequence identifier and an optional description such as a FASTA title line
          * Field 2: raw sequence letters
          * Field 3: starts with '+' and is optionally followed by the same sequence identifier and any description again
          * Field 4: corresponds to Field 2 with a quality value for each letter in the sequence, must have the same number of symbols as letters in the sequence
     * An example FASTQ structure is shown below
```
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65
```
* How is the quality of the data stored in the FASTQ files? How are paired reads identified?
     * The quality of the data is stored in Field 4, each symbol represents a different quality type
     * Paired reads can be identified by either '/1' (forward strand) or '/2' (reverse strand) at the end of the sequence ID in Field 1
* How is the quality of your data?
     * The DNA data quality is very good
     * The RNA data quality is not acceptable and needs to be trimmed then quality checked again
* What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
     * h

**Trimming**

Program: Trimmomatic
* How many reads have been discarded after trimming?
* How can this affect your future analyses and results?
* How is the quality of your data after trimming?
* What do the LEADING, TRAILING and SLIDINGWINDOW options do?