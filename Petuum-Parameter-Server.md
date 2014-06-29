# General Description
The Petuum Parameter Server is a distributed key-value store. It supports the classic BSP consistency model and the novel SSP consistency model. One may also choose to use the SSPPush model which communicates writes more aggressively with SSP for worst case guarantee.

# Core Parameter Server Configuration

## Thread IDs

## Global Configurations

The set of configurations must be identical for all clients.

>   int32_t num_total_server_threads;

Total number of server threads.

>   int32_t num_tables;

Total number of tables.

>   int32_t num_total_clients;

Total number of clients.

>   int32_t num_total_bg_threads;

Total number of background threads.

>   std::vector\<int32_t\> server_ids;

List of server thread IDs.

>   std::map\<int32_t, HostInfo\> host_map;

Map Server ID to HostInfo.

## Local Configuration
>   int32_t num_local_server_threads;

>   int32_t num_local_app_threads;

>   int32_t num_local_bg_threads;

>   int32_t client_id;

>   bool aggressive_clock;

>   ConsistencyModel consistency_model;

>   int32_t aggressive_cpu;

>   int32_t server_ring_size;


# Table Configuration
# Installation
# Link to Parameter Server Library
# Parameter Server API
## **TableGroup** API

## **Table** API

## Snapshot API

The snapshot API allows applications to take snapshot of the parameters stored in the parameter server and store them into a persistent key-value store (LevelDB) at pre-defined clock intervals. Such a feature can be used for recovering parameter server execution from failure or offline analysis of the model.

### Snapshot Configuration
>   int32_t snapshot_clock;

Determines how frequent a snapshot is taken in terms of number of clocks. A snapshot is taken at clocks _snapshot_clock_, _snapshot_clock_ * 2, _snapshot_clock_ * 3, ...

Set this parameter to zero or negative turns off snapshot taking.

Note that taking snapshot is very expensive, so it shouldn't be taken more frequently than once per hour.

>   int32_t resume_clock;

Initialize a table from an existing snapshot of the specified _resume_clock_. If an snapshot has been taken using the parameter above, it can be loaded into a table when the table is created. Set this parameter to zero or negative disables loading snapshot.

>   std::string snapshot_dir;

The absolute path to save and retrieve snapshots.

### Recovery From Failure

Failure recovery can be readily done by taking snapshots at regular intervals and restart the parameter server using the saved snapshots.

However, it requires users to detect failures, kill failed parameter server instances and restart the parameter server by themselves.

## Instrumentation

The parameter server provides a class (petuum_ps/util/stats.hpp) to collect system statistics and dump that into a file in the end of the execution.

### Enable stats collection

The parameter server provides utility functions to collect timing statistics. These need to be enabled at compile time with the compiler flag -DPETUUM_STATS, for both the parameter server library and the application. The easiest way to do this is to edit `defns.mk` in the root directory, and uncomment the line `#PETUUM_CXXFLAGS += -DPETUUM_STATS`. Once done, you should recompile the parameter server with `make clean; make`, and then recompile your application.

If stats is enabled, an additional TableGroup configuration parameter must be set

>   std::string stats_path;

It defines the path where the statistics will be output to.

After that, system stats will be automatically collected.

### Instrumentation API

The system provides a set of APIs for collecting additional (optional) application statistics.

An application program may have several phases and the instrumentation API may count time for them.

*Data loading phase.

> STATS_APP_LOAD_DATA_BEGIN()

Start timing the data loading phase.

> STATS_APP_LOAD_DATA_END()

End timing the data loading phase.

*Initialization Phase

> STATS_APP_INIT_BEGIN()

> STATS_APP_INIT_END() 

*Bootstrap phase

The application may execute some code before iterative computation solely for the purpose of speeding up parameter server execution. For example, in LDA, we may asynchronously fetch the parameters just to register callbacks.

> STATS_APP_BOOTSTRAP_BEGIN() 

> STATS_APP_BOOTSTRAP_END() 

*Iterative computation phase

Time is accumulated.

> STATS_APP_ACCUM_COMP_BEGIN() 

> STATS_APP_ACCUM_COMP_END() 

*Objective function computation phase

Time is accumulated.

> STATS_APP_ACCUM_OBJ_COMP_BEGIN() 

> STATS_APP_ACCUM_OBJ_COMP_END()

# Single-Machine Parameter Server