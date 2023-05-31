# Recommended
Bohra is a complex workflow with many dependencies, not all of which play well together. Bohra is best installed with conda using the instructions below.

1. Make sure you have a current version of `miniconda` - Instructions for installation can be found [here](https://docs.conda.io/en/latest/miniconda.html)

2. Get the `bohra` base environment. This environment has the `bohra` runner script installed and is the environment where `bohra` should be run.
```
conda create -n bohra bohra
```
3. Install all the `bohra` dependencies. 
```
conda activate bohra
bohra init
```
This will create environments for all of the dependencies and also download [`babykraken`](https://github.com/MDU-PHL/babykraken) if you do not already have a kraken2 default database set up.
4. Test your installation
```
bohra test
```
This will download and test a small dataset of _L. monocytogenes_ reads and a reference genome for testing.

# Other options
For those who like a challenge, you can also generate your own conda environments for `bohra` or try to install them all in a single environment (NOT recommended). However, unexpected behaviour may be observed where there are clashes of versions or dependencies of each of the tools. If the recommended route for installation is not available to you, please contact us at the issues page for help!
* nextflow
* snippy
* snp-dists
* iqtree
* kraken2
* seqkit
* any2fasta
* gubbins           
* csvtk
* panaroo
* mob_suite
* shovill
* spades
* skesa
* abritamr
* mlst
* prokka
* mash
* quicktree
* newick_utils    


