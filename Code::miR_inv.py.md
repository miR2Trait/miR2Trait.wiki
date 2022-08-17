**Input**: miR.csv in the current path

**Output**: Dictionary dict_gene_2 of gene:miRNA mappings

**Description**: Script to produce a Python data structure holding the contents of miR.csv . A dictionary dict_gene_2 of gene:miRNA mappings is generated with the gene as the key and its set of associated miRNAs as the value. This data structure dict_gene_2 could be imported into analysis using:

from miR_inv import dict_gene_2

**Usage**: python miR_inv.py
