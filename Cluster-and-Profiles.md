To fully leverage cluster environments, rules can be executed as individual jobs, running in parallel.
Snakemake provides so-called [profiles](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles)
to wrap the configurations necessary for each cluster environment.

In grenepipe, we provide a starting point for snakemake profiles, which might come in handy when running the pipeline locally or in a cluster environment. Our profiles are located in [`grenepipe/profiles`](https://github.com/lczech/grenepipe/tree/master/profiles).

## Usage

Typically, cluster environments provide a "login node" from which you submit jobs to the "compute nodes" of the cluster. In such a setup, you want to make sure that snakemake keeps running and submitting jobs for you, even when you close your terminal session on the login node. To this end, we recommend using Unix/Linux tools such as [tmux](https://en.wikipedia.org/wiki/Tmux) or [screen](https://en.wikipedia.org/wiki/GNU_Screen), which enable you to detach your session, and return to it later.

Then, you need to tell snakemake to actually use the cluster profile, so that jobs are not accidentally run on the login node.

Example: 

    snakemake [other options] --profile profiles/slurm

for our default `slurm` profile. Add or edit profiles as needed for your cluster environment.

Alternatively, snakemake looks for profiles in `~/.config/snakemake`. Hence, you can also copy
the contents of the `local` or the `slurm` subdirectory to that location on your system, 
and then do not need to specify `--profile` each time when calling snakemake.

## Profiles

### Local

The [`local`](https://github.com/lczech/grenepipe/tree/master/profiles/local) profile is meant 
as a helper to not having to set all necessary settings by hand each time snakemake is called.
Not really needed, but if you find yourself using a lot of individual snakemake settings, it might come in handy.

### Slurm

The [`slurm`](https://github.com/lczech/grenepipe/tree/master/profiles/slurm) profile is based 
on the [Snakemake Profiles cookiecutter template](https://github.com/Snakemake-Profiles/slurm), 
and is a general starting point for running grenepipe on slurm-based clusters that should work 
out of the box on most systems.

We also extended the original template as follows:
 - Slurm log files are collected in a subdirectory, instead of cluttering the main directory.
 - We write some more debugging log files that list how jobs are submitted to the cluster.
 - Some more quality of life additions and fixes, nicer output, etc.

There are two files of interest for customization:

 - `config.yaml`: General snakemake configuration, similar to what the above "local" profile offers.
   It also sets the submission scripts for slurm as needed.
 - `cluster_config.yaml`: This file contains per-rule customization, for example, execution times,
   memory limits, partitions and user names to use for the submission, etc.

The latter file is also important to set further slurm attributes that would normally go directly
into the submission script (via `#SBATCH` lines for example). Simply add those lines as key-value pairs
similar to the ones already present in our `cluster_config.yaml` - that is, either to the `__default__`
category for all jobs, or in sub-categories for individual rules only.

### Memex

The [`memex`](https://github.com/lczech/grenepipe/tree/master/profiles/memex) profile is a specialization 
of the above slurm profile for the Carnegie Science cluster 
["memex"](https://carnegiescience.edu/memex). It here serves as an example of how to customize
the profiles even more.

Note that we re-used the submission scripts via symlinks, 
and only copied the two config files to the memex profile directory.