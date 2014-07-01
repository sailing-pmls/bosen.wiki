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
For demonstration purpose, we put Lasso script file together with small sized input files. With assumption that Lasso is built according to the building instruction. Run the following command.
```sh
cd pyscript 
python lassosingle.py 
```


