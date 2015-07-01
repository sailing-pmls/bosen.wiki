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
See [STRADS machine configuration](https://github.com/petuum/bosen/wiki/Configuration-Files-for-Petuum-Apps#strads-configuration-files)

#Program Options 

