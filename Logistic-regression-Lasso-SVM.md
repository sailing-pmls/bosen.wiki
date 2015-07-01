# Quick start for Lasso/Logistic Regression
Petuum provides a linear solver for Lasso and Logistic Regression, using the **STRADS** scheduler system. These apps can be found in `strads/apps/linear-solver_release/`. From this point on, all instructions will assume you are in `strads/apps/linear-solver_release/`.

After building the STRADS main libraries (as explained under installation), you may build the the linear solver from `strads/apps/linear-solver_release/` by running 

`make`

Test the app (on your local machine) by running 

`python lasso.py`  for lasso 

`python logistic.py` for LR 

This will perform Lasso/LR on two separate synthetic data sets in `./input`. The estimated model weights can be found in `./output`.

**We will be adding SVM support soon.**

# Input data format

The Lasso/LR apps use the [[MatrixMarket format|http://math.nist.gov/MatrixMarket/formats.html]]:

```
%%MatrixMarket matrix coordinate real general
num_rows num_cols num_nonzeros
row col value 
row col value 
row col value 
```

The first line is the MatrixMarket header, and should be copied as-is. The second line gives the number of rows N, columns M, and non-zero entries in the matrix. This is followed by `num_nonzeros` lines, each representing a single matrix entry `A(row,col) = value` (where `row` and `col` are 1-indexed as like Matlab).

# Output format

The output file of lasso/LR also follows the MatrixMarket format.


# Machine configuration 
See [STRADS configuration files](https://github.com/petuum/bosen/wiki/Configuration-Files-for-Petuum-Apps#strads-configuration-files)

#Program Options 

```
machfile = ['./singlemach.vm']

# data setting                                                                                                         
datafilex = ['./input/lasso500by1K.X.mmt']
datafiley = ['./input/lasso500by1K.Y.mmt']
csample = [' 500 ']
column = [' 1000 ']

# scheduler setting                                                                                                    
cscheduler = [' 1 ']
scheduler_threads = [' 1 ']

# worker thread per machine                                                                                            
worker_threads = [' 1 ']

# degree of parallelism                                                                                                
set_size = [' 1 ']

prog = ['./bin/cdsolver ']

os.system(" mpirun -machinefile "+machfile[0]+" "+prog[0]+" --machfile "+machfile[0]+" -threads "+worker_threads[0]+" \
-samples "+csample[0]+" -columns "+column[0]+" -data_xfile "+datafilex[0]+" -data_yfile "+datafiley[0]+"  -schedule_si\
ze "+set_size[0]+" -max_iter 30000 -lambda 0.001 -scheduler "+cscheduler[0]+" -threads_per_scheduler "+scheduler_threa\
ds[0]+" -weight_sampling=false -check_interference=false -algorithm lasso");


```



