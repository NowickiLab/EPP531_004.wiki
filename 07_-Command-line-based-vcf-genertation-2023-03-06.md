###  Slides From Class [Link](https://drive.google.com/file/d/1P7lEV7Uq2Kfi2v4uxkyGsFaV-yfdXAno/view?usp=share_link)
# Softwares Needed
* BWA - [https://bio-bwa.sourceforge.net/](https://bio-bwa.sourceforge.net/)
* Samtools - [https://samtools.sourceforge.net/](https://samtools.sourceforge.net/)
* BCftools - [https://samtools.github.io/bcftools/bcftools.html](https://samtools.github.io/bcftools/bcftools.html)
* Trimmomatic - [http://www.usadellab.org/cms/?page=trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)

# Step 1: Fetch Input files from NCBI
Download SRR files from NCBI
```
mkdir 1_raw_data
cd 1_raw_data

spack load sratoolkit
fasterq-dump --split-files SRR13015848

cd ..
```

# Step 2: Quality Assessment
Analyze quality of your input sequences and adapter content
```
mkdir 2_fastqc_raw_data 
cd 2_fastqc_raw_data

spack load fastqc
mkdir results
fastqc -t 6 -o results ../1_raw_data/SRR13015848*.fastq

spack load py-multiqc
multiqc .

cd ..
```
# Step 3: Trimming Raw Data
Trimming can be done with [Skewer](https://github.com/relipmoc/skewer) as well. Here, we use trimmomatic.
```
mkdir 3_Trim_Data 
cd 3_Trim_Data

trimmomatic PE ../1_raw_data/SRR13015848_1.fastq ../1_raw_data/SRR13015848_2.fastq \
            SRR13015848_1.trim.fastq SRR13015848_1un.trim.fastq \
            SRR13015848_2.trim.fastq SRR13015848_2un.trim.fastq \
            SLIDINGWINDOW:4:20 MINLEN:25 ILLUMINACLIP:NexteraPE-PE.fa:2:40:15
cd ..
```

# Step 4: Reference Based Mapping
```
mkdir 4_Mapping
cd 4_Mapping
spack load bwa
```
Index the Cucumber genome
```
bwa index ChineseLong_genome_v3.fa
```
Mapping Reads
```
bwa mem -t 5 ChineseLong_genome_v3.fa ../3_Trim_Data/SRR13015848_1.trim.fastq ../3_Trim_Data/SRR13015848_2.trim.fastq > SRR13015848.sam

cd ..
```

# Step 5: Convert SAM to BAM
```
mkdir 5_SAM_2_BAM
cd 5_SAM_2_BAM

spack load /r67soln

samtools view -S -b SRR13015848.sam > SRR13015848.bam
samtools sort -o SRR13015848_sorted.bam SRR13015848.bam
samtools index SRR13015848_sorted.bam
```

## Generate stats on the bam file -
```
samtools flagstat SRR13015848_sorted.bam > SRR13015848_sorted.stats
```
What % of reads are mapped in your sample?

So,
```
spack load bc%gcc@8.4.1
# number of reads in pair1 and pair2 files
echo $(cat <trimmed_pair1.fastq> | wc -l)/2 | bc
# divide this number with the number provided by flagstat, that will be your % mapped reads

cd ..
```

# Step 6: Generate Variant Likelihood
```
mkdir 6_BCF
cd 6_BCF

samtools mpileup -g -f ChineseLong_genome_v3.fa  ../5_SAM_2_BAM/SRR13015848_sorted.bam > SRR13015848_sorted.bam.raw.bcf

cd ..
```

# Step 7: Generate VCF file
```
mkdir 7_VCF
cd 7_VCF

bcftools call -O b -vc ../6_BCF/SRR13015848_sorted.bam.raw.bcf > SRR13015848_sorted.bam.var.bcf

bcftools view SRR13015848_sorted.bam.var.bcf | vcfutils.pl varFilter > SRR13015848_sorted.bam.final.vcf
```
Generated Downstream VCF file can be used for any downstream analysis.

# Other Resources
* VCFtools - [https://www.ddocent.com/filtering/](https://www.ddocent.com/filtering/)
* PGD Spider - [http://www.cmpg.unibe.ch/software/PGDSpider/](http://www.cmpg.unibe.ch/software/PGDSpider/)
* Downstream Analysis - [VCF analysis in R](https://grunwaldlab.github.io/Population_Genetics_in_R/gbs_analysis.html)
* Automate Variant Calling: [Datacarpentery](https://datacarpentry.org/wrangling-genomics/05-automation/)

