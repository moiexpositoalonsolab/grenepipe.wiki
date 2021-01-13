The annotation tool [snpEff](https://pcingola.github.io/SnpEff/) annotates variants 
and predicts their effects on genes by using an interval forest approach.

In grenepipe, snpEff is used when the [`config.yaml`](https://github.com/lczech/grenepipe/blob/master/config.yaml)
key `settings: snpeff` is set to `true` (default). 

## Reference genome

For snpEff to work, we need to select a reference genome (by name) that snpEff understands.

1.  First, we install snpEff in a conda environment, so that we can work cleanly.

    Create the file `env-snpeff.yaml`:
    ```
    channels:
      - conda-forge
      - bioconda
    dependencies:
      - snpeff =4.3.1t
    ```

    Now, create and activate the conda environment:
    ```
    conda env create --name snpeff --file env-snpeff.yaml
    conda activate snpeff
    ```

2.  Next, find the name of your reference genome in the snpEff database.
    Here, we filter the database for some term that we expect to find.
    Of course, change "thaliana" to what you are looking for,
    or just omit the grep to get the whole list.

    ```
    snpEff databases | grep -i "thaliana"
    ```

3.  The first column of the output is what we are looking for:
    `Arabidopsis_thaliana` is the name of the reference genome for A. thaliana in the snpEff database.
    Put this name into your `config.yaml` file at the `data: reference: name` key.

With a correct name in place, grenepipe will take care of downloading the respective snpEff databases.

## Output format

Also note that SnpEff changed its output format at some point, which can be changed for backwards
compatibility via the `-formatEff` option, see https://pcingola.github.io/SnpEff/se_commandline/
for details. That option can set via your `config.yaml` file (along with other needed options of
course) as needed under the key `params: snpeff: extra`.
