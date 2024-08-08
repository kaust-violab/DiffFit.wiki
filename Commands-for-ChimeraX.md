### Split chains and simulate maps
`runscript "D:\GIT\DiffFit\src\split_chains.py" "D:\GIT\DiffFit\case_study_data\8SMK_composite\8smk.cif" "D:\GIT\DiffFit\case_study_data\8SMK_composite\subunits_cif" 3.5 0.835`

`runscript "D:\GIT\DiffFit\src\split_chains.py" "D:\GIT\DiffFit\case_study_data\7QIZ\7qiz.cif" "D:\GIT\DiffFit\case_study_data\7QIZ\subunits" 5.0 0.83`

`runscript "D:\GIT\DiffFit\src\convert2numpy.py" "D:\GIT\DiffFit\case_study_data\7QIZ\emd_14004.map"`

### Split and combine chains 

`split #7 chains`

`combine #1,3,5,2,4,6 modelId 7 name fit_8smk`