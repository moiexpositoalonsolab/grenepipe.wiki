This is the thorough walk-through. See [Quick Start and Full Example](../wiki/Quick-Start-and-Full-Example) for the short version. We here expect basic familiarity with Snakemake - please read the [Snakemake Tutorial](https://snakemake.readthedocs.io/en/stable/tutorial/tutorial.html) to get up to speed.

# Prerequisites

For the pipeline to run, we need

  - [snakemake](https://snakemake.readthedocs.io/en/stable/)
  - [conda](https://docs.conda.io/en/latest/) / [miniconda](https://docs.conda.io/en/latest/miniconda.html) / [anaconda](https://www.anaconda.com/) / [mamba](https://mamba.readthedocs.io/en/latest/) (highly recommended to use mamba, see below)

to be available.

We currently require at least snakemake >= 5.7.0, but highly recommend using snakemake >= 5.18.0 and [mamba](https://mamba.readthedocs.io/en/latest/), to be able to use mamba for dependency management via the [`snakemake --conda-frontend mamba`](https://snakemake.readthedocs.io/en/v5.18.0/executing/cli.html#CONDA) option when running the pipeline, as this is way faster for installing the tools that grenepipe uses.

In cluster environments, we often find that versions are outdated, or tools not even available. We hence recommend to simply install your own [miniconda](https://docs.conda.io/en/latest/miniconda.html) locally for your user. Use `wget` to obtain the binary (probably you want the generic linux one), and execute it to install locally, log out, log in again to activate it, and also get mamba:

    cd ~/path/to/my/software
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    sh Miniconda3-latest-Linux-x86_64.sh
    conda install mamba -n base -c conda-forge

Then, download grenepipe into the directory from where you want it to run - this can (and should) be a different directory as the one where your data is stored; see below for details. We recommend to download a [release version](https://github.com/moiexpositoalonsolab/grenepipe/releases) for reproducibility - simply click the "Source code" link below the release description.

# Preparing the environment

Snakemake, conda, python, pandas, and numpy are notorious for causing trouble when mixing their versions (see for example our issues [#5](https://github.com/moiexpositoalonsolab/grenepipe/issues/5) and [#21](https://github.com/moiexpositoalonsolab/grenepipe/issues/21)). We hence want to make sure to always use the same versions of these tools across all steps of the pipeline. We achieve that by running the main pipeline in an environment of its own with fixed versions of these tools, instead of relying on the local versions of the tools installed on your system. 

Currently, we recommend using grenepipe with:

  - snakemake == 6.0.5
  - python == 3.7.10
  - pandas == 1.3.1
  - numpy == 1.21.2

as listed in the [`grenepipe.yaml`](https://github.com/moiexpositoalonsolab/grenepipe/blob/master/envs/grenepipe.yaml) conda environment file. 

<details><summary>A note on these versions.</summary>
Note that somewhere between python 3.7.10 and 3.10.4, current versions of bcftools <= 1.13 are not compatible any more, and hence we currently do not use the latest python version. Furthermore, we have tested grenepipe with different versions of Snakemake between 5.32.1 (and probably even earlier, if needed) and 7.6.1, and it generally works. Currently, there is [a bug in Snakemake >= 6.1.0](https://github.com/snakemake/snakemake/issues/1654) that affects the way [we use cluster profiles](https://github.com/moiexpositoalonsolab/grenepipe/wiki/Cluster-and-Profiles), and hence use Snakemake 6.0.5 at the moment.
</details>

We install and activate that environment, from within the directory that you dowloaded grenepipe into:

    cd /path/to/grenepipe
    mamba env create -f envs/grenepipe.yaml
    conda activate grenepipe

We recommend to use `mamba`, which is way faster than `conda` for this step. From here on, we assume that this is the environment from which we run the pipeline. Individual rules create their own environments, but they match the versions of python, pandas, and numpy specified above, and hence hopefully avoid any trouble due to mismatches.

# Overview and Configuration

The file [`config.yaml`](https://github.com/lczech/grenepipe/blob/master/config.yaml) in the main grenepipe directory contains all configurations for the data and the tools to use:

 *  Path to a table of all sample `fastq` files to process, see below for the expected format.
 *  Path to the reference genome `fasta` file.
 *  Settings for which tools to use, and their parameters. There are a lot of tools and options. 

**This is the main file that needs to be adapted in order to configure a run of the pipeline.** Change the settings in this file to your needs, and see the comments in the config file itself for details on each of the tools and settings. Note that absolute file paths (starting with `/`) are needed in the config file!

# Samples Table

The configuration (`config.yaml`) expects the key `data: samples` to point to a tab-separated
table that lists all sample names and the absolute (!) paths to their `fastq` files:

    sample	unit	platform	fq1	fq2
    A	1	ILLUMINA	/path/to/A_R1_001.fastq.gz	/path/to/A_R2_001.fastq.gz
    B	1	ILLUMINA	/path/to/B_R1_001.fastq.gz	/path/to/B_R2_001.fastq.gz
    B	2	ILLUMINA	/path/to/B_002.fastq.gz

The above table contains two samples, `A` and `B`. 

 - Sample `A` consists of one unit (coming from one sequencing run), with paired-end reads. 
 - Sample `B` consists of two units (coming e.g., from different sequencing runs or multiple lanes per sample), 
   with the first unit being paired-end, and the second unit being single-end (hence, the last column is simply left empty).

Samples can either be in `fastq` format, or in compressed `fastq.gz` format (the file extension
itself does not matter though). See also [our exemplary table](https://github.com/lczech/grenepipe/blob/master/example/samples.tsv).

Columns have to be labelled as above (that is, simply copy the first row over to your table,
making sure that the tabs stay tabs and don't turn into spaces accidentally). 

The "platforms" column is optional. When the `settings: recalibrate-base-qualities` value is set in the `config.yaml`, we run GATK BaseRecalibrator, which needs to know the sequencing instrument/platform for each sample. This can be provided via the "platform" column in the table, as shown above. Alternatively, the `params: gatk: platform` setting in the `config.yaml` can be used to set the platform for all samples.

# Generate the table automatically

We also provide a script located at [`tools/generate-table.py`](https://github.com/lczech/grenepipe/blob/master/tools/generate-table.py) that automatically generates the samples table for paired end reads by (recursively) scanning a directory of fastq files. It scans for all files ending in `.fastq`, `.fa`, `.fq`, `.fastq.gz`, `.fa.gz`, and `.fq.gz`, and matches pairs by looking for file names that only differ in a `1` and `2` (with a preference for `R1` and `R2`, in case of multiple matches) for forward and backward files, e.g.:

    S1_R1_001.fq.gz
    S1_R2_001.fq.gz

The script prints the matched pairs that it determined. Everything before the matching `1` and `2` is considered to be the sample name (except for `R` if present, and any dashes or underscores), and everything after is used to determine the unit of the sample (identical text means same unit). For example, if two further files were present

    S1_R1_002.fq.gz
    S1_R2_002.fq.gz

the script would consider them as a second unit (second run of a sequencing machine on the same biological sample). These four example files hence would yield a table with two lines:

    S1	1	S1_R1_001.fq.gz	S1_R2_001.fq.gz
    S1	2	S1_R1_002.fq.gz	S1_R2_002.fq.gz

(leaving out platform here for simplicity)

Of course, the unit information does not have to be present. For example, file names such as `S1_R1.fq.gz` work fine, and would just use the `S1` part to determine the sample name, and always be single-unit, as there is nothing after the `R1` to distinguish between units.

Lastly, files for which no match is found are considered to be unpaired.

**Usage:** It only needs the directory to scan as input, and optionally takes the output file name for the table, which by default is `samples.tsv`:

    ./generate-table.py <directory-with-fastq-files> [<output-file-name=samples.tsv>]

If your file naming fits the above scheme, you can use the script to generate the table for you. If not, please [let us know](https://github.com/lczech/grenepipe/issues), so that we can adapt the script to other file naming schemes as well!

# Running the Pipeline

Simply run

    snakemake --cores <n> --use-conda [other options, see below]

from the main grenepipe directory, to execute the whole pipeline in the main directory with the config file given there.

Of course, any additional snakemake options can be set as needed:

  - See below for **two important options** (working directory and conda environments).
  - See our [Cluster and Profiles](../wiki/Cluster-and-Profiles) documentation for cluster environments.
  - See the snakemake [command line interface](https://snakemake.readthedocs.io/en/stable/executing/cli.html) for all options.

# Output

Once the pipeline is finished, there are several files of interest:

  - `filtered/all.vcf.gz`: The full variant call result (excluding SnpEff and VEP annotations).
  - `annotated/[snpeff|vep].vcf.gz`: If SnpEff and/or VEP are activated in the `config.yaml` (neither are by default), these are the annotated versions of the above variant call result. See [Variant Annotations](../wiki/Variant-Annotations) for details on SnpEff and VEP in grenepipe.
  - `qc/multiqc.html`: The [MultiQC](https://multiqc.info/) report. See also [Report and Quality Control](../wiki/Report-and-Quality-Control).

The pipeline also keeps most intermediate files, in case they are needed for further analyses.

Lastly, we provide statistics on the reference genome (number of sequences and their lenghts), using [SeqKit](https://bioinf.shenwei.me/seqkit), see also [doi:10.1371/journal.pone.0163962](https://doi.org/10.1371/journal.pone.0163962). The output file with the statistics is stored next to the reference genome file, with the additional suffix `.seqkit`.

# Working Directory

The above snakemake call will look for the `config.yaml` in the main directory, and produce output files there. This might get crowded.
Also, one might want to use different configurations, i.e., different sets of input data,
different choices of tools and their parameters, etc.

Hence, the snakemake `--directory` can be set, from which the `config.yaml` file is read and to which
output files are written:

    snakemake [other options] --directory my-analysis

That is, we are still calling snakemake from the main grenepipe directory as before, but this time we specify a different `--directory` for the config and output files.

Our typical (recommended) setup looks as follows:

 - For a new project/analysis, create a new directory. In that directory:
 - Create a `samples.tsv` table, listing all fastq file paths (which can be located wherever, depending on your preferences).
 - Copy the `config.yaml` into it, and edit as needed. In particular, edit the path to the `samples.tsv` table, and to the reference genome (which also can be located wherever).
 - Run the pipeline by calling snakemake from the main grenepipe directory, and specify the `--directory` to point to our newly created directory with the `samples.tsv` and `config.yaml` in it.

This puts all your results and outputs in that new directory, which also includes the configuration (good for reproducibility), without cluttering the grenepipe main directory.

# Conda Environments

With the above setup, snakemake unfortunately stores all conda environments inside the specified
`--directory`. That means, all conda environments are downloaded again and again for each `--directory`
that we use. This is of course not desirable (and it is mysterious why snakemake behaves that way),
so let's avoid that by setting

    snakemake [other options] --conda-prefix /path/to/some/stable/conda/directory

This stores all conda environments in the specified directory.

# Running only parts of the pipeline

Sometimes, you do not want to run all steps of the pipeline. To this end, we offer some shortcuts:

 * Only run quality control, see also [this page](https://github.com/moiexpositoalonsolab/grenepipe/wiki/Report-and-Quality-Control#multiqc).
   
       snakemake [other options] all_qc

   This will produce all quality control statistics, including the MultiQC report.
   Note that this might still need to run the whole variant calling if you activated SnpEff or VEP, as those will be included in the MultiQC report, and they depend on the variants. Deactivate them in the config to avoid this.

 * Only run the mapping, to get a set of bam files.
   
       snakemake [other options] all_bams

   This will yield all bam files that are requested in the config, i.e., just the sorted bams, the samtools filtered bams (e.g., for ancient DNA), the duplicate-marked bams, or the base quality recalibrated bams, in their respective output directories.

 * Only run the mapping, and the mpileup creation.
   
       snakemake [other options] all_pileups

   This is the same as the above `all_bams` step, but additionally creates the `mpileup` files as specified in the config "settings:pileups" list. Note that in order for this target to do anything at all, at least one of the pileup options has to be activated in the config file.

Furthermore, snakemake offers to just run certain rules, and has some other tricks up its sleeve, see their [command line interface](https://snakemake.readthedocs.io/en/stable/executing/cli.html) for details.

# Scaffolds

For some reference genomes, not all chromosomes/contigs have been fully assembled yet, and instead the reference genome consists of many small contigs/scaffolds. As some of the steps in the workflow however parallelize over contigs (for speed), this can lead to a large number of jobs being created, which in particular can cause issues when running in cluster environments.

To solve this issue, use the setting `contig-group-size` in the `config.yaml`. See there for more details and an explanation of how this feature works.