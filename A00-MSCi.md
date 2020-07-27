The control file for the parameter estimation under the MSC or MSCi (A00) is similar to the previous exercise. It differs in three main points: Analysis mode, species&tree, and for the MSCi model the addition of the phiprior. 

The Imap and the sequence files are prepared in exactly the same way as we described [before](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Preparing-data-for-bpp)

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

In the yeast example, we want the network to look like the following:


```
tree ((((Scer,Spar),Smik),Skud),Sbay);

# define labels on the internal nodes of the tree
define A as Scer,Spar
define B as Scer,Smik
define C as Scer,Skud
define R as Scer,Sbay

# define an introgression event from Skud to Sbay
hybridization Skud Sbay, ?????
```
!!!!!!!!!*here is the network_infor.txt[file] link

To create the network in newick under this description we execute:

```
bpp --msci-create msci.txt
```



## 3. phiprior 

```
```

## Final control file

Adding the lines mentioned above and with a similar setting for the "Input/Output" and "MCMC sampling parameters" as discussed for the [species tree inference](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Control-File-For-Species-Tree-Inference), the control file should like the following:

```
  seed =  -1

  seqfile = loci_realign.txt
  Imapfile = Imap.txt
  outfile = out.txt
  mcmcfile = mcmc.txt

  speciesdelimitation = 0
  speciestree = 0

  species&tree = 6  G  C  R  L  A  Q
                    2  2  2  2  2  2
        ((R, (Q)h[&phi=0.3,&tau-parent=no]) g, (f[&tau-parent=yes,&phi=0.3], (((((G, C)b)f[&tau-parent=no], A)e, h[&tau-parent=yes])d, L)c)a)o;

  usedata = 1
  nloci = 10
  cleandata = 1    * remove sites with ambiguity data (1:yes, 0:no)?

  thetaprior = 3 0.04 e  # Inv-gamma(a, b) for theta (integrated out by default; add E to also sample theta)
  tauprior = 3 0.2     # Inv-gamma(a, b) for root tau
  phiprior = 1 1  # Beta(a, b) for root tau & Dirichlet(a) for other tau's

  print = 1 0 0 0   * MCMC samples, locusrate, heredityscalars, Genetrees
  burnin = 16000
  sampfreq = 2
  nsample = 500000
```