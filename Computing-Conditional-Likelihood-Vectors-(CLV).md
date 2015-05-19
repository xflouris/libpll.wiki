# Computing Conditional Likelihood Vectors (CLV)

Let's use an example for computing the likelihood of a rooted tree:

![rooted tree](https://github.com/xflouris/assets/raw/master/libpll/images/rooted.png)

We assume that lineages evolve independently under the same stochastic process.

For every single site, the likelihood of the tree is the product of the likelihoods of base substitution through each branch in the the tree, times the prior probability of the state at the root node (i.e., the stationary frequency of the state). 

![likelihood complete](https://github.com/xflouris/assets/raw/master/libpll/images/clv-complete.png)

However, in practice we do not know the states at the inner nodes of the tree. Hence the likelihood will be the sum over all possible state assignments in those unknown positions.

![CLV node](https://github.com/xflouris/assets/raw/master/libpll/images/clv_atnode.png)