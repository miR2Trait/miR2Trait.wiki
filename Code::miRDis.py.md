**Input**: dict_mirna and dict_dis dictionaries from miR.py and Dis.py respectively in the current path 

**Output**: Dictionary miRDis of miRNA:Disease mappings; corresponding pickle file 'miRNA-Disease.pkl' 

**Description**: Script to generate the miR2Trait database of miRNA <-> Disease mappings. Imports the dict_mirna and dict_dis dictionaries generated from miR.py and Dis.py respectively, and integrates the information to generate the desired dictionary miRDis with miRNA as the key and its set of mapped Diseases as the value. Dumps the generated dictionary data structure to a pickle file, 'miRNA-Disease.pkl' (provided in the Data folder), that could be later loaded and used. Includes some diagnostic statements

**Usage**: python mirDis.py
