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