# From raw Illumina reads to phylogenetic inference
  
This document contains a detailed workflow for processing Illumina reads from sequence capture libraries, using the scripts from this github repository. The workflow is split into separate steps. Each step uses a different script, which is always listed in _italics_ at the beginning of the respective section. For dependency and version-issues, it is strongly recommendable to use the [anaconda environment] (https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda-2.3.0-Linux-x86_64.sh) for running these scripts, which contains the correct versions of all implemented commands, python packages, etc.  
  
Please make sure to set the conda folder as your default directory. You can do this by editing the .bashrc file in your home directory. To do this, follow the steps below:  
  
1. Enter your home directory:  
`cd ~`  
2. open the (hidden) .bashrc file:  
`nano .bashrc`  
3. Silence the following two line by adding a # in front of them:  
     `#export PATH="/usr/local/bin:/usr/local/jar:$PATH:/usr/local/bin"`  
     `#export CONDA_DEFAULT_ENV=/usr/local/`  
4. Add the following two lines to the .bashrc file and save the changes. Make sure to give the correct path to the anaconda repository as it is set up on your machine/cluster. The below command is specific for the computer-cluster Albiorix at Gothenburg University in Sweden:  
     `export PATH="/usr/local/anaconda/bin:/usr/local/anaconda/jar:$PATH:/usr/local/bin"`  
     `export CONDA_DEFAULT_ENV=/usr/local/anaconda`  
5. To exit the nano test-editor press CTRL+X, then press "Y" in order to save changes and hit ENTER to confirm.  
  
Important Note:  
Within this work-process you will be generating big amounts of data (>100GB per 48 samples). Please make sure you have enough free data storage available or check with your cluster-administrator where to perform this workflow.  

## 1. File preparation and inspection
First you need to unzip all of your Illumina fastq read files. In order to do so, copy all zipped fastq-files into one folder and run the following command from within that fastq-file containing folder:  
`gunzip *.gz`  
After all of your files are unzipped (the .gz at the end of the filename should now have disappeared), you can check the number of reads in each file with this command (run from within fastq-folder):  
`grep -c '^+$' *.fastq`  
We found that a read-count of at least 200,000 reads per file is preferable but even files with between 100,000 and 150,000 reads may yield some useful results. You will be able in the next step to select a read-count threshold for files you want to process further.  
## 2. Trimming and filtering
_clean_reads.py_  
  
  
#### Trimmomatic  
Within this step we clean our read data from adapter contamination and apply a quality filter to our read-data. Thereby we ensure to only process clean reads of sufficient quality.  
For this purpose this pipeline implements Trimmomatic, which needs to be pre-installed in order to run this script. You need to tell the script where Trimmomatic is installed on your local machine or the computer-cluster you are using for this operation. The common path for trimmomatic in the anaconda environment is the following:  
`/usr/local/anaconda/jar/trimmomatic.jar`  
This path is set as the default for the the script _clean_reads.py_. If the path alters from that default, you can set it by adding the flag `--trimmomatic` to the command, followed by the path to the Trimmomatic executable.  
  
  
#### Config file  
In order to perform the adapter trimming, you will need to provide the adapter sequences that were used during library preparation and a list of all sample IDs and their respective barcode sequences. You will have to put all of that information into a config file which you will feed the script in this step.  
The config file is a simple text file that contains the following sections:  
  
##### General set-up
[adapters]  
In this section you give the full sequence of the two Illumina adapters (i7 and i5) and mark the position where the sample-specific barcode is inserted with an asterisk [*].  
[names]  
This section contains a separate line for each sample that you want to process. Each line contains the ID of the sample as it is referred to in the fastq-filename followed by a colon [:] and then the delimiter which follows the sample ID in the fastq-filename (in most cases that is underscore [_]).  
[barcodes]  
In the third and last section you provide each samples barcodes, each barcode in a new line. Each line contains the information in which adapter (i7 or i5) the barcode has to be inserted, followed by a minus [-] and the sample ID, then a colon [:] and the respective barcode. In other words: adapter-sampleID:barcodesequence.  
This layout works for both, single and double indexed libraries.  
  
##### Example
This is an example for a config file for two samples (A11 and A12) for a double indexed library:  
  
[adapters]  
i7:GATCGGAAGAGCACACGTCTGAACTCCAGTCAC\*ATCTCGTATGCCGTCTTCTGCTTG  
i5:AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT\*GTGTAGATCTCGGTGGTCGCCGTATCATT  
[names]  
A11:_  
A12:_  
[barcodes]  
i5-A11:CGACACTT  
i5-A12:ACCGACAA  
i7-A11:AGCGTGTA  
i7-A12:AACGCCTT  

#### Run the script
You can check the available options/flags by calling the help-function for the script:  
`python2.7 clean_reads.py --h`  
  
Part of the screen output of the help function shows you the correct syntax for this script:  
`usage: clean_reads.py [-h] --input INPUT --config CONFIG --output OUTPUT [--read_min READ_MIN] [--index {single,double}] [--trimmomatic TRIMMOMATIC]`  
  
The flags in square brackets are optional additions to the command, all other flags are mandatory.  
  
Now, run the script and make sure that you give the correct path to the input-folder (`--input`) and the config file (`--config`). If required add the trimmomatic path with the `--trimmomatic` flag (see paragraph above) and the desired read-threshold (`--read-min`). If you are using double-indexed reads you will need to specify that in the command by setting the `--index` flag to `double`. The default setting is single-indexed (`--index single`).  

##### Example:
`python2.7 clean_reads.py --input path/to/fastq-folder/ --config path/to/config.txt --output path/to/cleaned-reads-folder --read-min 150000 --index double --trimmomatic /installation/path/of/trimmomatic.jar`  

## 3. Assembly
_assemble_reads.py_  
  
  
#### Trinity
This pipeline implements Trinity for the assembly of contigs. Trinity is a commonly used, free assembly-software and has proven to be a good and reliable tool. It is very time-intensive (in comparison to other, commercial software such as CLC) but it can be parallelized over multiple cores. Check the Trinity installation path on your machine/cluster and add the complete path to the command with the `--trinity` flag. The default path that is otherwise assumed by the script is `/usr/local/bin/Trinity.pl`.

#### Run the script
As before, you can check the basic syntax of the script by typing:  
`python2.7 assemble_reads.py --h`  
  
Which will return:  
`usage: assemble_reads.py [-h] --input INPUT --output OUTPUT [--trinity TRINITY] [--contig_length CONTIG_LENGTH] [--cores CORES]`  
  
The script needs the cleaned reads from the previous step as input. You can move the folder, containing the cleaned reads for all samples, where you want it, but don't change anything in the file structure within that folder, not even the names of the files/subfolders. The input folder needs to contain a separate subfolder for each sample, named in this manner `sampleID_clean`, which contains at least the cleaned forward read file (`sampleID_*_READ1.fastq`) and the cleaned backward read file (`sampleID_*_READ2.fastq`). But if you used the _clean\_reads.py_ script described above, on your data, you don't have to bother with the file-/folder-structure at all, you will be able to just give the path to the cleaned-reads-folder as input for the assembly.  
  
Otherwise you just have to name an output folder using the `--output` flag, and make sure that you give the script the correct path to Trinity.pl. You can choose a minimum contig length with the `--contig_length` flag. The default is 200 but you will have to decide what the best minimum for your data is (dependent on the length of the shortest loci that you tried to capture). In some cases you might want to choose an even lower threshold as e.g. 100, if you try to capture very short exons. You can parallelize Trinity over multiple computational cores, using the `--cores` flag.     
##### Example:
`python2.7 assemble_reads.py --input path/to/cleaned-reads-folder --output path/to/contig-folder --trinity /installation/path/of/Trinity.pl --contig_length 100 --cores 12`  
  
## 4. Finding Target Contigs  
_find_target_contigs.py_  
  
  
Now we need to figure out, which of the randomly assembled contigs from the previous step represent the target loci. The target loci are those genomic regions, which the capture-probes were designed for, and that were (hopefully) selectively amplified during the library preparation. Therefore we first need to dig out the probe-order-file which should be in fasta format. Alternatively you can also create a new fasta file containing all loci that you are potentially interested in. Having the reference fasta-file ready, and the folder containing the assembled contigs for all samples at hand, we can start blasting the reference sequences against our contig-file database. The following script does exactly that.  
  
#### Run the script
Let's first check the available options:  
  
`python2.7 find_target_contigs.py --h`  
  
This results in the following screen output:  
`usage: match_contigs_to_reference1.3.py [-h] --contigs CONTIGS --reference
                                        REFERENCE --output OUTPUT
                                        [--verbosity {INFO,WARN,CRITICAL}]
                                        [--log-path LOG_PATH]
                                        [--min-coverage MIN_COVERAGE]
                                        [--min-identity MIN_IDENTITY]
                                        [--dupefile DUPEFILE] [--regex REGEX]
                                        [--keep-duplicates KEEP_DUPLICATES]
                                        [--sqlite3 SQLITE3]`  
  
Here a little explanation of all the possible options:

**--contigs**: The directory containing the assembled contigs, organized in sample-specific subfolders.  
  
**--reference**: The fasta-file containing the reference sequences (probe-order-file).  
  
**--output**: The directory in which to store the resulting SQL database and LASTZ files.  
  
**--verbosity**: The logging level to use. You can choose between {INFO,WARN,CRITICAL}.  
  
**--log-path**: The path to a directory to store log-files.  
  
**--min-coverage**: The minimum percent coverage required for a match between contig and reference locus sequence [default=80].  
  
**--min-identity**: The minimum percent identity required for a match between contig and reference locus sequence [default=80].  
  
**--dupefile**: Path to self-to-self lastz results for baits to remove potential duplicate probes (Only relevant for probe-design).  
  
**--regex**: A regular expression, matching the name-pattern of the sequences in the reference fasta-file. This can be a part of the fasta-headers which you want to have as names in the output table [default='\w+_\d+_\d+']. The default regex works for a name pattern like this one: `SourceOrganismName_255_1` which is a common way to label your bait-sequences, containing the taxonomic name of the organism that the original sequence was extracted from (mostly only the genus name). The numbers are a code for a gene and the id of the exon of the respective gene, separated by an underscore [_].  
  
**--keep-duplicates**: An optional output file in which to store those loci that appear to be duplicates. Usually those loci are discarded.  
  
**--sqlite3**: The complete path to sqlite3.  
  

##### Example:  
  
`python2.7 find_target_contigs.py --contigs path/to/contig-folder --reference path/to/reference.fasta --output path/to/matches-folder --min-coverage 85 --min-identity 85 --regex "\w+_\d+_\d+" --sqlite3 /path/to/sqlite`  
  
You can play around with the settings a bit, particularly with the values for `--min-coverage` and `--min-identity` and check the log-file or the screen output for the number of contigs that could be matched to the reference and the number of duplicates/multiple hits. You have to find a good compromise between avoiding false hits (when identity thresholds are too low) and ensuring to get the maximum out of your contigs, including those contigs that differ somewhat more from the reference sequences, and would therefore be discarded if you set the thresholds too high.  
There is a text-file, which is stored in the output-folder with the name `match_table.txt`. Open this file in Excel to get an overview of which exons could be recovered for which samples.  
  
  
## 5. Extracting target contigs
  
_extract_contigs.py_
  
  
In the previous step we identified and listed those target loci that are present in the contig file for each sample. The script produced an SQL-database (`probe.matches.sqlite`, stored in the output folder) in the previous step. This database contains the information, which contigs could be found for which sample and what the corresponding contig-header in the contig fasta file is for each identified locus. With that information we can now extract all the desired contigs, which are listed in the database. If you want to view the database you can open it in sqlite3 by typing `sqlite3 probe.matches.sqlite`, but you don't have to bother with it, the following script accesses the database automatically for you.  
  
#### Run the script
All the files you need for the extraction of the target loci (besides the contigs-folder) are found in the output folder from the previous step (referred to as `path/to/matches-folder` in the example commands). The script needs to know where the contigs are stored (flag `--contigs`), where to find the database with the locus information (flag `--locus-db`) and the where the config file (which was automatically created in the previous command) is located (flag `--config`). Otherwise you just need to tell the script where to store the output, which will be a fasta file with all the target contigs for all samples (flag `--output`).
  
##### Example:
`python2.7 get_fastas_from_match_counts.py --contigs path/to/contig-folder --locus-db path/to/matches-folder/probe.matches.sqlite --config path/to/matches-folder/config --output path/to/matches-folder/matches.fasta`


## Align extracted contig sequences
`python2.7 align_contigs.py --fasta path/to/matches-folder/matches.fasta --taxa 48 --aligner mafft --output-format fasta --output ./alignments --no-trim`

![](blob:http://pasteboard.co/daaab9fd-e81b-4e15-b612-43cd00a1597b)
![](http://pasteboard.co/daaab9fd-e81b-4e15-b612-43cd00a1597b)