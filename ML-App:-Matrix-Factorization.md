# Least-squares Matrix Factorization

Given an input matrix `X` (with some missing entries), the Matrix Factorization app (MF for short) learns two matrices `L` and `R` such that `L*R` is approximately equal to `X` (except where an element of `X` is missing).

If `X` is N-by-M, then `L` will be N-by-K and `R` will be K-by-M. Here, K is a user-supplied parameter (the “rank”) that controls the accuracy of the factorization. Higher values of K usually result in a more accurate factorization, but at the cost of additional computation.

MF is commonly used to perform Collaborative Filtering, where `X` represents the known relationships between two categories of things - for example, `X(i,j) = v` might mean that “person i gave product j rating v”. Because we might not know all possible relationships in `X`, we can use MF to predict the unknown relationships. Specifically, we can predict any missing entry `X(i,j)`, using the learnt matrices `L` and `R`:

`X(i,j) = L(i,1)*R(1,i) + L(i,2)*R(2,i) + ... + L(i,K)*R(K,i)`

# Quick start

The MF app can be found in `apps/matrixfact/`. After building the main Petuum libraries, just run the following commands to build the MF app:

```
cd apps/matrixfact/
make
```

This will put the MF binary in the subdirectory `bin/`. You can test that the app works on one machine (with 4 worker threads) using:

```
cd scripts
run_matrixfact.sh ../sampledata/9x9_3blocks 3 100 mf_output localserver 4
```

You should get 2 output files:

```
mf_output.L
mf_output.R
```

In both files, you should see that lines 1-3 are similar, lines 4-6 are similar, and lines 7-9 are similar. For example, `mf_output.L` might look something like this:

```
0.308813 0.963073 -0.555122
0.308813 0.963073 -0.555122
0.308813 0.963073 -0.555122
1.29682 -0.362354 0.602023
1.29682 -0.362354 0.602023
1.29682 -0.362354 0.602023
```
