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
     * Untrimmed SRR4342137: 1,304,686
     * Trimmed Paired SRR4342137: 879,453
                 * Discarded: 425,233
     * Untrimmed SRR4342139: 1,213,040
     * Trimmed Paired SRR4342139: 724,229
                 * Discarded: 488,811
* How can this affect your future analyses and results?
     * The quality of future analyses will improve as there will be less interferences from bad sequencing or adapters
* How is the quality of your data after trimming?
     * The quality of the RNA is much better after trimming
* What do the LEADING, TRAILING and SLIDINGWINDOW options do?
     * LEADING: Cuts off bases off the start of a read, if they are below a set threshold quality
     * TRAILING: Cuts bases off the end of a read, if they are below a set threshold quality
     * SLIDINGWINDOW: Performs a sliding window approach; starts scanning at the 5' end of the sequence and clips the read once the average quality within the window falls below a set threshold