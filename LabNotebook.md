Welcome to the UGAFirstRotation wiki!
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
#SBATCH --mail-type=ALL                 # Mail events (BEGIN, END, FAIL, ALL)\

ml BEDTools/2.26.0-GCCcore-8.3.0                # Load software module and run bowtie2 below\

bedtools getfasta -fi /scratch/lw35327/BEDToolstest/Zm-B73-REFERENCE-NAM-5.0/Zm-B73-REFERENCE-NAM-5.0.fa -bed /scratch/lw35327/03.peak_assignment/zm_dir/zm_acr_classification.no_exons.all_$\


* Start on VS code interface.
* Start on BLAST.

BLASTn for nucleotide.


## 8/28-29

