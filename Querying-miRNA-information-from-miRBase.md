# Information about miRNAs: either from name or sequence; supports batch queries.

1. [Code::miRBase_Query.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miRBase_Query.py)
1. [Code::miRBase_Query-sequence.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miRBase_Query-sequence.py)

## (1) miRBase_Query.py:

Information about miRNAs from name.

**Input**:

First ascertains whether you wish to query a single miRNA or a batch query, then asks for the corresponding input. Batch queries should be a file containing one miRNA per line.

**Output**:

Returns the Accession#, Sequence and miRBase URL for the miRNA(s). The miRBase entry provides a comprehensive portal for further information about the desired miRNAs.

**Usage**: 

> python miRBase_Query.py

**Description**: A script to query a database of [human miRNAs](https://github.com/miR2Trait/miR2Trait/blob/master/Data/mirbase_human.csv) (derived from miRBase ver 22.1) by miRNA name for the sequence, accession ID and miRBase URL of the given miRNA(s). Supports batch input via file with one miRNA per line. 

## (2) miRBase_Query-sequence.py:

Information about miRNAs from sequence.

**Input**:

First ascertains whether you wish to query a single miRNA sequence or a batch query of multiple sequences, then asks for the corresponding input. Batch queries should be a file containing one miRNA sequence per line.

**Output**:

Returns the Accession#, Name and miRBase URL for the miRNA sequence(s). The miRBase entry provides a comprehensive portal for further information about the desired miRNAs.

**Usage**: 

> python miRBase_Query-sequence.py

**Description**: A script to query a database of [human miRNAs](https://github.com/miR2Trait/miR2Trait/blob/master/Data/mirbase_human.csv) (derived from miRBase ver 22.1) from sequence for the name, accession ID and miRBase URL of the given miRNA(s). Supports batch input via file with one miRNA sequence per line. 
