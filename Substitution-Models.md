_**[DRAFT]**_

# Models of amino acid replacement

A model of protein evolution indicates the probability of change from a given amino acid to another over a period of time, given some rate of change. Although mechanistic models exist (Thorne and Goldman, 2003), the models of protein evolution currently used are preferentially based on empirical matrices for computational and data-complexity reasons. These matrices were constructed upon large datasets consisting of many diverse protein families.

In PLL, the empirical parameters are divided in two arrays, containing the substitution rates and the amino acid frequencies respectively:

`double pll_aa_rates_MODEL[190];`

`double pll_aa_freqs_MODEL[20];`

where model is one of the following:

1. Dayhoff (Dayhoff et al., 1978)
1. LG (Le and Gascuel, 2008)
1. DCMut (Kosiol and Goldman, 2005)
1. JTT (Jones et al., 1992)
1. mtREV (Adachi and Hasegawa, 1996)
1. WAG (Whelan and Goldman, 2001)
1. RtREV (Dimmic et al., 2002)
1. CpREV (Adachi and Waddell, 2000)
1. VT (Muller and Vingron 2000)
1. Blosum62 (Henikoff and Henikoff, 1992)
1. MtMam (Cao et al., 1998)
1. MtArt (Abascal et al., 2007)
1. MtZoa
1. PMB
1. HIVw/HIVb (Nickle et al. 2007)
1. JTT-DCMut
1. FLU (Dang et al., 2010)
1. StmtREV
