# General Description
The Petuum Parameter Server is a distributed key-value store. It supports the classic BSP consistency model and the novel SSP consistency model. One may also choose to use the SSPPush model which communicates writes more aggressively with SSP for worst case guarantee.

# Essential Parameter Server Configuration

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
  int32_t num_local_server_threads;

  int32_t num_local_app_threads;

  int32_t num_local_bg_threads;

  int32_t client_id;

  bool aggressive_clock;

  ConsistencyModel consistency_model;

  int32_t aggressive_cpu;

  // In Async+pushing,
  int32_t server_ring_size;


# Table Configuration
# Installaiton
# Link to Parameter Server Library
# Parameter Server API
## **TableGroup** API
## **Table** API
## Snapshot API
# Single-Machine Parameter Server