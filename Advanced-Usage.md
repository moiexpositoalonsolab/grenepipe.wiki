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

# Reference genomes with many contigs/scaffolds

For some reference genomes, not all chromosomes/contigs have been fully assembled yet, and instead the reference genome consists of many small contigs/scaffolds. As some of the steps in the workflow however parallelize over contigs (for speed), this can lead to a large number of jobs being created, which in particular can cause issues when running in cluster environments.

To solve this issue, use the setting `contig-group-size` in the `config.yaml`. See there for more details and an explanation of how this feature works.
