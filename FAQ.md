**Q: How does Petuum differ from other Key-Value stores or Parameter Servers?**

A: Petuum has two major components: a dynamic scheduler system (STRADS) for model-parallel ML algorithms, and a bounded-asynchronous key-value store (Bosen) for data-parallel ML algorithms.

The Bosen key-value store supports tunable ML-specific consistency models that guarantee correct execution even under worst-case conditions. Eventually-consistent key-value stores do not have ML execution guarantees.

**Q: How does Petuum differ from Spark and Hadoop?**

A: Petuum uses bounded-asynchronous communication and fine-grained update scheduling to speed up ML algorithms, compared to bulk-synchronous execution. These techniques do not compromise ML algorithm correctness.

**Q: What kinds of clusters is Petuum targeted at?**

A: Petuum is designed to improve the speed and maximum problem size ML algorithms on moderate cluster sizes (10-100 machines).