# Performance
We will frequently update this section for latest performance we achieved.
## Throughput


Throughput (images/second) | 1 Node | 2 Nodes | 8 Nodes 
-------------------------------------|--------|---------|--------
staleness = 0 (w/o svb) | 150 | 295 | 1019 
staleness = 0 (w/ svb) | 129 | 239  | 835 
staleness >= 1 (w/o svb) | 159 | 329 | 1177 
staleness >= 1 (w/ svb) | 151 | 281  | 1096 

**Training**: We train the AlexNet (TODO: a link) with a minibatch size of 256. It's noteworthy that a larger batch size usually leads to better throughput.

**Environment**: The throughput is measured on distributed GPU clusters, every node of which is equipped with one K20 GPU card, 40 Gigabit Ethernet (GbE). Training data are partitioned and save on local HDD of every node. 