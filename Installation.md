# Recommended
Bohra is a complex workflow with many dependencies, not all of which play well together. Bohra is best installed with conda using the instructions below. The bohra workflow is best run with `conda >= 22.9` If you are running with a lower version it is STRONGLY recommended you update. If you choose not there maybe unexpected behaviour!!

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

### Updating `conda`

If you need to update your conda installation, you should run 
```
conda install -n base conda
```
This will install the latest version of conda.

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

# Apptainer (highly recommended)

If you would like to use apptainer instead of conda to install bohra, this can be beneficial as environments can change with conda versions leading to some unexpected behaviours.

```
apptainer pull docker://kristyhoran/bohra:v2.3.9
```

# A note on assemblers
`bohra` comes standard with [`shovill`](https://github.com/tseemann/shovill) as its default assembler (with spades version >= 3.15). In our experience this is a top all round performer for the majority of pathogens that are observed in our public health laboratory. However, if you would like to use spades or skesa, you are ofcourse free to. The standard `bohra` installation described above, also has spades version 3.13 and skesa version 2.4 as standard. It is possible to provide `spades` with additional options (for example `--cov-cutoff auto`). In addition, for the brave amongst you - you can always use a custom version of spades (or skesa). 
1. Setup a bespoke spades environment with the version of your choice
```
conda create -n bohra-spades spades=<Your_favorite_version>
```
2. Then setup the rest of the `bohra` dependencies
```
conda activate bohra
bohra init
```
This will NOT override your new `bohra-spades` environment, it will check that it is present and then move on. 

If there are particular versions of any of the tools `bohra` uses that you would like to update you can follow this same pattern. However, be aware that there may be unexpected errors or results, particularly if older versions are used. You can also reach out and request a particular tool or version be included.



