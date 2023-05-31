# Welcome to the bohra wiki!!
Thanks for checking out the bohra wiki! Here you will find information regarding installation options, pipeline options, setting up a run and see some sample reports.

Bohra is microbial genomics pipeline, designed predominantly for use in public health, but may also be useful in research settings. At a minimum the pipeline takes as input a tab-delimited file with the isolate IDs followed by the path to READ1 and READ2, where reads are illumina reads (other platforms are not supported at this stage).

Bohra was inspired by Nullarbor (https://github.com/tseemann/nullarbor) to be used in public health microbiology labs for analysis of short reads from microbiological samples. The workflow itself is written in [Nextflow](https://www.nextflow.io) with a 'runner' tool for setup, written in python.

# The pipeline
Overall the bohra workflow has 7 modules

![](https://github.com/MDU-PHL/bohra/blob/161710fc3d5b0c750b4b60cfb6c7f5449a15ee31/workflow.png)


## Preview


