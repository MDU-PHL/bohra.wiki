# Welcome to the bohra wiki!!
Thanks for checking out the bohra wiki! Here you will find information regarding installation options, pipeline options, setting up a run and see some sample reports.

Bohra is microbial genomics pipeline, designed predominantly for use in public health, but may also be useful in research settings. At a minimum the pipeline takes as input a tab-delimited file with the isolate IDs followed by the path to READ1 and READ2, where reads are illumina reads (other platforms are not supported at this stage).

Bohra was inspired by Nullarbor (https://github.com/tseemann/nullarbor) to be used in public health microbiology labs for analysis of short reads from microbiological samples. The workflow itself is written in [Nextflow](https://www.nextflow.io) with a 'runner' tool for setup, written in python.

# The pipeline
Overall the bohra workflow has 7 modules.

![](https://github.com/MDU-PHL/bohra/blob/161710fc3d5b0c750b4b60cfb6c7f5449a15ee31/workflow.png)

1. Read assessment - assesses the sequence data input, number of reads, Qscore, estimated genome size and coverage. This module also uses kraken2 to determine kmer ID.
2. Preview - this module uses mash and quicktree to provide a rapid overview of the sequences you provided.
3. SNPs - with use the reads and reference provided to identify variants, calculate the core genome and determine pairwise SNPs
4. Phylogeny - uses the results of the SNPs module to make a ML tree using iqtree
5. Assemble - will assemble the reads provided using shovill, spades or skesa. This step will also annotate the assemblies and determine the quality metrics of the assemblies. _You can provide pre-made assemblies and then just annotation and quality will be undertaken_.
6. AMR and typing - this module uses assemblies to identify AMR determinants, MLST and also serotyping.
7. Panaroo - this module uses the gff files create in module 5 to calculate the pangenome of the dataset. This is only performed as part of the full pipeline.


## Preview


