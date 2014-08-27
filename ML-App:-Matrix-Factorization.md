# Least-squares Matrix Factorization

Given an input matrix `X` (with some missing entries), the Matrix Factorization app (MF for short) learns two matrices `L` and `R` such that `L*R` is approximately equal to `X` (except where elements of `X` are missing).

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

You won’t see the exact same numeric values in different runs --- that's expected behavior, since there are multiple ways to factorize `X = L*R`. All you need to confirm is that each group of 3 lines is similar.

# Input matrix format

The MF app takes a sparse matrix as input:

```
row_0 col_0 value_0
row_1 col_1 value_1
row_2 col_2 value_2
...
```

This says that the matrix has elements `(row_0,col_0) = value_0`, `(row_1,col_1) = value_1`, and so on. The row and column indices are 0-indexed (meaning that the upper left corner is 0,0). If a matrix element is not explicitly specified, it is treated as a missing value, which is **not** the same as a zero value. In the Collaborative Filtering task, missing values are those that you want to predict, e.g. “How much will user x like product y?”

## Creating synthetic data

We provide a synthetic data generator for testing purposes (requires python 2.7+). To see detailed instructions, run

```
python sampledata/make_synth_data.py
```

For example, you can create a 1000-by-1000 matrix `data` by running

```
python sampledata/make_synth_data.py 10 100 0.1 data
```

# Running the Matrix Factorization application

To see the instructions for the MF app, run

```
scripts/run_matrixfact.sh
```

The basic syntax is

```
scripts/run_matrixfact.sh <datafile> <K> <iters> <output_prefix> <petuum_ps_hostfile> <client_worker_threads> "additional options"
```
* `<datafile>`: path to input data file
* `<K>`: factorization rank
* `<iters>`: number of iterations to run; one iteration = touch every matrix element once
* `<output_prefix>`: the factor matrices L and R will be written to `<output_prefix>.L`, `<output_prefix>.R`
* `<petuum_ps_hostfile>`: Petuum server configuration file, as described earlier in this manual
* `<client_worker_threads>`: how many worker threads to use on each machine

The final argument, `"additional options"`, is an optional quote-enclosed string of the form `"--opt1 x --opt2 y ..."` (you may omit this if you wish). This is used to pass in the following optional arguments:
* `--staleness x`: turn on Stale Synchronous Parallel (SSP) consistency at staleness level `x`; often improves performance when using many machines
* `--lambda x`: sets the L2 regularization strength to `x`; default is 0
* `--offsetsfile x`: used to provide an "offsets file" for limited-memory situations; this will be explained in a later section
* `--init_step_size x`, `--step_size_offset y`, `--step_size_pow z`: used to control the SGD step size. The step size at iteration `t` is `x * (y+t)^(-z)`. Default values are `x=0.5`, `y=100`, `z=0.5`.
* `--ps_row_cache_size x`: controls the cache size of each worker machine. By default, the MF app caches the whole `L`, `R` matrices for maximum performance, but this means every machine must have enough memory to hold a full copy of `L` and `R`. If you are short on memory, set `x` to the maximum number of `L` rows and `R` columns you wish to cache. For example, `--ps_row_cache_size 100` forces every client to only cache 100 rows of `L` and 100 columns of `R`.

For example, to use staleness 5 and lambda 0.1 in the Quick Start example, run

```
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--staleness 5 --lambda 0.1"
```

**Note:** If the objective function shows `nan` (not a number), it usually means the step size is too large. Divide `--init_step_size` by 10, and try again. You may need to do this several times.

## Terminating the MF app

The MF app runs in the background, and outputs its progress to stdout. If you need to terminate the app before it finishes, just run

```
scripts/kill_matrixfact.sh <petuum_ps_hostfile>
```

# Output format

The MF app outputs the two factor matrices `L`, `R` to `<output_prefix>.L`, `<output_prefix>.R`. These are whitespace-separated arrays of floating-point values:
* `<output_path>.L` will contain N lines, with K numbers on each line
* `<output_path>.R` will contain M lines, with K numbers on each line (it is the transpose of R)

# Handling large input data

By default, the MF app loads the whole input matrix into memory for maximum speed. If memory is limited, you can make the MF app read the matrix off disk. This requires some preprocessing; run the following command for instructions:

```
python scripts/matrixfact_data_partitioner.py
```

The basic syntax is

```
python scripts/matrixfact_data_partitioner.py <entries-per-block> <input-matrix-file> <output-offsets-file>
```
* `<entries-per-block>`: number of matrix entries to assign to each block; we suggest 1000000 (1 million)
* `<input-matrix-file>`: the input matrix file to be processed
* `<output-offsets-file>`: the output offsets file

**Note:** the total number of blocks (number of lines in `<input-matrix-file>` divided by `<entries-per-block>`) must be larger than `<client_worker_threads>` multiplied by the total number of machines (i.e. the total number of worker threads across the cluster), or the MF app will fail.

Once you have created `<output-offsets-file>`, you just need to provide it to the MF app using `"--offsetsfile <output-offsets-file>"`. As an example, please try the following command:

```
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--offsetsfile sampledata/9x9_3blocks.offsets"
```

We provide the file `sampledata/9x9_3blocks.offsets`, but you can also generate it yourself by running

```
python scripts/matrixfact_data_partitioner.py 9 sampledata/9x9_3blocks sampledata/9x9_3blocks.offsets
```

where we have used `<entries-per-block> = 9`.

# Special features

The following features provide additional functionality, but may slow down execution.

## Snapshots and failure recovery

The MF app supports snapshots and failure recovery via the following `"additional options"`:
* `--ps_snapshot_clock x`: take snapshots every `x` iterations
* `--ps_snapshot_dir x`: save snapshots to directory `x` (please make sure `x` already exists!)
* `--ps_resume_clock x`: if specified, resume from iteration `x` (note: if `--staleness s` is specified, then we resume from iteration `x-s` instead)
* `--ps_resume_dir x`: resume from snapshots in directory `x`. You can continue to take snapshots by specifying `--ps_snapshot_dir y`, but do make sure directory `y` is not the same as `x`!

You can try this with the Quick Start example:

```
mkdir snap
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--ps_snapshot_clock 10 --ps_snapshot_dir snap"
```

This takes snapshots every 10th iteration, and stores them in `snap/`. To resume from iteration 50 in `snap/`, run

```
mkdir snap2
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--ps_snapshot_clock 10 --ps_snapshot_dir snap2 --ps_resume_clock 50 --ps_resume_dir snap"
```

Note that this will produce a new series of snapshots in `snap2/`.

**Note:** Do not reuse `--ps_snapshot_dir` between app executions. Either delete everything in the directory, or specify a new one. The current snapshot implementation is not guaranteed to work if existing snapshots are present in `--ps_snapshot_dir`.

## Limited-memory single-machine MF (out-of-core Parameter Server)

If you only have one machine with limited memory, you may wish to try the single-machine PS version of the MF app. This version has out-of-core support for the factor matrices `L`, `R`, meaning that it can store them on disk rather than in memory (but at the cost of performance). To see the instructions, run

```
scripts/run_matrixfact_sn.sh
```

The syntax is almost identical to the regular MF app:

```
scripts/run_matrixfact_sn.sh <datafile> <K> <iters> <output_prefix> <ps_row_in_memory_limit> <client_worker_threads> "additional options"
```

In place of `<petuum_ps_hostfile>`, you instead provide an integer `<ps_row_in_memory_limit>` that controls how many rows of `L`, `R` can be cached in memory. For example, if `<ps_row_in_memory_limit> = 5`, then at most 5 rows of `L` and 5 rows of `R` can be cached in memory, while the full matrices are stored on disk. The more rows you can afford to cache in memory, the faster the app will run.

Here is an example based off the Quick Start:

```
scripts/run_matrixfact_sn.sh sampledata/9x9_3blocks 3 100 mf_output 6 4
```

In this example, we have only allowed 6 (out of 9) rows of `L`, `R` to be held in memory.

**Note 1:** The single machine MF is optional. You can always use the normal MF app with just one machine.

**Note 2:** The single machine MF creates a temporary directory `<output_prefix>.matrixfact_sn.localooc` in order to store `L`, `R` on disk. Do not delete this directory while the program is running. You may delete it afterwards.

**Note 3:** The single machine MF also supports `--offsetsfile`. This way, you can keep both the input matrix and the factors `L`, `R` on disk, without worrying about memory limits.

**Note 4:** The single machine MF does not support snapshots and recovery. `--ps_snapshot_clock` and `--ps_resume_clock` have absolutely no effect.

**Note 5:** The `--ps_row_cache_size` option has no effect on the single machine MF. Instead, `<ps_row_in_memory_limit>` controls the memory usage.