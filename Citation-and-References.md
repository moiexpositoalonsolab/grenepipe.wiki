## Citation

To cite grenepipe itself, please use

> Lucas Czech, Moises Exposito-Alonso.<br/>
> grenepipe: A flexible, scalable, and reproducible pipeline to automate variant calling from sequence reads.<br/>
> 2021, manuscript in preparation.

Furthermore, please do not forget to cite all tools that you selected to be run for your analysis.

## Read trimming

**AdapterRemoval**
> Lindgreen S.<br/>
> AdapterRemoval: Easy cleaning of next-generation sequencing reads.<br/>
> BMC Res Notes. 2012.<br/>
> doi:10.1186/1756-0500-5-337

> Schubert M, Lindgreen S, Orlando L.<br/>
> AdapterRemoval v2: Rapid adapter trimming, identification, and read merging.<br/>
> BMC Res Notes. 2016.<br/>
>  doi:10.1186/s13104-016-1900-2

**Cutadapt**
> Martin M. <br/>
> Cutadapt removes adapter sequences from high-throughput sequencing reads. <br/>
> EMBnet journal. 2011. <br/>
> doi:10.14806/ej.17.1.200

**fastp**
> Chen S, Zhou Y, Chen Y, Gu J. <br/>
> fastp: an ultra-fast all-in-one FASTQ preprocessor. <br/>
> Bioinformatics. 2018. <br/>
> doi:10.1093/bioinformatics/bty560

**skewer**
> Jiang H, Lei R, Ding S-W, Zhu S. <br/>
> Skewer: a fast and accurate adapter trimmer for next-generation sequencing paired-end reads. <br/>
> BMC Bioinformatics. 2014. <br/>
> doi:10.1186/1471-2105-15-182

**trimmomatic**
> Bolger AM, Lohse M, Usadel B. <br/>
> Trimmomatic: A flexible trimmer for Illumina sequence data. <br/>
> Bioinformatics. 2014. <br/>
> doi:10.1093/bioinformatics/btu170

## Read mapping, duplication removal, and quality score recalibration

**Bowtie 2**
> Langmead B, Salzberg SL. <br/>
> Fast gapped-read alignment with Bowtie 2. <br/>
> Nat Methods. 2012. <br/>
> doi:10.1038/nmeth.1923

**bwa mem**
> Li H, Durbin R. <br/>
> Fast and accurate short read alignment with Burrows-Wheeler transform. <br/>
> Bioinformatics. 2009. <br/>
> doi:10.1093/bioinformatics/btp324

**Picard MarkDuplicates**
> Broad Institute. <br/>
> Picard toolkit. <br/>
> GitHub repository, online: http://broadinstitute.github.io/picard/. Broad Institute; 2018.

**DeDup**
> Peltzer A, Jäger G, Herbig A, Seitz A, Kniep C, Krause J, et al. <br/>
> EAGER: efficient ancient genome reconstruction. <br/>
> Genome Biol. 2016. <br/>
> doi:10.1186/s13059-016-0918-z

**GATK BaseRecalibrator**

## Damage profiling

**mapDamage**
**DamageProfiler**

## Variant calling, genotyping, and filtering

**bcftools call**
> Li H. <br/>
> A statistical framework for SNP calling, mutation discovery, association mapping and population genetical parameter estimation from sequencing data. <br/>
> Bioinformatics. 2011. <br/>
> doi:10.1093/bioinformatics/btr509

**freebayes**
> Garrison E, Marth G. <br/>
> Haplotype-based variant detection from short-read sequencing. <br/>
> arXiv. 2012. Available: http://arxiv.org/abs/1207.3907

> Neph S, Kuehn MS, Reynolds AP, Haugen E, Thurman RE, Johnson AK, et al. <br/>
> BEDOPS: high-performance genomic feature operations. <br/>
> Bioinformatics. 2012;28. <br/>
> doi:10.1093/bioinformatics/bts277

**GATK HaplotypeCaller**, **GATK SelectVariants**, **GATK VariantFiltration**, **GATK VariantRecalibrator**
> McKenna A, Hanna M, Banks E, Sivachenko A, Cibulskis K, Kernytsky A, et al. <br/>
> The Genome Analysis Toolkit: A MapReduce framework for analyzing next-generation DNA sequencing data. <br/>
> Genome Res. 2010. <br/>
> doi:10.1101/GR.107524.110

## Quality control, statistics, SNP annotation, reporting

**FastQC**
> Andrews S. <br/>
> FastQC: a quality control tool for high throughput sequence data. <br/>
> Online: https://www.bioinformatics.babraham.ac.uk/projects/fastqc. <br/>
> Babraham Bioinformatics, Babraham Institute, Cambridge, United Kingdom; 2010. 

**samtool stats** and **samtool flagstat**
> Li H, Handsaker B, Wysoker A, Fennell T, Ruan J, Homer N, et al. <br/>
> The Sequence Alignment/Map format and SAMtools. <br/>
> Bioinformatics. 2009. <br/>
> doi:10.1093/bioinformatics/btp352

**QualiMap**
> Okonechnikov K, Conesa A, García-Alcalde F. <br/>
> Qualimap 2: Advanced multi-sample quality control for high-throughput sequencing data. <br/>
> Bioinformatics. 2016. <br/>
> doi:10.1093/bioinformatics/btv566

**Picard CollectMultipleMetrics**

**snpEff**
> Cingolani P, Platts A, Wang LL, Coon M, Nguyen T, Wang L, et al. <br/>
> A program for annotating and predicting the effects of single nucleotide polymorphisms, SnpEff: SNPs in the genome of Drosophila melanogaster strain w1118; iso-2; iso-3. <br/>
> Fly . 2012. <br/>
> doi:10.4161/fly.19695

**MultiQC**
> Ewels P, Magnusson M, Lundin S, Käller M. <br/>
> MultiQC: Summarize analysis results for multiple tools and samples in a single report. <br/>
> Bioinformatics. 2016. <br/>
> doi:10.1093/bioinformatics/btw354

## Additional references

**Snakemake**
> Köster J, Rahmann S. <br/>
> Snakemake--a scalable bioinformatics workflow engine. <br/>
> Bioinformatics. 2012. <br/>
> doi:10.1093/bioinformatics/bts480

**Bioconda**
> Grüning B, Dale R, Sjödin A, Chapman BA, Rowe J, Tomkins-Tinch CH, et al. <br/>
> Bioconda: A sustainable and comprehensive software distribution for the life sciences. <br/>
> Nat Methods. 2018. <br/>
> doi:10.1038/s41592-018-0046-7

**Fastq file format**
> Cock PJA, Fields CJ, Goto N, Heuer ML, Rice PM. <br/>
> The Sanger FASTQ file format for sequences with quality scores, and the Solexa/Illumina FASTQ variants. <br/>
> Nucleic Acids Res. 2009. <br/>
> doi:10.1093/nar/gkp1137

**Fasta file format**
> Pearson WR, Lipman DJ. <br/>
> Improved tools for biological sequence comparison. <br/>
> Proceedings of the National Academy of Sciences. 1988. <br/>
> Available: http://www.pnas.org/content/85/8/2444.abstract

**VCF file format**
> Danecek

**GrENE-net**
> Genomics of rapid Evolution in Novel Environments network (GrENE-net). Available: https://grenenet.org/
