Many tools report their output statistics via [MultiQC](https://multiqc.info/).
We store the resulting `html` file in `qc/multiqc.html` for each run.

We also offer to automatically generate a Snakemake report for a run of the pipeline

    snakemake --directory my-analysis --report my-analysis/report.html

This can of course also be used without the `--directory` option.

For this to work, the Python packages networkx and pygraphviz must be installed:

    sudo apt-get install python3-dev graphviz libgraphviz-dev pkg-config python-pip
    sudo pip install networkx pygraphviz
