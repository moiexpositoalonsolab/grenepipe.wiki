The default setup, using `trimmomatic` for read trimming, `bwa mem` for mapping, and `GATK HaplotypeCaller` for calling,
has the following rule dependencies and data flow:

![Rule call dependency graph](https://github.com/lczech/grenepipe/blob/master/doc/graphs/rules.png?raw=true)

If configured to use different tools, such as `bowtie2` and `bcftools call`,
the graph might look different, depending on which extra steps are needed for these tools.

To get the rule dependency graph (which rules depend on which other rules, as in the graph above) and the complete job call graph (called DAG, directed acyclic graph, which contains nodes for all jobs of all files that will be executed), use

    snakemake --rulegraph | dot -Tsvg > rules.svg
    snakemake --dag | dot -Tsvg > dag.svg

**Remarks**:
 - Note that you might need to specify the `--directory` in which your `config.yaml` is located for the above snakemake calls. 
 - The full graph might only be shown AFTER having run the pipeline. This is because before running, we cannot determine all rule dependencies, as we first need to process the reference genome files (as part of the pipeline).
 - Also, these commands need [graphviz](https://graphviz.org/download/) to be installed, which provides the `dot` command to draw the graph layout.

## Running only parts of the pipeline

Sometimes, you do not want to run all steps of the pipeline. To this end, we offer two shortcuts for this:

 * Only run quality control, see also [this page](https://github.com/moiexpositoalonsolab/grenepipe/wiki/Report-and-Quality-Control#multiqc).
   
       snakemake [other options] all_qc

   This will produce all quality control statistics, including the MultiQC report.
   Note that this might still need to run the whole variant calling if you activated SnpEff or VEP, as those will be included in the MultiQC report, and they depend on the variants. Deactivate them in the config to avoid this.

 * Only run the mapping, to get a set of bam files.
   
       snakemake [other options] all_bams

   This will yield all bam files that are requested in the config, i.e., just the sorted bams, the samtools filtered bams (e.g., for ancient DNA), the duplicate-marked bams, or the base quality recalibrated bams, in their respective output directories.

Furthermore, snakemake offers to just run certain rules, see their [command line interface](https://snakemake.readthedocs.io/en/stable/executing/cli.html) for details.