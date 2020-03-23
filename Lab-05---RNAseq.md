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

Read the documentation from this link to find the general syntax of tophat. Note that <argument> denotes mandatory arguments to the program.  

For the first mandatory argument: <genome_index_base> , use: /mnt/scratch/AppliedGenomics/RNAseq-yeast/DB/Saccharomyces_cerevisiae.R64-1-1.dna.toplevel
This is an indexed database of the yeast reference genome. It is fairly similar to the database that you have build in a previous lab to use BLAST (except that this one is for tophat, not BLAST...).

The second mandatory argument is the file containing the RNAseq reads.  
  
Note that tophat can take several sequencing reads and even several pairs of reads (in the case of paired-end data). Here, we are working with only a single sequencing read file.
  

The only option you will need to use here is the location of the directory in which TopHat will write all of its output. Direct this output to a folder named "**tophat-XVI**" somewhere in your home directory (for example, it could be in a sub-folder named "Lab-05").

Before using tophat, you will need to load the corresponding module with: `module load tophat2`

YIL053W
YJR150C

