# Random Forest
[Random Forest] is a combination of large numbers of classification trees. We implemented Random Forest based on [C4.5] decision trees using Petuum.

## Installation
This app is listed under apps/rand_forest. In order to build the app, go to the folder and type make.

    # From Petuum home directory.
    cd apps/rand_forest/
    make 

## Input format
The input data needs to be in the libsvm format or binary format.

## Setting up machines
The ip addresses and ports of all the machines used should be included in the hostfile. You also need to assign client id to each machine in the following format.

    # Client id, IP, Port (do not include this line)
    0    192.168.1.1 10000
    1000 192.168.1.2 10000
    2000 192.168.1.3 10000
    ...

See this [[page|Configuration-Files-for-Petuum-Apps]] for more details.

## Common parameters
All of the parameters required for running the application can be seen and changed in the sample script `run_rf.sh`.

Here are several important parameters that should be paid attention to.

- **train_file**: Path of training set file.
- **test_file**: Path of test set file.
- **num_trees**: Overall number of trees in the forest,
- **max_depth**: Maximum depth of each tree (ignore it  or set to 0 if you want it to grow freely).
- **num_data_subsample**: Number of samples used to train each tree (ignore it  or set to 0 if you want it to use all the data).
- **num_feature_subsample**: Number of features used to find best split of each node (ignore it  or set to 0 if you want it to use all the feature).
- **host_filename**: Path of hostfile.
- **num_app_threads**: Number of threads used by each client (machine).
- **perform_test**: Do the test if true.
- **save_pred && pred_file**: If save_pred is true, prediction on test set will be saved in pred_file.
- **save_trees && output_file**: If save_trees is true, trained trees will be saved in output_file.
- **load_trees && input_file**: If load_trees is set as true, training part will be ignored and the app only performs test on trees loaded from input_file.

## Run Random Forest on a sample dataset
A sample script `run_rf.sh` to run the app with various parameters is provided under `scripts/` directory. This script contains the various parameters that ought to be specified for running the application.

We also provide a small sample dataset [Iris] under `datasets/` directory and a hostfile `scripts/localserver` to run the algorithm locally.

After the application is built, simply execute `sh scripts/run_rf.sh` to run the application. 

After each client finishes building the trees, it will show the train and test error on this client. After all the clients finish their job, you can see the message *"Rand Forest finished and shut down!"*. 

    # Run on the sample dataset
    cd rand_forest/
    sh scripts/run_rf.sh

## Save prediction to file
The app allows users to save prediction on test set into file for future use.

To save prediction, set `save_pred` as true and set `pred_file`. If using provided script `run_rf.sh` or `run_rf_load.sh`, setting `pred_filename` will be enough. 

You can find the output file of prediction results under `output/rf.dataset.Sa.Tb.Mx.Ty/` (*dataset* for the name of dataset, *a* for staleness, *b* for number of epoch, *x* for number of client used and *y* for number of thread in each client). Note that if your machines do not have a shared file system, you can find the file only on client 0 as only thread 0 on client 0 will do the test and save results.

Remember to move important output to somewhere safe since the output directory will be rewrite if rerun the app with parameters above remaining the same.

## Save trained trees to file

The app provides the user with methods to do the training and testing separately.

To save trained model, set `save_trees` as true and set `output_file`. If using provided script *run_rf.sh*, setting `output_filename` will be enough, and output file will also be under directory `output/rf.dataset.Sa.Tb.Mx.Ty` (see details in the former section). 

Note that each client will generate one output file with postfix `.partn` where `n` is the client id. Each file will only contain trees trained by that client. So if the machines have a shared file system, you can find all output files in the output path. But if your machines do not have a shared file system, you have to collect them manually from all your clients and combine them to generate a final output file.

The format of output file is shown as below. Each line is the pre-order deserialization of a trained tree. Every `a:b` token indicates a node in the tree. For non-leaf node, `a` is the fearture used to split this node and `b` is the split threshold. For leaf node, `a` is -1 and `b` is the label.

    # Output file format
    3:0.934434 -1:0 2:4.703931 -1:1 -1:2 
    3:1.609452 2:3.019952 -1:0 -1:1 -1:2 
    2:2.264446 -1:0 3:1.774834 -1:1 -1:2 
    ...


Besides, by setting `perform_test` to false at the same time, the app will do the training only and save the trained trees for further test. Otherwise, the app will still do the test and the trained model is also saved to be reused later.

## Load trained trees from file

To load trained model from file and do test with it, set `load_trees` as true and set `input_file`. A seperate script `run_rf_load.sh` is provided to do this method, and an trained model with 500 trees trained on Iris dataset is also provided as `datasets/forest.model`. 

If you want to load your trees after saving them with `save_trees` parameter, remember to merge all the output files generated by all the clients into one and let `input_file` point to that file.

Once `load_trees` is set to true, the app will then skip the training part. Therefore, only one thread, say "Client 0 Thread 0" will be used to do the test part no matter how many machines and threads are claimed. In the meanwhile, `save_trees` and all the other random forest parameters that only used to train the model (such as `max_depth`, `num_data_subsample`, etc.) will be ignored. But `save_pred` can still be used to store the test result.

Note that if your machines do not have a shared file system, make sure that input file at least exists on Client 0.

## Run on other datasets
To run on any other datasets, simply change the corresponding parameters in `run_rf.sh`. 

If the data files are under `datasets/` directory, changing `train_file` and `test_file` will be enough. Otherwise, change `train_file_path` and `test_file_path` instead.

When the app is running using multiple machines, if it needs to be killed before it ends, run `scripts/kill_rand_forest.sh` with the path of hostfile as input.

    # Kill the app
    sh scripts/kill_rand_forest.sh <hostfile>
    
    
[Random Forest]: http://www.stat.berkeley.edu/~breiman/RandomForests/cc_home.htm
[C4.5]: http://en.wikipedia.org/wiki/C4.5_algorithm
[Iris]: https://archive.ics.uci.edu/ml/datasets/Iris
