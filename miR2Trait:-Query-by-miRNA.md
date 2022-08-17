# Querying miR2trait by miRNA

[Code::Query_by_miRNA.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Query_by_miRNA.py)

**Input**:
1. Asks for the location of [miRNA-Disease.pkl](https://github.com/miR2Trait/miR2Trait/blob/master/Data/miRNA-Disease.pkl) file 
1. Enter an miRNA to search in miR2Trait

**Output**:

Returns all or the user-specified number of diseases associated with the input miRNA. Optionally, returns the miRBase information on the user-entered miRNA, including their sequences, and the web-links to the corresponding miRBase Registry entries. If the query is not found in miR2trait, this is flagged.

**Usage**:

> python Query_by_miRNA.py 

**Description**: This script can be used to query miR2Trait by miRNA. The given miRNA is searched and the associated diseases are returned. If the user prefers only some number of diseases to be returned, this can be specified. The script performs more or less an exact match; regular expression searches can be performed on the [miR2Trait web-server](https://sas.sastra.edu/pymir18/).
