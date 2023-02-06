1. Overview of available methods and approaches - Lecture
2. Novowrap - installation, setup, and options
3. GetOrganelle - installation, setup, and options
[NOVOWRAP_GetOrganelle.txt](https://github.com/NowickiLab/EPP531_004/files/10458950/NOVOWRAP_GetOrganelle.txt)

https://github.com/wpwupingwp/novowrap
PAPER: https://onlinelibrary.wiley.com/doi/10.1111/1755-0998.13410
[novowrap_paper.pdf](https://github.com/NowickiLab/EPP531_004/files/10668046/novowrap_paper.pdf)
![image](https://user-images.githubusercontent.com/61125735/217056299-8b0a5650-c840-461d-ad7b-59655b291bc7.png)


https://github.com/Kinggerm/GetOrganelle
PAPER: https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02154-5
[GetOrganelle_paper.pdf](https://github.com/NowickiLab/EPP531_004/files/10668048/GetOrganelle_paper.pdf)
![image](https://user-images.githubusercontent.com/61125735/217056402-874f7a74-0ba1-4d6a-b884-3fb3bf387e1d.png)
[Johnston_Review_2019_JHT.pptx](https://github.com/NowickiLab/EPP531_004/files/10669135/Johnston_Review_2019_JHT.pptx)

Reference based assembly in Ubuntu
#####BWA-MEM + Pilon#####
bwa-mem2 index ../cpPyc.fasta && bwa-mem2 mem -t 12 ../cpPyc.fasta.fasta ../SRR16505594_1.fastq.* ../SRR16505594_2.fastq.* > draft1.sam && samtools view --threads 12 -b -o draft1.bam -S draft1.sam && samtools sort --threads 12 draft1.bam > draft1.sorted.bam && samtools index draft1.sorted.bam && pilon -Xmx60G --genome ../cpPyc.fasta.fasta --frags draft1.sorted.bam --tracks --outdir pilonOUT 
