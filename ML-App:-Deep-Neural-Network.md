# Deep Neural Network

In this app, we implemented Deep Neural Network (DNN) for multi-class classification. The DNN consists of an input layer, arbitrary number of hidden layers and an output layer. Each layer contains a certain amount of neuron units. Each unit in the input layer corresponds to an element in the feature vector. We represent the class label using 1-of-K coding and each unit in the output layer corresponds to a class label. The number of hidden layers and the number of units in each hidden layer are configured by the users. Units between adjacent layers are fully connected. In terms of DNN learning, we use the cross entropy loss and stochastic gradient descent where the gradient is computed using backpropagation method.

# Quick start

The DNN app can be found in `apps/dnn/`. **From this point on, all instructions will assume you are in `apps/dnn/`.** After building the main Petuum libraries (as explained earlier in this manual), you can build the DNN app from `apps/dnn` by running

```
make
```

This will put the DNN binary in the subdirectory `bin/`. 

Create a simulated dataset:
```
scripts/gen_data.sh 10000 440 1993 3 datasets
```
then you can test that the app works on the local machine (with 4 worker threads) using:

```
scripts/run_dnn.sh 4 5 machinefiles/localserver datasets/para_imnet.txt datasets/data_ptt_file.txt weights.txt biases.txt
```

The DNN app runs in the background (progress is output to stdout). After the app terminates, you should get 2 output files:

```
weights.txt
biases.txt
```

`weights.txt` saves the weight matrices. The order is: weight matrix between layer 1 (input layer) and layer 2 (the first hidden layer), weight matrix between layer 2 and layer 3, etc. All matrices are saved in row major order and each line corresponds to a row.

`biases.txt` saves the bias vectors. The order is: bias vector on layer 2 (the first hidden layer), bias vector on layer 3, etc. Each line is a bias vector.

# Input data format

We assume users have partitioned the data into M pieces, where M is the total number of clients (machines).
Each client will be in charge of one piece. User needs to provide a file recording the data partition information. In this file, each line corresponds to one data partition. The format of each line is
```
<data_file> \t <num_data_in_partition>
```
`<num_data_in_partition>` is the number of data points in this partition. `<data_file>` stores the class label and feature vector of a data sample in each line. `<data_file>` must be an absolute path. The format of each line in `<data_file>` is:
```
<class_label> \t <feature vector>
```
Elements in the feature vector are separated with single blank.
Note that class label starts from 0. If there are K classes, the range of class labels are [0,1,...,K-1]. 
 

## Creating synthetic data

We provide a synthetic data generator for testing purposes. The generator generates random data and automatically partitions the data into different files. To see detailed instructions, run

```
scripts/gen_data.sh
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

The generator will generate an amount of `<num_partitions>` files storing class labels and feature vectors. The data files are automatically named as 0_data.txt, 1_data.txt, etc. The generator will also generate a file `data_ptt_file.txt` where each line stores the data file of one data partition and the number of points in this partition. 

For example, you can create a dataset by running the following command. It will generate a dataset where the number of training examples is 10000, feature dimension is 440 and number of classes are 1993. Moreover, it will partition the dataset into 3 pieces and save the generated files to `datasets`.
```
scripts/gen_data.sh 10000 440 1993 3 datasets
```
In the directory `datasets`, you can find three data files 0_data.txt, 1_data.txt, 2_data.txt and a `data_ptt_file.txt` file in which you can find three lines:
```
/home/pengtaox/petuum_junrel/petuum/apps/dnn/datasets/0_data.txt	3333
/home/pengtaox/petuum_junrel/petuum/apps/dnn/datasets/1_data.txt	3333
/home/pengtaox/petuum_junrel/petuum/apps/dnn/datasets/2_data.txt	3334
```
Each line corresponds to one data partition and contains the data file of this partition and number of data points in this partition. Note that the path of data file must be an absolute path.

# Running the Deep Neural Network Application

To see the instructions for the DNN app, run

```
scripts/run_dnn.sh
```

The basic syntax is

```
scripts/run_dnn.sh   <num_worker_threads> <staleness> <hostfile> <parameter_file> <data_partition_file> <model_weight_file> <model_bias_file> "additional options"
```
* `<num_worker_threads>`: how many worker threads to use in each machine
* `<staleness>`: staleness value
* `<hostfile>`: machine configuration file
* `<parameter_file>`: configuration file on DNN parameters
* `<data_partition_file>`: a file containing the data file path and the number of training points in each data partition
* `<model_weight_file>`: the path where the output weight matrices will be stored
* `<model_bias_file>`: the path there the output bias vectors will be stored

The final argument, `"additional options"`, is an optional quote-enclosed string of the form `"--opt1 x --opt2 y ..."` (you may omit this if you wish). This is used to pass in the following optional arguments:
* `--ps_snapshot_clock x`: take snapshots every `x` iterations
* `--ps_snapshot_dir x`: save snapshots to directory `x` (please make sure `x` already exists!)
* `--ps_resume_clock x`: if specified, resume from iteration `x` (note: if `--staleness s` is specified, then we resume from iteration `x-s` instead)
* `--ps_resume_dir x`: resume from snapshots in directory `x`. You can continue to take snapshots by specifying `--ps_snapshot_dir y`, but do make sure directory `y` is not the same as `x`!

For example, to run the DNN app on local machine (one client) where the number of worker thread is 4, staleness is 5, machine file is `machinefiles/localserver`, DNN configuration file is `datasets/para_imnet.txt`, data partition file is `datasets/data_ptt_file.txt`, weight matrices path is `weights.txt`, bias vectors path is `biases.txt`, use the following command:
```
scripts/run_dnn.sh 4 5 machinefiles/localserver datasets/para_imnet.txt datasets/data_ptt_file.txt weights.txt biases.txt
```

## Format of DNN Configuration File
The DNN configurations are stored in `<parameter_file>`. Each line corresponds to a parameter and its format is
```
<parameter_name>: <parameter_value>
```
`<parameter_name>` is the name of the parameter. It is followed by a `:` (there is no blank between `<parameter_name>` and `:`). `<parameter_value>` is the value of this parameter. Note that `:` and `<parameter_value>` must be separated by a blank.

The list of parameters and their meanings are:

* num_layers: number of layers, including input layer, hidden layers, and output layer
* num_units_in_each_layer: number of units in each layer
* num_epochs: number of epochs in stochastic gradient descent training
* stepsize: learn rate of stochastic gradient descent
* mini_batch_size: mini batch size in each iteration
* num_smp_evaluate: when evaluating the objective function, we randomly sample `<num_smp_evaluate>` points to compute the objective 
* num_iters_evaluate: every `<num_iters_evaluate>` iterations, we do an objective function evaluation

Note that, the order of the parameters cannot be switched.
Here is an example:
```
num_layers: 6
num_units_in_each_layer: 440 512 512 512 512 1993
num_epochs: 2
stepsize: 0.05
mini_batch_size: 10
num_smp_evaluate: 2000
num_iters_evaluate: 100
```
## Single Machine Version DNN
We also provide a single machine DNN, whose usage is almost the same as the distributed DNN.
To see the instructions for the single machine DNN app, run

```
scripts/run_dnn_sn.sh
```

The basic syntax is

```
scripts/run_dnn_sn.sh   <num_worker_threads> <staleness> <parameter_file> <data_partition_file> <model_weight_file> <model_bias_file> "additional options"
```
The parameters are nearly the same as those in distributed DNN, except in "additional options", you can add
```
--ps_row_in_memory_limit <ps_row_in_memory_limit_value>
``` 
which is the number of rows of weight matrices to store in memory. The rest will go to disk. 
Here is an example based off the Quick Start:
```
scripts/run_dnn_sn.sh 4 5 datasets/para_imnet.txt datasets/data_ptt_file.txt weights.txt biases.txt
```
# Output format
The app outputs two files:
```
<model_weight_file>
<model_bias_file>
```

`<model_weight_file>` saves the weight matrices. The order is: weight matrix between layer 1 (input layer) and layer 2 (the first hidden layer), weight matrix between layer 2 and layer 3, etc. All matrices are saved in row major order and each line corresponds to a row. Elements in each row are separated with blank.

`<model_bias_file>` saves the bias vectors. The order is: bias vector on layer 2 (the first hidden layer), bias vector on layer 3, etc. Each line is a bias vector. Elements in each vector are separated with blank.
# Terminating the DNN app

The DNN app runs in the background, and outputs its progress to stdout. If you need to terminate the app before it finishes, for distributed version, run

```
scripts/kill_dnn.sh <petuum_ps_hostfile>
```
for single machine version, run
```
scripts/kill_dnn_sn.sh
```

 