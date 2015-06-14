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


### Relevant Models

#### TuMV Model

The Turnip Mosaic Virus (TuMV) is a positive-sense ssRNA virus. Sardanyes et al (2011) presented a basic model of TuMV genome amplification within a protoplast during an infection cycle. Since the TuMV uses host machinery to replicate its genome, the model they present only considers various copies of the genome and how they increase over time with no regard to available cellular resources. They do, however, account for the limited amount of viral genomes that may be present in the cell by assuming logistic growth.

From this paper we learned there are two essential methods of ssRNA genome amplification: Geometric and Stamping Machine replication. In pure geometric replication, the genome is duplicated and both the original and the newly-produced strand may be used as a template for further replication. Since TuMV lacks proofreading ability this leads to compounding errors in replication which may decrease viral fitness. In pure stamping machine replication, there are only a few original copies of genome which are used as templates to produce new copies. The new copies are not used to produce further copies in order to prevent errors from accumulating. In reality most viruses (including CaMV) use some combination of both types of replication. This allows for both rapid amplification (from geometric replication) and errors to be minimized (from stamping machine).

Specifically for TuMV, there are two different types of RNA strands that may encode the genome. These are the positive-sense and negative-sense RNA strands, which are complementary to one another. Ultimately it’s the positive-sense RNA which is packaged and infects cells, but negative-sense RNA is essential to amplification. The initial (+) sense strand is transcribed to produce a (-) sense strand which may itself be transcribed to form new (+) sense strands.

The model presented by Sardanyes et al initially considers three state variables: one is the concentration of negative-sense RNA and the other two are concentrations of positive-sense RNA separated by how the strands are synthesized. In order to simulate the initial infection by a few copies of the viral genome, the authors put the positive-sense RNA under the inducible 35S promoter from CaMV. This “initial” RNA is denoted by p_35S to indicate it’s origin and replication of the genomes directly from these copies is analogous of stamping machine replication (a few original copies used to produced many more). The negative-sense RNA is denoted by m. The concentration of positive-sense RNA synthesized from complementary negative-sense strands are denoted by p_repl and is analogous to geometric amplification.

They make the assumption that amplification is limited to logistic growth and get the system:

[	Eq’ns (1)-(4) in the paper	]

They perform further analysis on this first system, but it is fairly involved and mostly irrelevant to our system.

What we have learned from this model is that genome amplification is a combination of geometric and stamping machine replication. In our case it’s been confirmed that the newly-synthesized CaMV genomes may re-enter the plant nucleus and be used as templates, but most copies of 35S RNA are transcribed from a few initial templates. We also learned that it’s critical to track both the coding dsDNA as well as the complimentary 35S pregenomic RNA since they will be used to produce one another. The experimental methods may be useful for our lab team to help us determine parameter values for our model. Since the authors used the CaMV 35S promoter they already measured the transcription rate of 35S RNA. Finally, the authors later analysis may prove useful to us when trying to understand how mutation of our target sequence may alter effectiveness of our silencing system.

Viruses in the same group as TuMV include Tobacco Mosaic Virus (TMV), Tomato Mosaic Virus (ToMV), SARS-CoV, Rhinovirus, and lots of other famous human diseases. However, it is not too closely related to the CaMV so we will need to look into more closely related viruses as well.

#### HBV Model

The second model we summarize is the Hepatitis B model of intracellular replication presented by Nakabayashi and Sasaki (2011). Hepatitis B is a Group VII (dsDNA-RT) virus similar to the virus we are targeting so we expect their model to be similar to our own.

![Simplified diagram of the structure of hepatitis B virus (from Dr. G. Beards on [WikiMedia Commons](http://commons.wikimedia.org/wiki/File:HBV.png))]( http://upload.wikimedia.org/wikipedia/commons/7/78/HBV.png)

The HepB core particle consists of the viral genome (partially double stranded DNA - pdsDNA) which is packaged alongside viral polymerase inside a nucleocapsid (made of “core” protein - see the green hexagon in the image above). The core particle is itself packaged inside a capsid made of surface protein (the thick blue circle in the image above).

Upon infection, the viral polymerase fills gaps in the pdsDNA to form cccDNA (complete closed circular DNA). The cccDNA is then transcribed to produce 3.5kb pregenomic RNA as well as 2.4kb mRNA. The 3.5kb RNA is translated to make more viral polymerase and core protein. In order to make more core particles, the viral polymerase binds to the 3.5kb RNA to form a pregenome-polymerase complex. This complex is then coated by core protein and the pregenome is reverse transcribed to form a new core particle. The 2.4kb mRNA produces surface protein which then envelopes the core particle to make a complete viral particle.

This model is written as a system of ODEs:
[	eq’n (1) from Nakabayashi	]

Where x = [ core particle ], y = [ cccDNA ], R_g = [ 3.5kb RNA ], c = [ core protein ], p = [ polymerase ], z = [ pregenome-polymerase complex ], R_s = [ 2.4kb mRNA ], s = [ surface protein ], and v = [ virion ].

The viral assembly dynamics are remarkably similar to CaMV assembly! They are similar in that they both have a dsDNA genome which is transcribed to pregenomic RNA (3.5kb RNA vs 35S RNA) and separate mRNA molecules produced (2.4kb mRNA vs 19S RNA) to aid in assembly. They both code for reverse transcriptase (viral polymerase vs P5) and surface protein which are used to produce new dsDNA and package particles respectively.

The primary differences are that the dsDNA in HBV must be processed to produce cccDNA, HBV has a core particle, and P6 is used as an activator of the other genes in CaMV. However, these differences may easily be accounted for to produce a model similar to Nakabayashi and Sasaki’s HepB model.

#### Subsection: Summary of Relevant Models

**Table comparing all similar models**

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