# Lasso regression and Logistic regression



Lasso 
=====

Given a design matrix X (possibly with some missing entries) and a response vector Y (no missing entries in Y), the Lasso app estimates one vector (regression coefficient vector) BETA, where coefficients corresponding to the features relevant to Y become nonzero. If X is N-by-M and Y is N-by-1, then BETA will be M-by-1.  Lasso is commonly used to perform feature selection, where X represents the M features of N samples, and Y represents an output of interest for the same N samples. The Lasso algorithm optimizes the following objective function:

![](https://cloud.githubusercontent.com/assets/4082102/3437482/8d91ec34-00b1-11e4-81d0-ba39356170d4.png)

where lambda parameter determines the level of sparsity of BETA vector. The larger the lambda, the larger number of zero coefficients in BETA.

Parallel distributed coordinate descent based lasso is implemented with Petuum STRADS that schedules model parameters to update in parallel while avoiding parallel error that results from running CD algorithms in parallel. For performance comparison, we provide two version of lasso - one with sophisticated STRADS scheduling service and another without random scheduling.

