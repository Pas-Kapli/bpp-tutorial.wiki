# Running BPP
The following command executes BPP with the `A01.bpp.ctl` control file. 

```
$ ~/GIT/bpp/src/bpp --cfile A01.bpp.ctl
```

# Outputs files:

### 1. Posterior sample of trees.
For each tree, the corresponding taus are also printed while the thetas are only printed if the parameter is sampled. 
This output is usually named "mcmc.txt", however, the name is arbitrary and can be changed by the user.

For the brown frog example the mcmc.txt would look like this:
```
((K: 0.001502, C: 0.001502): 0.000303, (L: 0.001140, H: 0.001140): 0.000665);
(((K: 0.000144, C: 0.000144): 0.000082, L: 0.000225): 0.000619, H: 0.000844);
(((K: 0.000183, C: 0.000183): 0.000116, L: 0.000299): 0.000822, H: 0.001122);
(((K: 0.000239, C: 0.000239): 0.000151, L: 0.000391): 0.000675, H: 0.001066);
(((K: 0.000216, C: 0.000216): 0.000175, L: 0.000391): 0.000675, H: 0.001066);
(((K: 0.000216, C: 0.000216): 0.000175, L: 0.000391): 0.000675, H: 0.001066);
(((K: 0.000216, C: 0.000216): 0.000175, L: 0.000391): 0.000649, H: 0.001040);
(((K: 0.000216, C: 0.000216): 0.000175, L: 0.000391): 0.000649, H: 0.001040);
(((K: 0.000412, C: 0.000412): 0.000170, L: 0.000582): 0.000359, H: 0.000941);
(((K: 0.000157, C: 0.000157): 0.000244, L: 0.000401): 0.000552, H: 0.000952);
.
.
.
```
### 2. General output and summary file.

This file is often named "out.txt" but as before the name is arbitrary. In this file is stored the information printed in the screen after executing the program.

#### Before the MCMC sampling the program prints in the "out.txt" some information for the input files, i.e., 

i) the alignment site patterns per locus and their frequencies, and 

ii) the information given at the `species&tree` parameter in the control file. 

#### During the MCMC sampling 

iii) Performance traits and current estimates of some parameters are printed that can help in evaluating the efficiency of the run

#### At the end of the MCMC sampling 

iv) the program prints the frequency of the posterior trees and of individual splits

v) Majority-rule consensus tree and the most frequent tree with posterior probabilities for each node.


```
                     Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.67346 0.29618 0.00000 0.21683 0.28250   -    -    -    -    -    -    -    -    -    -
Current finetune: 17.40649 0.00015 0.00001 0.00072 0.35133   -    -    -    -    -    -    -    -    -    -
New finetune:     60.65609 0.00015 0.00000 0.00050 0.32778   -    -    -    -    -    -    -    -    -    -


                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.67288 0.29932 0.00000 0.18800 0.34050   -    -    -    -    -    -    -    -    -    -
Current finetune: 60.65609 0.00015 0.00000 0.00050 0.32778   -    -    -    -    -    -    -    -    -    -
New finetune:     99.00000 0.00015 0.00000 0.00030 0.38113   -    -    -    -    -    -    -    -    -    -

   0%  0.67 0.30 0.00 0.25 0.26 0.1480   0.0008   1697.74232  -3138.38344  0:13

                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.67329 0.30363 0.00000 0.25000 0.25800   -    -    -    -    -    -    -    -    -    -
Current finetune: 99.00000 0.00015 0.00000 0.00030 0.38113   -    -    -    -    -    -    -    -    -    -
New finetune:     99.00000 0.00015 0.00000 0.00024 0.32091   -    -    -    -    -    -    -    -    -    -

   5%  0.67 0.30 0.00 0.26 0.33 0.1380   0.0008   1672.38539  -3138.91705  0:30
  10%  0.67 0.30 0.00 0.26 0.33 0.1413   0.0008   1598.66284  -3138.83013  0:48
  15%  0.67 0.30 0.00 0.26 0.33 0.1394   0.0008   1766.03648  -3138.82064  1:08
  20%  0.67 0.30 0.00 0.26 0.33 0.1447   0.0008   1643.12516  -3138.87327  1:27
  25%  0.67 0.30 0.00 0.26 0.33 0.1476   0.0008   1564.52412  -3138.82742  1:47
  30%  0.67 0.30 0.00 0.26 0.33 0.1478   0.0008   1615.05933  -3138.80704  2:06
  35%  0.67 0.30 0.00 0.26 0.33 0.1461   0.0008   1698.68507  -3138.97020  2:25
  40%  0.67 0.30 0.00 0.26 0.33 0.1442   0.0008   1630.83021  -3138.97906  2:45
  45%  0.67 0.30 0.00 0.26 0.33 0.1470   0.0008   1728.12974  -3139.03273  3:05
  50%  0.67 0.30 0.00 0.26 0.33 0.1469   0.0008   1583.33377  -3139.04160  3:27
  55%  0.67 0.30 0.00 0.26 0.33 0.1481   0.0008   1659.73503  -3138.99175  3:48
  60%  0.67 0.30 0.00 0.26 0.33 0.1481   0.0008   1640.07499  -3139.00797  4:09
  65%  0.67 0.30 0.00 0.26 0.33 0.1485   0.0008   1634.95060  -3138.98076  4:30
  70%  0.67 0.30 0.00 0.26 0.33 0.1472   0.0008   1664.49662  -3139.02641  4:52
  75%  0.67 0.30 0.00 0.26 0.33 0.1474   0.0008   1657.20824  -3138.98267  5:14
  80%  0.67 0.30 0.00 0.26 0.33 0.1481   0.0008   1580.28363  -3138.95315  5:36
  85%  0.67 0.30 0.00 0.26 0.33 0.1478   0.0008   1663.18616  -3138.94772  5:57
  90%  0.67 0.30 0.00 0.26 0.33 0.1479   0.0008   1683.64890  -3138.99592  6:18
  95%  0.67 0.30 0.00 0.26 0.33 0.1484   0.0008   1659.90279  -3138.99601  6:40
 100%  0.67 0.30 0.00 0.26 0.33 0.1480   0.0008   1639.57722  -3139.00065  7:02

7:02 spent in MCMC

Species in order:
   1. K
   2. C
   3. L
   4. H
(A) Best trees in the sample (15 distinct trees in all)
    22153  0.22153  0.22153 (((C, K), L), H);
    10913  0.10913  0.33066 ((C, K), (H, L));
     9384  0.09384  0.42450 ((C, (H, L)), K);
     8631  0.08631  0.51080 (((C, L), K), H);
     8044  0.08044  0.59124 (((C, K), H), L);
     5638  0.05638  0.64762 (((C, H), L), K);
     5579  0.05579  0.70341 (C, ((H, L), K));
     5479  0.05479  0.75820 ((C, (K, L)), H);
     5280  0.05280  0.81100 (((C, L), H), K);
     4401  0.04401  0.85501 ((C, (H, K)), L);
     3923  0.03923  0.89424 (C, ((H, K), L));
     3691  0.03691  0.93115 (((C, H), K), L);
     3474  0.03474  0.96589 ((C, L), (H, K));
     1999  0.01999  0.98588 (C, (H, (K, L)));
     1412  0.01412  1.00000 ((C, H), (K, L));

(B) Best splits in the sample of trees (10 splits in all)
 41110 0.411096  1100
 36263 0.362626  1110
 25876 0.258757  0011
 20302 0.203018  0111
 17385 0.173848  0110
 16136 0.161358  1101
 11798 0.117979  1001
 11501 0.115009  1011
 10741 0.107409  0101
  8890 0.088899  1010

(C) Majority-rule consensus tree
(K, C, L, H);

(D) Best tree (or trees from the mastertree file) with support values
(((C, K) #0.411096, L) #0.362626, H);   [P = 0.221528]
```

To visualise the best or Majority-rule consensus tree you can copy and paste the tree it in a txt file and open it with seaview or Figtree.


Next, learn how to [estimate model parameters under the MSci model](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Parameter-Estimation-under-the-MSCi)
