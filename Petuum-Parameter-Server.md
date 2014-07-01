# General Description
The Petuum Parameter Server (PS) is a distributed key-value store. It allows multiple processes, typically one per physical machine, to share a large number of parameters. The interface of accessing the globally shared parameters closely mimics that of a in-memory hash table. The PS supports the classic BSP consistency model and the novel SSP consistency model. One may also choose to use the SSPPush model which communicates writes more aggressively with SSP as the worst case guarantee. This document describes how to create a distributed machine learning application using the parameter server. In this document, we will use the provided Matrix Factorization application as an example.

Initialize PSTableGroup
***

> petuum::PSTableGroup
is the application's handler to access the parameter server. When using the parameter server, each process must properly initialize petuum::PSTableGroup via

`static int Init(const TableGroupConfig &table_group_config,`
                  `bool table_access);`