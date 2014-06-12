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
# Installaiton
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
# Single-Machine Parameter Server