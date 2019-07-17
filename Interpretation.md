## Introduction
Determination and interpretation of genomic relatedness aims to find groups within a dataset and calculate the distances between individual isolates within those smaller groups. It can be performed using many methods, including but not limited to single-linkage analysis of pairwise SNP distances and application of SNP thresholds, as well as algorithms such as heirBAPS or tools like ClusterPicker.  The choice of method used to determine genomic relatedness should be dependent upon the species involved, the context of the analysis and may involve incorporation of additional information and domain knowledge.

## Examination of the dataset

The quality of the dataset is important when determining and interpreting genomic relatedness. The bohra pipeline provides some supplementary anaylsis which may be used to establish the validity of the dataset. In particular, the quality and depth of coverage of the sequencing should both be > 30 (based on MMS103 and MMS147 validation), isolates that do not adhere to these thresholds should be removed from the analysis and the bohra rerun (see Running). 

Other considerations that may impact an analysis include poor or outlying assemblies that may indicate that an isolate is not be suitable for analysis. In addition, the percentage of the genome which aligned to the reference (low percentage alignment would indicate that the reference could be reconsidered), distribution of the SNPs across the genome (a high concentration may indicate mobile elements). Observations that indicate poor assembly, alignment or the presence of mobile elements do not preclude the inclusion of an isolate in an analysis, but may be incorporated into the interpretation. 


Primarily the characteristics of the dataset should inform the choice of approach to determine genomic relationships. Characteristics that should be noted are phylogenetic characterstics, the distribution of pairwise distances (homogeneity of the dataset) as well as the year of sampling (where this information is not provided the prefix of the MDU ID may be a useful indicator)

## Choosing a method for determination of genomic relatedness

_Single-linkage clustering_

Calculating pairwise SNP distances followed by single-linkage clustering and application of thresholds can be implemented for many species routinely analysed at MDU. As demonstrated in section 8.2.2 of V0154 and in published studies it is useful for point source outbreaks. In addition, it can also be used in genomic surveillance for some species (such as M tuberculosis). 