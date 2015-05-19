# Computing Conditional Likelihood Vectors (CLV)

Let's use an example for computing the likelihood of a rooted tree:

![rooted tree](https://github.com/xflouris/assets/raw/master/libpll/images/clv-rooted.png)

We assume that lineages evolve independently under the same stochastic process.

For every single site, the likelihood of the tree is the product of the likelihoods of base substitution through each branch in the the tree, times the prior probability of the state at the root node (i.e., the stationary frequency of the state). 

![likelihood complete](https://github.com/xflouris/assets/raw/master/libpll/images/clv-complete.png)

However, in practice we do not know the states at the inner nodes of the tree. Hence the likelihood will be the sum over all possible state assignments in those unknown positions.

In a recursive way, we fill the CLV at each node:

![CLV node](https://github.com/xflouris/assets/raw/master/libpll/images/clv.png)

Given an inner node _u_, with children _v_ and _w_, we compute the conditional likelihood at a specific site for the rate _r_ and state _xi_ as:

![CLV node](https://github.com/xflouris/assets/raw/master/libpll/images/clv-atnode.png)

At the tip nodes, the states are known, and therefore the recursion ends. The CLV at the tip nodes are filled as explained in [Setting CLV vectors at tips from sequences and maps](https://github.com/xflouris/libpll/wiki/Setting-model-parameters#setting-clv-vectors-at-tips-from-sequences-and-maps)
