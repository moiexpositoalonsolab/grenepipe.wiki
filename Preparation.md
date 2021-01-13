There are some steps that need to be done before running the main data analysis.
These are mainly for preparing indices into the reference genome, 
which decide how our jobs are split up. 

In order for Snakemake to use this information, these steps (currently) have to be run
before starting the actual analysis:

    snakemake --cores <n> --use-conda --snakefile rules/prep.smk

will run the `prep` rules of the pipeline.
