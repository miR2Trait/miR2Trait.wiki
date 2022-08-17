# Querying miR2Trait by disease

[Code::Query_by_disease.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Query_by_disease.py)

**Input**:
1. Asks for the location of [Disease-miRNA.pkl](https://github.com/miR2Trait/miR2Trait/blob/master/Data/Disease-miRNA.pkl) file 
1. Enter a disease to search for in miR2Trait

**Output**:

Returns all or the user-specified number of miRNAs associated with the input disease. Optionally, returns the miRBase information on the miRNA hits, including their sequences, and web-links to the corresponding miRBase Registry entries. If the query is not found in miR2trait, this is flagged.

**Usage**:

> python Query_by_disease.py 

**Description**: This script can be used to query miR2Trait by disease. The given disease is searched and the associated miRNAs are returned. If the user prefers only some number of diseases to be returned, this can be specified. Sequences and links to the corresponding miRBase entries of the found miRNAs are also provided. The script performs more or less an exact match; regular expression searches can be performed on the [miR2Trait web-server](https://sas.sastra.edu/pymir18/).
