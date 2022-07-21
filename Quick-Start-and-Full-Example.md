This is meant for the impatient. See the [Snakemake Tutorial](https://snakemake.readthedocs.io/en/stable/tutorial/tutorial.html) for how to work with Snakemake in general, and see [Setup and Usage](../wiki/Setup-and-Usage) for a thorough explanation of all the steps of grenepipe.

## Example dataset

We provide a small test/exemplary data set at [`grenepipe/example`](https://github.com/lczech/grenepipe/tree/master/example).
This contains the files minimally needed to run the pipeline:

  - `samples.tsv`: table listing all input fastq files.
  - `TAIR10_chr_all.fa.gz`: reference genome (here, Arabidopsis thaliana).
  - `samples/*.fastq.gz`: actual sequence data.
  - `known-variants.vcf.gz`: to constrain the variant calling process. This file is simply the resulting vcf from running
the pipeline without known variants. It hence is of no actual use, and just for testing.
  - Lastly, a `config.yaml` file is needed to set up which input files, tools, and settings we are using. Simply copy this from the main grenepipe directory to the example directory.

The only change needed are the file paths in `config.yaml` and `samples.tsv`, which need to fit with where grenepipe is located. Simply call `prepare.sh` in the `example` directory, which adjusts the paths in these files as needed. Note that we are using Arabidopsis thaliana as a small exemplary genome here; the pipeline is however agnostic to the species under study.

## Preparing the environment

Snakemake, conda, python, pandas, and numpy are notorious for causing trouble when mixing their versions. We make sure to always use the same versions of these tools by running the main pipeline in an environment of its own, instead of using your local versions of the tools. First install and activate the environment, from within the main grenepipe directory:

    cd /path/to/grenepipe
    mamba env create -f envs/grenepipe.yaml
    conda activate grenepipe

Instead of `mamba`, you can also use `conda`, but it's not as fast.

## Running the pipeline

Simply download grenepipe to somewhere. After this, the data can be fully analyzed by running the following command from the main grenepipe directory:

```.sh
# Prepare as described above, can be skipped if already executed before.
./example/prepare.sh 

# Run the pipeline!
snakemake --use-conda --cores 4 --directory example/
```
   
to run the actual pipeline. We recommend specifying `--conda-frontend mamba` (since snakemake 5.18.0), for speed.

The most important outputs of this are:

  - The `filtered/all.vcf.gz` final variant call file (excluding SnpEff and VEP annotations).
  - The `qc/multiqc.html` MultiQC quality control statistics report.

See [Setup and Usage](../wiki/Setup-and-Usage) for more details.