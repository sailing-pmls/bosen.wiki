# New - Parameter Server v0.93 Reference Manual
Please find the parameter server reference manual here for more details:[ps_refman.pdf](https://github.com/petuum/public/blob/release_0.93/ps_refman.pdf?raw=true).

# General Description
The Petuum Parameter Server (PS) is a distributed key-value store. It allows multiple processes, typically one per physical machine, to share a large number of parameters. The interface of accessing the globally shared parameters closely mimics that of a in-memory hash table. The PS supports the classic BSP consistency model and the novel SSP consistency model. One may also choose to use the SSPPush model which communicates writes more aggressively with SSP as the worst case guarantee. This document describes how to create a distributed machine learning application using the parameter server step by step. In this document, we will use the provided Matrix Factorization (MF) application as an example.

The following operations should be done by all processes.

### Register Row Types

The parameter server organizes parameters as tables. Each tables consists of a set of rows and the table is simply a mapping from row id (32-bit integer) to row. A row is a mapping from column id (32-bit integer) to parameter.

In order to efficiently support a wide range of ML applications, each table is allowed to have a unique data structure for row. The system provides 3 row types:

1. `petuum::DenseRow` implements a fixed-sized vector;

2. `petuum::SparseRow` implements a hash table;

3. `petuum::SortedVectorMapRow` is a special row type used by the LDA application.

In order to use a row type for a table, it must be registered first, as
> petuum::PSTableGroup::RegisterRow\<petuum::DenseRow\<float> >(0);

The registration creates a mapping from row type ID (0 in this case) to a row type, which will be supplied to the PS when creating a table.

To be noted:

1. The application may register as many row types as needed (we even allow user-defined row types);

2. Calls to `RegisterRow` must happen before any other call to the PS;

3. All calls to `RegisterRow` must happen in the same thread (usually the main thread of the process) and all processes must create the same mapping from row type ID to row type.

### Initialize PSTableGroup

`petuum::PSTableGroup` is the application's handler to access the parameter server. After registering the row types, each process must properly initialize `petuum::PSTableGroup` via `static int Init(const TableGroupConfig &table_group_config, bool table_access);`

In MF, `petuum::PSTableGroup` is initialized as

> petuum::TableGroupConfig table_group_config;

> // Initialize table_group_config

> petuum::PSTableGroup::Init(table_group_config, false);

PS configuration parameter is supplied to the PS via `petuum::TableGroupConfig`. Please refer to `src/petuum_ps_common/config.hpp` for detailed explanation of the configuration parameters.

`petuum::PSTableGroup::Init()` must be invoked by the same thread that invokes `RegisterRow`.

The thread that invokes `Init()` is considered the Init thread for the PS, which may or may not access the parameters in the tables. Set `table_access` to `true` if the Init thread accesses the table parameters, otherwise `false`.

### Create Tables

After `Init()`, the Init thread may create a set of tables via `petuum::PSTableGroup::CreateTable(0,table_config)`.

Each table is configured with a `ClientTableConfig` object (`table_config` in this case). The first parameter is table ID (32-bit integer) which will be used to retrieve the table later.

The MF application creates 3 tables.

After creating all tables, the Init thread calls `petuum::PSTableGroup::CreateTableDone()` to signal the PS that all tables have been created.

### Create Worker Threads

The Init thread (main thread) may create a bunch of worker threads after creating all the tables. If the Init thread is intended to access the parameters, it has to synchronize with all other threads via
`petuum::PSTableGroup::WaitThreadRegister()`. Note this function is not used in MF because the Init thread does not need to access any parameters.

### Register Worker Threads with the PSTableGroup

Call `petuum::PSTableGroup::RegisterThread()` from the worker thread to register it with the PSTableGroup.
The worker thread may not access any PS API before it registers itself.

After that, all worker threads may access the parameter server and do its computation.

### APIs for accessing parameters

Parameters can be accessed via Table APIs. The application may retrieve a table via "petuum::PSTableGroup::GetTable(table_id)".

Each Table provides the following APIs for access its parameters:

> void Get(int32_t row_id, RowAccessor* row_accessor);

> void Inc(int32_t row_id, int32_t column_id, UPDATE update);

> void BatchInc(int32_t row_id, const UpdateBatch<UPDATE>& update_batch);