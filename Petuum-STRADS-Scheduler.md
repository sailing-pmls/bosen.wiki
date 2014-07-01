# STRucture-Aware Dynamic Scheduler (STRADS)


STRADS
=====
STRADS is a distributed scheduler framework for solving a big model Machine Learning problems. It schedules model parameters to update for improving convergence speed while avoiding inter dependency among model parameters. This release contains two applications, Lasso and Logistic Regression as applications.

Major Primitives of STRADS 
-------------------------
STRADS provide the following low level primitives to facilitate distributed programming. 
- Scheduling 
aa
- Model Parallelism 
- Global Barrier 
- Data Partitioning 


Three Components of STRADS
---------------------------
STRADS consists of three different components including scheduler, coordinator and workers. 


Workflow of STRADS 
------------------
Current version of STRADS support extended Scatter/Gather model with scheduling service. 


