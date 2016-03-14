### Tree rearrangements
* [`pll_utree_SPR()`](https://github.com/xflouris/libpll/wiki/API-Reference#pll_utree_SPR)


### Data structures

* [`pll_tree_rollback_t`](https://github.com/xflouris/libpll/wiki/API-Reference#pll_tree_rollback_t)
* [`pll_tree_edge_t`](https://github.com/xflouris/libpll/wiki/API-Reference#pll_tree_edge_t)

***

### List of functions

##### `pll_partition_create()`

```C
pll_partition_t * pll_partition_create(int tips, 
                                       int clv_buffers, 
                                       int states, 
                                       int sites,
                                       int mixture_matrices,
                                       int rate_matrices, 
                                       int prob_matrices, 
                                       int rate_cats, 
                                       int scale_buffers, 
                                       int attributes);
```

Creates a partition with `tips` tip elements (CLVs for sequences), and an additional `clv_buffers` number of CLV vectors which can be used by the user for computing CLVs at inner nodes. The partition is characterized by `states` number of states (e.g. 4 for nucleotide data and 20 for amino-acid data) and will allocate enough space to host an alignment of size `sites`. The number of different models that are applied to each single branch is given by `mixture_matrices`. The number of different substitution matrices that can be used simultaneously is given by `rate_matrices`. Note that this parameter will allocate `rate_matrices` arrays of substitution parameters, frequencies, and eigen-decomposition auxiliary arrays (which are transparent to the user). The number of probability matrices to be created is indicated by `prob_matrices`. This is typically set to the number of branches the tree has (_2n-3_ for unrooted and _2n-2_ for rooted, where _n_ is the number of tips/leaves). `libpll` will automatically create space for `prob_matrices`x`rate_cats`, where `rate_cats` is the number of different rate categories. This space is indexed from _0_ to `prob_matrices`_-1_. Each matrix entry has enough space to accommodate `rate_cats` matrices, which are stored consecutively in memory. Note that `libpll` **will not** allocate space for the different substitution matrices specified by `rate_matrices`. The user must indicate to `libpll` to allocate extra space by multiplying `prob_matrices` with the corresponding factor. Finally, `scale_buffers` declares the number of scaling buffers to be allocated (not yet implemented) and `attributes` states the hardware acceleration options to be used (not yet implemented). The function returns a pointer to the allocated `pll_partition_t` structure.

`rate_matrices` apply for addressing heterotachy, where the set of P matrices of different branches can be computed using different Q matrices (i.e., different models).
`mixture_matrices` are the Q models used for constructing one single set of P matrices. For example, LG4M and LG4X models. Each of the Q matrices applies to the corresponding rate category (matrices linked to categories).
