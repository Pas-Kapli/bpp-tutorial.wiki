# Running BPP
The following command executes BPP with the `A00.bpp.ctl` control file. 

```
$ ~/GIT/bpp/src/bpp --cfile A00.bpp.ctl
```

# Outputs files:

### 1. Posterior sample of parameters.
In this analysis, the species relationships are fixed therefore the posterior samples stored in the "mcmc.txt" file contain only the theta, tau and phi parameters for the yeast phylogeny.

The file would look like this:

```
Gen	theta_6R	theta_7ScerSparSmikSkudH	theta_8ScerSparSmik	theta_9ScerSpar	theta_10SkudH	theta_12H	tau_6R	tau_7ScerSparSmikSkudH	tau_8ScerSparSmik	tau_9ScerSpar	tau_10SkudH	tau_11H	phi_H	lnL
2	0.015433	0.021172	0.017040	0.009728	0.009654	0.036747	0.095759	0.080544	0.061371	0.037347	0.066799	0.066799	0.601148	-393543.825
4	0.014832	0.021172	0.017576	0.009728	0.009654	0.041430	0.096376	0.080544	0.060638	0.037347	0.067967	0.067967	0.600392	-393536.842
6	0.014769	0.023518	0.017793	0.009686	0.009613	0.032724	0.095965	0.079494	0.060001	0.037188	0.066445	0.066445	0.652426	-393524.722
8	0.014598	0.027179	0.017205	0.007735	0.009613	0.019508	0.096158	0.079494	0.060780	0.038171	0.065468	0.065468	0.601528	-393537.478
10	0.018506	0.028010	0.020064	0.007899	0.009613	0.009494	0.095288	0.079078	0.060422	0.037376	0.065468	0.065468	0.601528	-393530.112

.
.
.
```

### 2. General output and summary file.

This file is often named "out.txt" and it contains the information printed in the screen while executing the program.

#### Before the MCMC sampling the program prints in the "out.txt" some information for the input files, i.e., 

The first part of the output contains information regarding the data read from the input files as we show in the species tree inference example.

#### During the MCMC sampling 

Performance traits and current estimates of some parameters are printed that can help in evaluating the efficiency of the run

#### At the end of the MCMC sampling 

1. the program prints the frequency of the posterior trees and of individual splits
2. XXX 


```

```

