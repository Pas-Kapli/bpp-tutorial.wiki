The control file for the parameter estimation under the MSC or MSCi (A00) is similar to the previous exercise. It differs in three main points: Analysis mode, species&tree, and for the MSCi model the addition of the phiprior. 

The Imap and the sequence files are prepared in exactly the same way as we described [before](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Preparing-data-for-bpp). Use the links to download the yeast [Imap]() and [Seqfile]().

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

# define a hybridization event on edge C-X, coming from edge W-R, and label it as H (the node on C-X) and Y (the node on W-R). Both get a tau parameter (first yes corresponds to H-X), and phi=0.4 (corresponds to H-X)
hybridization Sbay R, Skud C as H D tau=yes,no phi=0.4
```
A txt version of the file above is here [file]()

To create the network in newick under this description we execute:

```
bpp --msci-create file.txt
```

The extended newick representation of the network is:

```
((((Scer,Spar)A,Smik)B,(H[&phi=0.600000,tau-parent=no],Skud)D)C, (Sbay)H[&phi=0.400000,tau-parent=yes])R;
```

And here is an illustration:

![yeast species network](https://raw.githubusercontent.com/xflouris/assets/master/bpp/yeast/yeast-5.png)



## 3. phiprior 

The phi parameter specifies a beta prior [beta(a, b)](https://en.wikipedia.org/wiki/Beta_distribution) for phi, i.e., the introgression probability under the MSci model.

Since we don't have other information regarding the phi parameter for the yeast species we will use a beta distribution that assigns an equal probability to all values from 0 to 1. 
```
  phiprior = 1 1
```

## Final control file

Assembling all the information in the control file (check previous pages for the "Input/Output" and "MCMC sampling parameters") [here](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Control-File-For-Species-Tree-Inference) would look like this:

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
                   ((((Scer,Spar),Smik),(Skud,(Sbay)H[&phi=0.5,&tau-parent=no])),H[&tau-parent=yes])R;


       usedata = 1    * 0: no data (prior); 1:seq like
         nloci = 106  * 29    * number of data sets in seqfile

     cleandata = 0    * remove sites with ambiguity data (1:yes, 0:no)?

    thetaprior = 3 0.04 e   # gamma(a, b) for theta
      tauprior = 3 0.2  # gamma(a, b) for root tau & Dirichlet(a) for other tau's
       phiprior = 1 1

         print = 1 0 0 0   * MCMC samples, locusrate, heredityscalars Genetrees
        burnin = 10000
      sampfreq = 2
       nsample = 100000
```

Next, [run BPP and checkout the output files](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Output-files-MSci)