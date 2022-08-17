# Information about miRNAs: supports batch queries

[Code::miRBase_Query.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miRBase_Query.py)

**Input**:

First ascertains whether you wish to query a single miRNA or a batch query, then asks for the corresponding option. Batch queries should be a file containing one miRNA per line.

**Output**:

Returns the Accession#, Sequence and miRBase URL for the miRNA(s). The miRBase entry provides a comprehensive portal for further information about the desired miRNAs.

**Usage**: 

> python miRBase_Query.py

**Description**: A script to query a database of [human miRNAs](https://github.com/miR2Trait/miR2Trait/blob/master/Data/mirbase_human.csv) (derived from miRBase ver 22.1) for the sequence, accession ID and miRBase URL of a given miRNA(s). Supports batch input via file with one miRNA per line. 
