Bioinformatics will return the result file (labelled MYYYY-NNNNN_meningotype, where MYYYY-NNNNN is the MDU sequencing run ID) via email to MDDI using the mdu-read-qc@lists.unimelb.edu.au address.

The result file contains two sheets:

**MMS144** 

Is a processed output of `meningotype` for compatibility with LIMs upload

MDU sample ID|Item code|_N. meningitidis_ capsule group|PorA VR type|FetA VR type|
-------------|---------|-------------------------------|------------|------------|
20XX-XXXX| |C|P1.5,2|F3-3|
20XX-XXXY| |B|P1.5,2|F3-3|
20XX-XXXZ| |-|P1.5,2|F3-3|

* _N. meningitidis_ capsule group defines the capsule group
* PorA VR type represents the amino acid sequence for variable regions VR1 and VR2 and each assigned an allele as per the pubMLST (https://pubmlst.org/neisseria/) database. 
* FetA VR type is given an allele prefixed with the letter F, for example, F1-5 or F3-6

**MENINGOTYPE**

Is the raw output of `meningotype` and is supplied for interest and will not be reported

MDU sample ID|Item code|MLST|ctrA|_N. meningitidis_ capsule group|PorA VR type|FetA VR type|
-------------|---------|----|----|-------------------------------|------------|------------|
20XX-YYYY|  |4821|ctrA|C|P1.5,2|F3-3|
20XX-YYYZ|  |4821|ctrA|C|P1.5,2|F3-3|