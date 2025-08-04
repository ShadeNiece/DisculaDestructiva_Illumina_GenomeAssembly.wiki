## Background
* This draft assembly was constructed ([Mantooth et al., 2017](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0180345)) using Illumina short reads from SSR sequencing (assembly never published on NCBI or anywhere else).
* Path to original assembly: `/pickett_centaur/project/discula_ssrs/analysis/1_ssrs/discula70_53.scafSeq`
* Estimated genome size: ~49 Mb.
* Phase Genomics mapped raw Hi-C reads to this Illumina draft assembly prior to delivery of Hi-C reads.
* Illumina  draft assembly quality was assessed (QUAST & BUSCO) before giving to Phase Genomics for mapping (documentation below).

## Assembly Statistics

<details><summary> 01. QUAST v5.0.2: Assembly Statistics </summary>

* Working Directory: `/pickett_centaur/project/lwy647/discula_draft_assembly`

1. Install QUAST
```
mamba create -n quast -c bioconda quast
```

2. Activate the QUAST environment
```
mamba activate quast
```

3. Run QUAST
```
nano 01_run_quast.sh
```

```
quast.py \
   -t 10 \
   discula70_53.scafSeq.fasta
```
I made a screen session, so I could come back to this later.
```
screen -S run_quast
bash 01_run_quast.sh
```

4. View QUAST assembly statistics
```
nano quast_results/results_2025_08_04_11_00_12/report.txt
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
N90                         32091
auN                         169841.7
L50                         102
L90                         357
# N's per 100 kbp           284.46  
```
</p>
</details>

<details><summary> 02. BUSCO v5.3.2: Assembly Statistics </summary>

* Working Directory: `/pickett_centaur/project/lwy647/discula_draft_assembly`

1. Install BUSCO
```
mamba create -n busco -c bioconda busco
```

2. Activate the BUSCO environment
```
mamba activate busco
```

3. Run BUSCO
```
nano 02_run_busco.sh
```
```
busco \
        -i discula70_53.scafSeq \
        -m genome \
        -l sordariomycetes_odb10 \
        -c 15 \
        --out discula70_53.scafSeq.BUSCO
```
* I'm using the lineage, sordariomycetes_odb10, because that is the closest I can get to the Diaporthales order lineage.
* You can search lineages to choose from using `busco --list-datasets`.
```
bash 02_run_busco.sh
```
4. View BUSCO assembly statistics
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
</p>
</details>

## Phase Genomics Hi-C QC Results
* [https://drive.google.com/file/d/12dZfz0Ps91c-ksEknLYje8UVpz8LYzhd/view?usp=share_link](https://drive.google.com/file/d/12dZfz0Ps91c-ksEknLYje8UVpz8LYzhd/view?usp=share_link)