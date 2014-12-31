# Random Forest
[Random Forest] is a combination of large numbers of classification trees. We implemented Random Forest based on [C4.5] decision trees using Petuum.

## Installation
This app is listed under apps/rand_forest. In order to build the app, go to the folder and type make.

    #from petuum home directory.
    cd apps/rand_forest/
    make 

## Input Format
The input data needs to be in the libsvm format or binary format.

## Setting up machines
The ip addresses and ports of all the machines used should be included in the hostfile. You also need to assign client id to each machine in the following format.

    # client id, ip, port
    0 127.0.0.1 10000

## Common Parameters
All of the parameters required for running the application can be seen and changed in the sample script “run_rf.sh”.

Important parameters:

- **train_file**: name of training set file
- **test_file**: name of test set file
- **train_file_path**: path of training set file
- **test_file_path**: path of test set file
- **num_trees**: number of trees in the forest
- **max_depth**: maximum depth of each tree(set to 0 if you want it to grow freely)
- **num_data_subsample**: number of samples used to train each tree
- **num_feature_subsample**: number of features used to find best split of each node
- **host_filename**: path of hostfile
- **num_app_threads**: number of threads used by each client(machine)

## Run Random Forest on a sample dataset
A sample script to run the app with various parameters is provided under scripts/. This script contains the various parameters that ought to be specified for running the application.

We also provide a small sample dataset [Iris] under datasets/ and a hostfile to run the algorithm locally "scripts/localserver".

After changing directory to apps/rand_forest, build the application by typing make. Once the application has been built, simply execute “sh scripts/run_rf.sh” to run the application. 

After each client finishes building the trees, it will show the train and test error on this client. After all the clients finish their job, you can see the message "Rand Forest finished and shut down!".

    # Run on the sample dataset
    sh scripts/run_rf.sh

    
## Run on other datasets
To run on any other datasets, simply change the corresponding parameters in "run_rf.sh". 

If the data files are under datasets/, changing "train_file" and "test_file" is enough. Otherwise, change "train_file_path" and "test_file_path" instead.

When the app is running using multiple machines, if it needs to be killed before it ends, run "scripts/kill_rand_forest.sh" with the path of hostfile as input.

    # Kill the app
    sh scripts/kill_rand_forest.sh <hostfile>
    

[Random Forest]: http://www.stat.berkeley.edu/~breiman/RandomForests/cc_home.htm
[C4.5]: http://en.wikipedia.org/wiki/C4.5_algorithm
[Iris]: https://archive.ics.uci.edu/ml/datasets/Iris
