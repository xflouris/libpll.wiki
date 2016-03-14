### Tree rearrangements
* [`pll_utree_SPR()`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_utree_SPR)


### Data structures

* [`pll_tree_rollback_t`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_tree_rollback_t)
* [`pll_tree_edge_t`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_tree_edge_t)

***

### List of functions

##### `pll_utree_SPR()`

```C
int pll_utree_SPR(pll_utree_t * p_edge,
                  pll_tree_edge_t * r_edge,
                  pll_tree_rollback_t * rollback_info);
```

Applies a SPR move to the tree by prunning `p_edge` and regrafting it into `r_edge`. If `rollback_info` is not null, it fills the structure such that the move can be undone.

![SPR move arguments](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr1.png)