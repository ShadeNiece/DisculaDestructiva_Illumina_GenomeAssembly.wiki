## Background
This scaffold level assembly was constructed in 2015 using Illumina short reads (never published on NCBI or anywhere else). More information can be found in the [2017 Mantooth et al. paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0180345). Genome size: ~49 Mb. In order to provide Phase Genomics a draft assembly to map sequences to, I am going to run some assembly statistics using QUAST & BUSCO.

## QUAST v5.0.2: Assembly Statistics

### 1. Make new directory to run QUAST
```
cd /pickett_shared/projects/lwy647
mkdir discula_draft_assembly
cd discula_draft_assembly
```

### 2. Install QUAST
```
mamba create -n quast -c bioconda quast
```

### 3. Activate the QUAST environment
```
mamba activate quast
```

### 4. Run QUAST
```
nano run_quast.sh
```

```
quast.py \
   -t 15 \
   discula70_53.scafSeq
```
I made a screen session, so I could come back to this later.
```
screen -S run_quast
bash run_quast.sh
```

### 5. View QUAST assembly statistics
```
cd quast_results/results_2023_08_31_17_25_15/report.txt
```
```
Assembly                    discula70_53.scafSeq
# contigs (>= 0 bp)         23334               
# contigs (>= 1000 bp)      861                 
# contigs (>= 5000 bp)      621                 
# contigs (>= 10000 bp)     532                 
# contigs (>= 25000 bp)     396                 
# contigs (>= 50000 bp)     284                 
Total length (>= 0 bp)      49127260
Total length (>= 1000 bp)   46562189
Total length (>= 5000 bp)   46005151
Total length (>= 10000 bp)  45331316
Total length (>= 25000 bp)  43137148
Total length (>= 50000 bp)  39063927
# contigs                   1008                
Largest contig              668298
Total length                46667427
GC (%)                      50.00
N50                         141734
N75                         73088
L50                         102
L75                         217
# N's per 100 kbp           284.46
```

## BUSCO v5.3.2: Assembly Statistics
I went back to my main discula_draft_assembly directory 
```
cd /pickett_shared/projects/lwy647/discula_draft_assembly
```

### 1. Activate the BUSCO environment
BUSCO is already installed, so I just activated the env
```
mamba activate busco
```

### 2. Run BUSCO
```
nano run_busco.sh
```

```
busco \
        -i discula70_53.scafSeq \
        -m genome \
        -l sordariomycetes_odb10 \
        -c 15 \
        --out discula70_53.scafSeq.BUSCO
```
I'm using the lineage, sordariomycetes_odb10, because that is the closest I can get to the Diaporthales order lineage. You can search lineages to choose from using:
```
busco --list-datasets
```

```
bash run_busco.sh
```

### 3. View BUSCO assembly statistics
```
        --------------------------------------------------
        |Results from dataset sordariomycetes_odb10       |
        --------------------------------------------------
        |C:95.1%[S:94.9%,D:0.2%],F:1.2%,M:3.7%,n:3817     |
        |3632   Complete BUSCOs (C)                       |
        |3624   Complete and single-copy BUSCOs (S)       |
        |8      Complete and duplicated BUSCOs (D)        |
        |45     Fragmented BUSCOs (F)                     |
        |140    Missing BUSCOs (M)                        |
        |3817   Total BUSCO groups searched               |
        --------------------------------------------------
```

## Phase Genomics
I sent the QUAST and BUSCO results to Phase to verify that this would work, and they were happy with the stats. I went forward with giving them this assembly, so they could map their Hi-C reads to it for QC. (Shade from the future): the assembly indeed worked great for mapping the Hi-C reads.