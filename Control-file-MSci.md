The control file for the parameter estimation under the MSC or MSCi (A00) is similar to the previous exercise.
It differs in three main points: [Analysis mode](#1.-Analysis-mode), [species&tree](#2.-species&tree), and for the MSCi model the addition of the [phiprior](3.-phiprior). 

## 1. Analysis mode

For this analysis we want both the species tree and the assignment of samples to species to be fixed. 

To achieve that we use the following two lines in the control file:

```
   speciesdelimitation = 0
   speciestree = 0
```

## 2. species&tree

For this section, we would need to provide the species relationships. Under an introgression hypothesis, the species relationships are not described by a binary tree but by a network. The representation of a network in newick format can easily get complicated. 

We can create the newick tree using bpp itself under the `--msci-create` flag and a description of the network in a text file. 

In the yeast example, we would do that as follows:


```
tree ((((Scer,Spar),Smik),Skud),Sbay);

# define labels on the internal nodes of the tree 
define A as Scer,Spar
define B as Scer,Smik
define C as Scer,Skud
define R as Scer,Sbay

# define a hybridization event
hybridization Sbay R, Skud C as H D tau=yes,no phi=0.4
```

A txt version of the file above is [here](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/data/msci_net.txt?token=ACIO644JG24W66PZG3K3OIS7FCS2E)

To create the network in newick under this description we execute:

```
bpp --msci-create file.txt
```

The extended newick representation of the network is:

```
((((Scer,Spar)A,Smik)B,(H[&phi=0.600000,tau-parent=no],Skud)D)C, (Sbay)H[&phi=0.400000,tau-parent=yes])R;
```

And here is the illustration:

![yeast species network](https://github.com/Pas-Kapli/bpp-tutorial/raw/master/aux/yeast_tree2.png)

We copy the newick tree in the `species&tree` parameter and fill in the rest of the information:
```
  species&tree = 5 Scer Spar Smik Skud Sbay
                   1    1    1    1    1
                   ((((Scer,Spar)A,Smik)B,(H[&phi=0.600000,tau-parent=no],Skud)D)C, (Sbay)H[&phi=0.400000,tau-parent=yes])R;
```

## 3. phiprior 

The phi parameter specifies a beta prior [beta(a, b)](https://en.wikipedia.org/wiki/Beta_distribution) for phi, i.e., the introgression probability under the MSci model.

Since we don't have other information regarding the phi parameter for the yeast species we will use a beta distribution that assigns an equal probability to all values from 0 to 1. 
```
  phiprior = 1 1
```

## Final control file

Assembling all the information in the control file (check previous pages for the "Input/Output" and "MCMC sampling parameters") [here](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Control-File-For-Species-Tree-Inference) would look like this:

Take a note at the definition of the `theta` parameter. The purpose of the analysis is to calculate the MSci parameters, among which is the theta. To achieve that we add the "e" after the alpha and beta of the prior, i.e., "thetaprior = 3 0.04 **e**"

```
      seed =  -1

      seqfile = Rokas2003-5species.phy
      Imapfile = Rokas2003-5species-Imap.txt
      outfile = out.txt
      mcmcfile = mcmc.txt

      speciesdelimitation = 0
      speciestree = 0

      species&tree = 5 Scer Spar Smik Skud Sbay
                        1    1    1    1    1
                   ((((Scer,Spar)A,Smik)B,(H[&phi=0.600000,tau-parent=no],Skud)D)C, (Sbay)H[&phi=0.400000,tau-parent=yes])R;


      usedata = 1
      nloci = 106  
      cleandata = 0
      model = JC69

      thetaprior = 3 0.04 e
      tauprior = 3 0.2
      phiprior = 1 1

      print = 1 0 0 0
      burnin = 8000
      sampfreq = 2
      nsample = 100000
```

Download the control  file [here](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/run1/A00.bpp.ctl?token=ACIO64YBYNEJTMU67PRSSY27FCTBS)

## Next, [run BPP and checkout the output files](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Output-files-MSci)