# miRNA List Enrichment Analysis

[Code::MiLEA.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/MiLEA.py)

**Input**: 

1. List of miRNAs when invoking the script at the command-line 
1. Final argument to be given when invoking the script at the command-line is the (adjusted) p-value desired for seeking enrichment. 
1. Asks for the location of Disease-miRNA.pkl file 
1. whether ('yes'?) to write the output at the end to a new file

**Output**: 
Returns all the significantly enriched diseases for the given set of miRNAs, with the effect size (odds-ratio) and adjusted p-value noted for each disease. Each row contains:

Disease		Effect-size	P-value		Adj.p-value

If the option was set to write the output to file, this above information is displayed and also written to a file "miLEA_out.csv" created in the current path.

**Usage**:

> python MiLEA.py miRNA1 mirna2 ... miRNAn adj_p-value

**To reproduce the examples discussed in the manuscript**, the following command-line invocations were used: 

> python3 MiLEA.py hsa-miR-346 hsa-miR-26a-5p hsa-miR-7-5p hsa-miR-34a-5p 0.05

> python3 MiLEA.py hsa-miR-2355-3p hsa-miR-214-3p hsa-miR-4801 0.05

**Description**:
This is the miRNA List Enrichment Analysis tool, analogous to the more familiar Gene Set Enrichment Analysis, except that the input is a set of miRNAs instead of genes. Uses the miR2Trait resource to identify the diseases enriched for the given set of miRNAs using the Fisher Contingency table test (see the manuscript for more details). Enriched diseases are significant at the p-value argument given when invoking the script. P-values are adjusted for multiple hypothesis testing. Various methods included for p-value correction are Bonferroni, Bonferroni-Holm, and Benjamini-Hochberg (default). Behaviour of the function for p-value correction can be modified in the script to switch the correction technique to one of the other two. Results are displayed in the format noted above, and saved to an output file if the user indicated so. 

We call it miRNA list enrichment analysis, not miRNA set enrichment analysis, in deference to the two different data structures in Python. 
