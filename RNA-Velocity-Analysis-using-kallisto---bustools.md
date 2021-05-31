## Prerequisites

- Create a new conda environment with Python 3 and use `pip` to install the `kb` wrapper into it, see [kb documentation](https://www.kallistobus.tools/tutorials/kb_velocity_index/python/kb_velocity_index/#install-kb). `kb` is a wrapper around `kallisto` and `bustool` commands and it simplifies the RNA velocity workflow. 

```
conda create --name KB_env python=3
conda activate KB_env
pip install git+https://github.com/pachterlab/kb_python@count-kite
conda deactivate
```

## Step 1 - Generate index

- A genome .fa file and gene models .gtf file for the organism of interest needs to be downloaded first e.g. from ENSEMBL. To maintain consistency with the genome and gene models used in cell ranger, I am using the mm10 (mouse) or GRCh38 (human) ones by cell ranger which can be downloaded [here](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest). 
- To generate an index suitable for RNA velocity, the following command can be used. 

```
REFDIR=/homes/nhi.hin/REFS/refdata-gex-mm10-2020-A
source activate KB_env

kb ref -i index.idx -g t2g.txt -f1 cdna.fa -f2 intron.fa -c1 cdna_t2c.txt -c2 intron_t2c.txt --workflow lamanno -n 8 --overwrite \
$REFDIR/fasta/genome.fa \
$REFDIR/genes/genes.gtf

cat cdna.fa intron.fa > cdna_intron.fa
kallisto index -i index_cDNA_introns.idx -k 31 cdna_intron.fa
```
- This command will create an index suitable for use with `kallisto` called `index_cDNA_introns.idx`. It also splits the genome .fa file into the cDNA and intron .fa files. It will also create two transcript-to-capture lists `cdna_t2c.txt` and `intron_t2c.txt`. 

## Step 2 - Generate count matrices 

- The count matrices containing counts for each cell's cDNA (unspliced transcripts) and intron (spliced transcripts) are generated using `kb count` using a script like this. See [kb documentation](https://www.kallistobus.tools/tutorials/kb_velocity/python/kb_velocity/#generate-rna-velocity-count-matrices) for more details. 

```
#!/bin/bash

FASTADIR=/homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY
REFDIR=/homes/nhi.hin/REFS/refdata-gex-mm10-2020-A
RESULTSDIR=/homes/nhi.hin/WORKING/Peter_Velocity_HeartAorta/kbResults

source activate KB_env

# Get list of files
# $(find "$(cd ..; pwd)" -regextype posix-extended -regex .*(R1|R2)_001.fastq.gz)

kb count -i $REFDIR/index.idx -g $REFDIR/t2g.txt -x 10XV3 -o $RESULTSDIR \
-c1 $REFDIR/spliced_t2c.txt -c2 $REFDIR/unspliced_t2c.txt --lamanno --filter bustools -t 2 \
/homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmAT2/AOPEmAT2_S1_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmAT2/AOPEmAT2_S1_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmPBS/AOPEmPBS_S5_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmPBS/AOPEmPBS_S5_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpAT2/AOPEpAT2_S2_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpAT2/AOPEpAT2_S2_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpPBS/AOPEpPBS_S6_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpPBS/AOPEpPBS_S6_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmAT2/HEPEmAT2_S3_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmAT2/HEPEmAT2_S3_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmPBS/HEPEmPBS_S7_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmPBS/HEPEmPBS_S7_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpAT2/HEPEpAT2_S4_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpAT2/HEPEpAT2_S4_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpPBS/HEPEpPBS_S8_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpPBS/HEPEpPBS_S8_L001_R2_001.fastq.gz
```

- **Note**: I'm getting [errors](https://github.com/pachterlab/kb_python/issues/31) running the above even though it should technically work since I just copied and pasted straight from the documentation. However, doing this part manually using `kallisto bus` seems to work OK:

```
kallisto bus -i $REFDIR/cDNA_introns.idx \
-o $RESULTSDIR -x 10xv3 -t8 \
/homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmAT2/AOPEmAT2_S1_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmAT2/AOPEmAT2_S1_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmPBS/AOPEmPBS_S5_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEmPBS/AOPEmPBS_S5_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpAT2/AOPEpAT2_S2_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpAT2/AOPEpAT2_S2_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpPBS/AOPEpPBS_S6_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/AOPEpPBS/AOPEpPBS_S6_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmAT2/HEPEmAT2_S3_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmAT2/HEPEmAT2_S3_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmPBS/HEPEmPBS_S7_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEmPBS/HEPEmPBS_S7_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpAT2/HEPEpAT2_S4_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpAT2/HEPEpAT2_S4_L001_R2_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpPBS/HEPEpPBS_S8_L001_R1_001.fastq.gz /homes/nhi.hin/WORKING/Peter_Heart/HeartData/outs/fastq_path/H3TJYDRXY/HEPEpPBS/HEPEpPBS_S8_L001_R2_001.fastq.gz
```

## Relevant Links

- https://bustools.github.io/BUS_notebooks_R/velocity.html#directly_using_kallisto_and_bustools
- https://www.kallistobus.tools/tutorials/kb_velocity/python/kb_velocity/