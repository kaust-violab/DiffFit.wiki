### Activate env 
```
D:\GIT\DiffFit\.venv\Scripts\activate
```

### float 32 best speed: 15-sec 
```
(.venv) C:\Users\luod>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=0 --conv_kernel_sizes="" --conv_weights="" --n_iters 101
Time elapsed:  0:00:15.386778

(.venv) C:\Users\luod>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=0 --conv_kernel_sizes="" --conv_weights="" --n_iters 101
Time elapsed:  0:00:14.811981

(.venv) C:\Users\luod>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=0 --conv_kernel_sizes="" --conv_weights="" --n_iters 101
Time elapsed:  0:00:14.711581
```


### Adding 3 conv layers doesn't take too much time. 

2 more seconds in a 22-sec run

```
(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=0 --conv_kernel_sizes="" --conv_weights="" --n_iters 101
Time elapsed:  0:00:20.304093

(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=3 --conv_kernel_sizes="5,5,5" --conv_weights="1,1,1" --n_iters 101
Time elapsed:  0:00:22.544264
```

### Doubling N_shifts doesn't take too much time 

2 more seconds in a 24-sec run

```
(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 10 --device cuda --conv_loops=3 --conv_kernel_sizes="5,5,5" --conv_weights="1,1,1" --n_iters 101
Time elapsed:  0:00:22.544264

(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 20 --device cuda --conv_lo
ops=3 --conv_kernel_sizes="5,5,5" --conv_weights="1,1,1" --n_iters 101
Time elapsed:  0:00:24.438751
```

### Doubling n_iters does take double the amount of time 

```(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 20 --device cuda --conv_lo
ops=3 --conv_kernel_sizes="5,5,5" --conv_weights="1,1,1" --n_iters 101
Time elapsed:  0:00:24.438751

(.venv) D:\GIT\DiffFitStar\demo\5wvi>python D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 20 --device cuda --conv_loops=3 --conv_kernel_sizes="5,5,5" --conv_weights="1,1,1" --n_iters 201
Time elapsed:  0:00:44.357016
```


### bottleneck profiling cmd 

```
(.venv) D:\GIT\DiffFitStar\demo\5wvi>python -m torch.utils.bottleneck D:\GIT\DiffFit\src\DiffAtomComp.py --target_vol D:\GIT\DiffFitStar\demo\5wvi\6693_seg\emd_6693_region_4208.mrc  --target_surface_threshold 0.3  --structures_dir D:\GIT\DiffFitStar\demo\5wvi\AF_input --out_dir D:\GIT\DiffFitStar\demo\5wvi\DF_torch_profile --out_dir_exist_ok True --N_shifts 30 --device cuda --n_iters 201
```
