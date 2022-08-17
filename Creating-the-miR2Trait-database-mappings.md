# Generating the core mappings constituting the database resource in miR2Trait

1. [Code::miRDis.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/miRDis.py)
1. [Code::Dis_miR.py](https://github.com/miR2Trait/miR2Trait/blob/master/Code/Dis_miR.py)

(1) miRDis.py:

**Input**: dict_mirna and dict_dis dictionaries from miR.py and Dis.py respectively in the current path 

**Output**: Dictionary miRDis of miRNA:Disease mappings; corresponding pickle file ['miRNA-Disease.pkl'](https://github.com/miR2Trait/miR2Trait/blob/master/Data/miRNA-Disease.pkl) 

**Description**: Script to generate the miR2Trait database of miRNA <-> Disease mappings. Imports the dict_mirna and dict_dis dictionaries generated from miR.py and Dis.py respectively, and integrates the information to generate the desired dictionary miRDis with miRNA as the key and its set of mapped Diseases as the value. Dumps the generated dictionary data structure to a pickle file, 'miRNA-Disease.pkl' (provided in the Data folder), that could be later loaded and used. Includes some diagnostic statements

**Usage**: 

> python mirDis.py

(2) Dis_miR.py:

**Input**: dict_gene_2 and dict_gene dictionaries from miR_inv.py and Dis_inv.py respectively (imported)

**Output**: Dictionary Dis_miR of Disease:miRNA mappings; corresponding pickle file '[Disease-miRNA.pkl'](https://github.com/miR2Trait/miR2Trait/blob/master/Data/Disease-miRNA.pkl)

**Description**: Script to generate the miR2Trait database of Disease <-> miRNA mappings. Imports the dict_gene_2 and dict_gene dictionaries generated from miR_inv.py and Dis_inv.py respectively, and integrates the information to generate the desired dictionary Dis_miR with Disease_name as the key and its set of mapped miRNAs as the value. Dumps the generated dictionary data structure to a pickle file, 'Disease-miRNA.pkl' (provided in the Data folder), that could be later loaded and used. Includes some diagnostic statements

**Usage**: 

>python Dis_mir.py
