**Input**: miR.csv in the current path

**Output**: Dictionary dict_mirna of miRNA:gene mappings

**Description**: Script to produce a Python data structure holding the contents of miR.csv . A dictionary dict_mirna of miRNA:gene mappings is generated with the miRNA as the key and its set of associated genes as the value. This data structure dict_mirna could be imported into other scripts using:

from miR import dict_mirna

**Usage**: python miR.py
