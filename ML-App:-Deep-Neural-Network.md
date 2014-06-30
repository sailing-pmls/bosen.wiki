# Deep Neural Network

In this app, we implemented Deep Neural Network (DNN) for multi-class classification. The DNN consists of an input layer, arbitrary number of hidden layers and an output layer. Each layer contains a certain amount of neuron units. Each unit in the input layer corresponds to a component in the feature vector. We represent the class label using 1-of-K coding and each unit in the output layer corresponds to a class label. The number of hidden layers and the number of units in each hidden layer are configured by the users. Units between adjacent layers are fully connected. In terms of DNN learning, we use the cross entropy loss and stochastic gradient descent where the gradient is computed using backpropagation method.

# Quick start

The DNN app can be found in `apps/dnn/`. **From this point on, all instructions will assume you are in `apps/dnn/`.** After building the main Petuum libraries (as explained earlier in this manual), you can build the DNN app from `apps/dnn` by running

```
make
```

This will put the DNN binary in the subdirectory `bin/`. You can test that the app works on the local machine (with 4 worker threads) using:

```
scripts/run_dnn.sh 4 5 machinefiles/localserver datasets/para_imnet.txt datasets/data_ptt_file.txt datasets model
```

The DNN app runs in the background (progress is output to stdout). After the app terminates, you should get 2 output files in <model>:

```
weights.dat
biases.dat
```

`weights.dat` saves the weight matrices in float binary format. The order is: weight matrix between layer 1 (input layer) and layer 2 (the first hidden layer), weight matrix between layer 2 and layer 3, etc. All matrices are saved in row major order.

`biases.dat` saves the bias vectors in float binary format. The order is: bias vector on layer 2 (the first hidden layer), bias vector on layer 3, etc.

# Input data format

The input data are stored in the file：

```
<client_id>_data.txt
```

We assume users have partitioned the data into M pieces, where M is the total number of clients (machines).
Each client whose client id is `<client_id>` will read one piece from `<client_id>_data.txt`. Note that the data file name is required to be in the format of `<client_id>_data.txt`. `<client_id>_data.txt` stores the class label and feature vector of a data sample in each line. The format of each line is:
```
<class_label> \t <feature vector>
```
components in the feature vector are separated with single black.
Note that class label starts from 0. If there are K classes, the range of class labels are [0,1,...,K-1]. 
 

## Creating synthetic data

We provide a synthetic data generator for testing purposes. The generator generates random data and automatically partitions the data into different files. To see detailed instructions, run

```
scripts/run_dnn_sn.sh
```
The basic syntax is 

```
scripts/gen_data.sh   <num_train_data> <dim_feature> <num_classes> <num_partitions> <save_dir>
```
* `<num_train_data>`: number of training data
* `<dim_feature>`: dimension of features
* `<num_classes>`: number of classes
* `<num_partitions>`: how many pieces the data is going to be partitioned into
* `<save_dir>`: the directory where the generated data will be saved

The generator will generate an amount of `<num_partitions>` files storing class labels and feature vectors. The data files are automatically named as 0_data.txt, 1_data.txt, etc. The generator will also generate a file `data_ptt_file.txt` which records the number of training data points in each partition.

For example, you can create a dataset by running the following command. It will generate a dataset where the number of training examples is 10000, feature dimension is 440 and number of classes are 1993. Moreover, it will partition the dataset into 3 pieces. In the directory `./datasets`, you can find three data files 0_data.txt, 1_data.txt, 2_data.txt and a `data_ptt_file.txt` file in which you can find three numbers: 3333 3333 3334, which correspond to the number of training points in partition 0, 1, 2.

```
scripts/gen_data.sh 10000 440 1993 3 ./datasets
```

# Running the Deep Neural Network application

To see the instructions for the DNN app, run

```
scripts/run_dnn.sh
```

The basic syntax is

```
scripts/run_dnn.sh   <num_worker_threads> <staleness> <hostfile> <parameter_file> <data_partition_file> <data_dir> <model_dir> "additional options"
```
* `<num_worker_threads>`: how many worker threads to use in each machine
* `<staleness>`: staleness value
* `<hostfile>`: machine configuration file
* `<parameter_file>`: configuration file on DNN parameters`
* `<data_partition_file>`: a file containing the number of training points in each data partition
* `<data_dir>`: the directory where the input data should be read
* `<model_dir>`: the directory where the output model should be saved

The final argument, `"additional options"`, is an optional quote-enclosed string of the form `"--opt1 x --opt2 y ..."` (you may omit this if you wish). This is used to pass in the following optional arguments:
* `--ps_snapshot_clock x`: take snapshots every `x` iterations
* `--ps_snapshot_dir x`: save snapshots to directory `x` (please make sure `x` already exists!)
* `--ps_resume_clock x`: if specified, resume from iteration `x` (note: if `--staleness s` is specified, then we resume from iteration `x-s` instead)
* `--ps_resume_dir x`: resume from snapshots in directory `x`. You can continue to take snapshots by specifying `--ps_snapshot_dir y`, but do make sure directory `y` is not the same as `x`!

For example, to run the DNN app on local machine (one client) where the number of worker thread is 4, staleness is 5, machine file is `machinefiles/localserver`, DNN configuration file is `datasets/para_imnet.txt`, data partition file is `datasets/data_ptt_file.txt`, input data directory is `datasets`, output model directory is `model`, use the following command:
```
scripts/run_dnn.sh 4 5 machinefiles/localserver datasets/para_imnet.txt datasets/data_ptt_file.txt datasets model
```

**Note:** If the objective function shows `nan` (not a number), it usually means the step size is too large. Divide `--init_step_size` by 10, and try again. You may need to do this several times.

## Terminating the DNN app

The DNN app runs in the background, and outputs its progress to stdout. If you need to terminate the app before it finishes, just run

```
scripts/kill_dnn.sh <petuum_ps_hostfile>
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

Note that the total number of blocks must be larger than the total number of worker threads across all machines, or the MF app will fail.

Once you have created `<output-offsets-file>`, you just need to provide it to the MF app using `"--offsetsfile <output-offsets-file>"`. As an example, please try the following command:

```
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--offsetsfile sampledata/9x9_3blocks.offsets"
```

We provide the file `sampledata/9x9_3blocks.offsets`, but you can also generate it yourself by running

```
python scripts/matrixfact_data_partitioner.py 9 sampledata/9x9_3blocks sampledata/9x9_3blocks.offsets
```

where we have used `<entries-per-block> = 9`.

# Experimental features

The following features are experimental. They provide additional functionality, but may reduce performance.

## Snapshots and failure recovery

The MF app supports snapshots and failure recovery via the following `"additional options"`:
* `--ps_snapshot_dir x`: save and load snapshots to/from directory `x` (please make sure `x` already exists!)
* `--ps_snapshot_clock x`: take snapshots every `x` iterations
* `--ps_resume_clock x`: if specified, resume from iteration `x` (note: if `--staleness s` is specified, then we resume from iteration `x-s` instead)

You can try this with the Quick Start example:

```
mkdir snap
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--ps_snapshot_dir snap --ps_snapshot_clock 10"
```

This takes snapshots every 10th iteration. To resume from iteration 50, run

```
scripts/run_matrixfact.sh sampledata/9x9_3blocks 3 100 mf_output scripts/localserver 4 "--ps_snapshot_dir snap --ps_snapshot_clock 10 --ps_resume_clock 50"
```

**NOTE:** if you want to start a fresh run without resuming from an existing snapshot, you should delete everything inside `--ps_snapshot_dir`.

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

**Note 2:** The single machine MF creates a temporary directory `<output_prefix>.matrixfact_sn.localooc` in order to store `L`, `R` on disk. Do not delete this directory while the program is running.

**Note 3:** The single machine MF also supports `--offsetsfile`. This way, you can keep both the input matrix and the factors `L`, `R` on disk, without worrying about memory limits.

**Note 4:** The single machine MF does not support snapshots and recovery. `--ps_snapshot_clock` and `--ps_resume_clock` have absolutely no effect.