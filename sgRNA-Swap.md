# Introduction
Over a few weeks, Steven, Patrick, and Mark devised a method that would allow scientists to swap out the gRNA segment of the sgRNA. This would allow scientists to change the targets of the CRISPR/Cas9 adaptive immunity system at will. This wiki will begin with an introduction to the structural composition of the sgRNA scaffold, followed by a detailed explanation of the different modifications created for this "swap." 

The entire sgRNA is approximately 100 base-pairs (bps) long and 20bps of this 100bps is the gRNA. gRNAs are typically 20bps long because Cas1 and Cas2 are naturally designed to remove 20bps of viral DNA at a time for integration into the CRISPR array. The other 80bps make up the scaffold which is necessary for Cas9 binding. Research shows that the gRNA length can vary among naturally occurring CRISPR arrays in bacteria and archaea, and remain full functional. 

The scaffold consists of six parts. Starting at the 21st bp of the sgRNA (ie. after the gRNA), there is: the lower stem, the bulge, the upper stem, the nexus, and two hairpins. These components vary in size and number depending on the cognate Cas9. Not all bacteria use the same Cas9, meaning that there is a variety of sgRNA scaffolds corresponding to orthogonal Cas9 enzymes. Our Cas9 is derived from Streptococcus Pyogenes and will be shortened to SpyCas9 for brevity. 

##Briner et al. Research in sgRNA Scaffold Structure

Research from Briner et al. (2014) provides an abundance of information about the effects of mutant sgRNAs on SpyCas9 functionality. To test the effects of the sgrRNA scaffold mutations, they used an in vitro and an in vivo method. The in vitro method was a biochemical assay where isolated gRNA, SpyCas9, and target DNA were mixed together in a buffered solution, followed by a diagnostic agarose gel electrophoresis experiment to determine the final lengths of DNA after this cleavage period. 

The in vivo method used HEK-293 cell lines that were modified to express SpyCas9 and sgRNAs. These cells were then exposed to the target DNA, followed by a T7E1 assay that 

One large conclusion from this research is that the lower stem is tolerant to individual substitutions, insertions, and deletions.

## Nishimasu et al. Research into Crystal Structure

Investigation of the crystal structure of the Cas9/sgRNA/DNA target structure by Nishimasu et al. (2014) identified several important features of the sgRNA/protein interface relevant to the design of the modified sgRNA. Most importantly, the base of the stem loop (referred to as the repeat-antirepeat duplex by Nishimasu et al.) is a G-U (non-Watson-Crick) pair. It also revealed that Cas9 binds to the phosphate backbone of the helix formed by the next 5 bases (22-26) and their pairs (49-45) of the sgRNA lower stem. This supports previous findings (Briner et al. 2014) that suggest that sgRNA binding is independent of the sequence of the lower stem. 

This means that the sgRNA lower stem can be replaced by any restriction enzyme site beginning with a G, and only one restriction site will be present in the DNA (see image below).

![sgRNA Modification](https://github.com/mglubber/uwaterloo-igem-2015/blob/master/wiki_stuff/sgRNA_mod_pic.jpg)

The non-Watson-Crick pairing means only one restriction site is added to the DNA sequence, so only one location will be cut. This allows the scaffold RNA to be synthesized separately from the guide.