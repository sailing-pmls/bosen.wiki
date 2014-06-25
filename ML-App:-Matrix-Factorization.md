# Least-squares Matrix Factorization

Given an input matrix `X` (with some missing entries), the Matrix Factorization app (MF for short) learns two matrices `L` and `R` such that `L*R` is approximately equal to `X` (except where an element of `X` is missing).

If `X` is N-by-M, then `L` will be N-by-K and `R` will be K-by-M. Here, K is a user-supplied parameter (the “rank”) that controls the accuracy of the factorization. Higher values of K usually result in a more accurate factorization, but at the cost of additional computation.

MF is commonly used to perform Collaborative Filtering, where `X` represents the known relationships between two categories of things - for example, `X(i,j) = v` might mean that “person i gave product j rating v”. Because we might not know all possible relationships in `X`, we can use MF to predict the unknown relationships. Specifically, we can predict any missing entry `X(i,j)`, using the learnt matrices `L` and `R`:

`X(i,j) = L(i,1)*R(1,i) + L(i,2)*R(2,i) + ... + L(i,K)*R(K,i)`

Our MF app uses the Stochastic Gradient Descent (SGD) algorithm to learn the matrices `L`, `R`, with optional L2 regularization.

# Quick start

The MF app can be found in `apps/matrixfact/`. **From this point on, all instructions will assume you are in `apps/matrixfact/`.** After building the main Petuum libraries (as explained earlier in this manual), you can build the MF app from `apps/matrixfact` by running

```
make
```

This will put the MF binary in the subdirectory `bin/`. You can test that the app works on the local machine (with 4 worker threads) using:

```
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4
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

You won’t see the exact same numeric values in different runs --- that is expected behavior, since the algorithm is randomized and there can be multiple ways to factorize `X = L*R`. All you need to confirm is that each group of 3 lines is similar.

# Input data

## Format

The MF app takes a sparse matrix as input:

```
row_0 col_0 value_0
row_1 col_1 value_1
row_2 col_2 value_2
...
```

This says that the matrix has elements `(row_0,col_0) = value_0`, `(row_1,col_1) = value_1`, and so on. If a matrix element is not explicitly specified, it is treated as a missing value, which is **not** the same as a zero value. In the Collaborative Filtering task, missing values are those that you want to predict, e.g. “How much will user x like product y?”

## Creating synthetic data

If you want to test larger matrices, we provide a synthetic data generator in the `sampledata/` subdirectory (this requires python 2.7+). To see the instructions, run

```
python sampledata/make_synth_data.py
```

For example, you can create a 1000-by-1000 matrix `data` by running

```
python sampledata/make_synth_data.py 10 100 0.1 data
```

Please see the instructions for a detailed description of each argument.

# Running the Matrix Factorization application

To see the instructions for the MF app, run

```
scripts/run_matrixfact.sh
```

The basic syntax is

```
scripts/run_matrixfact.sh <datafile> <K> <iters> <output_prefix> <petuum_ps_hostfile> <client_worker_threads> "additional options"
```

An explanation of each argument:
* `<datafile>`: path to input data file
* `<K>`: factorization rank
* `<iters>`: number of iterations to run; one iteration = touch every matrix element once
* `<output_prefix>`: the factor matrices L and R will be written to `<output_prefix>.L`, `<output_prefix>.R`
* `<petuum_ps_hostfile>`: Petuum server configuration file, as described earlier in this manual
* `<client_worker_threads>`: how many worker threads to use on each machine

The final argument, `"additional options"`, is an optional quote-enclosed string of the form `"--opt1 x --opt2 y ..."` (you may omit this if you wish). This is used to pass in the following optional arguments:
* `--staleness x`: turn on Stale Synchronous Parallel (SSP) consistency at staleness level `x`; often improves performance when using many machines
* `--lambda x`: sets the L2 regularization strength to `x`; default is 0
* `--offsetsfile x`: used to provide an "offsets file" for limited-memory situations; see the following section for details
* `--init_step_size x`, `--step_size_offset y`, `--step_size_pow z`: used to control the SGD step size. The step size at iteration `t` is `x * (y+t)^(-z)`. Default values are `x=0.5`, `y=100`, `z=0.5`.

For example, to use staleness 5 and lambda 0.1 in the Quick Start example, run

```
scripts/run_matrixfact.sh ../sampledata/9x9_3blocks 3 100 mf_output localserver 4 "--staleness 5 --lambda 0.1"
```

## Terminating the MF app

Our MF app runs in the background, while outputting progress to stdout. If you need to terminate the app for any reason, just run

```
scripts/kill_matrixfact.sh <petuum_ps_hostfile>
```

## Dealing with large data