Walk through of yAD1DB4 analysis. 

**Merge the fastq files so that we have three samples (6 files) in total: (include read counts for each file)**
  * yAD1DB4_presort
  * yAD1DB4_GFP_high
  * yAD1DB4_GFP_low

**Build a reference fasta file for the alignment (if needed)**
  * The reference fasta is based on `20180627_byORFeome_DB_AA.xlsx` and `20180627_byORFeome_AD.xlsx`
  * Required col: `Locus, Group, DnTag_Sequence, UpTag_Sequence`
  * Link to reference (on guru): `/home/rothlab/rli/02_dev/08_bfg_y2h/ref/`

**Align the fastq file to reference fasta (bowtie2)**
  * Command `./sge.sh /home/rothlab/rli/01_ngsdata/180709_merged_yAD1DB4/ /home/rothlab/rli/02_dev/08_bfg_y2h/test_output/`
  * Alignment results (sam files) are on GURU: 
  * `/home/rothlab/rli/02_dev/08_bfg_y2h/test_output` (yAD1DB4 - aligned to fasta file that contains all the reads)
  * `/home/rothlab/rli/02_dev/08_bfg_y2h/ds_prs_rrs_output` (PRS/RRS)

**From the `.sam` file, count barcodes** ...
  * We need to specify number of barcodes in AD and DB: in this case, we have a dn tag matrix and a up tag matrix
  * Count each pair of dn-dn and up-up in the sam file (R1 and R2)
  
  **Stats**
  * Up and dn tag correlation of each sample

**Calculate scores**
  * [Detail math](https://docs.google.com/document/d/13O2FvB5GukAwVMqmAu72o3Ep_F11GKx3I9pYEYrlX9k/edit?usp=sharing)
