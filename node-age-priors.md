Node age priors can be set using the `--prior_file` switch, by passing the name of the file containing the priors.

It is possible to set at most one prior per node, and can be any of the following distributions:
* Exponential
* Log-normal
* Normal (Gaussian)
* Uniform

#### General format
The general pattern for specifying a node age prior is:

`taxa distribution-identifier ( distribution-parameters )`

where `taxa` can be one of the following:
* a comma-separated list of taxa (tip labels) specifying a most recent common ancestor (mRCA)
* one inner node label, i.e. directly specifying the mRCA.
* one taxon (extinct tip or fossil) when using `--method_tipdates`

and `distribution-identifier` is one of the following case-insensitive strings :
* EXP
* LN
* NORM
* UNI

All blank lines are ignored. Anything after a '#' character is also ignored. Note that, it is perfectly valid to split a node age prior entry into multiple lines, as long as the general pattern format is maintained.

#### Distribution parameters
The parameters for each distribution are listed below:

##### Exponential
The exponential distribution accepts two parameters; the *mean* of the distribution and an *offset* (minimum age). The format is `(mean,offset)`.

##### Log-normal
The log-normal distribution accepts three parameters; the *mean* &#956; and *standard deviation* &#963; of the associated normal, and an *offset* (minimum age).
The format is `(mean,stdev,offset)`.

##### Normal
The normal distribution accepts three parameters; the *mean* &#956;, *standard deviation* &#963; and an *offset* (minimum age).
The format is `(mean,stdev,offset)`.

##### Uniform
The uniform distribution accepts two parameter; the *minimum* and *maximum* age. The format is `(min,max)`.

#### Examples

All examples below are fictive and do not correspond to reality.

```
# An example specifying the mRCA of three tips, assigning to it an 
# exponential distribution with mean=2 and minimum age set to 120 Mya
Hippelates,Dioryctria,Camponotus EXP (2,120)

# Setting the age prior for a fossil to a log-normal distribution with
# mean=2 and stdev=0.5 of the associated normal, and a minimum age of 160 Mya.
Blapsium LN (2,0.5,160)
```