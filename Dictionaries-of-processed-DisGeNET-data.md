# Creating Python dictionary data structures of processed DisGeNET data

1. [Code::Dis.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Dis.py)
1. [Code::Dis_inv.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Dis_inv.py)

(1) Dis.py:

**Input**: Dis.csv in the current path

**Output**: Dictionary dict_dis of disease:gene mappings

**Description**: Script to produce a Python data structure holding the contents of Dis.csv . A dictionary dict_dis of disease:gene mappings is generated with the disease as the key and its set of associated genes as the value. This data structure dict_dis could be later imported into other scripts using:

from Dis_inv import dict_dis 

**Usage**: 

>python Dis.py

(2) Dis_inv.py:

**Input**: Dis.csv in the current path

**Output**: Dictionary dict_gene of gene:disease mappings

**Description**: Script to produce a Python data structure holding the contents of Dis.csv . A dictionary dict_gene of gene:disease mappings is generated with the gene as the key and its set of associated diseases as the value. This data structure dict_gene could be later imported into other scripts using:

from Dis import dict_gene 

**Usage**: 

>python Dis_inv.py
