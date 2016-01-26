##FastQC
__code__
```bash
$ ~/FastQC/fastqc *.fastq
$ for zip in *.zip > do > unzip $zip > done
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results/fastqc$ cat */summary.txt > fastqcsummaries.txt

```
[FastQC results summary document](https://drive.google.com/open?id=0B2H2-Cr1Gk4IVmRwRlJKNVZMS1E)

[FastQC html files](https://drive.google.com/open?id=0B2H2-Cr1Gk4IbC1mcmNQcDF6YTQ)



##Trimmomatic
__code__
```javascript
java -jar /home/matt/sw/trinityrnaseq_r20131110/trinity-plugins/Trimmomatic-0.30/trimmomatic-0.30.jar PE -phred64 /home/matt/Desktop/fastq/120920_SN650_0288_AC13J4ACXX_lane6_CD010_GAGTGG_1.fastq /home/matt/Desktop/fastq/120920_SN650_0288_AC13J4ACXX_lane6_CD010_GAGTGG_2.CLC-modified.fastq /home/matt/Desktop/fastq/CD010_1_output_forward_paired.fq /home/matt/Desktop/fastq/CD010_1_output_forward_unpaired.fq /home/matt/Desktop/fastq/CD010_3_output_reverse_paired.fq /home/matt/Desktop/fastq/CD010_3_output_reverse_unpaired.fq  LEADING:3 TRAILING:3 HEADCROP:10 SLIDINGWINDOW:4:15 MINLEN:50
```

##Trinity
````
matt@matt-VirtualBox:/media/sf_vmdata/Ai/data$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --seqType fq --JM 120G --left /media/sf_vmdata/Ai/data/allforward.fq --right /media/sf_vmdata/Ai/data/allreverse.fq --output /media/sf_vmdata/Ai/results/trinityoutput/
````

resolved errors: "Error, cannot find path to bowtie () or bowtie-build (), which is now needed as part of Chrysalis' read scaffolding step.  If you should choose to not run bowtie, include the --no_bowtie in your Trinity command." 
typed 'bowtie' in command line and was prompted to install it with sudo command.  This installed bowtie and Trinity command above was run again successfully. 