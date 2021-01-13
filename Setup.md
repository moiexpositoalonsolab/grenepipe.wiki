## Samples Table

The configuration (`config.yaml`) expects the key `data: samples` to point to a tab-separated
table that lists all sample names and the absolute (!) paths to their `fastq` files:

    sample	unit	platform	fq1	fq2
    A	1	ILLUMINA	/path/to/A_R1_001.fastq.gz	/path/to/A_R2_001.fastq.gz
    B	1	ILLUMINA	/path/to/B_R1_001.fastq.gz	/path/to/B_R2_001.fastq.gz
    B	2	ILLUMINA	/path/to/B_002.fastq.gz

The above table contains two samples, `A` and `B`. Sample `A` consists of one unit (coming from one
sequencing run), with paired-end reads. Sample `B` consists of two units (coming e.g., from
different sequencing runs or multiple lanes per sample), with the first unit being paired-end,
and the second unit being single-end (hence, the last column is simply left empty).
Samples can either be in `fastq` format, or in compressed `fastq.gz` format (the file extension
itself does not matter though).

Columns have to be labelled as above. Currently, the "platform" column is ignored.

## Preparation Step

There are some steps that need to be done before running the main data analysis.
These are mainly for preparing indices into the reference genome, 
which decide how our jobs are split up. 

In order for Snakemake to use this information, these steps (currently) have to be run
before starting the actual analysis:

    snakemake --cores <n> --use-conda --snakefile rules/prep.smk

will run the `prep` rules of the pipeline.
