Much of the excitement around CRISPR systems has centred around their potential for genome editing. However, the use of CRISPR immune systems in eukaryotes is also being explored. A recent study by Seeger & Sohn (2014) targeted Hepatitis B virus in a human cell line. They found that most sgRNA targets were able to reduce the number of HBV-positive cells five-fold or more, but mechanism of immunity not entirely clear. 

For most sgRNA designs, the Cas9 breaks induced short insertions and deletions, likely caused by error-prone Non-Homologous End Joining of the cleaved ends, and the number of indels correlated with the reduction in virulence. One deisng, however, left 55% of cells wild-type while achieving similar reductions. The dynamics of repair and deletion after double-stranded cleavage by Cas9 is a major focus of the mathematical modelling this year.

However, we didn't have time to finish those models before ordering our sgRNA constructs, so we decided to design targets for several possible situations.

#### I. Targeting P1, P3, P5, P6

We chose to target these genes because they have well-established functions related to the dynamics of CaMV inside the plant cell. P2 is not targeted because it is related to interactions with the aphid vector and P4 has a number of isomorphisms that make it somewhat impractical for targeting. You can see more about the functions of each of these genes on the [[Cauliflower Mosaic Virus]] wiki page.

#### II. Multiple targets on P6

P6 trans-activates the 35s mRNA and is responsible for many of the viral defences against the plant cell, making it the obvious choice if only a single gene is targeted. By placing a number of targets on P6, we hope we might disrupt its activity more immediately and induce large deletions when multiple cuts occur at one.

#### III. Target non-coding locations around promoter

This design lets us examine whether large deletions may be created by flanking a region with Cas9 sites and whether double-stranded breaks alone are descrutive. If CRISPR immunity is mainly conferred by frameshift mutations or small deletions caused by NHEJ, we wouldn't expect this design to offer much reduction in virulence. However, if CRISPR immunity is mainly conferred by degradation of cleaved DNA or large deletions between neighbouring cut sites, we would still expect a significant reduction in virulence. If we see a significant reduction in virulence with this design, we'll have to examine the DNA structure to see if there are large deletions.

#### IV. Reduce mRNA transciption using dCas9

It's possible that NHEJ is insufficiently error-prone to eliminate the viruses at the pace we need or that NHEJ introduces non-destructive mutations that nonetheless change the DNA sequence and prevent the sgRNA targets from recognizing the sites for a second cut. If this is the case, suppression of the 35S promoter using dCas9 might do more to prevent virulence that cleavage using Cas9.

## sgRNA Selection Criteria

To select the sgRNA targets, we ran the CaMV genomic sequence through the [Benchling](http://benchling.com) CRISPR design tool, identifying 682 possible targets in the CaMV with NGG pam sites. To narrow down the list of targets, we considered four factors: genome position, conservation, off-targeting and efficiency.

#### Genome Position

The goal with many of the designs is to target a specific gene or genes and induce frameshift mutations. Previous research (Doench et al. 2014) suggests that any frameshifts within the first 50% of a gene should be deleterious enough to prevent it from producing a functional protein- for Design I we used a more stringent cut-off of the first 40% of the gene after looking at the functionality of the CaMV transcripts. The targets for Designs II-IV were subset by location (correct protein, non-coding) but didn't have to all be near the beginning of the gene.

#### Conservation

We want to target what's important and what is unlikely to have isomorphisms, thus: conserved areas.

#### Off-Targeting (score as well as BLAST results)

We really don't want to cut apart the plant.

#### Efficiency

Someone needs to read the Doench paper though and write this section.
Created 4 designs after learning about NHEJ:

#### Non-overlapping

Matters for Cas9 (mutations kill both) and dCas9 (overlaps/interference)

## Protocol

To include: links to data along with steps followed (reproducibility!)

### References
1. Doench, J.G., Hartenian, E., Graham, D.B., Tothova, Z., Hegde, M., Smith, I. et al. (2014). *Rational design of highly active sgRNAs for CRISPR-Cas9–mediated gene inactivation*. Nature Biotechnology, 32, 1262–1267. doi:10.1038/nbt.3026
2. Seeger, C. and Sohn, J.A. (2014). *Targeting Hepatitis B Virus With CRISPR/Cas9*. Molecular Therapy- Nucleic Acids. 3, e216. doi: 10.1038/mtna.2014.68

