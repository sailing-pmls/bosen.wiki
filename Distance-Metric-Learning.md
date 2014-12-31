# Distance Metric Learning

In this app, we implemented Distance Metric Learning (DML) proposed in [1]. DML takes data pairs labeled either as similar or dissimilar to learn a Mahalanobis distance matrix such that similar data pairs will have small distances while dissimilar pairs are separated apart. 

[1] Xing, Eric P., Michael I. Jordan, Stuart Russell, and Andrew Y. Ng. "Distance metric learning with application to clustering with side-information." In Advances in neural information processing systems, pp. 505-512. 2002.

# Quick start

The DML app can be found in `apps/dml/`. **From this point on, all instructions will assume you are in `apps/dml/`.** After building the main Petuum libraries (as explained earlier in this manual), you can build the DML app from `apps/dml` by running

```
make
```

This will put the DML binary in the subdirectory `bin/`. 

Next, download the proprocessed MNIST dataset from http://www.cs.cmu.edu/~pengtaox/dataset/mnist_petuum.zip. Unzip the files and copy them to the `datasets` folder. You can use the following commands:

```
cd datasets
wget http://www.cs.cmu.edu/%7Epengtaox/dataset/mnist_petuum.zip
unzip mnist_petuum.zip
cd ..
```

Using the MNIST dataset, you can test that the app works on the local machine (with 4 worker threads). From the `apps/dml/` directory, run:

```
scripts/run_dml.sh 4 10 machinefiles/localserver datasets/dml_para.txt datasets/mnist_petuum/minist_reformatted.txt datasets/mnist_petuum/mnist_simi_pairs.txt datasets/mnist_petuum/mnist_diff_pairs.txt dismat.txt
```

The DML app runs in the background (progress is output to stdout). After the app terminates, you should get 1 output file:

```
dismat.txt
```

`dismat.txt` saves the distance matrix in row major order and each line corresponds to a row.


# Running the Distance Metric Learning Application

To see the instructions for the DML app, run

```
scripts/run_dml.sh
```

The basic syntax is

```
scripts/run_dml.sh   <num_worker_threads> <staleness> <hostfile> <parameter_file> <feat file> <simi pairs file> <diff pairs file> <dismat_file>  "additional options"
```
* `<num_worker_threads>`: how many worker threads to use in each machine
* `<staleness>`: staleness value
* `<hostfile>`: machine configuration file
* `<parameter_file>`: configuration file on DML parameters
* `<feat file>`: file storing features of data samples
* `<simi pairs file>`: file storing similar pairs
* `<diff pairs file> `: file storing dissimilar pairs
* `<dismat_file>`: the path where the learned distance matrix will be stored

The final argument, `"additional options"`, is an optional quote-enclosed string of the form `"--opt1 x --opt2 y ..."` (you may omit this if you wish). This is used to pass in the following optional arguments:
* `--ps_snapshot_clock x`: take snapshots every `x` iterations
* `--ps_snapshot_dir x`: save snapshots to directory `x` (please make sure `x` already exists!)
* `--ps_resume_clock x`: if specified, resume from iteration `x` (note: if `--staleness s` is specified, then we resume from iteration `x-s` instead)
* `--ps_resume_dir x`: resume from snapshots in directory `x`. You can continue to take snapshots by specifying `--ps_snapshot_dir y`, but do make sure directory `y` is not the same as `x`!

For example, to run the DML app on local machine (one client) where the number of worker thread is 4, staleness is 10, machine file is `machinefiles/localserver`, DML configuration file is `datasets/dml_para.txt`, file storing data features is `minist_reformatted.txt`, file storing similar pairs is `mnist_simi_pairs.txt`, file storing dissimilar pairs is `mnist_diff_pairs.txt`, distance matrix path is `dismat.txt`, use the following command:
```
scripts/run_dml.sh 4 10 machinefiles/localhost datasets/dml_para.txt datasets/minist_reformatted.txt datasets/mnist_simi_pairs.txt datasets/mnist_diff_pairs.txt dismat.txt
```

## Format of DML Configuration File
The DML configurations are stored in `<parameter_file>`. Each line corresponds to a parameter and its format is
```
<parameter_name>: <parameter_value>
```
`<parameter_name>` is the name of the parameter. It is followed by a `:` (there is no blank between `<parameter_name>` and `:`). `<parameter_value>` is the value of this parameter. Note that `:` and `<parameter_value>` must be separated by a blank.

The list of parameters and their meanings are:
* src_feat_dim: dimension of the observed feature space
* dst_feat_dim: dimension of the latent space
* learn_rate: learning rate of Stochastic Gradient Descent (SGD)
* epoch: number of epochs in SGD
* num_total_pts: number of data samples
* num_simi_pairs: number of similar pairs
* num_diff_pairs: number of dissimilar pairs
* mini_batch_size: size of mini-batch
* num_iters_evaluate: every `<num_iters_evaluate>` iterations, we do an objective function evaluation
* num_smp_evaluate: when evaluating the objective function, we randomly sample `<num_smp_evaluate>` points to compute the objective 

Note that, the order of the parameters cannot be switched.
Here is an example:
```
src_feat_dim: 780
dst_feat_dim: 600
lambda: 1
thre: 1
learn_rate: 0.001
epoch: 50
num_total_pts: 60000
num_simi_pairs: 1000
num_diff_pairs: 1000
mini_batch_size: 100
num_iters_evaluate: 1000
num_smps_evaluate: 1000
```
## Input data format
The input data is stored in three files
```
<feat file>
<simi pairs file>
<diff pairs file> 
```
`<feat file>` stores the features of data samples in sparse format. Each lines corresponds to one data sample. The format is 

`<class label> <num of nonzero features> <feature id>:<feature value> <feature id>:<feature value> ...`

`<simi pairs file>` stores the data pairs labeled as similar. Each line contains a similar data pair separated with tab.
`<diff pairs file>` stores the data pairs labeled as dissimilar. Each line contains a dissimilar data pair separated with tab.


## Output model format
The app outputs the learned model to one file:
```
<dismat_file>
```

`<dismat_file>` saves the distance matrix in row major order and each line corresponds to a row. Elements in each row are separated with blank.

## Terminate DML app

The DML app runs in the background, and outputs its progress to stdout. If you need to terminate the app before it finishes, for distributed version, run

```
scripts/kill_dml.sh <petuum_ps_hostfile>
```


 