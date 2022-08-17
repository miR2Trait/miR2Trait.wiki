# Network post-processing to yield consensus central nodes

[Code::Network_postprocess.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Network_postprocess.py)

**Input**:
1. topNum: How many top miRNAs to return 
1. measureNum: How many centrality measures should agree for consensus
1. Prompt for Results file from Cytoscape Cytohubba centrality analysis 

**Output**:
Consensus.txt (in current path): file with the sorted consensus top miRNAs.

**Usage**:

> python Network_postprocess.py topNum measureNum

**Description**: Script for processing the results from Cytoscape centrality analysis. The CSV output from createAdjNetwork_miRNA.py could be loaded into Cytoscape and the miRNA adjacency network could then be analyzed using the Cytoscape plugin Cytohubba. Cytohubba calculates various centralities (as discussed in the manuscript), and outputs a single file with several centralities calculated. This file is postprocessed to yield the consensus top miRNAs as follows: 

### STEPS:
1. reading the raw result file from Cytohubba analysis of the reconstructed network, and formatting it into a CSV file
1. creating separate files for each centrality and sorting the miRNA order in each file by the centrality score
1. Collating the miRNAs in the ith rank (denoted by miRNAs) in each centrality for each i, into a single csv / spreadsheet file. Each (i,j) cell in the file contains the name of the miRNA in the ith rank of the jth centrality.
1. creating a temp-file slicing the top miRNAs from the csv file passing the topNum cutoff . 
1. Finding the centrality quotient of each miRNA in this temp-file -- how many centrality measures rank a given miRNA in the top topNum rank?
1. identifying those that pass the measureNum consensus cutoff, sorting the eligible miRNAs by the centrality quotient in descending order, and creating output file 'Consensus.txt' with the sorted consensus top miRNAs. 
1. The script provides an option to retrieve detailed information about the top miRNAs from the miRBase registry.
