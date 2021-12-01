We will use BPP to estimate the population size (theta), divergence times (tau), and introgression (phi) parameters for the following five species of budding yeast:


| Species name (acronym)    |
| ------------------------- |
| *S. cerevisiae* (Scer)    |
| *S. paradoxus* (Spar)     |
| *S. mikatae* (Smik)       |
| *S. kudriavzevii* (Skud)  |
| *S. bayanus* (Sbay)       |


Phylogenetic studies on these taxa ([Rokas et al., 2003](https://www.nature.com/articles/nature02053), [Edwards et al., 2007](https://www.pnas.org/content/104/14/5936.short)) have recovered conflicting topologies. In particular, regarding the relationships of the *S. kudriavzevii* and the *S. bayanus* to the rest of the species. Later on, it was shown that there is substantial introgression from *S. kudriavzevii* to *S. bayanus* ([Wen and Nakhleh, 2018](https://academic.oup.com/sysbio/article/67/3/439/4568576), [Flouri et al,2020](https://academic.oup.com/mbe/article/37/4/1211/5673394)), which justifies the topological conflict when gene flow is ignored. 

We assume the following MSC with introgression model:

![yeast species network](https://github.com/Pas-Kapli/bpp-tutorial/raw/master/aux/yeast_tree1.png)

**Prepare for the exercise:**

1.  Create a folder named `A00_Yeast` and in that folder create the folders `data` `run1` `run2`.
2.  Download the corresponding [Imap.txt](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/data/Imap.txt) and [bpp_seqfile.txt](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/data/bpp_seqfile.txt) and store them in you working directory

```
wget https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/data/Imap.txt
wget https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A00_Yeast/data/bpp_seqfile.txt
```

The Imap and the sequence files are prepared in exactly the same way as we described [before](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Preparing-data-for-bpp). 

## Next, we learn how to [prepare the control file for MSci parameter estimation analysis](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Control-file-MSCi/)
