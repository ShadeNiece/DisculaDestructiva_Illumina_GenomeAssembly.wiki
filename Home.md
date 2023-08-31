## In order to provide Phase Genomics a draft assembly to map sequences to, I am going to run some assembly statistics using QUAST.

### 1. Make new directory to run QUAST
```
cd /pickett_shared/projects/lwy647
mkdir discula_draft_assembly
cd discula_draft_assembly
```
### 2. Copy draft assembly in Centaur to new `discula_draft_assembly` directory in Sphinx
I logged into Centaur and 
```

```

### 3. Install QUAST
```
mamba create -n quast -c bioconda quast
```

### 4. Activate the QUAST environment
```
mamba activate quast
```

### 5. Run QUAST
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

### 6. View QUAST assembly statistics
