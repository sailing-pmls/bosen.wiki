# We are currently updating the wiki for a new release of Petuum. Please excuse any inaccuracies.

# Foreword - please read

Petuum is a distributed machine learning framework. It takes care of the difficult system "plumbing work", allowing you to focus on the ML. Petuum runs efficiently at scale on research clusters and cloud compute like Amazon EC2 and Google GCE.

The Petuum project is organized into 3 Github repositories:
* [Bosen (C++ bounded-async key-value store)](https://github.com/petuum/bosen)
* [STRADS (C++ model-parallel scheduler)](https://github.com/petuum/strads)
* [JBosen (Java bounded-async key-value store)](https://github.com/petuum/jbosen)

To install Bosen and STRADS, please continue reading this manual. If you have a Java environment and want to use JBosen, please start [here](https://github.com/petuum/jbosen/wiki).

# Petuum Bosen/STRADS v1.1 manual

1. [[Installing Petuum|Installation]]
  1. [[Configuration and Machine Files for Petuum Apps|Configuration-Files-for-Petuum-Apps]]
  1. [[Running on Hadoop clusters with YARN/HDFS|Running-on-YARN-HDFS]]
  1. [[Frequently Asked Questions|FAQ]]
1. ML Applications
  1. Topic Models
    1. [[Latent Dirichlet Allocation (topic modeling)|Latent-Dirichlet-Allocation]]
    1. [[MedLDA (constrained topic modeling)|MedLDA]]
  1. Deep Learning
    1. [[Convolutional Neural Network (CNN): Caffe on Petuum|CNN:-Caffe-on-Petuum]]
    1. [[General-purpose Deep Neural Network (DNN)|General-purpose-Deep-Neural-Network-(DNN)]]
      1. [[DNN for Speech Recognition|DNN-for-Speech-Recognition]]
  1. Matrix Factorization and Sparse Coding
    1. [[Matrix Factorization (collaborative filtering)|Matrix-Factorization]]
    1. [[Non-negative Matrix Factorization (NMF)|Non-negative-Matrix-Factorization-(NMF)]]
    1. [[Sparse Coding|Sparse-Coding]]
  1. Regression
    1. [[Lasso Regression|Logistic-regression-Lasso-SVM]]
  1. Metric Learning
    1. [[Distance Metric Learning|Distance-Metric-Learning]]
  1. Clustering
    1. [[K-means Clustering|Kmeans-Clustering]]
  1. Classification
    1. [[Random Forest|Random-Forest]]
    1. [[Logistic Regression|Logistic-regression-Lasso-SVM]]
    1. [[SVM|Logistic-regression-Lasso-SVM]] (Coming soon)
    1. [[Multi-class Logistic Regression|Multi-class-Logistic-Regression]]
    
1. Programming API
  1. [[Bosen Bounded-Async Key-Value Store|Bosen-Bounded-Async-Key-Value-Store]]
  1. [[STRADS Model-Parallel Scheduler|STRADS-Model-Parallel-Scheduler]] (Coming soon)

# Introduction to Petuum

Petuum is a distributed machine learning framework. It takes care of the difficult system "plumbing work", allowing you to focus on the ML. Petuum runs efficiently at scale on research clusters and cloud compute like Amazon EC2 and Google GCE.

Petuum provides essential distributed programming tools to tackle the challenges of ML at scale: **Big Data** (many data samples), and **Big Models** (very large parameter and intermediate variable spaces). To address these challenges, Petuum provides two key platforms:

* Bosen, a bounded-asynchronous key-value store for Data-Parallel ML algorithms
* STRADS, a scheduler for Model-Parallel ML algorithms

Unlike general-purpose distributed programming platforms, Petuum is designed specifically for ML algorithms. This means that Petuum takes advantage of data correlation, staleness, and other statistical properties to maximize the performance for ML algorithms.

ML programs are built around update functions that are iterated repeatedly until convergence, as the following diagram illustrates:

![Data and Model Parallelism](http://petuum.org/images/data_model_parallelism.png)

The update function takes the data and model parameters as input, and outputs a change to the model parameters. **Data parallelism** divides the data among different workers, whereas **model parallelism** divides the parameters among different workers. Both styles of parallelism can be found in modern ML algorithms: for example, Sparse Coding via Stochastic Gradient Descent is a data-parallel algorithm, while Lasso regression via Coordinate Descent is a model-parallel algorithm. The Petuum Bosen and STRADS systems are built to enable data-parallel and model-parallel styles, respectively.

## Key Petuum features

* Runs on compute clusters and cloud compute, supporting up to 100s of machines
* **Bosen**, a bounded-asynchronous distributed key-value store for data-parallel ML programming
  * Bosen uses the Stale Synchronous Parallel consistency model, which allows asynchronous-like performance that beats MapReduce, yet does not sacrifice ML algorithm correctness
* **STRADS**, a dynamic scheduler for model-parallel ML programming
  * STRADS performs fine-grained scheduling of ML update operations, prioritizing computation on the parts of the ML program that need it most, while avoiding dependent parallel operations that could hurt performance
* Programming interfaces for C++ and Java
* YARN and HDFS support, allowing execution on Hadoop clusters
* **ML library with 10+ ready-to-run algorithms**
  * Newer algorithms such as discriminative topic models, deep learning, distance metric learning and sparse coding
  * Classic algorithms such as logistic regression, k-means, and random forest

## Ready-to-run ML applications

Petuum comes with distributed ML algorithms that can be used for Big Data analytics. For a full list of applications, see the table of contents at the top of this page.

## What does "Petuum" mean?

Petuum comes from "perpetuum mobile," which is a musical style characterized by a continuous steady stream of notes. [Paganini's Moto Perpetuo](https://www.youtube.com/watch?feature=player_detailpage&v=dPRWshWq9E4#t=3) is an excellent example. It is our goal to build a system that runs efficiently and reliably -- in perpetual motion.

## Support and Bug reports

For support, or to simply report a bug, please send email to petuum-user@googlegroups.com. Please provide your name and affiliation; we do not support anonymous inquiries.
