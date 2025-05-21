# Working directory

We **always** call snakemake from within the grenepipe directory, because this is where it is looking for the code run the pipeline. However, that typically is not the directory where you want to store your data. Hence, we need to tell snakemake where to find the `config.yaml` file of your run.

To this end, we use the the snakemake `--directory` option, which specifies the directory where your `config.yaml` file is, and to which
output files will be written:

    snakemake [other options] --directory /path/to/my-analysis

That is, we are still calling snakemake from the directory where you downloaded grenepipe to, but we specify a `--directory`, telling Snakemake where to find the the config file and where to put the output files.

Our typical (recommended) setup looks as follows:

 - For a new project/analysis, create a new directory. **In that directory:**
 - Create a `samples.tsv` table, listing all fastq file paths (which can be located wherever, depending on your preferences), for example by using [the `generate-table.py` script](../wiki/Setup-and-Usage#generate-the-table-automatically). Note that your actual sequence data (fastq) files do _not_ need to be stored there as well - and we even recommend to not have them stored with your analysis. They can be in some safe storage on your cluster, and only need to be referenced from the samples table.
 - Copy the `config/config.yaml` into that directory as well, and edit as needed. In particular, edit the path to the `samples.tsv` table, and to the reference genome (which also can be located wherever).
 - Run the pipeline by calling snakemake from the directory where you downloaded grenepipe to, and specify the `--directory` to point to our newly created directory (the one with the `samples.tsv` and `config.yaml` in it).

This puts all your results and outputs in that new directory, which also includes the configuration (good for reproducibility). 

Using a different `--directory` for each run will also easily allow you to repeat analyses with different tools and parameters, which is useful for data exploration. You will only need to create a new copy of the `config.yaml` file per run, each in a separate directory, specify your settings, and start the pipeline.


# Processing of the mapped reads

We offer many optional steps to process the mapped reads, before the variant calling. Here, we explore their order.

 1. First, reads are mapped, using the selected `mapping-tool` of the config file.
 2. Reads are then sorted, and the units (different sequencing runs of the same biological sample/library) are merged. The output of these steps are `mapping/sorted` and `mapping/merged`.
 3. Next, optionally, if `filter-mapped-reads` is set, `samtools view` is used for filtering. Output in `mapping/filtered`.
 4. Next, optionally, if `clip-read-overlaps` is set, `bam clipOverlap` is used to clip paired end reads. Output in `mapping/clipped`.
 5. Now, optionally, duplicates can be removed, depending on `remove-duplicates` and `duplicates-tool`, using either `Picard MarkDuplicates` or `dedup`. Output in `mapping/dedup`.
 6. Finally, optionally, if `recalibrate-base-qualities` is set, the nucleotide base quality scores of the reads are recalibrated, using `GATK BaseRecalibrator`. Output in `mapping/recal`.

Whichever steps are activated, the respective next in the list uses the output of the corresponding previous one as its input. The resulting bam files are then used for all downstream processing, such as variant calling. This is also the case when only the mapping is being run (see below, `all_bams`).

To avoid confusion, and for convenience, the final set of bam files (one per sample) that are going to be used for the subsequent steps of the pipeline (in particular, the variant calling) are provided in the directory `mapping/final` as symlinks to whichever is the last and final step of the above steps.

Note also that some tools such as the bam QC tools (`samtools stats`, `samtools flagstat`, `Picard CollectMultipleMetrics`, `qualimap`) offer to instead run on the mapped, sorted, and merged reads only, that is, as they are produced by step 2 in the above list. This is offered in case users want to see the "raw" mapping QC, instead of the one after the other processing steps as listed above. This can be changed in the `config.yaml` if needed.

<details>
<summary>[Expand] A note on the behavior before grenepipe v0.12.0.</summary>

The order of steps was different prior to grenepipe v0.12.0, where we worked on un-merged bam files, one per unit per sample, instead. That is, the "merging" of different units of the same sample did not happen on the bam files, but instead we forwarded all bam files of a sample to the selected variant caller. This usually works, as the bam files contain Read Group information that identifies them as the same sample. But still, this approach was not the most efficient way, and might have confused some downstream tools. So all releases since v0.12.0 merge the bam files per sample (all its units) first.

One down side of this old approach was that samples where the same biological material was sequenced multiple times could contain duplicate reads in its units (i.e., its re-sequencing runs) that were marked and removed as duplicates _within_ each bam file (by step 5 of the above process), but were still duplicates _between_ the samples (i.e., two bam files containing the same read). Those would not be marked/removed, and hence might have influenced downstream steps. With the new approach, duplicates are marked and removed _after_ merging, so that those between-units duplicates are also found.
</details>


# Running only parts of the pipeline

Sometimes, you do not want to run all steps of the pipeline. To this end, we offer some shortcuts to stop the run early:

 * Only run the **reference genome preparation** step.

       snakemake [other options] all_prep

   This can be useful if you want to start several runs of grenepipe with the same reference genome, but different config files (e.g., for exploring the effects of different tools and parameters). In that case, if you started all runs at the same time, they would all be trying to process the reference genome simultaneously, which might lead to corrupt files. Running the preparation step once before makes sure that all later runs already have the necessary index files etc, and do not try to create them again, thus avoiding clashes.

 * Only run **quality control**, see also [this page](https://github.com/moiexpositoalonsolab/grenepipe/wiki/Report-and-Quality-Control#multiqc).
   
       snakemake [other options] all_qc

   This will produce all quality control statistics, including the MultiQC report.
   Note that this might still need to run the whole variant calling if you activated SnpEff or VEP, or bcftools stats, as those will be included in the MultiQC report, and they depend on the variants to be called. Deactivate them in the config to avoid this.

 * Only run the **mapping**, to get a set of bam files.
   
       snakemake [other options] all_bams

   This will yield all bam files that are requested in the config, i.e., just the sorted and merged bams, the samtools filtered bams (e.g., for ancient DNA), the clipped bams, the duplicate-marked bams, or the base quality recalibrated bams, in their respective output directories, depending on whether these options are activated in the config, as explained above. These bam files are all based on the mapped files, sorted by coordinate, and merged by sample, that is, combining all units (independent sequencing runs) per sample into one bam file. That means, the respective last bam files as listed represent the same data that would also be used for variant calling downstream (if that part of the pipeline is being run).

   This step also outputs a list of symlink files in `mapping/final` that link to the final bam files that the pipeline produces after all the above steps in the mapping. These are meant as a user convenience, to make it easier to decipher which bam files are the ones being used for the variant calling.

   With these final mapped files (or any other given set of bam files), it is then also possible to _start_ the pipeline from that set of bam files, for instance to combine multiple runs. See below for details.

 * Only run the **mapping and mpileup** creation.
   
       snakemake [other options] all_pileups

   This is the same as the above `all_bams` step, but additionally creates the `mpileup` files as specified in the config "settings:pileups" list. Note that in order for this target to do anything at all, at least one of the pileup options has to be activated in the config file.

Furthermore, snakemake offers to just run certain rules, and has some other tricks up its sleeve, see their [command line interface](https://snakemake.readthedocs.io/en/v6.0.5/executing/cli.html) for details.


# Running the variant calling from a set of bam files

In certain circumstances it might be useful to skip the initial fastq-based steps (trimming, mapping, read filtering), and instead start the pipeline from a set of bam files. This can help exploring the right parameters, or to merge distinct runs for a combined variant calling (as long as they use the same reference genome). In this case, only the steps downstream of the mapping are executed: The variant calling, and the quality control (which, for convenience, is also run on the bam files themselves).

In order to use this feature, we need to replace the [Samples table](https://github.com/moiexpositoalonsolab/grenepipe/wiki/Setup-and-Usage#samples-table) that is usually used to list the `fastq` files of the samples with a "mappings" table, listing the `bam` files per sample instead. To this end, the configuration (`config.yaml`) has an entry `data: mappings-table`, which works essentially the same as the `samples-table` of the normal pipeline. If that entry is given, then the `samples-table` entry is ignored (it needs to be left in the config file though, so that the syntax check still succeeds), and instead the mappings table is used.

The `mappings-table` then needs to point to a tab-separated file that lists all sample names and the absolute (!) paths to their `bam` files:

    sample	bam
    S1	/path/to/S1.bam
    S2	/path/to/S2.bam
    S3	/path/to/S3.bam

A typical way to get just bam files is the `all_bams` rule as explained above, which runs grenepipe for only the mapping, and stops there. After the mapping, the final bam files (which would then used for variant calling) can be found in `mapping/final`. Use these files (or a subset as needed) to create the above table. When running grenepipe, this table is also produced in `mapping/final.tsv`. That means, for instance, when you want to combine the variant calling process of grenepipe by re-using mapped bam files from other runs, you can use these tables, and merge them into one larger table (mind that the header line only should appear once in the beginning), and then run variant calling from there.

Alternatively, if you already have bam files from some other context outside of grenepipe, you can instead create this table yourself. At the time being, we do not provide a script equivalent to the [`generate-table.py` script](../wiki/Setup-and-Usage#generate-the-table-automatically) for this use case though. The mapping table file is however less complex, and so hopefully easy to create. As the bam files are expected to be per sample (all reads in a single bam file), there are no units here (e.g., from re-sequencing a library). This is similar to the normal workflow, were the variant calling is run on the merged files per sample as explained above. 

In summary: To use this feature, create a new directory, place the `config.yaml` file in there, and adjust the `data: mappings-table` setting to point to a table listing your bam files. Then run grenepipe on that directory as usual. That is all - with that, the pipeline will start variant calling on these bam files. All settings in the `config.yaml` related to fastq and bam processing are ignored, and only the settings for variant calling are used. 

Note: We recommend to start such a run with a new directory, only containing the `config.yaml` and the table listing the bam files. Do not copy or move the bam files themselves to this directory - they can stay where they are, and only need to be listed in the table. Otherwise, [this](https://github.com/moiexpositoalonsolab/grenepipe/issues/64) can happen.


# Ancient DNA (aDNA)

A more advanced use case is that of ancient DNA. In that case, similar to the above section, we usually do not want to run the whole pipeline - variant calling might not be of interest. Instead, typically, we want to run all steps _prior_ to the usual calling step, that is, trimming, mapping, duplicate removal, and furthermore the damage control tools.

To achieve that, we can use the same above methods of running only parts of the pipeline. Two approaches are to run either `all_bams` or `all_qc`, as explained in the section above. The former will only run everything up until (and including) the mapping, with all its associated steps (clipping, duplicate removal, base recalibration) as far as those steps are activated in the `config.yaml`. The latter will additionally run the QC steps, which also include the two damage profiling tools (`mapdamage` and `damageprofiler`) if those are activated in the `config.yaml`. The bam files resulting from these steps can then be used for downstream analyses with external tools as needed.

Note however that some of the optional step in the `config.yaml`, such as `snpeff`, `vep`, and `bcftools-stats`, require the filtered VCF as input. Hence, if you want to run the QC steps, but without any VCF-related steps, you may not activate these steps. Before submitting any large jobs to the cluster, we recommend to run `snakemake [other options] -nq`, which is a dry run summary that lists all steps that would be executed - and use this to check that only the intended steps are being listed. You can further use `snakemake [other options] -n --reason` to list the reason for every step being run, if you need to investigate why certain steps are listed.


# Pool sequencing (Pool-seq)

Although grenepipe is to a large extend about calling variants from sequenced individuals, we also offer tools that are useful for pool-sequencing data, where each sample is obtained from genetic material of a whole pool of individuals (of the same species). This can be a cost effective way to assess diversity and changes in allele frequencies, for example in Evolve and Resequence experiments. See for example [here](https://www.biorxiv.org/content/10.1101/2022.02.02.477408v2.abstract) for some details and experiments with that approach.

For Pool-seq, we do generally not recommend to run any variant calling. This is because the typical callers operate under the assumption that each sample represents reads from one individual, and their statistical models hence do not hold up for pooled data - resulting in invalid and noisy calls. See again [here](https://www.biorxiv.org/content/10.1101/2022.02.02.477408v2.abstract) for comparisons of different approaches, and an evaluation of the effects of invalid usage of variant callers on Pool-seq data.

Instead, it is better to work with the allele frequencies obtained from the mapped reads directly. For each sample - representing a pool of individuals - we just count the bases at each position, and compute the frequency of any alternative base compared to the reference base (based on the reference genome). For grenepipe, this means that we only want to run the workflow up until the mapping step (and QC as needed), but do not run variant calling. See above for how to do this.

Furthermore, we recommend checking out our tool [grenedalf](https://github.com/lczech/grenedalf), which is specifically written for analyzing Pool-seq data. It computes some typical statistics, and can also generally help with file processing, such as generating a allele frequency table from the mapping bam files produced here.


# Frequency calling from Pool-seq data with HAF-pipe

Furthermore, in many types of Pool-seq experiments where populations are sequenced over multiple generations, we often have a founder generation of individuals that we can use to improve the statistical quality of the frequencies. In grenepipe, we offer to run [HAF-pipe](https://github.com/petrov-lab/HAFpipe-line), which is a tool to calculate haplotype-inferred allele frequencies from pool-seq data and founder SNP profiles.

After setting the necessary files and parameters in the `hafpipe` section of the `config.yaml`, run

    snakemake [other options] all_hafpipe

to obtain the frequency files. We improve upon the original HAF-pipe, which outputs individual files per sample and per chromosome, by creating a combined table containing all frequencies in the file "hafpipe/all.csv".

See the `hafpipe` section in the `config.yaml` for more details and information.


# Un-assembled reference genomes with many contigs/scaffolds

For some reference genomes, not all chromosomes/contigs have been fully assembled yet, and instead the reference genome consists of many small contigs/scaffolds. As some of the steps in the workflow however parallelize over contigs (for speed), this can lead to a large number of jobs being created, which in particular can cause issues when running in cluster environments. It will slow down the snakemake execution itself, but also might start hundreds of thousands of jobs, which is rarely a good idea.

To solve this issue, use the setting `contig-group-size` in the `config.yaml`. See there for more details and an explanation of how this feature works. In short, it runs the computation for several contigs in a single job, without however affecting the produced output.


# Re-using conda environments

With the typical setup, snakemake unfortunately stores all conda environments inside the specified `--directory`. That means, all conda environments are downloaded again and again for each `--directory` (i.e., each run of the pipeline) that we use. This is of course not desirable (and it is mysterious why snakemake behaves that way), so let's avoid that by setting

    snakemake [other options] --conda-prefix ~/path/to/my/software/conda-envs

This stores all conda environments in the specified directory. This can be in your home directory (`~/conda-envs`) for example. Just make sure to use the same prefix for every run.


# Cluster environments with different file system partitions

Many clusters have different file system partitions, intended for different use cases. Often, there is long-term storage (typically backed-up), and so-called scratch space, which is meant for faster file access. This temporary storage is often recommended for fast access of large files - such as what we need in grenepipe.

Hence, when your cluster offers such a scratch partition, we recommend to copy your input fastq files onto this partition (typically, you want to _copy_ instead of _move_, to ensure that a backed-up version of the files remains). To this end, you can use the [`tools/copy-samples.py`](https://github.com/lczech/grenepipe/blob/master/tools/copy-samples.py) script. The script also allows to clean up sample and file names with invalid or difficult characters, which might be useful as well.

Furthermore, it is recommended to use a [working directory](../wiki/Advanced-Usage#working-directory) for running grenepipe that is also located on that scratch space, for the same reasons. See above for details on this. Furthermore, see our [Cluster and Profiles](../wiki/Cluster-and-Profiles) page for more details on running grenepipe on clusters.
