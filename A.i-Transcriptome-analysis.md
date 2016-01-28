##codes that worked at least a little
##FastQC
*26Jan2016*

```bash
$ ~/FastQC/fastqc *.fastq
$ for zip in *.zip > do > unzip $zip > done
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results/fastqc$ cat */summary.txt > fastqcsummaries.txt

```
[FastQC results summary document](https://drive.google.com/open?id=0B2H2-Cr1Gk4IVmRwRlJKNVZMS1E)

[FastQC html files](https://drive.google.com/open?id=0B2H2-Cr1Gk4IbC1mcmNQcDF6YTQ)


***


##Trimmomatic
*2015*

```javascript
java -jar /home/matt/sw/trinityrnaseq_r20131110/trinity-plugins/Trimmomatic-0.30/trimmomatic-0.30.jar PE -phred64 /home/matt/Desktop/fastq/120920_SN650_0288_AC13J4ACXX_lane6_CD010_GAGTGG_1.fastq /home/matt/Desktop/fastq/120920_SN650_0288_AC13J4ACXX_lane6_CD010_GAGTGG_2.CLC-modified.fastq /home/matt/Desktop/fastq/CD010_1_output_forward_paired.fq /home/matt/Desktop/fastq/CD010_1_output_forward_unpaired.fq /home/matt/Desktop/fastq/CD010_3_output_reverse_paired.fq /home/matt/Desktop/fastq/CD010_3_output_reverse_unpaired.fq  LEADING:3 TRAILING:3 HEADCROP:10 SLIDINGWINDOW:4:15 MINLEN:50
```

##Trinity
*27Jan2016*
````
matt@matt-VirtualBox:/media/sf_vmdata/Ai/data$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --seqType fq --JM 120G --left /media/sf_vmdata/Ai/data/allforward.fq --right /media/sf_vmdata/Ai/data/allreverse.fq --output /media/sf_vmdata/Ai/results/trinityoutput/
````

resolved errors: "Error, cannot find path to bowtie () or bowtie-build (), which is now needed as part of Chrysalis' read scaffolding step.  If you should choose to not run bowtie, include the --no_bowtie in your Trinity command." 
typed 'bowtie' in command line and was prompted to install it with sudo command.  This installed bowtie and Trinity command above was run again successfully. 

####Error when running inchworm through trinity:
````
Wednesday, January 27, 2016: 10:30:48	CMD: /home/matt/sw/trinityrnaseq_r20140717/Inchworm/bin/inchworm --kmers jellyfish.kmers.fa --run_inchworm -K 25 -L 25 --monitor 1  --DS  --keep_tmp_files  --num_threads 2  --PARALLEL_IWORM  > /media/sf_vmdata/Ai/results/trinityoutput/inchworm.K25.L25.DS.fa.tmp
Kmer length set to: 25
Min assembly length set to: 25
Monitor turned on, set to: 1
-retaining tmp files
double stranded mode set
setting number of threads to: 2
-setting parallel iworm mode.
-reading Kmer occurences...

[805M] Kmers parsed.     Killed
Error, cmd: /home/matt/sw/trinityrnaseq_r20140717/Inchworm/bin/inchworm --kmers jellyfish.kmers.fa --run_inchworm -K 25 -L 25 --monitor 1  --DS  --keep_tmp_files  --num_threads 2  --PARALLEL_IWORM  > /media/sf_vmdata/Ai/results/trinityoutput/inchworm.K25.L25.DS.fa.tmp died with ret 35072 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1990.
````

#### retrying trinity on controls only (CD001 and CD002) smaller data set to see if massive file size is the issue:
*28Jan2016*
````
mkdir /media/sf_vmdata/Ai/results/trintyoutput_controlsonly
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --seqType fq --JM 200G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````