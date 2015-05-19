Here we describe how to create `libpll` partition instances for computing the likelihood of the data given the model parameters. We show how to create partitions and how to deallocate them when they are no longer needed.
This page covers the following topics:

* [Creating a partition instance](https://github.com/xflouris/libpll/wiki/Managing-%60libpll%60-partition-instances#creating-a-partition-instance)
* [Destroying a partition instance](https://github.com/xflouris/libpll/wiki/Managing-%60libpll%60-partition-instances#destroying-a-partition-instance)

## Creating a partition instance

> _Associated API reference:_ [`pll_create_partition()`](https://github.com/xflouris/libpll/wiki/API-Reference#pll_create_partition)

The function call for creating a partition is

```C
pll_partition_t * pll_create_partition(int tips, 
                                       int clv_buffers, 
                                       int states, 
                                       int sites,
                                       int rate_matrices, 
                                       int prob_matrices, 
                                       int rate_cats, 
                                       int scale_buffers, 
                                       int attributes);
```


## Destroying a partition instance

> _Associated API reference:_ [`pll_destroy_partition()`](https://github.com/xflouris/libpll/wiki/API-Reference#pll_destroy_partition)

The function call for destroying a partition is

```C
int pll_destroy_partition(pll_partition_t * partition);
```