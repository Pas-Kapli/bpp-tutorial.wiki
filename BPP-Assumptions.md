The major assumptions of Bpp are the following 

### 1. There is no recombination within a locus

To ensure this assumption is met a good strategy is to target short (e.g., 500 to 1,000 bp) genomic segments (loci).

### 2. There is free recombination between loci

The different loci should be physically distant from one another in the genome; 
this ensures that recombination between them is common  allowing the loci to have approximately independent histories

### 3. There is no migration (gene flow) between species

The populations for analysis should not be experiencing significant ongoing gene flow if they are then the version of Bpp assuming gene flow or other relevant programs should be used

If there is the suspicion for gene flow it can be tested using preliminary population genetic analyses, e.g., XXX

### 4. All loci are characterized by neutral evolution

Loci should be evolving neutrally, implying that their gene trees are not affected to a significant extent by natural selection
Despite this assumption, protein-coding genes appear to be useable for BPP analysis even if they show obvious evidence of purifying selection. Most proteins perform similar functions in closely related species and the main effect of purifying selection on nonsynonymous mutations is a reduction of the neutral mutation rate for the locus. Studies comparing species trees inferred using exons and using introns or noncoding DNA gave highly consistent results between the two kinds of data (Shi and Yang 2018). Nevertheless, it is prudent to analyze noncoding and coding regions of the genome as separate data sets.

### 5. All loci evolve clock-like

This assumption arises because BPP currently uses the JC69 model (Jukes and Cantor 1969) to correct for multiple mutations/substitutions at a site with a constant rate over time (the molecular clock). The program is thus suitable for analyzing closely related species with sequence divergences below ∼10%