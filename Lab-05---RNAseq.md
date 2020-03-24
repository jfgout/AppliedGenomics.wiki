# Introduction.

RNAseq (RNA sequencing) is a genomics/transcriptomics technique which consists in extracting RNA molecules from cells, generating the corresponding cDNA via reverse-transcription and sequencing of the cDNA molecules (see lectures #10 and 11).

The main application of RNAseq is to quantify the expression level of genes. The number of RNAseq reads coming from a given gene is used as a proxy for its expression level (see the RPKM formula in lecture #10).

Another application of RNAseq is to identify the location of genes (and more precisely, the location of exons).

In this lab, we will use a real RNAseq dataset for both application.

# 1. Annotation of transcripts on chromosome XVI (_Saccharomyces cerevisiae_)

The folder /mnt/scratch/AppliedGenomics/RNAseq-yeast/PRJNA484406 contains a file (XVI.fastq) with RNAseq reads from chromosome XVI of _S. cerevisiae_.  

## 1.1 Read mapping

Our first goal is to **map** these reads onto the yeast genome.
The program that we will be using for this task is called **tophat**: [http://ccb.jhu.edu/software/tophat/manual.shtml#toph](http://ccb.jhu.edu/software/tophat/manual.shtml#toph)

Read the documentation from this link to find the general syntax of tophat. Note that **\<argument\>** denotes mandatory arguments to the program.  

For the first mandatory argument: <genome_index_base> , use:` /mnt/scratch/AppliedGenomics/RNAseq-yeast/DB/Saccharomyces_cerevisiae.R64-1-1.dna.toplevel`
This is an indexed database of the yeast reference genome. It is fairly similar to the database that you have build in a previous lab to use BLAST (except that this one is for tophat, not BLAST...).

The second mandatory argument is the file containing the RNAseq reads.  
  
Note that tophat can take several sequencing reads and even several pairs of reads (in the case of paired-end data) for its second argument. Here, we are working with only a single sequencing read file.
  

The only option you will need to specify here is the location of the directory in which topHat will write all of its output. Direct this output to a folder named "**tophat-XVI**" somewhere in your home directory (for example, it could be in a sub-folder named "Lab-05").

Before using tophat, you will need to load the corresponding module with: `module load tophat2`  

As with the genome assembly (see previous labs), you will need to submit the tophat command as a job using a script file and qsub. However, it is a good idea to first test the command directly in the terminal and make sure it works. If you immediately obtain an error message, modify your tophat command until you obtain an error-free command.  
  
For example, if your tophat command terminates immediately with this error message:  
`Error: Could not find Bowtie 2 index files (Saccharomyces_cerevisiae.R64-1-1.dna.toplevel.*.bt2l)`  
It indicates that the path to the first mandatory argument is erroneous.  
  
Once you have the right command line, it should take a while to go past this message:  
`Mapping left_kept_reads to genome Saccharomyces_cerevisiae.R64-1-1.dna.toplevel with Bowtie2 `
  
At this point, you can interrupt the command with `ctrl+c` and copy-paste the correct command in your script file which you then submit with qsub.  
  
Once the mapping is done, you should have several files inside the output directory, including a 19M file named `accepted_hits.bam`.  
  
The file `accepted_hits.bam` contains the mapping coordinates of each read that was mapped by tophat. Howver, this file is in a binary format, so you wont be able to explore it with the usual tools (cat, less, head, ...). For those of you curious to know how the mapping information is encoded, you can see a plain-text version of the same file here: `/mnt/scratch/AppliedGenomics/RNAseq-yeast/PRJNA484406/XVI-accepted_hits.sam`


## 1.2 Transcript annotation building

You will now use the program cufflinks ([http://cole-trapnell-lab.github.io/cufflinks/cufflinks/index.html](http://cole-trapnell-lab.github.io/cufflinks/cufflinks/index.html)) to parse the `accepted_hits.bam` file (this program is capable of working with this type of binary file).  
cufflinks will perform two actions: (1) merge each overlapping transcribed region into one transcript and (2) compute the FPKM value (see lecture #10) for each of these transcripts.  
To illustrate point (1), imagine there are overlapping reads covering positions 100 to 400 of chromosome I, then no read from position 401 to 600, then again overlapping reads from 601 to 800.  
Under this scenario, cufflinks will annotate two genes: one from 100 to 400 and the other from position 601 to 800.  
  
The only option that should be specified is the location of the directory where cufflinks will output the results.  
  
After you successfully run cufflinks, the result directory should contain a number of files, including one named `transcripts.gtf`  
You may use less (or any other command you prefer) to look at the content of this file. It should look quite familiar to you if you remember the previous lab (Genome Browsers and GFF files).  

## 1.3 Visualizing the annotation

You will now use the ensembl website to visualize the annotation (transcripts.gtf) that you have generated. To do this, you will need to transfer the transcripts.gtf file to your computer using scp (see: https://kb.iu.edu/d/agye).  
If you experience difficulties using scp, I've also uploaded the transcripts.gtf on canvas, so you can download it directly from there.  
  
Next step: go to [https://fungi.ensembl.org/Saccharomyces_cerevisiae/Location/View?r=XVI:20266-41273;db=core](https://fungi.ensembl.org/Saccharomyces_cerevisiae/Location/View?r=XVI:9763-51778;db=core) and load the transcripts.gtf file as a custom track (see previous lab).  
  
Make sure you are looking at the region: **XVI:9763-51778** and compare your custom track to the SGD track.   Question: Assuming that the SGD track is perfect, what kind of errors do you find for your custom track in this region?  
  
  
  
# 2. Gene expression level measurement.

We are now going to use RNAseq to measure gene expression level (still in _S. cerevisiae_) in two different conditions: aerobic and anaerobic growth.  
  
The data you will be using is a subset from a large dataset that was uploaded to the NCBI SRA (Short Read Archive) public database: https://www.ncbi.nlm.nih.gov/sra?linkname=bioproject_sra_all&from_uid=484406  
You can also read the publication that resulted form this analysis here (optional, although reading the abstract would be a good idea...): https://www.g3journal.org/content/8/12/3881  
  
You will find 4 RNAseq Illumina fastq files in `/mnt/scratch/AppliedGenomics/RNAseq-yeast/PRJNA484406`:  
  
`SRX4506363.fastq --> aerobic condition, replicate #1  `
`SRX4506364.fastq --> aerobic condition, replicate #2  `
`SRX4506365.fastq --> anaerobic condition, replicate #1  `
`SRX4506366.fastq --> anaerobic condition, replicate #2  `


YIL053W
YJR150C

