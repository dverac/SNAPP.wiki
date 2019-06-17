Welcome to the SNAPP wiki!

This repository contains the code for the later processing steps (Step 4 and subsequent analysis) of the pipeline developed for haplotypes detection in targeted deep sequencing.  The complete pipeline goes as follows: 

#### 1. Paired reads merging - PEAR
For each replicate, their paired reads are merged using PEAR. A software that takes into account the overlapping region as well as the quality scores on the bases located in such region. The merging was performed under default parameters.

`pear -f  sam1_rep1_R1_001.fastq.gz  -r  sam1_rep1_R2_001.fastq.gz -o  sam1_rep1`

#### 2. Fragments quality filtering - Seek Deep Extractor
Fragments are now filter to exclude those with low quality scores and sequences whose ends doesn't match the primers sequences employed for amplification. 
The following parameters were used for all the samples. 

`seekdeep extractor -fastq  sam1_rep1_pear.fastq -id  gene.id  -checkComplement -qualCheck 25 -qualCheckCutOff .75 -variableStart 20 -minLen 350 -maxLen 450 --overWriteDir -dout  sam1_rep1`

#### 3. Haplotypes calculation - Seek Deep Qluster
The filtered fragments from each replicate are now collapsed.  Each unique sequence is associated with their respective number of reads that belong to it. After sorting such clusters by their number of reads a collapsing iteration is performed. Low-frequency clusters are compared against more abundant clusters if their sequence only diverges in 1 base and such base is located in a low-quality region, the small cluster is added to the major one.  The final clusters are considered afterward as haplotypes. 

`seekdeep qluster -fastq sam1_rep1_sd_extractor/gene.fastq  -par ./tabs/illumina_lkmer2 --overWriteDir --noHomopolymerWeighting  -dout  sam1/rep1`

#### 4. Haplotypes consolidation - Merging replicates data for each sample

Per each sample, all its replicates are considered. Shared haplotypes between each possible pair of replicates are obtained after excluding singletons. In general, for samples with more than 2 replicates, the pair with the best correlation between the frequencies of their shared haplotypes are chosen as representatives of each sample. Using the same idea, samples in which the pair of replicates are poorly correlated were flagged since they could lead to inaccurate final frequencies of the shared haplotypes.  

Once the best pair of replicas are chosen, the final relative frequency of each haplotype is the weighted mean of their frequencies, using the read number per replicate as weight. Haplotypes with a frequency over the selected threshold (for our studies our threshold is 0.436%) are kept and those below the threshold or non shared are collapsed to their closest shared haplotype that satisfies the frequency threshold. Finally, shared haplotypes are tested for chimeric origin. A haplotype is considered a chimera if it is the product of local partial alignments to other two haplotypes present in the same sample at higher frequencies. 