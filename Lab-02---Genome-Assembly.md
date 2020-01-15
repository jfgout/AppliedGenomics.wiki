
# Applied Genomics - Lab 02 - Assembling a genome


Our goal is to assemble a genome from some Illumina paired-end sequencing reads. To do so, we will be using a software named spades (http://cab.spbu.ru/software/spades/). In this lab, you will familiarize yourself with handling files and running programs on the supercomputer before finally assembling a genome!

# 1. Let's look at the data we'll be using...

The reads sequence is in these two files: /mnt/scratch/AppliedGenomics/GenomeAssembly/SRR8420302_1.fastq and /mnt/scratch/AppliedGenomics/GenomeAssembly/SRR8420302_2.fastq

Use the "tabulation" auto-completion trick as much as possible to type the following command:  
**cat /mnt/scratch/AppliedGenomics/GenomeAssembly/SRR8420302_1.fastq**

The command **cat** displays a file on the screen. However, because SRR8420302_1.fastq is a BIG file, displaying all the lines on the screen is not very convenient (and it can take a lot of time). You can interrupt the long ongoing cat command with the key combination: **ctrl+c** (yes, this means that ctrl+c will NOT work as a shortcut for "copy" in the terminal).

When looking at large text files, you can use the command **less**. Type the following command:  
**less /mnt/scratch/AppliedGenomics/GenomeAssembly/SRR8420302_1.fastq**  
and navigate through the file using the up/down arrows (as well as page up/page down and space bar). Simply type **q** to exit.

So, how big is this file? We can use the command **ls** to find out. Type the following (again, using the tabulation auto-completion as much as possible):  
**ls -l /mnt/scratch/AppliedGenomics/GenomeAssembly**  
(note, this is exactly equivalent to **ls -l /mnt/scratch/AppliedGenomics/GenomeAssembly/** - the extra slash at the end of the last folder's name is optional)

You can see that the file size is 453,920,598 octets. To display the file size in a more "human readable" unit, you can use the following:  
**ls -lh /mnt/scratch/AppliedGenomics/GenomeAssembly**  

To see all the possible usages of the **ls** command, type the following: **man less**   
**man** stands for "manual" and is the standard way to obtain help on a command in the shell.

Use the command **head** to display only the first 10 lines of a file. Read the manual page for **head** and find the correct syntax to display only the first 4 lines of the SRR8420302_1.fastq file.  

What type of information is present on the different lines that are currently displayed?

Now, display the first 8 lines of SRR8420302_1.fastq and then SRR8420302_2.fastq. Notice how paired reads share the same identifiers and are in the same order between the two files.

Use the manual to find out how to use the **wc** command to count how many lines are in the SRR8420302_1.fastq file. How many reads does this correspond to?


# 2. Getting ready to assemble the genome.

Before we can use the software Spades, you will need to type the following command:  
**module load spades/3.13.0**  
Note that if you log out and then log back in to the server, you will need to type this command again before using spades (the effect of command lasts only as long as your current session on the server - if you are curious about what this "module" command does, you can read more about it here: http://modules.sourceforge.net/ However, for the purpose of this class, you only need to remember to use this command before using spades or any over software listed under **module avail**).

