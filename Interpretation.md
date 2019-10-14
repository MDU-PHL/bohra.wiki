## Introduction
Determination and interpretation of genomic relatedness aims to find groups within a dataset and calculate the relative distances between individual isolates within those smaller groups. It can be performed using many methods, including but not limited to single-linkage analysis of pairwise SNP distances and application of SNP thresholds, as well as algorithms such as heirBAPS.  

The interpretation of genomic relatedness is an iterative process, the requestor or epidemiologist of record is a vital participant in the interpretation. Results must be discussed with the requestor or epidemiologist until they are satisfied with the level of resolution the analysis has provided.

If the analysis is part of an ongoing job request, for example surveillance or MJOI with an accepted interpretive method, this method should be continued. However, if the analysis is a new analysis, a best-practice approach should be chosen from the literature. This is an approach that is widely used by public health laboratories and is relevant to the species or species sub-type and the specific use case, with peer reviewed publications. If there is none available, then single-linkage clustering with SNP distance thresholds should be applied and resolution of dataset assessed and data presented to the requestor or epidemiologist of record. This process is detailed below in the decision tree represented in Figure 1.

![](https://bioinformatics.mdu.unimelb.edu.au/~khhor/images/cluster_interpretation.png)
*Figure 1: Decision tree for process of interpretation of genomic relatedness*




## Examination of the dataset

The quality of the dataset is important when determining and interpreting genomic relatedness. The bohra pipeline provides some supplementary anaylsis which may be used to establish the validity of the dataset. In particular, the quality and depth of coverage of the sequencing should be > 30 and > 40 respectively (based on MMS103 and MMS147 validation), isolates that do not adhere to these thresholds should be removed from the analysis and the bohra rerun (see Running). 

Other considerations that may impact an analysis include poor or outlying assemblies that may indicate that an isolate is not be suitable for analysis. In addition, the percentage of the genome which aligned to the reference (low percentage alignment would indicate that the reference could be reconsidered), distribution of the SNPs across the genome (a high concentration may indicate mobile elements). Observations that indicate poor assembly, alignment or the presence of mobile elements do not preclude the inclusion of an isolate in an analysis, but may be incorporated into the interpretation. 


It should be noted that a set method will not always be appropriate, even within the same species, and the choice should be determined by the dataset and context of the data. Characteristics that should be noted are phylogenetic characterstics, the distribution of pairwise distances (homogeneity of the dataset) as well as the year of sampling (where this information is not provided the prefix of the MDU ID may be a useful indicator). 

## Choosing a method for determination of genomic relatedness

Below is a discussion of commonly used approaches for determining genomic relatedness and factors that may effect the interpretation of the results. Other algorithms and approaches may be used if the dataset meets the statistical or algorithmic assumptions of the approach.

_Single-linkage clustering_

Calculating pairwise SNP distances followed by single-linkage clustering and application of thresholds can be implemented for many species routinely analysed at MDU. As demonstrated in section 8.2.2 of V0154 and in published studies it is useful for point source outbreaks. In addition, it can also be used in genomic surveillance for some species (such as _M tuberculosis_).
Determination of appropriate thresholds for clustering is species and dataset specific. They should be chosen based on domain knowledge and examination of relevant literature sources. Homogeneity in the pairwise distances should also be considered, for example a population of species from a particular environmental niche may exhibit a very homogenous population and therefore the application of thresholds determined from a more diverse population would not be appropriate. Furthermore the temporal relationships between isolates may impact in the validity and application of single-linkage clustering and SNP distance thresholds and should be considered when interpreting genomic relatedness.

_heirBAPS_

Single-linkage clustering treats all SNP distances as equal and does not incorporate the positional information of SNPs. For rapidly evolving species or datasets that are temporally restricted this positional information may not be relevant. However, for some datasets this sort of resolution will be important to interpret genomic relatedness. heirBAPS is an algorithm which assigns sequences to groups based on allele frequency. Sequences are partitioned based allele frequency, and these partitions further clustered again based on allele frequencies. This process can be repeated until the desired level of resolution is reached.

_Bootstrap support_

In some instances, the above algorithms may not be necessary or suitable, such as in instances where there is a clear clade of interest that is quite distinct from the rest of the phylogeny. In these instances an alternative approach, which may in fact be applied to many settings, is to identify clades of interest in a maximum-liklihood phylogeny based on high bootstrap support and perform clustering only on the isolates in those clades of interest. This approach has the advantage of being computationally less intensive and providing good resolution specific to isolates of interest.

## Interpreting the degree of genomic-relatedness

_Acceptance/Rejection_

Only data that has passed MMS103 (Whole Genome Sequencing) is to be used in this test. As such all data will have met the LOD for hqSNP detection laid out in V0154 (>= 30X coverage). For this reason there are no circumstances under which this test should be rejected.

_Interpretation_

Interpreting the degree of genomic relatedness will be dependent upon the species involved, the specific question that is being addressed (outbreak investigations, surveillance etc) and also the method that is employed. Outbreak investigations will generally be interpreted in relation to an index or set of query isolate(s). Surveillance investigations should be interpreted in relation to any isolate for which a relationship has been identified, possibly within a given timeframe. The timeframe will likely be specified by the requesting organisation on the basis of disease characteristics such as incubation time, duration of illness and mode of transmission. 

Relationships should be reported as degrees of relatedness, such as 'possibly', 'highly' or 'unlikely' with the method and criteria used to establish these degrees reported. 

## Recommended methods for common species

These methods are recommended for species for which interpretation of genomic relatedness is common at MDU. However these methods are not directly transferable to all cases, if there is a valid reason for implementing an alternative method or threshold this should be discussed with a senior Bioinformatician. Furthermore, 

Species      | Recommended method | Alternative method |
-------------|--------------------|--------------------|
*S. enterica* | Single-linkage clustering of pairwise distances (thresholds 5,10,20) | NA |
*L. monocytogenes* | Single-linkage clustering of pairwise distances (thresholds 5,10) | heirBAPS |
*M. tuberculosis* | Single-linkage clustering of pairwise distances (thresholds 5,12) | NA |
Carbapenamase producing enterobacteria (CPE) | Bootstrap support | NA | 
