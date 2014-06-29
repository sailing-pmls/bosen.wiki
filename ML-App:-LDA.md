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

This runs LDA on [20 Newsgroups dataset](http://qwone.com/~jason/20Newsgroups/)