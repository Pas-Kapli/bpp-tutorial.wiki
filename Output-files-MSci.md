# Running BPP
The following command executes BPP with the `A00.bpp.ctl` control file. 

```
$ ~/GIT/bpp/src/bpp --cfile A00.bpp.ctl
```

# Outputs files:

### 1. Posterior sample of parameters.
In this analysis, the species relationships are fixed therefore the posterior samples stored in the "mcmc.txt" file contain only the theta, tau and phi parameters for the yeast phylogeny.

Below is how the first few lines of the file would look like:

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

A summary of the posterior sample of the estimated parameters is provided at the end of the output.txt

The most information is the mean and the standard deviation for each of the sampled parameters.

The ESS values help us assess whether the analysis suffers from mixing problems. The larger this number is for each of the parameters the more efficient the MCMC sampling has been (i.e., covering a wider range of possible parameter combinations). 

```
          theta_6R	theta_7ScerSparSmikSkudH	theta_8ScerSparSmik	theta_9ScerSpar	theta_10SkudH	theta_12H	tau_6R	tau_7ScerSparSmikSkudH	tau_8ScerSparSmik	tau_9ScerSpar	tau_10SkudHtau_11H	phi_H	lnL
mean      0.016178  0.027775  0.016586  0.009514  0.012808  0.019760  0.093621  0.079485  0.061194  0.037562  0.066829  0.066829  0.702229  -393525.155774
median    0.015954  0.027205  0.016384  0.009434  0.012182  0.014921  0.093600  0.079501  0.061206  0.037574  0.066875  0.066875  0.702840  -393524.861000
S.D       0.003376  0.005204  0.002678  0.001536  0.004277  0.016976  0.002623  0.001064  0.001012  0.000735  0.001447  0.001447  0.070794  20.227433
min       0.006086  0.012810  0.008344  0.004692  0.003685  0.002423  0.083829  0.074198  0.056691  0.034281  0.058947  0.058947  0.412436  -393618.111000
max       0.035481  0.088762  0.034362  0.018362  0.054870  0.226422  0.104239  0.083643  0.065247  0.040906  0.072465  0.072465  0.970690  -393437.030000
2.5%      0.010273  0.019276  0.011940  0.006766  0.006305  0.005506  0.088514  0.077361  0.059176  0.036093  0.063858  0.063858  0.563153  -393565.657000
97.5%     0.023403  0.039479  0.022413  0.012813  0.022851  0.064577  0.098814  0.081509  0.063143  0.038967  0.069541  0.069541  0.839292  -393486.580000
2.5%HPD   0.010009  0.018265  0.011639  0.006654  0.005632  0.003491  0.088501  0.077378  0.059211  0.036096  0.063996  0.063996  0.569322  -393564.826000
97.5%HPD  0.023008  0.038019  0.021963  0.012639  0.021374  0.048704  0.098791  0.081523  0.063174  0.038970  0.069653  0.069653  0.844735  -393485.781000
ESS*      1783.034840  6999.716293  10384.153384  5180.384863  1993.277323  907.792311  804.015433  4394.757837  6951.426682  5941.079773  5515.723561  5515.723561  1541.977086  5759.795824
Eff*      0.017830  0.069997  0.103842  0.051804  0.019933  0.009078  0.008040  0.043948  0.069514  0.059411  0.055157  0.055157  0.015420  0.057598
```

Illustration of the yeast phylogeny based on these results. 

!!! USE figure from paper


To verify the reliability of the results it would be necessary to repeat the analysis at least one more time. 

Next, learn how to [run the analysis faster check by using parallel computations](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Parallelization-and-Checkpointing)
