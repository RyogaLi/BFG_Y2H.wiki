Walk through of yAD1DB4 analysis. 

0. Merge the fastq files so that we have three samples (6 files) in total: (include read counts for each file)
    * yAD1DB4_presort
    * yAD1DB4_GFP_high
    * yAD1DB4_GFP_low

1. Build a reference fasta file for the alignment 
    * The reference fasta is based on `20180627_byORFeome_DB_AA.xlsx` and `20180627_byORFeome_AD.xlsx`
    * Required col: "Locus, Group, DnTag_Sequence, UpTag_Sequence"
    * Link to reference (on guru):

2. Align the fastq file to reference fasta (bowtie2)


3. From the `.sam` file, count barcodes