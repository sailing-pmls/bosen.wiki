# Q: What is the difference between Petuum and other Key-Value stores or Parameter Servers?

A: Petuum has two major components: a dynamic scheduler system (STRADS) for model-parallel ML algorithms, and a bounded-asynchronous key-value store (Bosen) for data-parallel ML algorithms. Petuum is designed to improve the speed and scale of ML algorithms on moderate cluster sizes (10-100 machines), while still maintaining correctness guarantees that can be verified.

