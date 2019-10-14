## Introduction
Determination and interpretation of genomic relatedness aims to find groups within a dataset and calculate the relative distances between individual isolates within those smaller groups. It can be performed using many methods, including but not limited to single-linkage analysis of pairwise SNP distances and application of SNP thresholds, as well as algorithms such as heirBAPS.  The choice of method used to determine genomic relatedness should be dependent upon the species involved, the context of the analysis and may involve incorporation of additional information and domain knowledge.
![image](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=cluster_interpretation.drawio#R7V1bc6M2FP41fvQOd%2FBj4iRtZ7rbTNNOu32TQTbqYsQKnMT99ZW4I8leHGMR1pud2ZiDBFjf0dF3LiIzc7l9%2FYmAJPyIAxjNDC14nZl3M8OwDFejv5hkX0hMzTEKyYagoJDpjeAJ%2FQdLYdlxs0MBTDsNM4yjDCVdoY%2FjGPpZRwYIwS%2FdZmscde%2BagA0UBE8%2BiETpXyjIwkLq2Voj%2FxmiTVjdWdfKM1tQNS4FaQgC%2FNISmfczc0kwzopP29cljNjoVeNS9Hs4cLZ%2BMALjrE8HzXv49DVevUKyBH88%2F%2BO%2F7Lf3c8cqHy7bV98YBnQAykNMshBvcAyi%2B0Z6S%2FAuDiC7rEaPmja%2FYpxQoU6F%2F8Is25dogl2GqSjMtlF5Fr6i7G%2FW%2FYNdHn1unbl7La%2BcH%2Byrgzgj%2B1Yndvi5fa7plh9V%2FdKM4C9wiSNM8u9nehr7V5%2BpUKV43BZjwQbg4BiXohTviA%2BPDGyp5RkgG5gdaWfWmkDnEMRbSJ%2Bd9iMwAhl67j4HKHV5U7dr4KYfSsRPQL98yGcQ7co7%2FZlC9oV3qwilIYWY3jRJCAZ%2BKOhJowUMuJcQZfApAfmgvFBj0EV8jaKohcF6vTZ8X4ZO4Kwc26mxeIYkg6%2FH0RBHr%2BpQTb3S%2BMzN8vilmcl6ZaHC1ix2tAsNuO2OO92M%2FvNtpHlj9pw3izHnjSnMm5nhRPRxbwP0TD9u2McljtMdFRoPBCYUtXzlYsOU0BVti%2BjAblBanP66g2lGx7m8CJW1riO5dCVaEV7Cd53enNXtzpzVLVucs57KOWsJYN%2BkKUxThmfIrGVAYSRotcsQjukhXudfGJEXlBvTp0%2BPZSMQ%2B5TKTA8Ty%2BHsqCuxo0oxsQVMliHG%2BXADZgVAvIEVFPkClhAEMhGNHEMC05DSwjSnh4TdOkYZAuwhADWz%2BxRNEjS7C5ohYmZoKjFzBMweIaEDvmUji%2BJNBOcRir%2BAHDk%2F2qUZJFScPzJ9YioLKcIxB9nkcakdhtGAsRbjkpIzOMnDg0N%2FLs1J3J6cxNTkyKshJbY9KowtEBtIe8K4cO801303MI6JoitYyTtcM43if6kdpI%2BX4ugZ1g9K2WfIgiSF%2BURxQ1dABmbmw6CmMwDQW0tNp%2BN7cLW%2BkOn0xjad7qhzTu%2FMOeP4pKvjJ3onetIEU%2FrGT9TY3IUqm5t3vSEE7FsNEoziLG1d%2BZEJWl7KoquJpsPF3rj2pn1ee0c%2F3l7XrDM7GI7NzYZiTJq5UQ%2Fu26fLQjBuvxSmq3aAtZSilq5RHnoqeV9htiL4nMeWc06fG7vK4SrON1Rdo3z%2FuYgaT9HKzbmolSmJWtXhcSVWrrpZC7cH6iMVAcIBxxfqgQ1dKUFwXBMMRMCNboChdm7bzqyh1JnVhFF8p8RtsBi8GsKnVwmjby0iujHEIiIYWTpxuro2X3A6VDxZ2Y1TowHsbTUAvMGlfDDNTSazp%2FEGF252y4KWlpcaZdBkAuhDQpIQmBVjYmj08UIc4Gizn6KZ5ZbYuZRNLpTaWUOAqwmRdLGosPow6MiriYDMa45eD73EBKsdeZGZiDY5Dm5YQpke%2BRFIU%2BSfH9CYmEHtS8r1A6S8ha8tgbeSnWl2efWydE5tiu8pWF2RJOvdC3mKzbchph6UaOVIqT%2Brp3bZYyqXy3t%2BvE5MRrnEHMr3rFx2T%2BVyxlQuLs9m8%2BvdW3XL5i3gpXVLzPV8z7rl9NQt9z0ZLoFMTUW5qnBIS7l%2Bh%2BCclDwl0VruFx1PQ5Zxpk46uXCBZk3muHGR6J0nGX9yuQoMaeZYpqj8AjZcuY3oF93BNYoPpO87oIFogwn1ZreDIqHGUXK59UCWKtYdCRIX85NMWeXTqYb9gM9Tnzvg88gXBO20BUGNn1SZqG9nLw4Enn7QjZO0ckg%2F6S3h0HNTaopKK42eWvmDAw%2BhlCIHXoZliVqcL0x0jYqrUGpnzapJRZ6194s6UlBymTI0m8IY5avdCtFvwGKEtIGP2KWnt86ZXajq7GebcahNyYxcEuVoVscOLTxTTRzxSHKf3fCRqigdYUjK%2FkNap77lOZZclxSV54ybqzulgH9iseXe%2BB%2BgTGcuO%2Fpi0bFBc962XHq5EAu%2FylQdJFVZ8wqm2TwhwKeW%2FvA2HbkrWhdOtGvDJumf8rUx8sSd0m095oDpo25RV998%2FJkEVE1NV%2B98vDlqpIxjI3PrjQx0Xu8tqyioqdamWGL6v8kn11WkU04l21yBhYw5qs0kW2Ks6s2m4KyaakU%2BZd%2FYt3UASDVT2uPmtP3WrJ04pxW7ldaoO0hPWZxGWmSsvjtIzQNhDkW7NZwxcZzAbo3%2BOJ4JY9711AJwfiuCrR2vtxZ243nH2xvcwsa1v0x5tiVG9%2B8wbLJq3PaTOkx1BVtPbL6mSLIFVvGuvZGKgyb2Hg6rr89hHbAjagjKvI5vVhs4tMEYiq2YobyX4g81fKN%2Frm%2FUtMp3pGD2BN9ZNIkEYVV%2FroZyybZLdDlPz8DLUHpVLdUtw%2FVZ8r4OSiKyrmp04YpxDDmaUopAhDYxM3kwzlMot4ySIB9EN%2BWJLQqCXFtlFKirwWscZzJOPgDXmXOVYtIAqyUxVcaluI4rBrI%2B4WkAUy9CAwBjWO8OGDHadY3A2DoPjKRmTi0woit3lcDwbrfkbVJqcRG9tmvEhY%2FHmpIdYGpxEZ2Wa8TF5cMcoy8wYlr8GnHRPS7PJdm0rhYXMeN9lVzZ9N7byu%2BJXPkqkfH4pV9SPK8WGJErXykwXVO2GBsXkZJdJS6Ww70YZey135PtUC1ec8uGYcZKo6uRcL7ucPHGW1PLf9qi4mW4v%2B2yZMd6rQlmBTC3OCSsqi5BCYyKzUQfPz7pLMFev0u3uM8lXqbr%2BVBeHrPybJYsHCaSY3HvHzEkk81Q%2BuZWb4DswCnh0UOkTGXqq%2FiCg4Rovb77mPVR622EV3w4by%2B44V%2BFxkeFL5xt8EQP5DqXBy7GpV9u3aaHzZ%2FFKHBs%2FrqIef8%2F)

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
