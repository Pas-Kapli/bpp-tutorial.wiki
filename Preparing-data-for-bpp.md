## Imap file
The imap file is a two-column file the contains the assignment of the samples to species. In the first column of the file are the names of the samples followed by the species name it corresponds to. Each sample name needs to be the same across loci. 

The **Imap file format** is as follows:
```
SampleName1  SpeciesName
SampleName2  SpeciesName
SampleName3  SpeciesName
SampleName4  SpeciesName
SampleName5  SpeciesName
SampleName6  SpeciesName
SampleName7  SpeciesName
SampleName8  SpeciesName
SampleName9  SpeciesName
SampleName10 SpeciesName
```
*The spaces between the `SampleName` and the `SpeciesName` can be space(s) or tab(s) or a mixture of the two characters. 

Download the Imap file for the Brown Frogs [Imap.txt.](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A01_Frogs/data/Imap.txt?token=ACIO6452RZHKT5ADDWJX2PS7FCQKG)


## Sequence file

Bpp takes as input a single file containing all the aligned loci of the dataset. In this file, the alignments are arranged one after the other, in contrast to other phylogenetic software that usually concatenate them one next to the other.

The **sequence file format** is as follows:

```
[#SEQUENCES LOCUS1] [#ALIGNMENT_SITES_LOCUS1]

SpeciesName^SampleName1     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName2     GGAGCCAACAGAGTTTAACATTCT...
SpeciesName^SampleName3     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName4     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName5     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName6     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName7     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName8     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName9     GGAGCCAACAGAGTTTAACGTTCT...
SpeciesName^SampleName10    GGAGCCAACAGAGTTTAACGTTCT...
.
.

[#SEQUENCES LOCUS2] [#ALIGNMENT_SITES_LOCUS2]

SpeciesName^SampleName1     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName2     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName3     TCCCTTTCTCRGGCATTG...
SpeciesName^SampleName4     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName5     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName6     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName7     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName8     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName9     TCCCTTTCTCGGGCATTG...
SpeciesName^SampleName10    TCCCTTTCTCGGGCATTG...
.
.

```
The `SpeciesName` and `SampleName` correspond to those provided in the Imap file shown above. 

### Prepare sequence file for large datasets

Preparing the sequence file will need a manual approach which might be a challenging task for large datasets. Below is an example of how we can convert a collection of independent [phylip formatted](http://scikit-bio.org/docs/0.5.0/generated/skbio.io.format.phylip.html) files into one a BPP sequence input file. 

In a folder containing the desired phylip alignments, we run the following for loop. This adds all alignments in a single file with two spaces between each alignment. 

Download a zip folder containing the [four alignment files](https://github.com/Pas-Kapli/bpp-tutorial/raw/master/A01_Frogs/data/individual_loci.zip)

```
for i in *phy; do cat ${i}; printf '\n%.0s' {1..2}; done > bpp_sequence_file.phy
```

Next, we want to change the sample names according to the BPP sequence format. That is easily done using bash with a `sed` command.

To rename a single species the command would look like this:
```
sed -i "s/^SampleName /SpeciesName^SampleName/g" bpp_sequence_file.phy
```

Download a bash script with the `sed` commands for the frog data [rename_frog_seqfile.sh](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A01_Frogs/data/individual_loci/rename_frog_seqfile.sh?token=ACIO645ZPKCWUJQR3LETU727FCQZW)

If for any reason you haven't managed to create it here is the formatted [Seqfile](https://raw.githubusercontent.com/Pas-Kapli/bpp-tutorial/master/A01_Frogs/data/bpp_seqfile.txt?token=ACIO64ZJ5VY3B4T73R2V4IC7FCQ6K) for BPP

## Next, learn how to format the control file for [Species Tree inference](https://github.com/Pas-Kapli/bpp-tutorial/wiki/Control-File-For-Species-Tree-Inference)
