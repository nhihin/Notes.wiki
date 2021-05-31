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
```

- This command will create an index suitable for use with `kallisto` called `index.idx`. It also splits the genome .fa file into the cDNA and intron .fa files. 