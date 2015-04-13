### Notes to be filled in:

Much of the excitement around CRISPR systems has centred around their potential for genome editing. However, the use of CRISPR immune systems in eukaryotes is also being explored. A recent study by Seeger & Sohn (2014) targeted Hepatitis B virus in a human cell line. They found that most sgRNA targets were able to reduce the number of HBV-positive cells five-fold or more, but mechanism of immunity not entirely clear. For most sgRNA designs, the Cas9 breaks induced short insertions and deletions, likely caused by error-prone Non-Homologous End Joining of the cleaved ends, and the number of indels correlated with the reduction in virulence. One deisng, however, left 55% of cells wild-type while achieving similar reductions. The dynamics of repair and deletion after double-stranded cleavage by Cas9 is a major focus of the mathematical modelling this year.

However, we didn't have time to finish those models before ordering our sgRNA constructs, so we decided to design targets for several designs:

1. Target P1, P3, P5, P6
2. Target just P6
3. dCas9 Promoter Targets
4. Non-optimal targets (control)

To select the sgRNA targets, we ran the CaMV genomic sequence through the [Benchling](http://benchling.com) CRISPR design tool, identifying 682 possible targets in the CaMV with NGG pam sites. To narrow down the list of targets, we considered four factors: genome position, conservation, off-targeting and efficiency.

1. Genome Position
2. Conservation
3. Off-Targeting (score as well as BLAST results)
4. Efficiency

Created 4 designs after learning about NHEJ:

### References
Seeger, C. and Sohn, J.A. (2014). *Targeting Hepatitis B Virus With CRISPR/Cas9*. Molecular Therapy- Nucleic Acids. 3, e216. doi: 10.1038/mtna.2014.68