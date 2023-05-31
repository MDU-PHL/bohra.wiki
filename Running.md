# Choosing your pipeline
`bohra` is made up of modules, these modules are grouped together into 7 possible pipelines. All pipelines require at least an input file with the sample ID and paths to read 1 and read2. If you have these files in a folder somewhere you can use 
```
bohra generate_input --read_path <path_to_reads>
```
This will output a file called `isolates.tab` which can be used for all `bohra` pipelines.

All `bohra` pipelines will run through a setup step, checking inputs and setting up the directory and then output a nextflow command to run the pipeline. You can also use `--proceed` to automatically jump into the pipeline, once setup is complete.

## Preview
The preview pipeline is great if you have an unfamilar dataset and just want to get a basic overview of each sequence and its suitability. This pipeline will generate basic read statistics, kmer IDs and also a mash tree so that you can identify anything that is particularly out pof place. To run this pipeline, all you need is the input file described above. 

```
bohra run -i isolates.tab
```

## SNPS
The SNP pipeline can be used if you simply want to identify variants in your genomes and don't require any assembly or typing. You will need the input file and a reference (both .gbk and .fa are supported).
```
bohra run -i isolates.tab -p snps --no_phylo -r <path_to_reference>
```
You can also provide a mask file to be used in the calculation of the core genome, to mask sites or phage or other areas of the genome that you wish to not be included in the core. This file should be a bed file
```
bohra run -i isolates.tab -p snps --no_phylo -r <path_to_reference> -m mask.bed
```
This will genrate all `snippy` output files, core genome alignments (from snippy-core) and pairwise SNP distance matrix, as well as read assessment and kmer ID.
## Phylogeny
If you would like to generate a core genome alignment and also a phylogenetic tree you can run the phylogeny pipeline
```
bohra run -p phylogeny -i isolates.tab -r <path_to_reference> -m mask.bed (optional)
```
OR 
```
bohra run -i isolates.tab -p snps -r <path_to_reference> -m mask.bed (optional)
```
This will generate all the same files as the SNPs pipeline but also a phyologenetic tree.

