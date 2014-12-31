# KMeans Clustering
Kmeans clustering is a clustering algorithm to identify cluster centers for the given data. We implemented the Mini-Batch Kmeans algorithm[1] on the Petuum Parameter Server.

## Installation
The app can be found at `apps/kmeans`. To build the app, cd into the folder and run `make`.

    #from petuum home directory.
    cd apps/kmeans/
    make 

## Input Format
The input data needs to be in the libsvm format. Currently, we only support dense data format. We would extend support to sparse vectors in the future. 

A pythons script has been provided to generate a sample data set. It is located under the datasets subdirectory of the main app folder. This script uses Python's numpy and scipy modules.

To generate a sample dataset,
    
    cd datasets
    python data_generate.py 100 100 10000 libsvm
    # This generates a dataset of 10000 points drawn from 100 centers with each vector having a dimensionality of 100

2 files are generated. `datasets/synthetic.txt` contains the datapoints and `datasets/centers.txt` contains the centers for these data points.


## Setting up machines
Put the desired machine IP addresses in the Parameter Server machine file. See this page for more information: [[Configuration-Files-for-Petuum-apps]].

## Common Parameters
All of the required parameters required for running the application have been documented in the sample scripts `run_kmeans.sh`. In order to run it on local machine, a secondary script called `run_kmeans_local.sh` has also been provided.
Important parameters:
* host_filename = **Parameter Server machine file.** Contains a list of the ip addresses and port numbers for machines in the cluster.
* train_file = Name of the training file present under the datasets folder. It is assumed the entire file is present on a shared file system.
* total_num_of_training_samples = Number of data points that need to be considered.
* num_epochs = Number of mini batch Iterations.
* mini_batch_size = Size of the mini batch.
* num_centers = The number of cluster centers.
* dimensionality = The number of dimensions in each vector.
* num_app_threads = The number of application threads to run minibatch iterations in parallel.
* load_clusters_from_disk = true/talse indicating whether to do initialization of centers from external source. If set False, a random initialization is performed.
* cluster_centers_input_location = Location to the file containing the cluster centers. This file is read if the above argument is set to true.
* output_dir = The directory location where the cluster centers information is written after optimization. The assignments for the data points is written in the assignments sub-directory of the same folder.

## Center Initialization
As of now, we are only providing support for a random initialization for centers. But you could also provide any choice of clusters centers as input to the algorithm. This option can be enabled in the script provided for running the application. The data format for the input centers is same as the one specified for the training dataset. 


## Running the KMeans application
A sample script to run the app with various parameters configuration is provided under scripts subdirectory of the app. This script contains the various parameters that ought to be specified for running the application.

After changing directory to `apps/kmeans`, build the application by typing make. Once, the application has been built, please execute `sh scripts/run_kmeans.sh` to execute the application. 
Once this is done, the objective value for the datasets before and after running the application are printed to the screen. 

Before running on a cluster, make sure you set the Parameter Server machine file and number of threads in the scripts accordingly.

    #script for local machine
    sh scripts/run_kmeans_local.sh

    #script for cluster use
    sh scripts/run_kmeans.sh

## Output
The centers obtained by running the application can be found under the `output/` subdirectory. The indices of the centers run from 0 to k-1 , where k is the number of cluster centers. 
The assignment of the nearest cluster center to the training data points can be found in the assignments  subdirectory. The files in this subdirectory contain the line number of the training data point in the training file and its correspoding cluster center index.


## References
[1]: Sculley, D. "Web-scale k-means clustering." Proceedings of the 19th international conference on World wide web. ACM, 2010.




