This page logs some things for which the developers have identified as future wishes to add|improve|implement in the MetaboQC package.

1. implement a ppca(), probabilistic PCA analysis as currently we are imputing missingness in metabolite data as median estimates - for the purposes of the PCA only.
2. address the address the relevance of RUNDAY and MS_method tag as a runday batch variable in Metabolon data sets.
3. factor analysis on PCAs. Functions are already in MetaboQC package. Just need to implement. 
4. integration of the iPVs package to identify principal variables and a list of "independent" features.
5. allow user to provide a list of metabolites to exclude from the various QC steps (eg in the way that derived measures and/or xenos are normally excluded).