To fully leverage cluster environments, rules can be executed as individual jobs, running in parallel. See the [Snakemake Cluster Execution](https://snakemake.readthedocs.io/en/stable/executing/cluster.html) page for details. Snakemake provides so-called [profiles](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles)
to wrap the configurations necessary for each cluster environment.

In grenepipe, we provide a starting point for Snakemake profiles, which might come in handy when running the pipeline locally or in a cluster environment. Our profiles are located in [`grenepipe/profiles`](https://github.com/lczech/grenepipe/tree/master/profiles). Currently, we provide profiles for the [slurm workload manager](https://slurm.schedmd.com/documentation.html). See [the Snakemake-Profiles repository](https://github.com/Snakemake-Profiles) for templates for other cluster environments.

## Usage

Typically, cluster environments provide a "login node" from which you submit jobs to the "compute nodes" of the cluster. In such a setup, you want to make sure that Snakemake keeps running and submitting jobs for you, even when you close your terminal session on the login node. To this end, we recommend using Unix/Linux tools such as [tmux](https://en.wikipedia.org/wiki/Tmux) or [screen](https://en.wikipedia.org/wiki/GNU_Screen), which enable you to detach your session, and return to it later.

That is, on the login node, start a screen or tmux session. In that session, start Snakemake with grenepipe as described below. Do not submit this main Snakemake command as a job itself - we do not want it to stop once that job runs out of time or the like. This main Snakemake call needs only few resources, as it merely submits and checks the actual compute jobs, so it is okay to run this on the login node. With the cluster profiles setup as described below, the actual compute jobs are then automatically submitted to the cluster compute nodes by Snakemake.

For this, you need to tell Snakemake to actually use the cluster profile, so that jobs are not accidentally run on the login node.

Example: 

    snakemake [other options] --profile profiles/slurm

for our default `slurm` profile. Add or edit profiles as needed for your cluster environment.

Alternatively, Snakemake looks for profiles in `~/.config/snakemake`. Hence, you can also copy
the contents of the `local` or the `slurm` subdirectory to that location on your system, 
and then do not need to specify `--profile` each time when calling Snakemake.

## Profiles

### Local

The [`local`](https://github.com/lczech/grenepipe/tree/master/profiles/local) profile is meant 
as a helper to not having to set all necessary settings by hand each time Snakemake is called.
Not really needed, but if you find yourself using a lot of individual Snakemake settings, it might come in handy.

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

 - `config.yaml`: General Snakemake configuration, similar to what the above "local" profile offers.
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