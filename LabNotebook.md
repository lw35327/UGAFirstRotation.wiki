Welcome to the UGAFirstRotation in Bob Schmitz lab wiki!
Hello!
***
## 8/16-19

* Cluster training 
* Paper reading

Keywords: Plant accessible chromatin regions (ACRs) in relation to CREs


Warning: work in scratch space! No files in the shared work directory can be used for job submissions!


## 8/21-25

* Successfully obtained ACR regions from genome (sequence data) and bed files (position data) for both Zm and Sb.

BEDTool.sh: Shell script for BED\
#!/bin/bash\
#SBATCH --job-name=testBEDTool          # Job name (testBEDTool)\
#SBATCH --partition=batch               # Partition name (batch, highmem_p, or gpu_p)\
#SBATCH --ntasks=1                      # 1 task (process) for below commands\
#SBATCH --cpus-per-task=1               # CPU core count per task, by default 1 CPU core per task\
#SBATCH --mem=65GB                      # Memory per node (4GB); by default using M as unit\
#SBATCH --time=1:00:00                  # Time limit hrs:min:sec or days-hours:minutes:seconds\
#SBATCH --output=%x_%j.out              # Standard output log, e.g., testBowtie2_12345.out\
#SBATCH --mail-user=lw35327@uga.edu    # Where to send mail\
#SBATCH --mail-type=ALL                 # Mail events (BEGIN, END, FAIL, ALL)

ml BEDTools/2.26.0-GCCcore-8.3.0                # Load software module and run bowtie2 below

bedtools getfasta -fi /scratch/lw35327/BEDToolstest/Zm-B73-REFERENCE-NAM-5.0/Zm-B73-REFERENCE-NAM-5.0.fa -bed /scratch/lw35327/03.peak_assignment/zm_dir/zm_acr_classification.no_exons.all_$


* Start on VS code interface.
* Start on BLAST.

BLASTn for nucleotide.


## 8/28-29

* Joined Sohyon and listened to her project related to the WUSU protein and the shape of corn. Abnormal express in central organizing center?
* Joined Haidong with his bioinformatcis Python and R introductory meeting with Alex. Learnt about script pipelines.

* Generated BLASTn file with .html format:

#!/bin/bash
#SBATCH --job-name=testBLAST           
#SBATCH --partition=batch             
#SBATCH --ntasks=1                    
#SBATCH --cpus-per-task=1             
#SBATCH --mem=65GB                   
#SBATCH --time=1:00:00              
#SBATCH --output=%x_%j.out           
#SBATCH --mail-user=lw35327@uga.edu  
#SBATCH --mail-type=ALL            

ml BLAST+/2.12.0-gompi-2020b     

makeblastdb -in /scratch/lw35327/BEDToolstest/Sb_ACR/Sorghum_bicolor_var_BTx623.mainGenome.fasta -out ZmBLASTdb -dbtype nucl/
blastn -query /scratch/lw35327/BEDToolstest/Zm_ACR/zm_test_ACR.fa -db ZmBLASTdb -out zm_ACR_compare_Sb.html -outfmt 6


Notice: need to create database for blast first. Can write pipelines in shell script.

Use dos2unix command to change file format from DOS to UNIX. Tab-key issue!

---change the output format to 6, as the files you sent me are going to be pretty hard to work with downstream




## 9/1

* Read blast data using Python
* Want to filter the significant result based on e-values of the blast output (the lower the smaller chance that it is a chance result)
* Generated and manipulated the limits to a histogram (seaborn package) to see the distribution of e-values and stats (pandas) (want to know cutoff e-value - where to filter)



## 9/4

* Filtered out eval using 75% quantile
* Filter out using overlapping length (if too short it might be chance)
* Plot histogram of length



## 9/11

Remember to profile python command when it takes unusual long time to run.

* Filtered out using overlapping length shorter than 50% quantile
* Tried to count what is left but took very long to run the code


## 9/12

* Keep an excel track of numbers: # of ACRs, # of ACRs after filtering, Avg ACR length, for Zm vs Sb and Sb vs Zm, to see if things start to make sense
* Reciprocal best hit - compare Zm ACR with Sb ACR after filtering to see how many are overlapping (not enough time to do)
* Reduce peak width of ACRs (500 given in the bed file --> condense down to 150 -> 100 -> 50) -- maybe quickest way to do is take 100 seq off from each side of every ACR region? 


Downstream questions: these ACRs in common conserved over time of evolution -- might be biological important based on their evolutionary rate!


* to do: see how to write Python script, set up VS code to cluster, bypass the two step authentication 


## 9/14

* Wrote .py to cut down width of ACRs in bed files ft. Pablo
* Downloaded windows terminal





### Schematic path of ACR project

1. Receive bed files on ACR (500bp of region) and genome fasta files -> bedtool to get ACR sequences as .fasta 

2. blast to align ACR with other sepcies genome 

3. read (parse) blast.txt output in Python (use argparse to run in command lines) 

4. filter down based on e value (need small) and alignment length (need sufficiently long ones) 

5. count numbers of ACRs left 

6. compare ACRs positions in two species (reciprocal best hits, not done), if overlap may have biological importance thru evolution. 


7. Reduce initial bed file to 250bp ACR -> repeat above...

Reduced bed file path: /scratch/lw35327/ReduceACR/zm_acr_reduced_250.bed

Python module: Python/3.10.4-GCCcore-11.3.0

Code:

genome path:/scratch/lw35327/ReduceACR/genomes/Sorghum_bicolor_var_BTx623.mainGenome.fasta

Zm-B73-REFERENCE-NAM-5.0.fa

--------
1. shell script

ml BEDTools/2.30.0-GCC-11.3.0

bedtools getfasta -fi /scratch/lw35327/BEDToolstest/Zm-B73-REFERENCE-NAM-5.0/Zm-B73-REFERENCE-NAM-5.0.fa -bed /scratch/lw35327/03.peak_assignment/zm_dir/zm_acr_classification.no_exons.all_ACRs.classified.sorted.bed -fo /scratch/lw35327/zm_test_ACR.fa


path: /scratch/lw35327/ReduceACR/zm_ACR_reduced_250.fa


3.
ml BLAST+/2.13.0-gompi-2022a



## 9/15
The # of ACRs is fewer with shorter bps - don't make sense! Need troubleshoot.

* filtered 500 & 150 back to bed file -- more biological problems, see what ACRs were left out with shorter bps.


##9/18

* Reciprocal best hit of 500bp ACR (sb vs zm) only and 150bp ACR (for both zm and sb)

* Continued troubleshooting: 
1. try to reduce ACR bps using others ways - previously take n/2 bps on each side of the original 500bp ACR bedfile, now take n bps off from beginning and end -- still fewer counts of ACR...

2. take a look of mismatches and percent identity -- no big difference can tell 


