### Split chains and simulate maps
`runscript "D:\GIT\DiffFit\src\split_chains.py" "D:\GIT\DiffFit\case_study_data\8SMK_composite\8smk.cif" "D:\GIT\DiffFit\case_study_data\8SMK_composite\subunits_cif" 3.5 0.835`

`runscript "D:\GIT\DiffFit\src\split_chains.py" "D:\GIT\DiffFit\case_study_data\7QIZ\7qiz.cif" "D:\GIT\DiffFit\case_study_data\7QIZ\subunits" 5.0 0.83`

`runscript "D:\GIT\DiffFit\src\convert2numpy.py" "D:\GIT\DiffFit\case_study_data\7QIZ\emd_14004.map"`

### Split and combine chains 

`split #7 chains`

`combine #1,3,5,2,4,6 modelId 7 name fit_8smk`

### Run DiffFit on Windows command line

```bash
D:\GIT\DiffFit\.venv\Scripts\activate

(.venv) D:\GIT\DiffFit\case_study_data\7QIZ\100-500aa>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol segmented_maps\all_smaller_than_500aa_region_3909.mrc --target_surface_threshold 0.02 --structures_dir D:\GIT\DiffFit\case_study_data\7QIZ\100-500aa\subunits_cif --structures_sim_map_dir D:\GIT\DiffFit\case_study_data\7QIZ\100-500aa\subunits_mrc --out_dir out_test --out_dir_exist_ok True --N_shifts 100 --device cuda
Time elapsed:  0:03:10.981280

```