# Quick start for Lasso/Logistic Regression
Petuum linear solver provide Lasso and Logistic Regression, which are found in `./apps/linear-solver_release` directory. From this point on, all instructions will assume you are in `./apps/linear-solver_release`. After building the STRADS main libraries (as explained under installation), you may build the the linear solver from `./apps/linear-solver_release` by running 

`make`

Test the app (on your local machine) by running 

`python lasso.py`  for lasso 

`python logistic.py` for LR 

This will perform Lasso/LR on two separate synthetic data sets in `./input`. Estimated weights are stored  in `./output`.

**SVM support will be released very soon**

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


# SVM (Coming soon)

