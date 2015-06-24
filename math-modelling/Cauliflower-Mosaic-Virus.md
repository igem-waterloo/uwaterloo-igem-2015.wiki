*a few things to fix*
* Models should be moved to [this page](https://github.com/igem-waterloo/uwaterloo-igem-2015/wiki/Viral-Assembly) -> also put formatted references in References at the end
* No clarification of what "subdomain B" is related to mutations -> should clarify with genomic coordinates
* Intracellular plant defences section not very organized

Cauliflower Mosaic Virus (CaMV) was chosen as the proof-of-concept for our plant immune system because it infects *A. thaliana* and has a double-stranded genome for much of its life cycle. The dsDNA genome is needed since Cas9 has only been demonstrated *in vivo* with double-stranded PAM sites (though [PAMmers](http://www.nature.com/nature/journal/v516/n7530/abs/nature13769.html) may change this soon).

### CaMV Genome

The CaMV genome ([NC_001497](http://www.ncbi.nlm.nih.gov/nuccore/9626938)) is 8024 bp long and mostly double-stranded. It has 7 ORFs (called gp1-gp7) though the function for gp1 has yet to be identified. The ORFs with known functions are the genes P1-P6, where P1 is gp2. A visualization of the CaMV genome, created after importing the NCBI record into [Benchling](http://benchling.com), is shown below.

![CaMV Genome Plasmid View (created with Benchling)](http://igem.uwaterloo.ca/wp-content/uploads/2015/04/CaMV_genome.png)

Two mRNA transcripts are produced by CaMV: the 19S transcript, which encodes only the protein P6, and the 35S transcript, which contains the template for reproduction of the entire genome. P6 trans-activates the proteins P1-P5 on the 35S transcript, which have the following functions: P1, the movement protein; P2, the aphid transmission factor; P3, a virion-associated packaging protein; P4, the main caspid coating protein and P5, a polyprotein precursor of reverse transcriptase, proteinase and and ribonuclease (Khelifa et al. 2010, Yasaka et al. 2014).

An unusual feature of the CaMV genome are the three single-stranded gaps in its genome (**can we give more detail on this?**) 

### CaMV Life Cycle

In nature, CaMV is spread through aphid transmission and usually targets Brassica crops such as cabbage, broccoli and cauliflower.  Each step in the CaMV life cycle is outlined below, referencing Khelifa et al. 2010 and Yasaka et al. 2014:

1. The virus enters the host cell via an aphid vector.
2. The virion(s) is transported via NLS to to the nuclear pore and imported into the nucleus.
3. DNA sequence discontinuities are repaired and the genome is formed into minichromosomes by the histones in the cell.
4. These mini chromosomes are then translated by RNA Polymerase II (i.e. reverse transcription) into two RNA pieces, the 35S pregenomic RNA and the subgenomic 19S RNA.
5. The 19S RNA piece is translated into the P6 protein. Once P6 proteins hit some density (**do we have a number on this?**), they condense into viroplasms (called a cytoplasmic viral factories) and transactivates the translation (i.e. TAV - translational transactivation) of all other viral proteins P1 through P5 from the 35S RNA.
6. Among these, P5 replicates the genome by reverse transcription using 35S RNA as a template.  
7. The newly transcribed viral DNA is encapsidated, resulting in generation of virus particles the electron dense inclusion bodies, so new virus particles are created. 

![Steps of CaMV Replication shown inside a plant cell.](http://igem.uwaterloo.ca/wp-content/uploads/2015/06/camvreplication.png)

Steps in CaMV Replication, reproduced from Haas et al. 2002.

Said more formally by Khelifa et al. (2010):

> Once introduced within a host cell, virions migrate to the nuclear envelope, where they presumably decapsidate (Karsies et al., 2002). The viral genomes then enter the nucleus where they form minichromosomes that are transcribed by the host RNA polymerase II to generate two mRNAs, the polycistronic 35S RNA comprising the entire genome encoding 6 proteins, and the 19S RNA encoding a single protein, P6. In the cytoplasm, P6 is translated from the 19S RNA and aggregates in small inclusion bodies, where it transactivates translation of all other viral proteins from the 35S RNA, P1 through P5.  The 35S RNA is also the template for the production of viral genomic DNA, which is probably encapsidated into virions during or shortly after its synthesis (Mesnard and Carriere, 1995).  The progeny virions are sequestered mostly into the P6 inclusions that grow over time and form numerous viral factories — the so-called electron dense inclusions (Khelifa et al. 2010).  

Macia (2009) clarifies the term "electron dense inclusion bodies":
> In plant cells infected by CaMV, two different viral inclusion bodies emerge, the electron-lucent inclusion bodies (elIB) and electron-dense inclusion bodies (edIB). Studies show that the inclusion bodies precisely control, besides other viral functions, the aphid-transmission of CaMV. In fact, the constituents of the transmissible complex are stored differentially in the two inclusion bodies. 95% of the virus particles, in complex with P3, are contained in the edIB where they are enclosed in a matrix composed of viral protein P6. The remaining 5% of the virus particles are confined, together with all of the helper protein P2, in the elIB.  

This 95%/5% distribution values are verified by other sources such as Bak et al. (2013). 

The length of a single replication cycle for CaMV was found to be 21 hours across multiple host plants (Khelifa et al. 2010).  P6 was first detected around 15 hours post infection (hpi) (Khelifa et al. 2010) thus steps 1-5 occur over ~15 hours and the remaining steps are ~6 hours.  Further cell-to-cell movement of virus particles is accomplished through tubules, targeting to the nucleus and aphid uptake.  

### Mutations and Viability

P6 protein in CaMV is responsible for suppressing the hypersensitive response, RNA silencing, and salicylic acid-response defence signalling. Several in-frame mutated versions of the CaMV virus were tested by Laird et al. 2013 and their results follow: (first is control, non-mutated)

CaMV - Symptoms appearing 13 days post-infection, stunting, leaf distortion at 28 days

CaMV-TAVD2 - mutation in subdomain 1b, no symptoms, no viral load could be detected

CaMV-TAVD3 - mutation in subdomain 1b, no symtoms (mostly; occasional minor ones appeared near 28 day mark), near normal viral load detected (!)

CaMV-TAVD6 - mutation in miniTAV domain, cannot replicate in turnip. No viral load detected.

### Intracellular Plant Defenses

![Figure 3 from Yang et al. 1997 showing simplified signal transduction in plant defence responses.](http://igem.uwaterloo.ca/wp-content/uploads/2015/06/yangetalfigure3.png)
Simplified model for signal transduction in plant defence responses, reproduced from Figure 3 in Yang et al. (1997).

Elicitors tend to be AVR/antivirulence proteins within viruses. 

Ion fluxes as well as oxygen bursts function intercellularly. Crosslinking of cell wall proteins occurs as well - VS subgroup knows more?

Defense gene expression is the activation of the specific response gene. Soon after the hypersensitive response is triggered, PR proteins begin to be synthesized in the entire plant.

Secondary signals in arabidopsis include salicylic acid, ethylene, jasmonic acid and abscisic acid. (Adie et al., 2007) Possibly also nitric oxide. These go on, in varying levels of importance (Laura note: there does not seem to be much agreement between papers about which ones are important or even contribute significantly - salicylic acid seems to be the most dependable?), to trigger hypersensitive response and systemic acquired response. (PR proteins being synthesized in entire plant)

The presentation in plants tends to be the formation of necrotic lesions at the site of pathogen entry due to hypersensitive response. When successful, the plant noticeably more resistant to lesion formation in the future (Klessig et al., 2000).

Block quote from Klessig et al to condense and re-write (goes into more detail on above, with specific compound types):

> One of the earliest responses activated after host plant recognition of an Avr protein or a non-host specific elicitor is the oxidative burst, in which levels of reactive oxygen species (ROS) rapidly increase (3,4). Other rapid responses include the cross-linking of cell wall proteins, the activation of protein kinases, and the increased expression of various plant protectant and defense genes (5, 6). Some of these genes encode peroxidases, glutathione S-transferases, proteinase inhibitors, and various biosynthetic enzymes, such as phenylalanine ammonia lyase (PAL). PAL is the first enzyme in the phenylpropanoid pathway, which is involved in the synthesis of low molecular weight, antimicrobial compounds known as phytoalexins.

> At somewhat later times, resistant plants often develop a hypersensitive response (HR), in which necrotic lesions form at the site(s) of pathogen or elicitor entry (5, 7). The localized cell death associated with the HR resembles animal programmed cell death, and it may help prevent the pathogen from spreading to uninfected tissues. Just before or concomitant with the appearance of a HR is the increased synthesis of several families of pathogenesis-related (PR) proteins in the inoculated leaves (8). Many of these proteins have been shown to exhibit antimicrobial activity either in vitro or in vivo. PR proteins are subsequently expressed in the uninoculated portions of the plant, concurrent with the development of a long lasting, broad-based resistance known as systemic acquired resistance (SAR) (9). Because of this correlation, increased PR gene expression is frequently used as a marker for SAR. Interestingly, although plants lack a circulatory system and do not produce antibodies, SAR shares several common characteristics with the innate immune system of animals.

### Inclusion Body Structure and Formation

#### Electron-Dense Inclusion Bodies


#### Electron-Lucent Inclusion Bodies

##### ELIB Structure and Function
- Late in the infection cycle each cell has one large ELIB (Khelifa et al., 2007; Martinière et al., 2009)
- The ELIB primarily consists of P2 and virion-free P3, but also contains ~5% of virions in each cell (Drucker et al., 2002)
- It's function is to aid in host-host transmission (Drucker et al., 2002; Khelifa et al., 2007)
- The ELIB spatially separates P2 from virions, this is thought to allow P2 to bind to aphid stylet first which allows P3-associated virions to then bind to the stylet (Drucker et al., 2002; Khelifa et al., 2007)
- P2 is known to form oligomers of 200-300 subunits and may "polymerize as long paracrystalline filaments" (Blanc et al., 1993; Hebrard et al, 2001)
- P2 likes to bind to things such as aphid stylets (Drucker et al., 2002), P3:virion (Drucker et al., 2002; Plisson et al., 2005), microtubules (Karasev et al., 1992), actin (Prokhnevsky et al., 2005), and itself (see note above)
- ADD MORE LATER

##### ELIB Formation
- **Stage one** of ELIB formation is the accumulation of P2 in viroplasms
- P2 is produced in the EDIBs (Khelifa et al., 2010)
- P2 production is transactivated by P6 (Khelifa et al., 2010)
- In order to be translated, ORF II must be spliced from 35S RNA (Kiss-Lászlóet al., 1995; Froissart et al., 2004)
- **Stage two** of ELIB formation is the movement of P2/P3 along cytoskeleton
- As stated above, P2 associates with microtubules and actin filaments
- The P2 is transported along microtubules to a single large IB (Martinière et al., 2009)
- It's unknown if transport along microtubules is passive or if cellular motors are used
- P3 associates with P2 as it's transported, it comes along for the ride (Martinière et al., 2009)
- **Stage three** is a single large inclusion body, the results of all P2 and virion-free P3 being transported along microtubules (Martinière et al., 2009)

- ELIB formation is very similar to how aggresomes form in animal cells and how viroplasms form in animal viral infections, but not too similar to CaMV EDIB formation (Martinière et al., 2009)
- Animal cells have a microtubule-organizing centre, misfolded protein in the cell is transported along microtubules to the MTOC where it aggregates to form an aggresome
- The aggresome sequesters misfolded proteins so they cannot harm the cell
- Many plant viruses hijack the aggresome formation machinery to produce their own viroplasms
- Viroplasms are viral factories that protect viral formation from plant defenses
- For citations of above, see the section "Why is there exactly one ELIB per infected cell?" in Martinière et al., 2009

### References

1. Adie, Bruce A.T. et al., (2007). *ABA Is an Essential Signal for Plant Resistance to Pathogens Affecting JA Biosynthesis and the Activation of Defenses in Arabidopsis*. The Plant Cell (Vol 19, p. 1665-1681). DOI: 10.1105/tpc.106.048041.
2. Bak, A. et al., (2013). *Virus Factories of Cauliflower Mosaic Virus Are Virion Reservoirs That Engage Actively in Vector Transmission*. J Virol (Vol 87, p. 12207 - 12215). DOI: 10.1128/JVI.01883-13.
3. Haas, M., Bureau, M., Geldreich, A., Yot, P., Keller, M. (2002).  *Cauliflower Mosaic Virus: still in the news*. Mol Plant Pathol (Vol 3, p. 419-429).  DOI: 10.1046/j.1364-3703.2002.00136.x.
4. Khelifa, M., Massé, D., Blanc, S. and Drucker, M. (2010). *Evaluation of the minimal replication time of Cauliflower mosaic virus in different hosts*. Virology 296, 238-245.
5. Laird et al. (2013). Identification of the domains of cauliflower mosaic virus protein P6 responsible for suppression of RNA silencing and salicylic acid signalling. J Gen Virol (Vol. 94, p. 2777-2789). DOI: 10.1099/vir.0.057729-0
6. Macia, J. (2009). UMR BGPI (Biologie et Génétique des Interactions Plante-Parasite) Cirad, Inra, SupAgro - France. Retrieved June 4, 2015, from http://umr-bgpi.cirad.fr/equipes/equipe2-uk-detail.htm  
7. Yang, Y., Shah, J., Klessig, D.F. (1997). *Signal perception and transduction in plant defense responses*. Genes & Development (Vol. 11, p. 1621-1639).  ISSN: 0890-9369
8. Yasaka, R., Nguyen, H.D., Ho, S.Y.W., Duchêne, S., Korkmaz, S., Katis, N. et al. (2014) 
*The Temporal Evolution and Global Spread of Cauliflower mosaic virus, a Plant Pararetrovirus*. PLoS ONE 9(1): e85641. doi:10.1371/journal.pone.0085641

##### Ref to add
1. Drucker M, Froissart R, Hébrard E, Uzest M, Ravallec M, Espérandieu P, Mani JC, Pugnière M, Roquet F, Fereres A, Blanc S. 2002. Intracellular distribution of viral gene products regulates a complex mechanism of Cauliflower mosaic virus acquisition by its aphid vector. Proc. Natl. Acad. Sci. U. S. A. 99:2422–2427.
2. Khelifa, M., Journou, S., Krishnan, K., Gargani, D., Espérandieu, P., Blanc, S. and Drucker, M. (2007) Electron-lucent inclusion bodies are structures specialized for aphid transmission of cauliflower mosaic virus. J. Gen. Virol. 88, 2872–2880. 
3. Martinière, A., Gargani, D., Uzest, M., Lautredou, N., Blanc, S. and Drucker, M. (2009), A role for plant microtubules in the formation of transmission-specific inclusion bodies of Cauliflower mosaic virus. The Plant Journal, 58: 135–146. doi: 10.1111/j.1365-313X.2008.03768.x
4. Blanc S, Schmidt I, Kuhl G, Esperandieu P, Lebeurier G, Hull R, Cerutti M, Louis C. Paracrystalline structure of cauliflower mosaic virus aphid transmission factor produced both in plants and in a heterologous system and relationship with a solubilized active form. Virology. 1993;197:283–292.
5. Hebrard, E., Drucker, M., Leclerc, D., Hohn, T., Uzest, M., Froissart, R., … Blanc, S. (2001). Biochemical Characterization of the Helper Component of Cauliflower Mosaic Virus. Journal of Virology, 75(18), 8538–8546. doi:10.1128/JVI.75.18.8538-8546.2001
6. Plisson, C., Uzest, M., Drucker, M., Froissart, R., Dumas, C., Conway, J., Thomas, D., Blanc, S. and Bron, P. (2005) Structure of the mature P3-virus particle complex of cauliflower mosaic virus revealed by cryo-electron microscopy. J. Mol. Biol. 346, 267–277.
7. Karasev, A.V., Kashina, A.S., Gelfand, V.I. and Dolja, V.V. (1992) HSP70-related 65 kDa protein of beet yellows closterovirus is a microtubule-binding protein. FEBS Lett. 304, 12–14.
8. Prokhnevsky, A.I., Peremyslov, V.V. and Dolja, V.V. (2005) Actin cytoskeleton is involved in targeting of a viral Hsp70 homolog to the cell periphery. J. Virol. 79, 14421–14428.
9. Froissart, R., Uzest, M., Ruiz-Ferrer, V., Drucker, M., Hébrard, E., Hohn, T. and Blanc, S. (2004) Splicing of Cauliflower mosaic virus 35S RNA serves to downregulate a toxic gene product. J. Gen. Virol. 85, 2719–2725.
10. Kiss-László, Z., Blanc, S. and Hohn, T. (1995) Splicing of cauliflower mosaic virus 35S RNA is essential for viral infectivity. EMBO J. 14, 3552–3562.