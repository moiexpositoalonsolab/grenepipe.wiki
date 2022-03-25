This is meant for the impatient. See the [Snakemake Tutorial](https://snakemake.readthedocs.io/en/stable/tutorial/tutorial.html) for how to work with Snakemake in general, and see [Setup and Usage](../wiki/Setup-and-Usage) for a thorough explanation of all the steps of grenepipe.

We provide a small test/exemplary data set at [`grenepipe/example`](https://github.com/lczech/grenepipe/tree/master/example).
This contains the files minimally needed to run the pipeline:

  - `samples.tsv`: table listing all input fastq files.
  - `TAIR10_chr_all.fa.gz`: reference genome (here, Arabidopsis thaliana).
  - `samples/*.fastq.gz`: actual sequence data.
  - `known-variants.vcf.gz`: to constrain the variant calling process. This file is simply the resulting vcf from running
the pipeline without known variants. It hence is of no actual use, and just for testing.
  - Lastly, a `config.yaml` file is needed to set up which input files, tools, and settings we are using. Simply copy this from the main grenepipe directory to the example directory.

The only change needed are the file paths in `config.yaml` and `samples.tsv`, which need to fit with where grenepipe is located. Simply replace all `/path/to` in these two files with the actual path where you downloaded grenepipe to.

Alternatively to copying `config.yaml` and changing file paths in there and in `samples.tsv`, you can also simply call `prepare.sh` in the `example` directory, which does these steps automatically.

After this, the data can be fully analyzed by running the following command from the main grenepipe directory:

    snakemake --use-conda --cores 4 --directory example/
   
to run the actual pipeline.

The most important outputs of this are:

  - The `filtered/all.vcf.gz` final variant call file (excluding SnpEff and VEP annotations).
  - The `qc/multiqc.html` MultiQC quality control statistics report.

See [Setup and Usage](../wiki/Setup-and-Usage) for more details.