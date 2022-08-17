# Creation of miRNA-miRNA and disease-disease adjacency networks

1. [Code::createAdjNetwork_miRNA.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/createAdjNetwork_miRNA.py)
1. [Code::createAdjNetwork_Dis.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/createAdjNetwork_Dis.py) 

**Input**:
Assumes the location of miRNA-Disease.pkl (or, in the case of disease-disease adjacency network creation, location of Disease-miRNA.pkl) file in the current path

**Output**:
CSV file ('miRnetworkData.txt') of miRNA-miRNA pair table that could be readily read into Cytoscape .sif network. Specifically the format of each row is:

'miR1', 'miR2', P-value, Odds-ratio

In the case of disease-disease adjacency network, the output is a CSV file ('Dis_NetworkData.txt') of disease-disease pair table that could be readily read into Cytoscape .sif network. Specifically the format of each row is:

'Disease1', 'Disease2', P-value, Odds-ratio

**Usage**: Invoke as:

> python createAdjNetwork_miRNA.py #to create miRNA-miRNA adjacency network

> python createAdjNetwork_Dis.py #to create disease-disease adjacency network

**Description**: Uses the information contained in miR2Trait to create an adjacency network of miRNAs based on strength of shared diseases. Two miRNAs are linked if they mediate at least one common disease. The edges are weighted by the size of (-log10 of adj.p-value) of the contingency table between the two miRNAs. The rows are sorted by the odds-ratio, and to preserve the ability to analyze these networks, the top 10,000 edges could be used. The disease enrichment between a pair of miRNAs is calculated using the fisher_exact function from scipy.stats; this function returns the (p-value, odds-ratio) for each miRNA pair. 

In a similar fashion, the adjacency network of diseases could be created. In this case, the input would be 'Disease-miRNA.pkl' file, and two diseases would be linked if they share common regulatory miRNAs. The edges could similarly be weighted by the size of (-log10 of adj.p-value) of the contingency table between the two diseases. The rows would be sorted by the odds-ratio. The disease enrichment between a pair of diseases is calculated using the fisher_exact function from scipy.stats .
