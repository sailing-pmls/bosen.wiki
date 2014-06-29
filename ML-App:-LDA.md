# Latent Dirichlet Allocation (LDA)

# Quick start

The LDA app can be found in `apps/lda/`. **From this point on, all instructions will assume you are in `apps/lda/`.** After building the main Petuum libraries (as explained earlier in this manual), you can build the LDA app from `apps/lda` by running

```
# Assuming you have 2 cores, this parallelizes the build
make -j2
```

This will put the LDA binary in the subdirectory `bin/`. You can test that the app works on the local machine using:

```
sh scripts/run_lda.sh
```

This runs LDA on [20 Newsgroups dataset](http://qwone.com/~jason/20Newsgroups/) with 100 topics for 5 iterations using 1 (worker) thread. The printout should end with something like

```
1 -1.7976e+07 7.56624
2 -1.70697e+07 13.0409
3 -1.64262e+07 18.1871
4 -1.58389e+07 23.0327
5 -1.5282e+07 27.5552
I0629 15:30:31.241577 25084 lda_main.cpp:179] LDA finished!
I0629 15:30:31.298487 25084 lda_main.cpp:181] LDA shut down!
```

This columns are: `iteration-number` `log-likelihood` `time so far in seconds`. You should get similar log-likelihood, but the time will depends on your machine spec. The log likelihood outputs is also stored in `output/lda.S0.M1.T1/lda_out.llh`. Note that the log-likelihood is still increasing and hasn't converged in 5 iterations. It should converge to around `-1.24e+07` when running 100 iterations (with 100 topics, and both hyperparameters of LDA set to 0.1). Currently the program does not print topic vocabularies of each topic, but it could be easily implemented if necessary.

# Data Format and Processing

`datasets/20news.dat` is an example of raw data. It looks like this:

```
0 0:4 2:10 3:4 4:2 6:1 7:1 8:3 9:9 10:2 12:1 13:4 14:2 16:6 17:2 ...
0 38:2 233:1 579:1 611:1 769:1 770:1 771:2 772:2 773:2 775:1 776:1 777:1 ...
...
```

Each line is a document. The first column is the document label, which is ignored as LDA is an unsupervised algorithm. Second column onward are `word:count` pairs. For example `0:4` means vocabulary 0 occurs 4 times in that document.

We then convert this data to store in [LevelDB](http://leveldb.googlecode.com/svn/trunk/doc/index.html). LevelDB is a disk-based key-value store that's pretty easy to use. The processing code is in `src/data_preprocessor.cpp`. You can use the following script:

```
# This prints the usage message
sh scripts/run_lda_processor.sh

# Creating two partitions from 20 newsgroup dataset.
# Naming convention: 20news2 means 20news in 2 partitions.
sh scripts/run_lda_processor.sh datasets/20news.dat datasets/20news2 2
```

This partitions 20 newsgroup dataset into two partitions: `datasets/20news2.0` `datasets/20news2.1`. They are backed up at `datasets/20news2.0.bak`, `datasets/20news2.1.bak` which are useful in the disk-streaming use case (see below). There's also associated meta-data: `datasets/20news2.0.meta`, `datasets/20news2.1.meta`. Each process reads from one partition, so create as many partitions as the number of machines you have.

20 newsgroup dataset has ~11k documents, ~53k vocabularies, and 1.3M tokens. We are also providing two bigger datasets:

* [NYTimes](https://docs.google.com/uc?id=0BxRiAB3QAruLZmtQSVctamZkNVE&export=download): Originally from [UCI's repository](https://archive.ics.uci.edu/ml/datasets/Bag+of+Words). The NYT corpus has about 300k documents, 100k vocabularies, and 100M tokens.

* [Pubmed](https://drive.google.com/uc?id=0BxRiAB3QAruLVGM2RE9idU5vVnM&export=download): Also from UCI's repository. The Pubmed corpus has about 8.2M documents, 141k vocabularies, and 740M tokens.

Decompress the dataset with `tar jxf nytimes.tar.bz2` (note that the size would increase by ~5x). The downloaded dataset is in the same format as 20news.dat, so same processing procedure applies. Since they both very sizable (especially Pubmed), you will need hundreds of cores to run these datasets to finish reasonable amount of time.

# Running the LDA Application

There are many parameters involved for running LDA. We provide default values for all of them in `scripts/run_lda.sh`. Some important ones are:

- Input files
    * `doc_filename="datasets/20news1"`: This tells the client machine 0 to read `datasets/20news1.0` (and client machine 1 to read `datasets/20news1.1` etc, if applicable.).
    * `host_filename="scripts/localserver"`: The server file. See [ML App Preliminaries](ML-App-Preliminaries#parameter-server-configuration-files).

- LDA parameters
    * `num_topics=100`: Number of topics in LDA.
    * `alpha=0.1`: The Dirichlet prior for document-topic vectors.
    * `beta=0.1`: The Dirichlet prior for word-topic vectors.

- Execution parameters
    * `num_work_units=5`: Number of work units. Each unit consists of one or more iterations, as defined in `num_iters_per_work_unit`.
    * `num_iters_per_work_unit=1`: Number of iterations per work unit. Has to be integer. Default to 1 iteration per work unit.
    * `num_clocks_per_work_unit=1`: Number of clocks per work unit. Higher values generally uses more bandwidth. Tune this in conjunction with `num_iters_per_work_unit`
    * `compute_ll_interval=1`: Compute log-likelihood every `compute_ll_interval` work units. `-1` turns off log-likelihood computation. The log-likelihood computation is usually pretty fast compared with the sampling time.

- System parameters
    * `client_worker_threads=1`: Number of threads running LDA.
    * `staleness=0`: The staleness for all tables.
    * `word_topic_table_process_cache_capacity=-1`: Process cache size. -1 caches all vocabs in word_topic_table. Don't change it unless you don't have enough memory.
    * `disk_stream=false`: If your dataset cannot fit in memory, set it to true to stream from disk. Currently there's about 2x speed penalty.

#### Terminating the LDA app

The LDA app runs in the background, and outputs its progress to standard error. If you need to terminate the app before it finishes, just run

```
sh scripts/kill_lda.sh <petuum_ps_hostfile>
```

#### Handling Large Data

If you run out of memory, you can have some combination of the following two options:

1. Adjust `word_topic_table_process_cache_capacity` to less than `num_vocabs` (which are available in the meta data files generated from the processing step). This limit the cache for word-topic table but the system would fetch more parameters over the network.
2. Use disk streaming by setting `disk_stream=true`.  There's currently about 2x runtime penalty for using disk stream. If you are using disk streaming you can tune `disk_stream_batch_size` in `src/lda_main.cpp`. The default batch size of 1000 docs usually works well enough.

