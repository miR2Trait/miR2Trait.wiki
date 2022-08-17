# Creating Python dictionary data structures of processed miRTarBase data

1. [Code::miR.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miR.py)
1. [Code::miR_inv.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miR_inv.py)

(1) miR.py

**Input**: miR.csv in the current path

**Output**: Dictionary dict_mirna of miRNA:gene mappings

**Description**: Script to produce a Python data structure holding the contents of miR.csv . A dictionary dict_mirna of miRNA:gene mappings is generated with the miRNA as the key and its set of associated genes as the value. This data structure dict_mirna could be imported into other scripts using:

> from miR import dict_mirna

**Usage**: 

> python miR.py

(2) miR_inv.py

**Input**: miR.csv in the current path

**Output**: Dictionary dict_gene_2 of gene:miRNA mappings

**Description**: Script to produce a Python data structure holding the contents of miR.csv . A dictionary dict_gene_2 of gene:miRNA mappings is generated with the gene as the key and its set of associated miRNAs as the value. This data structure dict_gene_2 could be imported into analysis using:

> from miR_inv import dict_gene_2

**Usage**: 

>python miR_inv.py
