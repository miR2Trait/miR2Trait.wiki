**Input**: dict_gene_2 and dict_gene dictionaries from miR_inv.py and Dis_inv.py respectively (imported)

**Output**: Dictionary Dis_miR of Disease:miRNA mappings; corresponding pickle file 'Disease-miRNA.pkl'

**Description**: Script to generate the miR2Trait database of Disease <-> miRNA mappings. Imports the dict_gene_2 and dict_gene dictionaries generated from miR_inv.py and Dis_inv.py respectively, and integrates the information to generate the desired dictionary Dis_miR with Disease_name as the key and its set of mapped miRNAs as the value. Dumps the generated dictionary data structure to a pickle file, 'Disease-miRNA.pkl' (provided in the Data folder), that could be later loaded and used. Includes some diagnostic statements

**Usage**: python Dis_mir.py
