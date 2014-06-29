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

This columns are: <iteration-number> <log-likelihood> <time so far in seconds>. You should get similar log-likelihood, but the time will depends on your machine spec. The log likelihood outputs is also stored in `output/lda.S0.SSPPush.M1.app1.bg1/lda_out.llh`. Note that the log-likelihood is still increasing and hasn't converged in 5 iterations. It should be around `-1.24189e+07` when running 100 iterations.

