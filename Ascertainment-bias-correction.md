# Ascertainment Bias Correction

Ascertainment bias correction is useful for binary/morphological datasets that only contain variable sites. The   identical morphological features are usually not included in the alignments, hence you need to correct for this,   see, e.g., [Lewis (2001)](http://sysbio.oxfordjournals.org/content/50/6/913.short).

PLL supports currently 3 different algorithms for ascertainment bias correction: 

* Standard acquisition bias correction (Lewis 2001): `PLL_ATTRIB_ASC_BIAS_LEWIS`
* Reconstituted likelihood (Kuhner et al. 2000, McGill et al. 2013): `PLL_ATTRIB_ASC_BIAS_FELSENSTEIN`
  This correction introduced by Joe Felsenstein allows to explicitly specify the number of invariable sites one wants to correct for. 
* Refined reconstituted likelihood correction:
  A correction introduced by Alexandros Stamatakis that requires to explicitly specify the number of invariable sites for each character (if known) one wants to correct for.

## References

* Kuhner, M. K., P. Beerli, J. Yamato, and J. Felsenstein. 2000. Usefulness of single nucleotide polymorphism data for estimating population parameters. Genetics 156:439–447.
* Lewis P.O. 2001. A likelihood approach to estimating phylogeny from discrete morphological character data. Syst. Biol. 50:913–925.
* McGill, J. R., E. A. Walkup, and M. K. Kuhner. 2013. Correcting coalescent analyses for panel-based SNP ascertainment. Genetics 193:1185–1196.