# Disease Set Abundance Analysis

[Code::Disease_Set_Analysis.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Disease_Set_Analysis.py)

**Input**:

1. Asks for the location of [Disease-miRNA.pkl](https://github.com/miR2Trait/miR2Trait/blob/master/Data/Disease-miRNA.pkl) file 
1. When prompted, Query diseases are entered one by one; when there are no more, just press Enter
1. Asks for the minimum number of miRNA occurrences to search for

**Output**:
1. Diseases not found in miR2Trait are flagged
1. Counts the over-represented miRNAs, sorts them by the count, and returns the information in the following table: 
miRNA	"Occurrence count in disease set"

**Usage**: Invoke as

> python Disease_Set_Analysis.py 

and follow the prompts

**Description**:
Given a set of diseases, this tool retrieves the associated miRNAs for each disease from miR2Trait, and ranks the miRNAs by the count of their occurrences in the set of diseases. Initially parses the input diseases to ensure that they are present in miR2Trait, then returns the 'over-represented' miRNAs, where over-representation is defined as simply those miRNAs that occur in the  set of input diseases more often than a specified cutoff number of occurrences. Note that a statistical enrichment analysis is not performed; only a simple over-representation analysis is implemented here. 

**The script provides an option to retrieve detailed information about the top miRNAs from the miRBase registry.**

