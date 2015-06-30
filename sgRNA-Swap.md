# Introduction
The goal of the sgRNA-Swap project is to modify the sgRNA sequence in a way that allows scientists to swap out the gRNA segment of the sgRNA, thus bequething the power to flexibly change the targets of the CRISPR/Cas9 adaptive immunity system at will. We will begin with an introduction to the structural composition of the sgRNA scaffold, followed by a summary of the research analyzed in order to develop the prototype we call the “Swap Destroyer,” which contains the exchangeable gRNA site. 

## Scaffold Structure
sgRNAs are approximately 100 base-pairs (bps) long; 20bps belong to the gRNA and 80bps belong to the scaffold. The gRNA is typically 20bps long because Cas1 and Cas2 are naturally designed to remove 20bps of viral DNA at a time for integration into the CRISPR array (Han et al., 2009). Research shows that the gRNA length can vary, yet remain fully functional (Fu et al., 2014). This same research also reveals that the 5’ end is dispensable and actually improves target specificity when 2 to 3 bps have been eliminated from it, thus supporting the hypothesis that the 5’ end of gRNA contains accessory nucleotides to help improve sgRNA:target DNA binding when the middle of the gRNA contains mismatches (Fu et al., 2014). 

The scaffold consists of six parts. Starting at the 21st bp of the sgRNA (ie. after the gRNA), there is: the lower stem, the bulge, the upper stem, the nexus, and two hairpins. These components vary in size an numbers depending on the cognate Cas9. Not all bacteria use the same Cas9, meaning that there is a variety of sgRNA scaffolds corresponding to orthogonal Cas9 enzymes (Briner et al.2014). Our Cas9 is derived from Streptococcus Pyogenes and will be shortened to SpyCas9 for brevity. 

##Briner et al. Research in sgRNA Scaffold Structure

Research from Briner et al. (2014) provides a lot of information about the effects of mutant sgRNAs on SpyCas9 functionality. To test the effects of the sgrRNA scaffold mutations, they used an in vitro and an in vivo method. The in vitro method was a biochemical assay where isolated gRNA, SpyCas9, and target DNA were mixed together in a buffered solution, followed by a diagnostic agarose gel electrophoresis experiment to determine the final lengths of DNA after this cleavage period. 

The in vivo method used HEK-293 cell lines that were modified to express SpyCas9 and sgRNAs. These cells were then exposed to the target DNA, followed by a T7E1 assay that 

First, the lower stem is tolerant to individual substitutions, insertions, and deletions.

## Nishimasu et al. Research into Crystal Structure

Investigation of the crystal structure of the Cas9/sgRNA/DNA target structure be Nishimasu et al. (2014) identified several important features of the sgRNA/protein interface relevant to the design of the modified sgRNA. Mostly importantly, the base of the stem loop (referred to as the repeat-antirepeat duplex by Nishimasu et al.) is a G-U (non-Watson-Crick) pair. It also revealed that Cas9 binds to the phosphate backbone of the helix formed by the next 5 bases (22-26) and their pairs (49-45) of the sgRNA lower stem. This supports previous findings (Briner et al. 2014) that suggest that sgRNA binding is independent of the sequence of the lower stem. 

This means that the sgRNA lower stem can be replaced by any restriction enzyme site beginning with a G, and only one restriction site will be present in the DNA (see image below).

![sgRNA Modification](https://github.com/mglubber/uwaterloo-igem-2015/blob/master/sgRNA_swap/sgRNA_mod_pic.jpg)

The non-Watson-Crick pairing means only one restriction site is added to the DNA sequence, so only one location will be cut. This allows the scaffold RNA to be synthesized separately from the guide.