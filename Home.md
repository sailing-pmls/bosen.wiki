# Petuum v0.9 manual

1. [[Installing Petuum|Installation]]
2. ML Applications
  1. **[[Read me first: Preliminaries|ML-App-Preliminaries]]**
  2. [[Latent Dirichlet Allocation (topic modeling)|ML-App:-LDA]]
  3. [[Least-squares Matrix Factorization (collaborative filtering)|ML-App:-Matrix-Factorization]]
  4. [[Lasso regression, Logistic regression, Support Vector Machines|ML-App:-Lasso,-LR,-SVM]]
  5. [[Deep Neural Network|ML-App:-Deep-Neural-Network]]
3. Programming API
  1. [[Petuum Parameter Server|Petuum-Parameter-Server]]
  2. [[STRADS Scheduler|Petuum-STRADS-Scheduler]]

# Introduction to Petuum

Petuum is a distributed machine learning framework. It takes care of the difficult system "plumbing work", allowing you to focus on the ML. Petuum runs efficiently at scale on research clusters and cloud compute like Amazon EC2 and Google GCE.

Petuum provides essential distributed programming tools to tackle the challenges of ML at scale: **Big Data** (many data samples), and **Big Models** (very large parameter and intermediate variable spaces). To address these challenges, Petuum provides the following tools:

* Distributed parameter server (i.e. key-value storage)
* Distributed model scheduler (STRADS)
* Out-of-core (disk) storage for limited-memory situations

Unlike general-purpose distributed programming platforms, Petuum is designed specifically for ML algorithms. This means that Petuum takes advantage of data correlation, staleness, and other statistical properties to maximize the performance for ML algorithms.

ML programs are built around update functions that are iterated repeatedly until convergence, as the following diagram illustrates:

![Data and Model Parallelism](http://petuum.org/images/data_model_parallelism.png)

An update function updates the model parameters and/or latent model states 𝜃 by some function 𝚫𝜃(𝓓) of the data 𝓓. **Data parallelism** divides the data 𝓓 among different workers, whereas **model parallelism** divides the parameters (and/or latent states) 𝜃 among different workers. Both styles of parallelism can be found in modern ML algorithms: for example, Matrix Factorization via Stochastic Gradient Descent is a data-parallel algorithm, while LASSO regression via Coordinate Descent is a model-parallel algorithm. The Petuum parameter server and model scheduler are built to enable data-parallel and model-parallel styles, respectively.

## Ready-to-run ML applications

In addition to distributed ML programming tools, Petuum comes with distributed ML algorithms that not only serve to demo Petuum’s capabilities, but can also be used at massive scale for real Big Data analytics. All programs are implemented on top of the Petuum framework for speed and scalability. Currently, Petuum includes:

* Latent Dirichlet Allocation (a.k.a Topic Modeling)
* Least-squares Matrix Factorization (a.k.a Collaborative Filtering)
* LASSO regression
* Deep Neural Network

Future releases will include even more ML applications.

## What does "Petuum" mean?

Petuum comes from "perpetuum mobile," which is a musical style characterized by a continuous steady stream of notes. [Paganini's Moto Perpetuo](https://www.youtube.com/watch?feature=player_detailpage&v=dPRWshWq9E4#t=3) is an excellent example. It is our goal to build a system that runs efficiently and reliably -- in perpetual motion.
