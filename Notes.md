Welcome to the libpll wiki!

# NOTES

* _**pll_set_invariant_sites_proportion(...)**_ cannot be called before initializing the tip states
 *  each time the proportion of invariant sites is updated, it is also necessary to update the probability matrices: _**pll_update_prob_matrices(...)**_