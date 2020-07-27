The control file for the parameter estimation under the MSC or MSCi (A00) is similar to the previous exercise. It differs in three main points: Analysis mode, species&tree, and for the MSCi model the addition of the phiprior. 

1. Analysis mode

For the 



```
  seed =  -1

  seqfile = frogs.txt
  Imapfile = ~/bpp_excercise/A01/frogs.Imap.txt
  outfile = ~/bpp_excercise/A01/out.txt
  mcmcfile = ~/bpp_excercise/A01/mcmc.txt
  
  speciesdelimitation = 0
  speciestree = 1  0.4 0.2 0.1
  
  speciesmodelprior = 1

  species&tree = 4  K  C  L  H
                    9  7 14  2
                 ((K, C), (L, H));
  phase =   1  1  1  1
  usedata = 1 
  nloci = 4
  cleandata = 1

  thetaprior = 3 0.002   # invgamma(a, b) for theta
  tauprior = 3 0.004    # invgamma(a, b) for root tau & Dirichlet(a) for other tau's

  print = 1 0 0 0
  burnin = 8000
  sampfreq = 2
  nsample = 100000
```