Lasso/Logistic Regression INSTALL
================
Build Requirements
-------------------
- OS: Ubuntu 12.04LTS / Ubuntu 14.04LTS 
- cmake 2.8.7

Build instructions
-------------------
Assume that your current working directory is STRADS root directory `src/strads`
- Building Lasso 
``` sh
  mkdir build
  mkdir build/lasso
  cd build/lasso
  cmake -D APP_COMPILE:string=LASSO -D CMAKE_CXX_COMPILER=g++ ../../
  make
```
- Building Logistic Regression 
``` sh
  mkdir build
  mkdir build/logistic 
  cd build/logistic
  cmake -D APP_COMPILE:string=LOGI -D CMAKE_CXX_COMPILER=g++ ../../
  make
```

Lasso
============

Given a design matrix X (possibly with some missing entries) and a response vector Y (no missing entries in Y), the Lasso app estimates one vector (regression coefficient vector) BETA, where coefficients corresponding to the features relevant to Y become nonzero. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Lasso is commonly used to perform feature selection, where X represents the M features of N samples, and Y represents an output of interest for the same N samples. The Lasso algorithm optimizes the following objective function:

![](https://cloud.githubusercontent.com/assets/4082102/3437482/8d91ec34-00b1-11e4-81d0-ba39356170d4.png)

where lambda parameter determines the level of sparsity of BETA vector. The larger the lambda, the larger number of zero coefficients in BETA. With Petuum STRADS, we implement parallel distributed coordinate descent based lasso. STRADS schedules model parameters to update in parallel while control degree of dependency among model parameters. In each dispatch, STRADS do weight-based sampling so that the selected model parameters are to make more contribution on the convergence speed than randomly selected model parameters.

Data Format
-----------
STRADS assume that Input Data is stored in the form of Matrix Market Exchange Format called MMT format (For details, refer to http://math.nist.gov/MatrixMarket/formats.html). For fast data uploading, it is required to convert MMT format into STRADS binary format. For the convenience of conversion, file converter from MMT format to STRADS binary format is provided.

- Building of Data Converter 

  Assume that your current working directory is STRADS root directory

```sh 
    cd tool/mmt2bin
    make 
    mmt2bin <input_mmt_file> <output_stradsfile_name>
```

Here is a simple example of an MMT-formatted file, representing a 3-by-3 matrix with 5 nonzero entries:

```
%%MatrixMarket matrix coordinate real general
% First line: rows cols entries
% Subsequent lines = entries: i j val (1-indexed)
3 3 5
1 1 1.0
2 2 3.0
3 3 5.0
1 3 2.0
2 3 3.0
```

Run Lasso Sample on single machine
----------------
For demonstration purpose, we put Lasso script file together with small sized input files. With assumption that Lasso is built according to the building instruction and your current working directory is the STRADS root directory `src/strads`. Run the following commands.

```sh
    cd pyscript 
    python singlelasso.py 
```
It will run STRADS Lasso application with one machine creating three processes. Results will be similar the following. Due to the stochastic property of scheduling, your results might be slightly different. 

```sh
		 1000 iter  Elaptime(0.845536) sec		 Object 0.001631 nz(4930)
		 2000 iter  Elaptime(1.700898) sec		 Object 0.001600 nz(4664)
		 3000 iter  Elaptime(2.513912) sec		 Object 0.001575 nz(4520)
		 4000 iter  Elaptime(3.328590) sec		 Object 0.001554 nz(4421)
		 5000 iter  Elaptime(4.160760) sec		 Object 0.001534 nz(4404)
		 6000 iter  Elaptime(4.990915) sec		 Object 0.001517 nz(4381)
		 7000 iter  Elaptime(5.814701) sec		 Object 0.001501 nz(4379)
		 8000 iter  Elaptime(6.637410) sec		 Object 0.001485 nz(4388)
		 9000 iter  Elaptime(7.462466) sec		 Object 0.001471 nz(4387)
		 10000 iter  Elaptime(8.292242) sec		 Object 0.001457 nz(4358)
		 11000 iter  Elaptime(9.113457) sec		 Object 0.001445 nz(4328)
		 12000 iter  Elaptime(9.910599) sec		 Object 0.001433 nz(4294)
		 13000 iter  Elaptime(10.709856) sec		 Object 0.001421 nz(4275)
		 14000 iter  Elaptime(11.459291) sec		 Object 0.001410 nz(4323)
		 15000 iter  Elaptime(12.187501) sec		 Object 0.001399 nz(4309)
		 16000 iter  Elaptime(12.917369) sec		 Object 0.001389 nz(4277)
		 17000 iter  Elaptime(13.640178) sec		 Object 0.001378 nz(4268)
		 18000 iter  Elaptime(14.364920) sec		 Object 0.001368 nz(4228)
		 19000 iter  Elaptime(15.087067) sec		 Object 0.001359 nz(4218)
		 20000 iter  Elaptime(15.836900) sec		 Object 0.001350 nz(4175)
		 21000 iter  Elaptime(16.627429) sec		 Object 0.001340 nz(4177)
		 22000 iter  Elaptime(17.377234) sec		 Object 0.001331 nz(4185)
		 23000 iter  Elaptime(18.126490) sec		 Object 0.001322 nz(4152)
		 24000 iter  Elaptime(18.869651) sec		 Object 0.001314 nz(4149)
		 25000 iter  Elaptime(19.608713) sec		 Object 0.001305 nz(4153)
		 26000 iter  Elaptime(20.355096) sec		 Object 0.001298 nz(4166)
		 27000 iter  Elaptime(21.109876) sec		 Object 0.001290 nz(4127)
		 28000 iter  Elaptime(21.862709) sec		 Object 0.001283 nz(4138)
		 29000 iter  Elaptime(22.603951) sec		 Object 0.001276 nz(4106)
		 30000 iter  Elaptime(23.345057) sec		 Object 0.001269 nz(4123)
Congratulation ! Finishing task.
````

Run Lasso Sample on multiple Machines 
----------------
To run STRADS LS in a cluster, you need to create configuration files and modify lasso.py to point to the location of configuration files. 

**- MPI machine file**
Each line contains a IP address of a machine you are going to use to run a MPI program. One example is following with the assumption that your cluster has five machines with IP address 10.55.1.1 ~ 5. 
```sh 
   10.55.1.1
   10.55.1.2
   10.55.1.3
   10.55.1.4
   10.55.1.5
```
Let's save this file as./pyscript/mach5.vm file 
**- Node file **

Each entry represents an vertex with IP address, id, default handler. One example is following. 
```sh 
   10.55.1.1   0     default_handler
   10.55.1.2   1     default_handler
   10.55.1.3   2     default_handler
   10.55.1.4   3     default_handler
   10.55.1.5   4     default_handler
```
**- Link file**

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
Let's save this file as./pyscript/node5.conf
 
**- Lasso script file (lasso.py)**

You need to modify some entries to specify the location of configuration files and input file.

``` sh
Regarding configuration files, 
``machfile=['./mach5.vm']``
``node = [' --nodefile ./node5.conf ']`` 
``link = [' --linkfile ./star5.conf ']``

Regarding input files
``udfile = ['--filename "./sparse.X20000.txt.unsorted.bin"'] \\ your design matrix A``
``udfile3 = ['--filename3 "./sparse_Y20000.txt.bin"'] \\ your response vector Y``
``modelparams = ['--modelsize 20000'] \\ the number of coefficients``
``samples=['--samples 500'] \\ the number of samples``
```

Logistic Regression    
============

Given a design matrix X (possibly with some missing entries) and a response vector Y (binary value), the Logistic Regression app estimates one vector (regression coefficient vector) BETA, where coefficients are used to predict response value for a given sample. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Logistic Regression is commonly used to perform binary classification. We focus on L1-regularized Logistic Regression to avoid overfitting. With Petuum STRADS, we implement parallel distributed coordinate descent based LR. STRADS schedules model parameters to update in parallel while control degree of dependency among model parameters. In each dispatch, STRADS do weight-based sampling so that the selected model parameters are to make more contribution on the convergence speed than randomly selected model parameters.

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
		 1000 iter  Elaptime(0.686693) sec		 Object 0.687371 nz(281)
		 2000 iter  Elaptime(1.619452) sec		 Object 0.675143 nz(287)
		 3000 iter  Elaptime(2.310968) sec		 Object 0.665100 nz(291)
		 4000 iter  Elaptime(3.020370) sec		 Object 0.655755 nz(295)
		 5000 iter  Elaptime(3.732172) sec		 Object 0.647713 nz(298)
		 6000 iter  Elaptime(4.440351) sec		 Object 0.640571 nz(300)
		 7000 iter  Elaptime(5.146547) sec		 Object 0.634278 nz(300)
		 8000 iter  Elaptime(5.851053) sec		 Object 0.628781 nz(296)
		 9000 iter  Elaptime(6.555436) sec		 Object 0.623623 nz(296)
		 10000 iter  Elaptime(7.261213) sec		 Object 0.618909 nz(300)
		 11000 iter  Elaptime(7.965513) sec		 Object 0.614345 nz(297)
		 12000 iter  Elaptime(8.668896) sec		 Object 0.610357 nz(293)
		 13000 iter  Elaptime(9.372893) sec		 Object 0.606761 nz(292)
		 14000 iter  Elaptime(10.076099) sec		 Object 0.603155 nz(293)
		 15000 iter  Elaptime(10.779550) sec		 Object 0.600088 nz(293)
		 16000 iter  Elaptime(11.484313) sec		 Object 0.597178 nz(291)
		 17000 iter  Elaptime(12.197356) sec		 Object 0.594638 nz(288)
		 18000 iter  Elaptime(12.911297) sec		 Object 0.592231 nz(286)
		 19000 iter  Elaptime(13.625945) sec		 Object 0.590099 nz(281)
		 20000 iter  Elaptime(14.342025) sec		 Object 0.588047 nz(276)
		 21000 iter  Elaptime(15.055050) sec		 Object 0.586147 nz(273)
		 22000 iter  Elaptime(15.768304) sec		 Object 0.584381 nz(271)
		 23000 iter  Elaptime(16.480155) sec		 Object 0.582622 nz(273)
		 24000 iter  Elaptime(17.194103) sec		 Object 0.580994 nz(271)
		 25000 iter  Elaptime(17.903679) sec		 Object 0.579480 nz(266)
		 26000 iter  Elaptime(18.725017) sec		 Object 0.578009 nz(262)
		 27000 iter  Elaptime(19.644875) sec		 Object 0.576603 nz(261)
		 28000 iter  Elaptime(20.574573) sec		 Object 0.575277 nz(259)
		 29000 iter  Elaptime(21.513274) sec		 Object 0.574094 nz(260)
		 30000 iter  Elaptime(22.439621) sec		 Object 0.572985 nz(257)
Congratulation ! Finishing task.
````

Run LR Sample on multiple Machines 
----------------
See the section **Run Lasso Sample on multiple machines** 

