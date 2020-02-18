In this lab, we will have a closer look at the genome assembly that you obtained in the previous lab. To ensure that everyone works on the exact same file, copy the file **/mnt/home/jfgout/AppliedGenomics/GenomeAssembly/assembly_with_pacbio.fna** into your home directory.

**Question 1:** What is the file extension ".fna" used for? How about the file extension ".faa"?  
Hint: do a google search of "fna vs faa".

## Identifying the organism that was sequenced.

Our first objective is to identify the mystery organism which was sequenced in the previous lab. While the assembly size might already give you an idea of what type of organism we are dealing with, you will now use the sequence itself to obtain a precise identification.

Use the command "head" to extract a small portion of the assembly and search for organisms with a similar sequence on the NCBI BLAST: [https://blast.ncbi.nlm.nih.gov/](https://blast.ncbi.nlm.nih.gov/)

**Question 2:** Which flavor of BLAST will you be using to perform this task?

**Question 3:** Based on the result of the BLAST query, can you make any inference regarding the organism that was sequenced?

## Identifying genes in the assembly.

### Local BLAST database building

We will now identify the location of genes in the assembly. The first step consists in "transforming" the assembly into a database from which any sequence can be extracted (for example if you want to extract sequence covering positions 8,000 to 9,000 of scaffold "NODE_1") and against which BLAST queries can be executed.

This is done with the command "**makeblastdb**" . You can create a custom database from a multi-FASTA file of sequences with this minimal command:

`makeblastdb –in mydb.fsa –dbtype nucl –parse_seqids`

"makeblastdb" is available with: module load blast/2.8.1

You can read a more detailed documentation at [https://www.ncbi.nlm.nih.gov/books/NBK279688/](https://www.ncbi.nlm.nih.gov/books/NBK279688/).

After you have created the local database, list the files present in the folder containing the assembly.   **Question 4:** What do you notice?

### Extracting a specific region of the genome.

Annotating all the genes present in a genome assembly requires the use of complex pipelines. Here, we will focus on small regions or specific genes to illustrate the important principles behind gene annotation.
Let's start by extracting the region from 38750 to 40150 of the second scaffold.

Use the command "**grep**" to find the exact name of the second scaffold from the assembly fasta file. Then, use the blastdbcmd command to extract the relevant region into a file that you will name "sequence-01.fna".
See help on using blastdbcmd here: [https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.blastdbcmd_application_opti/](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.blastdbcmd_application_opti/)

