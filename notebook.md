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

#### retrying trinity on controls only (CD001 and CD002) smaller data set and adding normalization to see if massive file size is the issue:
*28Jan2016*
````
mkdir /media/sf_vmdata/Ai/results/trintyoutput_controlsonly
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 200G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````

####removed normalization because of the following error
Thursday, January 28, 2016: 11:25:06	CMD: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 29964487533  --canonical  both.fa
terminate called after throwing an instance of 'jellyfish::large_hash::array_base<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, jellyfish::large_hash::array<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, allocators::mmap> >::ErrorAllocation'
  what():  Failed to allocate 115418766840 bytes of memory
Error, cmd: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 29964487533  --canonical  both.fa died with ret 134 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1990.


####reran as

````
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 120G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````

#### error
Thursday, January 28, 2016: 11:26:46	CMD: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 17693152402  --canonical  both.fa
terminate called after throwing an instance of 'jellyfish::large_hash::array_base<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, jellyfish::large_hash::array<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, allocators::mmap> >::ErrorAllocation'
  what():  Failed to allocate 68151401864 bytes of memory
Error, cmd: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 17693152402  --canonical  both.fa died with ret 134 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1990.

####deleted all temp folders because it seemed to be using existing both.fa (??)

#### reran below.  contains normalization again - forgot to remove. will let run and see.

````
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 120G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````
####failed again - error:
Thursday, January 28, 2016: 12:11:13	CMD: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 15910263819  --canonical  both.fa
terminate called after throwing an instance of 'jellyfish::large_hash::array_base<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, jellyfish::large_hash::array<jellyfish::mer_dna_ns::mer_base_static<unsigned long, 0>, unsigned long, atomic::gcc, allocators::mmap> >::ErrorAllocation'
  what():  Failed to allocate 63641055280 bytes of memory
Error, cmd: /home/matt/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 15910263819  --canonical  both.fa died with ret 134 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1990.

#### trying again using default memory settings

````
matt@matt-VirtualBox:/media/sf_vmdata/Ai/results$ /home/matt/sw/trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 10G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````

#### progress!  got past previous sticking point.  holding my breath

#### inchworm passed. chrysalis failed.
````
###########################################################
## Running Bowtie to map fragment ends to Inchworm Contigs
## to use pairing info for Chrysalis' clustering 
###############################################################

CMD: ln -sf /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa target.fa 
ln: failed to create symbolic link ‘target.fa’: Read-only file system
COMMAND: ln -sf /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa target.fa 
Died with exit code 256
Exiting.
time(seconds)        unlimited
file(blocks)         unlimited
data(kbytes)         unlimited
stack(kbytes)        8192
coredump(blocks)     0
memory(kbytes)       unlimited
locked memory(kbytes) 64
process              325427
nofiles              1024
vmemory(kbytes)      unlimited
locks                unlimited

Error, the Chrysalis process failed:
Error, cmd: /home/matt/sw/trinityrnaseq_r20140717/Chrysalis/Chrysalis -i both.fa -iworm /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa -o /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/chrysalis -cpu 2  -min_glue 2 -min_iso_ratio 0.05 -glue_factor 0.05 -kmer_size 24 -weldmer_size 48  -min 200 -dist 500 -max_reads 200000  -sort_exec "/usr/bin/sort --parallel=2"  -sort_buffer_size 10G -max_mem_reads 10000000  -paired  -reads_for_pairs both.fa  -butterfly /home/matt/sw/trinityrnaseq_r20140717/Butterfly/Butterfly.jar  2>&1  died with ret 65280 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1990.

 at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1525.
	main::run_chrysalis('/media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchwo...', 'both.fa', 200, 500, undef, 'both.fa') called at /home/matt/sw/trinityrnaseq_r20140717/Trinity line 1335
````

#### per matt, run Trinity on Linus 3, a designated Trinity machine with additional memory
Ran into issues with folder sharing, but matt fixed it saying that when the updates were made, sharing had to be reconifgured 

### ran Trinity with all data (allforward.fq and allreverse.fq) on Linus 3
had to install bowtie first
````
gobler@linus3:~/sw$ trinityrnaseq_r20140717/Trinity --seqType fq --JM 120G --left /media/sf_vmdata/Ai/data/allforward.fq --right /media/sf_vmdata/Ai/data/allreverse.fq --output /media/sf_vmdata/Ai/results/trinityoutput/
````
did not normalize.  This is taking FOREVER

after 2 days of parsing >1000M kmers, halted run, deleted all filesand started over with normalization

````
gobler@linus3:~/sw$ trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 120G --left /media/sf_vmdata/Ai/data/allforward.fq --right /media/sf_vmdata/Ai/data/allreverse.fq --output /media/sf_vmdata/Ai/results/trinityoutput/
````

####Spent >5 days on "pruning kmers" (1.4billion kmer count
Restarting assembly on with normalliztion on controls only on linus3.  Machine was very slow to respond, so I restarted it before running the code below
````
gobler@linus3:~/sw$ trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 10G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
````

####Died with following error:
````
gobler@linus3:~/sw$  trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 10G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output /media/sf_vmdata/Ai/results/trinityoutput_controlsonly
Current settings:
time(seconds)        unlimited
file(blocks)         unlimited
data(kbytes)         unlimited
stack(kbytes)        8192
coredump(blocks)     0
memory(kbytes)       unlimited
locked memory(kbytes) 64
process              629545
nofiles              1024
vmemory(kbytes)      unlimited
locks                unlimited


Paired mode requires bowtie. Found bowtie at: /usr/bin/bowtie

 and bowtie-build at /usr/bin/bowtie-build


Found samtools at: /usr/bin/samtools

-since butterfly will eventually be run, lets test for proper execution of java
#######################################
Running Java Tests
Wednesday, February 24, 2016: 15:56:01	CMD: java -Xmx64m -jar /home/gobler/sw/trinityrnaseq_r20140717/util/support_scripts/ExitTester.jar 0
CMD finished (0 seconds)
Wednesday, February 24, 2016: 15:56:01	CMD: java -Xmx64m -jar /home/gobler/sw/trinityrnaseq_r20140717/util/support_scripts/ExitTester.jar 1
-we properly captured the java failure status, as needed.  Looking good.
Java tests succeeded.
###################################

Converting input files. (in parallel)left file exists, nothing to doright file exists, nothing to doDone converting input files.Wednesday, February 24, 2016: 15:56:02	CMD: cat left.fa right.fa > both.fa
CMD finished (45 seconds)
-------------------------------------------
----------- Jellyfish  --------------------
-- (building a k-mer catalog from reads) --
-------------------------------------------

Wednesday, February 24, 2016: 15:57:01	CMD: /home/gobler/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish count -t 2 -m 25 -s 1377378889  --canonical  both.fa
CMD finished (191 seconds)
Wednesday, February 24, 2016: 16:00:12	CMD: /home/gobler/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish dump -L 1 mer_counts.jf > jellyfish.kmers.fa
CMD finished (188 seconds)
Wednesday, February 24, 2016: 16:03:20	CMD: /home/gobler/sw/trinityrnaseq_r20140717/trinity-plugins/jellyfish/bin/jellyfish histo -t 2 -o jellyfish.kmers.fa.histo mer_counts.jf
CMD finished (18 seconds)
Wednesday, February 24, 2016: 16:03:39	CMD: touch jellyfish.1.finished
CMD finished (0 seconds)
----------------------------------------------
--------------- Inchworm ---------------------
-- (Linear contig construction from k-mers) --
----------------------------------------------

Wednesday, February 24, 2016: 16:03:39	CMD: /home/gobler/sw/trinityrnaseq_r20140717/Inchworm/bin/inchworm --kmers jellyfish.kmers.fa --run_inchworm -K 25 -L 25 --monitor 1  --DS  --keep_tmp_files  --num_threads 2  --PARALLEL_IWORM  > /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa.tmp
Kmer length set to: 25
Min assembly length set to: 25
Monitor turned on, set to: 1
-retaining tmp files
double stranded mode set
setting number of threads to: 2
-setting parallel iworm mode.
-reading Kmer occurences...
 [78M] Kmers parsed.     
 done parsing 78986543 Kmers, 78986543 added, taking 233 seconds.

TIMING KMER_DB_BUILDING 233 s.
Pruning kmers (min_kmer_count=1 min_any_entropy=0 min_ratio_non_error=0.05)
Pruned 198810 kmers from catalog.
	Pruning time: 148 seconds = 2.46667 minutes.

TIMING PRUNING 148 s.
-populating the kmer seed candidate list.
Kcounter hash size: 78986543
Processed 78787733 non-zero abundance kmers in kcounter.
-Not sorting list of kmers, given parallel mode in effect.
-beginning inchworm contig assembly.
Total kcounter hash size: 78986543 vs. sorted list size: 78787733
num threads set to: 2
Done opening file. tmp.iworm.fa.pid_2673.thread_0
Done opening file. tmp.iworm.fa.pid_2673.thread_1

	Iworm contig assembly time: 719 seconds = 11.9833 minutes.

TIMING CONTIG_BUILDING 719 s.

TIMING PROG_RUNTIME 1120 s.
CMD finished (1137 seconds)
Wednesday, February 24, 2016: 16:22:36	CMD: touch /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa.finished
CMD finished (0 seconds)
Wednesday, February 24, 2016: 16:22:36	CMD: /home/gobler/sw/trinityrnaseq_r20140717/Chrysalis/Chrysalis -i both.fa -iworm /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa -o /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/chrysalis -cpu 2  -min_glue 2 -min_iso_ratio 0.05 -glue_factor 0.05 -kmer_size 24 -weldmer_size 48  -min 200 -dist 500 -max_reads 200000  -sort_exec "/usr/bin/sort --parallel=2"  -sort_buffer_size 10G -max_mem_reads 10000000  -paired  -reads_for_pairs both.fa  -butterfly /home/gobler/sw/trinityrnaseq_r20140717/Butterfly/Butterfly.jar  2>&1 
Path to executables: /home/gobler/sw/trinityrnaseq_r20140717/Chrysalis/
-------------------
---- Chrysalis ----
-------------------

###########################################################
## Running Bowtie to map fragment ends to Inchworm Contigs
## to use pairing info for Chrysalis' clustering 
###############################################################

CMD: ln -sf /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa target.fa 
ln: failed to create symbolic link ‘target.fa’: Read-only file system
COMMAND: ln -sf /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa target.fa 
Died with exit code 256
Exiting.
time(seconds)        unlimited
file(blocks)         unlimited
data(kbytes)         unlimited
stack(kbytes)        8192
coredump(blocks)     0
memory(kbytes)       unlimited
locked memory(kbytes) 64
process              629545
nofiles              1024
vmemory(kbytes)      unlimited
locks                unlimited

Error, the Chrysalis process failed:
Error, cmd: /home/gobler/sw/trinityrnaseq_r20140717/Chrysalis/Chrysalis -i both.fa -iworm /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa -o /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/chrysalis -cpu 2  -min_glue 2 -min_iso_ratio 0.05 -glue_factor 0.05 -kmer_size 24 -weldmer_size 48  -min 200 -dist 500 -max_reads 200000  -sort_exec "/usr/bin/sort --parallel=2"  -sort_buffer_size 10G -max_mem_reads 10000000  -paired  -reads_for_pairs both.fa  -butterfly /home/gobler/sw/trinityrnaseq_r20140717/Butterfly/Butterfly.jar  2>&1  died with ret 65280 at trinityrnaseq_r20140717/Trinity line 1990.

 at trinityrnaseq_r20140717/Trinity line 1525.
	main::run_chrysalis('/media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchwo...', 'both.fa', 200, 500, undef, 'both.fa') called at trinityrnaseq_r20140717/Trinity line 1335
````

####
continuing to get error regarding making link
####
CMD: ln -sf /media/sf_vmdata/Ai/results/trinityoutput_controlsonly/inchworm.K25.L25.DS.fa target.fa 
ln: failed to create symbolic link ‘target.fa’: Read-only file system

Tried rerunning but sending all results to local folder.  This got through the "failed to create symbolic link" usually encountered at the beginning of Bowtie

````
gobler@linus3:~/sw$ trinityrnaseq_r20140717/Trinity --normalize_max_read_cov 30 --seqType fq --JM 10G --left /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq  --right /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq --output argo/results
````

Trinity was a success!!!  Woot woot.
##Trinotate
###Transdecoder 
COpied and moved Trinity.fasta file to Linus 2 machine local folder and ran as below

````
./TransDecoder.LongOrfs -t /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta 
````

***

### Blast Search Trinity Transcripts
#### downloading databases (uniprot_sprot.trinotate.pep and uniprot_uniref90.pep)
[Database instructions here](https://trinotate.github.io/#SoftwareRequired)
#### generic command
````
 -query Trinity.fasta -db uniprot_sprot.trinotate.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 > blastx.outfmt6
````
Could not seem to get blastx to work using command below.  Continually getting below error inspite of moving files, re-unzipping, etc.
````
BLAST Database error: No alias or index file found for protein database [uniprot_sprot.trinotate_v2.0.pep] in search path [/home/matt/sw/ncbi-blast-2.2.29+::]
````
###Took FOREVER to get databases to be recognized 
Finally worked by:
1. Downloading zip file of database using chrome within virtual machine. 
2. Moved zipped file (using right click function) to ncbi/db folder.
````
mv uniprot_sprot.trinotate_v2.0.pep.gz uniprot_sprot.trinotate.pep.gz
gunzip uniprot_sprot.trinotate.pep.gz
makeblastdb -in uniprot_sprot.trinotate.pep -dbtype prot
````
4. navigated to ncbi folder and ran blast command.  still had same problem... had to put in full path for database file

# search Trinity transcripts
````
matt@matt-VirtualBox:~/sw/ncbi-blast-2.2.29+$ blastx -query /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta -db /home/matt/sw/ncbi-blast-2.2.29+/db/uniprot_sprot.trinotate.pep
````
Approx 8 days run time but seemed to finish successfully.
***
###search Transcoder predicted proteins

Generic code: blastp -query transdecoder.pep -db uniprot_sprot.trinotate.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 > blastp.outfmt6

Approx 2 days run time

***
````
matt@matt-VirtualBox:~/sw/ncbi-blast-2.2.29+$ blastp -query /home/matt/sw/TransDecoder-2.0.1/Trinity.fasta.transdecoder_dir/longest_orfs.pep -db /home/matt/sw/ncbi-blast-2.2.29+/db/uniprot_sprot.trinotate.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 > blastp.outfmt6
````
***
###Run HMMscan (HMMER)
downloaded most recent version of PFAM.hmm database
[PFAM](ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release)
downloaded to "Downloads"
Right click to move to home/matt/sw/Trinotate folder
gunzip... changed name to Pfam-A.hmm Renamed old file PfamOld.hmm
Generic code: hmmscan --cpu 8 --domtblout TrinotatePFAM.out Pfam-A.hmm transdecoder.pep > pfam.log
````
matt@matt-VirtualBox:~/sw/hmmer-3.1b1-linux-intel-x86_64$  hmmscan --cpu 8 --domtblout /media/sf_vmdata/Ai/results/trinotate/TrinotatePFAM.out /home/matt/sw/Trinotate_r20140708/Pfam-A.hmm /home/matt/sw/TransDecoder-2.0.1/Trinity.fasta.transdecoder_dir/longest_orfs.pep > /media/sf_vmdata/Ai/results/trinotate/pfam.log
````

***

###Run Signal P
Generic code: signalp -f short -n signalp.out transdecoder.pep
````
matt@matt-VirtualBox:~/sw/signalp-4.1$ ./signalp -f short -n /media/sf_vmdata/Ai/restults/trinotate/signalp.out /home/matt/sw/TransDecoder-2.0.1/Trinity.fasta.transdecoder_dir/longest_orfs.pep
````
***
###Run TMHMM for transmembrane domains
Did not work... immediatley returned command prompt and resulted in tmhmm.out file of 0kB. Skipping this for now...
Generic code:  tmhmm --short < transdecoder.pep > tmhmm.out
````
matt@matt-VirtualBox:~/sw/tmhmm-2.0c/bin$ ./tmhmm --short < /home/matt/sw/TransDecoder-2.0.1/Trinity.fasta.transdecoder_dir/longest_orfs.pep > /media/sf_vmdata/Ai/results/trinotate/tmhmm.out

```
***
###rRNAmmer
did not work (see commands and error below) optional so moving on for now.
Generic code: $TRINOTATE_HOME/util/rnammer_support/RnammerTranscriptome.pl --transcriptome Trinity.fasta --path_to_rnammer /usr/bin/software/rnammer_v1.2/rnammer
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708/util/rnammer_support$ ./RnammerTranscriptome.pl --transcriptome /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta --path_to_rnammer /usr/bin/software/rnammer_v1.2/rnammer
CMD: /home/matt/sw/Trinotate_r20140708/util/rnammer_support/util/superScaffoldGenerator.pl /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta transcriptSuperScaffold 100
acc: c142388_g1_i1     

Done.

CMD: perl /usr/bin/software/rnammer_v1.2/rnammer -S euk -m tsu,lsu,ssu -gff tmp.superscaff.rnammer.gff < transcriptSuperScaffold.fasta
Can't open perl script "/usr/bin/software/rnammer_v1.2/rnammer": No such file or directory
Error, cmd: perl /usr/bin/software/rnammer_v1.2/rnammer -S euk -m tsu,lsu,ssu -gff tmp.superscaff.rnammer.gff < transcriptSuperScaffold.fasta died with ret 512 at ./RnammerTranscriptome.pl line 80.
matt@matt-VirtualBox:~/sw/Trinotate_r20140708/util/rnammer_support$ ./RnammerTranscriptome.pl --transcriptome /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta --path_to_rnammer /home/matt/sw/rnammer-1.2/rnammer
CMD: /home/matt/sw/Trinotate_r20140708/util/rnammer_support/util/superScaffoldGenerator.pl /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta transcriptSuperScaffold 100
acc: c142388_g1_i1     

Done.

CMD: perl /home/matt/sw/rnammer-1.2/rnammer -S euk -m tsu,lsu,ssu -gff tmp.superscaff.rnammer.gff < transcriptSuperScaffold.fasta

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect

FATAL: POSIX threads support is not compiled into HMMER; --cpu doesn't have any effect
CMD: /home/matt/sw/Trinotate_r20140708/util/rnammer_support/util/rnammer_supperscaffold_gff_to_indiv_transcripts.pl -R tmp.superscaff.rnammer.gff -T transcriptSuperScaffold.bed > Trinity.fasta.rnammer.gff
WARNING: No RNAMMER features are described in file: tmp.superscaff.rnammer.gff at /home/matt/sw/Trinotate_r20140708/util/rnammer_support/util/rnammer_supperscaffold_gff_to_indiv_transcripts.pl line 46.
Error, cmd: /home/matt/sw/Trinotate_r20140708/util/rnammer_support/util/rnammer_supperscaffold_gff_to_indiv_transcripts.pl -R tmp.superscaff.rnammer.gff -T transcriptSuperScaffold.bed > Trinity.fasta.rnammer.gff died with ret 65280 at ./RnammerTranscriptome.pl line 80.
````
***
###Load Transcripts and coding regions
Generic Code: $TRINITY_HOME/util/support_scripts/get_Trinity_gene_to_trans_map.pl Trinity.fasta >  Trinity.fasta.gene_trans_map

````
matt@matt-VirtualBox:~/sw/trinityrnaseq_r20140717$ ./util/support_scripts/get_Trinity_gene_to_trans_map.pl /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta > /media/sf_vmdata/Ai/results/trinotate/Trinity.fasta.gene_trans_map
````
***
###Load into sqlite database
Generic code: Trinotate Trinotate.sqlite init --gene_trans_map Trinity.fasta.gene_trans_map --transcript_fasta Trinity.fasta --transdecoder_pep transdecoder.pep
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$ ./Trinotate /media/sf_vmdata/swissTrembl.sqlite init --gene_trans_map /media/sf_vmdata/Ai/results/trinotate/Trinity.fasta.gene_trans_map --transcript_fasta /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta --transdecoder_pep /home/matt/sw/TransDecoder-2.0.1/Trinity.fasta.transdecoder_dir/longest_orfs.pep
````
***
###Load Protein Hits
Generic code: Trinotate Trinotate.sqlite LOAD_swissprot_blastp blastp.outfmt6
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$ ./Trinotate /media/sf_vmdata/swissTrembl.sqlite LOAD_swissprot_blastp /home/matt/sw/ncbi-blast-2.2.29+/blastp.outfmt6^C
````
***
###Load transcript hits
generic code: Trinotate Trinotate.sqlite LOAD_swissprot_blastx blastx.outfmt6
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$ ./Trinotate /media/sf_vmdata/swissTrembl.sqlite LOAD_swissprot_blastx /home/matt/sw/ncbi-blast-2.2.29+/blastx.outfmt6
````
***
###Load PFAM
generic code: Trinotate Trinotate.sqlite LOAD_pfam TrinotatePFAM.out
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$ ./Trinotate /media/sf_vmdata/swissTrembl.sqlite LOAD_pfam /media/sf_vmdata/Ai/results/trinotate/TrinotatePFAM.out
````
****
###Output Annotation report 
other optional parameters not loaded
generic code: Trinotate Trinotate.sqlite report [opts] > trinotate_annotation_report.xls
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$  ./Trinotate /media/sf_vmdata/swissTrembl.sqlite   report -E 0.0001 > /media/sf_vmdata/Ai/results/trinotate/trinotate_annotation_report.xls
````
No data in blastx column.  redoing blastx file. existing file is 0kb and empty
***
###blastX redo
generic: blastx -query Trinity.fasta -db uniprot_sprot.trinotate.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 > blastx.outfmt6

code used to yield 8 day empty file. looks like I never specified output. 
````
matt@matt-VirtualBox:~/sw/ncbi-blast-2.2.29+$ blastx -query /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta -db /home/matt/sw/ncbi-blast-2.2.29+/db/uniprot_sprot.trinotate.pep -num_threads 8 -max_target_seqs 1 -outfmt 6 > /media/sf_vmdata/Ai/results/trinotate/blastx.outfmt6
````
Let run and then reload into database.  Consdier renaming database to make sure nothing is leftover from last time (?)

###reloading BlastX
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$ ./Trinotate /media/sf_vmdata/swissTrembl.sqlite LOAD_swissprot_blastx /media/sf_vmdata/Ai/results/trinotate/blastx.outfmt6
````
####Generate New report
````
matt@matt-VirtualBox:~/sw/Trinotate_r20140708$  ./Trinotate /media/sf_vmdata/swissTrembl.sqlite   report -E 0.0001 > /media/sf_vmdata/Ai/results/trinotate/trinotate_annotation_report.xls
````
***
####Redoing RSEM analysis
Downloaded newest version of RSEM 1.2.29- used file extractor. 
Typed "make" in RSEM directory
Types "make ebseq"

[RSEM walk through](http://deweylab.github.io/RSEM/README.html)

####preparing reference
````
matt@matt-VirtualBox:~/sw/RSEM-1.2.29$ ./rsem-prepare-reference --bowtie2 /media/sf_vmdata/argo/CD001002Assembly/Trinity.fasta RSEMREF031516
````
###calculating expression values
repeat for each pair. Tried to direct path to save file in Ai/Results/ directory but it couldn't redirect there for some reason. Drive was running out of room... retried direction to sf_vmdata folder.
````
matt@matt-VirtualBox:~/sw/RSEM-1.2.29$ ./rsem-calculate-expression --time --bowtie2 -p 16 --paired-end /media/sf_vmdata/argo/CD001_1_output_forward_paired.fq /media/sf_vmdata/argo/CD001_3_output_reverse_paired.fq RSEMREF031516 /media/sf_vmdata/Ai/results/RSEM/CD001
````
*****
###DESeq 
3/29/2016 
While remainder of samples are running RSEM, get DESeq running.
Open R Studio on my lap top
Following [these directions](http://bioconductor.org/packages/release/bioc/html/DESeq.html)
Paste ````## try http:// if https:// URLs are not supported
source("https://bioconductor.org/biocLite.R")
biocLite("DESeq")```
Installed all updates to previously installe dpackages when prompted.
Copied and pasted "expected count" column for each sample into excel spread sheet "Master"
Saved as Tab deliminted file

