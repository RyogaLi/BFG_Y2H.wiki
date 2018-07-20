### About sam files ###

Sample header: run with `--no-sq` to not include the `@SQ`

```
@HD	VN:1.0	SO:unsorted
@SQ	SN:1dn	LN:63
@SQ	SN:2dn	LN:63
@SQ	SN:3dn	LN:63
```

Sample read:

```
'NS500310:165:H7T5HBGX3:1:11101:26156:1042', '0', '1487dn', '1', '255', '63M13S', '*', '0', '0', 'CTCCANGGTTAGGCAGATGCCAATACGAAGAAATTGACACGAAACAATCGCACTATCCCGCTGATAACTTCGTATA', 'A/AAA#/AEEAEEEEEA/E/AE//E//A//EEEEEEE<<A//EAE/E<E/EEEEE/AAEEAEEEE/AAAEEE6EEE', 'AS:i:118', 'XN:i:0', 'XM:i:2', 'XO:i:0', 'XG:i:0', 'NM:i:2', 'MD:Z:5G16T40', 'YT:Z:UU'
```

Useful flags:
```
1 The read is one of a pair
2 The alignment is one end of a proper paired-end alignment
4 The read has no reported alignments
8 The read is one of a pair and has no reported alignments
16 The alignment is to the reverse reference strand
32 The other mate in the paired-end alignment is aligned to the reverse reference strand
64 The read is mate 1 in a pair
128 The read is mate 2 in a pair
```

**`MAPQ` score**

log10 of (1 - probability of correctly mapping some random read) * -10

> MAPQ: MAPping Quality. It equals −10 log10 Pr{mapping position is wrong}, rounded to the nearest integer. A value 255 indicates that the mapping quality is not available.


### SAMTOOLS ###

**Converting SAM directly to a sorted BAM file**

Like many Unix tools, SAMTools is able to read directly from a stream i.e. stdout.

`samtools view -bS file.sam | samtools sort - file_sorted`

**Creating a BAM index file**

`samtools index test_sorted.bam test_sorted.bai`

**Filtering out unmapped reads in BAM files**

`samtools view -h -F 4 blah.bam > blah_only_mapped.sam`

`samtools view -h -F 4 -b blah.bam > blah_only_mapped.bam`

**Simple stats using SAMTools flagstat**

The flagstat command provides simple statistics on a BAM file. Here I downloaded a BAM file from the 1000 genome project: ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data/NA06984/alignment/NA06984.chrom20.ILLUMINA.bwa.CEU.low_coverage.20111114.bam

`samtools flagstat NA06984.chrom20.ILLUMINA.bwa.CEU.low_coverage.20111114.bam`


#### Application to our sam files (with examples) ####

1. For each sam file, we first convert it to a sorted BAM file: 

    `samtools view -bS yAD1DB4_GFP_high_R1_AD_BC.sam > yAD1DB4_GFP_high_R1_AD_BC.bam`
2. Sort the bam file

    `samtools sort yAD1DB4_GFP_high_R1_AD_BC.bam yAD1DB4_GFP_high_R1_AD_BC_sorted`
3. Get stats

    `samtools flagstat yAD1DB4_GFP_high_R1_AD_BC_sorted.bam`
4. Filter out unmapped reads, get stats

    `samtools view -h -F 4 -b yAD1DB4_GFP_high_R1_AD_BC_sorted.bam > yAD1DB4_GFP_high_R1_AD_BC_sorted_filtered.bam`

    `samtools flagstat yAD1DB4_GFP_high_R1_AD_BC_sorted_filtered.bam`
