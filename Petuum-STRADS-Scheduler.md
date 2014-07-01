# STRucture-Aware Dynamic Scheduler (STRADS)

STRADS
=====
STRADS is a distributed scheduler framework for solving iterative Machine Learning problems with big model. It schedules model parameters to update for improving convergence speed while avoiding inter dependency among model parameters. This release contains two applications, Lasso and Logistic Regression as applications.

Four Components of STRADS
---------------------------
STRADS consists of four different components including scheduler, coordinator, workers and aggregator. A Coordinator, multiple workers and an aggregator make a scatter/gather style topology. 

- Scheduler

Scheduler maintain weight information of model parameter. In each iteration, scheduler selects a set of promising model parameters to dispatch based on the weight information so that updating the scheduled parameters is likely to increase convergence speed than updating randomly selected parameter as common in stochastic method. Scheduler update weight information on receiving weight change from the coordinator when the dispatched is completed in the coordinator side. In addition to weight based sampling, STRADS scheduler runs user defined model dependency checking routine for a give set of model parameters. If any pair of parameters has too strong interference, one of them will be removed from the set. 

- Coordinator 

Coordinator is in charge of keeping model parameters, scattering a dispatch of parameter over the worker machines, sending back weight change information to the scheduler. In i-th iteration, the coordinator receive a dispatch set from the scheduler and scatter the dispatch together to all over the worker machines. On receiving updated model parameter values from the aggregator, it will udpate model parameters and send weight change information to the scheduler.   

- Worker

On receiving a dispatch, worker executes user function to make a partial result with a partition of input data that is assigned to the worker machine. Each worker sends back its partial results to the aggregator. 

- Aggregator 

On collecting all partial results of one dispatch, aggregator runs user defined aggregation function to get new value of model parameters. New model parameter values are sent to the coordinator to be kept. 


Other Primitives of STRADS 
-------------------------
STRADS provide the following low level primitives to facilitate distributed programming. 

- Scheduling 
- Global Barrier 
- Data Partitioning
- Message abstraction


STRADS Programming Interface 
==============================
STRADS provides programming interface that advanced ML developers can develop their own distributed ML algorithms as far as the algorithms fit into STRADS scatter/gather programming model. Programming with STRADS requires c++ programming skills since STRADS APIs are designed with C++ template primitives. 

Basically, STRADS allows users to define functions to run on scheduler, coordinator, workers and aggregator vertexes. In addition to the functions, use can define message types as C++ template for communicating across different vertexes. STRADS programming interfaces are implemented in the form of two classes.  

Handler Class
--------------
Handler class is a template class<T1, T2, T3, T4, SYSMSG> where user can define user functions as class method here. T1 ~ T4 are template of user defined messages and used as parameter and return type of class methods(user functions). STRADS requires 4 major user functions for scheduling/updating parameters and three minor function for checking progress such as calculating objective function value. 
Major User Functions
--------------------
- T1 &dispatch_scheduling(SYSMSG, T3)
- do_work(T1, T2)
- do_msgcombiner(T2, stradsctx)
- do_aggregator(T3, stradsctx)

- update_weight(SYSMSG)




- set_initi_priority(list weight, model_count)




Message Class
-------------


