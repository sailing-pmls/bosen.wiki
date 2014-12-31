# Multi-class Logistic Regression

Multi-class logistic regression, or Multinomial Logistic Regression (MLR) generalizes binary logistic regression to handle settings with multiple classes. It can be applied directly to multiclass classification problem or used within other models such as the last layer of deep neural net.

### Preliminaries:

MLR uses the `ml` module in Petuum. If you followed the installation instructions, this should already be built, but if not, go to the repo's root directory and run

```
make ml_lib
```

# Quick Start

Petuum MLR can be found in `apps/mlr`. From this point on, all instructions will assume you are in `apps/mlr`.  After building the main Petuum libraries (as explained earlier in this manual), you can build the MLR app from apps/mlr by running

```
make
```

This will put the MLR binaries in the subdirectory `bin`. You can test that the app works on the local machine (using a subset of the [Covertype dataset](https://archive.ics.uci.edu/ml/datasets/Covertype)) using:

```
sh scripts/run_mlr.sh
```

You should see something like

```
38 11400 0.245833 0.605974 1200 0.180000 50 6.92929
39 11700 0.244167 0.60558 1200 0.180000 50 7.11052
40 12000 0.244167 0.605211 1200 0.180000 50 7.29074
40 12000 0.244167 0.605211 1200 0.180000 50 7.29166
I1227 03:38:29.503470  8009 mlr_engine.cpp:283] Final eval: 40 12000 train-0-1: 0.244167 train-entropy: 0.605211 num-train-used: 1200 test-0-1: 0.180000 num-test-used: 50 time: 7.29166
I1227 03:38:29.505100  8009 mlr_engine.cpp:410] Loss up to 40 (exclusive) is saved to /home/wdai/petuum/apps/mlr/output/mlr.covtype.scale.train.small.S0.E40.M1.T4/mlr_out.loss in 0.0016155
I1227 03:38:29.506687  8009 mlr_sgd_solver.cpp:183] Saved weight to /home/wdai/petuum/apps/mlr/output/mlr.covtype.scale.train.small.S0.E40.M1.T4/mlr_out.weight
I1227 03:38:29.776325  8002 mlr_main.cpp:150] MLR finished and shut down!
```

The numbers will be slightly different as it's executed indeterministically with multi-threads. The results are saved to `output/mlr.covtype.scale.train.small.S0.E40.M1.T4` such as the final weights (`output/mlr.covtype.scale.train.small.S0.E40.M1.T4/mlr_out.weight`) and the loss over time (`output/mlr.covtype.scale.train.small.S0.E40.M1.T4/mlr_out.loss`).

Now that you got it working, let's delve into the details.

# Data Format

MLR accepts both libsvm format (good for data with sparse features) and dense binary format (for dense features). Here we focus on libsvm. The covtype data set (`datasets/covtype.scale.train.small`) uses libsvm and looks like:

```
2 1:0.341596 2:0.637566 3:3.05741 4:1.32943 5:1.22779 6:0.909315 7:-2.65783 8:0.995448 9:1.89365 10:-0.596055 13:1 47:1 
1 1:0.195157 2:0.771602 3:-0.680908 4:2.20452 5:1.22779 6:2.26125 7:-0.379156 8:1.24836 9:1.05749 10:2.58174 11:1 43:1
```

where the first column is the class label and the rest are `feature_id:feature_value` pairs. Similarly for the covtype test data `datasets/covtype.scale.test.small`. Each data file is associated with a meta data. For example, the covtype training data has meta file `datasets/covtype.scale.train.small.meta` with the following fields:

- num_train_total: Number of training data.
- num_train_this_partition: Number of training data in this partition (different from num_train_total if partitioned)
- feature_dim: Number of features.
- num_labels: Number of classes.
- format: Data format: libsvm or bin.
- feature_one_based: 1 if feature id starts at 1 instead of 0.
- label_one_based: 1 if class label starts at 1 instead of 0.
- snappy_compressed: 1 if the file is compressed by [Snappy](https://code.google.com/p/snappy/) which often leads to 2~4x reduction in size.

Similarly for test set meta file `datasets/covtype.scale.test.small.meta`.

# Synthetic Data

While we are on the topic of data, let's look at the synthetic data generator which was built in previous `make`. An example script is provided for generating sparse synthetic data in `scripts/run_gen_data_sparse.sh`. The parameters in the scripts are explained in the source code's flag definitions `src/tools/gen_data_sparse.cpp`. In particular, `num_train`, `feature_dim`, `nnz_per_col` will primarily determine the size of your data set. The generation mechanism is well documented in the header comment in the source code if you are interested in how multi-class sparse data is generated. The generator will automatically output both the data file and the associated meta data required by MLR to make it easy for MLR to consume.

You can run it with the default parameters:

```
sh scripts/run_gen_data_sparse.sh
```

and find the data at `datasets/lr10sp_dim200_s10000_nnz100`.

# Running MLR

With the data in place, let's look at the input parameters for MLR in `scripts/run_mlr.sh`:

- Input Files:
    * `train_file="covtype.scale.train.small"`: Training file. This assumes the existence of two files:    `datasets/covtype.scale.train.small` and the meta file `datasets/covtype.scale.train.small.meta`.
    * `test_file="covtype.scale.test.small"`: Test file, analogous to `train_file`. Optional if `perfor_test=false`.
    * `global_data=true`: `true` to let all client machines read the same file. `false` to use partitioned data set where each machine reads from a partition named `train_file.X`, X being the machine ID (0 to num_machines - 1). 
    * `perform_test=true`: `true` to perform test. `test_file` is ignored / not required if `perform_test=false`.

- Initialization:
    * `use_weight_file=false`: true to continue from a previous run.
    * `weight_file=`: When `use_weight_file=true`, `weight_file` is the file output by previous run, e.g. `output/mlr.covtype.scale.train.small.S0.E40.M1.T4/mlr_out.weight` generated from Quick Start above. `weight_File` is ignored otherwise.

- Execution Parameteres:
    * `num_epochs=40`: Number of passes over the entire data set.
    * `num_batches_per_epoch=300`: Number of mini-batches in each epoch. We clock the parameter server at the end of each mini-batch.
    * `learning_rate=0.01`: Learning rate for gradient in stochastic gradient descent.
    * `decay_rate=0.95`: We use multiplicative decay, i.e., learning rate at epoch `t` is `learning_rate`*`decay_rate^t`.
    * `num_batches_per_eval=300`: Evaluate (approximately) the training (and test error if `perform_test=true`) every `num_batches_per_eval`. Usually set to `num_batches_per_epoch` to evaluate after each epoch.  
    * `num_train_eval=10000`: Number of training examples used to evaluate the intermediate training error. The final evaluation will use all training example.
    * `num_test_eval=20`: Number of test examples used to evaluate the approximate training error.

- System Parameters:
    * `host_filename="scripts/localserver"`: Machine file. See [[Configuration Files for Petuum Apps|Configuration Files for Petuum Apps]]
    * `num_app_threads=4`: Number of application worker threads.
    * `staleness=0`: Staleness for the weight table (the main table).
    * `loss_table_staleness=0`: Staleness for the table that aggregate loss (0 is generally fine).
    * `num_comm_channels_per_client=1`: The number of threads running server and back ground communication. See Parameter Server guide.

#### Terminating the MLR app

The MLR app runs in the background, and outputs its progress to standard error. If you need to terminate the app before it finishes, just run

```
sh scripts/kill_mlr.sh <petuum_ps_hostfile>
```