In this lab, we will have a closer look at the genome assembly that you obtained in the previous lab. To ensure that everyone works on the exact same file, copy the file /mnt/home/jfgout/AppliedGenomics/GenomeAssembly/assembly_with_pacbio.fna into your home directory.

Question 1: What is the file extension ".fna" used for? How about the file extension ".faa"? Hint: do a google search of "fna vs faa".

## Identifying the organism that was sequenced.

Our first objective is to identify the mystery organism which was sequenced in the previous lab. While the assembly size might already give you an idea of what type of organism we are dealing with, you will now use the sequence itself to obtain a precise identification.

Use the command "head" to extract a small portion of the assembly and search for organisms with a similar sequence on the NCBI BLAST: [https://blast.ncbi.nlm.nih.gov/](https://blast.ncbi.nlm.nih.gov/)

Question 2: Which flavor of BLAST will you be using to perform this task?

Question 3: Based on the result of the BLAST query, can make any inference regarding the organism that was sequenced?

## Identifying genes in the assembly.

We will now identify the location of genes in the assembly. The first step consists in "transforming" the assembly into a database from which any sequence can be extracted (for example if you want to extract sequence covering positions 8,000 to 9,000 of scaffold "NODE_1") and against which BLAST queries can be executed.

This is done with the command "makeblastdb" 
Read the documentation at [https://www.ncbi.nlm.nih.gov/books/NBK279688/](https://www.ncbi.nlm.nih.gov/books/NBK279688/) and find the command which will create a blast database from the assembly fasta file.
"makeblastdb" is available with: module load blast/2.8.1



