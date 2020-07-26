A detailed description of the variables in the control file is provided in the program's documentation.
Here, we focus on a subset of the available parameters that are relevant to species tree inference.

**Basic information:** 
1. Blank lines are not interpreted by the program you can add to add clarity among parameter sections.

2. Anything that follows an `*` in the same line is not interpreted by the software, it can be used to add comments or comment out a parameter. 

3. The control file is read line by line starting from the first on and until the end. If the same parameter is given twice with different options each time, the second one overwrites the first one.

## In the following sections, we will gradually build the control file for the species tree inference.

## Seed
In the first line of the control file, we always provide the Seed, which is a random number for initializing the MCMC sampling. Using the same seed in different runs allows us to repeat the analysis in the same exact way. We can either provide a number of our choice or use `seed = -1` to pick a random number.

## Input/Output commands
Next, we provide the name of the file containing the sequences, the Imap file, as well as the name for the output information and the posterior sample as follows.

```
  seed =  -1

  seqfile = frogs.txt
  Imapfile = frogs.Imap.txt
  outfile = out.txt
  mcmcfile = mcmc.txt

```

If all or some of the files are not in the current working directory we can provide complete paths before the file name.
For example:
```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
  Imapfile = ~/bpp_excercise/A01/frogs.Imap.txt
  outfile = ~/bpp_excercise/A01/out.txt
  mcmcfile = ~/bpp_excercise/A01/mcmc.txt

```

## Analysis mode

To activate the species tree search with a fixed assignment of samples to species we add two lines in the control file:
```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
  Imapfile = ~/bpp_excercise/A01/frogs.Imap.txt
  outfile = ~/bpp_excercise/A01/out.txt
  mcmcfile = ~/bpp_excercise/A01/mcmc.txt
  
  speciesdelimitation = 0
  speciestree = 1  0.4 0.2 0.1
```

## Species Tree Prior

For the `speciesmodelprior` we have four options 

1. `speciesmodelprior = 0`: 
2. `speciesmodelprior = 1`: 
3. `speciesmodelprior = 3`:
4. `speciesmodelprior = 4`:


In our example, we will use the second one: 
```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
  Imapfile = ~/bpp_excercise/A01/frogs.Imap.txt
  outfile = ~/bpp_excercise/A01/out.txt
  mcmcfile = ~/bpp_excercise/A01/mcmc.txt
  
  speciesdelimitation = 0
  speciestree = 1  0.4 0.2 0.1
  
  speciesmodelprior = 1
```

## Species, starting tree and data
In the next set of parameters, we define:
1. `species&tree`: the number of species followed by their names, in the following line the number of samples per species and in the following a rooted binary tree with the species defined above. This tree serves as the starting point for the tree search.
2. `phase`: this parameter has two options `phase = 0` which means the sequences are phased and `phase = 1` when they are not. The parameter is defined per species. In the frogs' example, all sequences for all four species are unphased.
3. `usedata`: we set `usedata = 1` to use the sequence data, if `usedata = 0` the analysis runs under the prior. 
4. `nloci`: we set this to `nloci = number of alignments in the seqfile` when we want to use the entire alignment (in this example four). For the frog data if we set `nloci = 2` the analysis will take into account the first two loci.
5. `cleandata`: this parameter takes two options, `cleandata=0` means that all alignment sites are taken into account, with `cleandata=1` the sites with gaps or degenerate characters are removed before the analysis. 

```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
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
```

## Theta and Tau priors

```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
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
```


## MCMC samping parameters

```
  seed =  -1

  seqfile = ~/bpp_excercise/A01/frogs.txt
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


