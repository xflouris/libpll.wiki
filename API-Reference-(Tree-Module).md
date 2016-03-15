### Tree rearrangements
* [`pll_utree_TBR()`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_utree_TBR)
* [`pll_utree_SPR()`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_utree_SPR)
* [`pll_utree_NNI()`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_utree_NNI)

### Additional utilities
* [`pll_utree_traverse_apply()`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_utree_traverse_apply)

### Data structures

* [`pll_tree_rollback_t`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_tree_rollback_t)
* [`pll_tree_edge_t`](https://github.com/xflouris/libpll/wiki/API-Reference-(Tree-Module)#pll_tree_edge_t)

***

### List of functions

##### `pll_utree_TBR()`

```C
int pll_utree_TBR(pll_utree_t * b_edge,
                  pll_tree_edge_t * r_edge,
                  pll_tree_rollback_t * rollback_info);
```

Applies a TBR move (tree bisection and reconnection) to the tree by bisecting the tree at `b_edge` and reconnect the edges `r_edge.parent` and `r_edge.child`. If `rollback_info` is not null, it fills the structure such that the move can be undone.

![TBR move 1](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_tbr1.png)

1 Bisect tree. `p_edge` and the adjacent edges are removed. The result of this operation is 2 unconnected trees.

![TBR move 2](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_tbr2.png)

2 Reconnect tree. `r_edge.parent` and `r_edge.child` are joint together.

![TBR move 3](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_tbr3.png)

3 The result is a new tree. Nodes and branches were rearranged for clarity.

![TBR move 3](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_tbr4.png)

##### `pll_utree_SPR()`

```C
int pll_utree_SPR(pll_utree_t * p_edge,
                  pll_utree_t * r_edge,
                  pll_tree_rollback_t * rollback_info);
```

Applies a SPR move (subtree pruning and regrafting) to the tree by prunning `p_edge` and regrafting it into `r_edge`. If `rollback_info` is not null, it fills the structure such that the move can be undone.

![SPR move 1](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr1.png)

1 Prune subtree. `p_edge` is detached from the tree and the adjacent edges are joint together.

![SPR move 2](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr2.png)

2 Regraft subtree. The node is attached to `r_edge`.

![SPR move 3](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr3.png)

3 Rollback information.

![SPR move rollback 1](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr4.png)
![SPR move rollback 2](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_spr5.png)

##### `pll_utree_NNI()`

```C
int pll_utree_NNI(pll_utree_t * edge,
                  int type,
                  pll_tree_rollback_t * rollback_info);
```

Applies a NNI move (nearest neighbor interchange) to the tree by interchanging the branch adjacent to `edge` with one of the branches at the complementary side.

![NNI move 1](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_nni1.png)

1 Adjacent branch to `edge` is interchange with a non-adjacent one according to `type`, that chooses between the 2 possible NNI moves across one branch.

![NNI move 2](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_nni2.png)

2 Rollback information.

![NNI move rollback](https://github.com/xflouris/assets/raw/master/libpll/images/moves/pll_utree_nni3.png)

##### `pll_utree_traverse_apply()`

```C
PLL_EXPORT int pll_utree_traverse_apply(pll_utree_t * root,
                                        int (*cb_pre_trav)(pll_utree_t *, void *),
                                        int (*cb_post_trav)(pll_utree_t *, void *),
                                        void *data);
```