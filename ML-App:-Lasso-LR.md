# Lasso regression and Logistic regression
Lasso 
============

Given a design matrix X (possibly with some missing entries) and a response vector Y (no missing entries in Y), the Lasso app estimates one vector (regression coefficient vector) BETA, where coefficients corresponding to the features relevant to Y become nonzero. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Lasso is commonly used to perform feature selection, where X represents the M features of N samples, and Y represents an output of interest for the same N samples. The Lasso algorithm optimizes the following objective function:

![](https://cloud.githubusercontent.com/assets/4082102/3437482/8d91ec34-00b1-11e4-81d0-ba39356170d4.png)

where lambda parameter determines the level of sparsity of BETA vector. The larger the lambda, the larger number of zero coefficients in BETA. With Petuum STRADS, we implement parallel distributed coordinate descent based lasso. STRADS schedules model parameters to update in parallel while control degree of dependency among model parameters. In each dispatch, STRADS do weight-based sampling so that the selected model parameters are to make more contribution on the convergence speed than randomly selected model parameters.

Data Format
-----------
STRADS assume that Input Data is stored in the form of Matrix Market Exchange Format called MMT format (For details, refer to http://math.nist.gov/MatrixMarket/formats.html). For fast data uploading, it is required to convert MMT format into STRADS binary format. For the convenience of conversion, file converter from MMT format to STRADS binary format is provided.

Run Lasso Sample 
----------------
For demonstration purpose, we put Lasso script file together with small sized input files. With assumption that Lasso is built according to the building instruction and your current working directory is STRADS root directory. Run the following commands.

```sh
cd pyscript 
python lassosingle.py 
```
It will run STRADS Lasso application with one machine creating three processes. Results will be similar the following. Due to the stochastic property of scheduling, your results might be slightly different. 

```sh
		 1000 iter  Elaptime(0.936836) sec		 Object 0.001631 nz(4930)
		 2000 iter  Elaptime(1.760933) sec		 Object 0.001600 nz(4664)
		 3000 iter  Elaptime(2.541277) sec		 Object 0.001575 nz(4520)
		 4000 iter  Elaptime(3.307148) sec		 Object 0.001554 nz(4421)
		 5000 iter  Elaptime(4.082175) sec		 Object 0.001534 nz(4404)
		 6000 iter  Elaptime(4.859010) sec		 Object 0.001517 nz(4381)
		 7000 iter  Elaptime(5.635453) sec		 Object 0.001501 nz(4409)
		 8000 iter  Elaptime(6.392353) sec		 Object 0.001485 nz(4381)
````

L1-regularized Logistic Regression Lasso 
============

Given a design matrix X (possibly with some missing entries) and a response vector Y (no missing entries in Y), the Lasso app estimates one vector (regression coefficient vector) BETA, where coefficients corresponding to the features relevant to Y become nonzero. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Lasso is commonly used to perform feature selection, where X represents the M features of N samples, and Y represents an output of interest for the same N samples. The Lasso algorithm optimizes the following objective function:

![](https://cloud.githubusercontent.com/assets/4082102/3437482/8d91ec34-00b1-11e4-81d0-ba39356170d4.png)

where lambda parameter determines the level of sparsity of BETA vector. The larger the lambda, the larger number of zero coefficients in BETA. With Petuum STRADS, we implement parallel distributed coordinate descent based lasso. STRADS schedules model parameters to update in parallel while control degree of dependency among model parameters. In each dispatch, STRADS do weight-based sampling so that the selected model parameters are to make more contribution on the convergence speed than randomly selected model parameters.

Data Format
-----------
STRADS assume that Input Data is stored in the form of Matrix Market Exchange Format called MMT format (For details, refer to http://math.nist.gov/MatrixMarket/formats.html). For fast data uploading, it is required to convert MMT format into STRADS binary format. For the convenience of conversion, file converter from MMT format to STRADS binary format is provided.

Run Lasso Sample on single machine
----------------
For demonstration purpose, we put Lasso script file together with small sized input files. With assumption that Lasso is built according to the building instruction and your current working directory is STRADS root directory. Run the following commands.

```sh
cd pyscript 
python lassosingle.py 
```
It will run STRADS Lasso application with one machine creating three processes. Results will be similar the following. Due to the stochastic property of scheduling, your results might be slightly different. 

```sh
		 1000 iter  Elaptime(0.647838) sec		 Object 0.687371 nz(281)
		 2000 iter  Elaptime(1.303970) sec		 Object 0.675143 nz(287)
		 3000 iter  Elaptime(2.101465) sec		 Object 0.665100 nz(291)
		 4000 iter  Elaptime(2.899343) sec		 Object 0.655755 nz(295)
		 5000 iter  Elaptime(3.696758) sec		 Object 0.647713 nz(298)
		 6000 iter  Elaptime(4.494951) sec		 Object 0.640571 nz(300)
		 7000 iter  Elaptime(5.294444) sec		 Object 0.634278 nz(300)
		 8000 iter  Elaptime(6.092042) sec		 Object 0.628781 nz(296)
		 9000 iter  Elaptime(6.891100) sec		 Object 0.623623 nz(296)
````

Run Lasso Sample on multiple Machines 
----------------
To run STRADS LS in a cluster, you need to create configuration files and modify lasso.py to point to the location of configuration files. 

- MPI machine file
Each line contains a IP address of a machine you are going to use to run a MPI program. One example is following with the assumption that your cluster has five machines with IP address 10.55.1.1 ~ 5. 
```sh 
   10.55.1.1
   10.55.1.2
   10.55.1.3
   10.55.1.4
   10.55.1.5
```
- Node file 
Each entry represents an vertex with IP address, id, default handler. One example is following. 
```sh 
   10.55.1.1   0     default_handler
   10.55.1.2   1     default_handler
   10.55.1.3   2     default_handler
   10.55.1.4   3     default_handler
   10.55.1.5   4     default_handler
```
- Link file
Each line represent a link with source vertex id, port number, destination vertex id, port number. Current version of STRADS support start topology. Center vertex is a coordinator and neighbors of the center vertex are divided into scheduler and workers. Examples are following. Port numbers (46000 ~ 46003, 36000 ~ 36004) are randomly chosen. You should make sure that no other process in the system is using your chosen port numbers.    
```sh
    4 46000 0 36000
    4 46001 1 36000
    4 46002 2 36000
    4 46003 3 36000
    0 46000 4 36001
    1 46000 4 36002
    2 46000 4 36003
    3 46000 4 36004
```
- Lasso script file (lasso.py) 
You need to modify some entries to specify the location of configuration files and input file.





Logistic Regression    

============

Given a design matrix X (possibly with some missing entries) and a response vector Y (binary value), the Logistic Regression app estimates one vector (regression coefficient vector) BETA, where coefficients are used to predict response value for a given sample. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Logistic Regression is commonly used to perform binary classification. We focus on L1-regularized Logistic Regression to resolve overfitting problem. The Logistic Regression algorithm optimizes the following objective function:

![](https://cloud.githubusercontent.com/assets/4082102/3437482/8d91ec34-00b1-11e4-81d0-ba39356170d4.png)

where lambda parameter determines the level of sparsity of BETA vector. The larger the lambda, the larger number of zero coefficients in BETA. With Petuum STRADS, we implement parallel distributed coordinate descent based LR. STRADS schedules model parameters to update in parallel while control degree of dependency among model parameters. In each dispatch, STRADS do weight-based sampling so that the selected model parameters are to make more contribution on the convergence speed than randomly selected model parameters.

Data Format
-----------
See data format in Lasso. Logistic Regression use the same data forms as Lasso.

Run LR Sample on Single Machine 
----------------
For demonstration purpose, we put Lasso script file together with small sized input files. With assumption that Lasso is built according to the building instruction and your current working directory is STRADS root directory. Run the following commands.

```sh
cd pyscript 
python singlelogi.py 
```
Singlelogi.py run STRADS LR application with one machine creating three processes. Results will be similar the following. Due to the stochastic property of scheduling, your results might be slightly different. 
```sh
		 1000 iter  Elaptime(0.719808) sec		 Object 0.687371 nz(281)
		 2000 iter  Elaptime(1.615915) sec		 Object 0.675143 nz(287)
		 3000 iter  Elaptime(2.520554) sec		 Object 0.665100 nz(291)
		 4000 iter  Elaptime(3.419222) sec		 Object 0.655755 nz(295)
		 5000 iter  Elaptime(4.327290) sec		 Object 0.647713 nz(298)
		 6000 iter  Elaptime(5.235500) sec		 Object 0.640571 nz(300)
		 7000 iter  Elaptime(6.144532) sec		 Object 0.634278 nz(300)
````

Run LR Sample on multiple Machines 
----------------
To run STRADS LS in a cluster, you need to create configuration files and modify lasso.py to point to the location of configuration files. 

