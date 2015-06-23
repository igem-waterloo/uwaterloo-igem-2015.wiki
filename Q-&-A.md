## Open Questions

These are our lingering questions that we are hoping to get everyone's input on.

### Viral Spread

#### How exactly does CaMV get out of the cell and into another?
* Microtubule growth (CAUSED by CaMV?), plasmodesmata (how all plant cells share information), lysis?, cellular highway/leaf vasculature entry
* How from one part of the plant to another -> i.e. not cell-cell but in e.g. xylem & phloem

* Does it secrete or lyse? CaMV just secretes, no lysis, according to page 25 of [this dissertation](https://etd.ohiolink.edu/!etd.send_file?accession=toledo1393863253&disposition=inline).

_Partial answer: I got most of my understanding from Carrington et al. 1996. Tromas et al. 2014 also has a bit, with the upward-directed viral movement in the vasculature, but I haven't read their reference._

_Apparently inclusion bodies prevent release of lots of viral particles until an aphid starts feeding, P2 helps with this in the electron-dense inclusion bodies_

#### What signs of infection do we measure? What possible results can we see from the viral tests?
* Just wilting? Of leaves or whole plants? -> does wilting indicate systemic infection, or just local?
* **How long after infection until we see symptoms?**

### Viral Assembly

#### What role to do inclusion bodies play in viral replication?
* What are the relevant functions and which can we disregard? What is the process of entering the inclusion body and of leaving the cell? Is there just one electron-lucent (viral factory) inclusion body per cell?
* How does each CaMV protein interact with the inclusion bodies?

#### How are genomes sent either to capsids or back to nucleus from inclusion bodies?
* Is there a decision-making process? Are there other double-stranded phases that we can target?

#### What are the cellular limitations on viral assembly?
* Relevant state variables

### Tridimensional Task Force

#### What are the domains (specific residues) of Cas9 that are involved with 1) PAM binding and 2) gRNA binding? How do they differ across different Cas9s?

#### What are the steps of initiation of R-loop unwinding of DNA?
* i.e. between PAM site recognition and testing R-loop matching

### CRISPR/Cas9 Group

#### What are the dynamics of indels being caused?
* Are there left and right indels- do you have to account for which side of the PAM indels happen on?
* Can you have insertion and deletion at the same event? Does it usually go insertion first, then deletion?

#### If Cas9 binds a matching target, what is the probability of cleavage? 
* Once bound to a matching target, is there always a cut?
* Can we express off-targeting as just a change in the binding probability, or do we have to account for frameshifts off-target?

#### If the genome target has been changed with an insertion or deletion, how does that affect probability of binding?
* For example, can the gRNA just bend around a few nucleotides of indel?


### Relevant for many folks

#### What plant defenses do we need to take into account for this model?
* Apoptosis, RNAi, pore closing –> are they equally important? How does signal transduction (Yang et al. 1997; Klessig et al. 2000) come into it? 
* Clarify where in the network we think plant defences play a role
* How does RNAi play a role? Is it the most important?
* Can we black box apoptosis (hypersensitive reponse) with an input/output response? e.g. forward lookup on Yang et al.?

## Answered Questions

#### How do cells change state? Is there an immune state?

Paraphrased from Conrath, Uwe. “Systemic Acquired Resistance.” Plant Signaling & Behavior 1.4 (2006): 179–184. [PubMed](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2634024/):

>> Systemic Acquired Resistance (SAR) refers to how a plant develops an enhanced resistance to further pathogen attacks after an initial one. It is known that a graft of an infected leaf can lead to SAR in the roots of a plant, so there is some long-distance signal for SAR, but its identity is unknown. Some results suggest it is Salicylic Acid (SA) is the long-distance signal, some suggest lipid signalling is involved. Bursts of H2O2 and "micro Hypersensitive Reponse" lesions seem to show the process of acquiring resistance. But yeah, there's no one established signal.

>> SAR is an immune state in that it "primes" the plants against further infection by having defence genes be activated either faster or stronger. The biochemistry of this is still unclear, but SA is clearly an important signal- it seems like low doses of it set up  genes for activation and higher doses actually activate defence genes. The gene *npr1* and a MAP kinase seem important for priming also.

>> In terms of seeing whether cells are in an immune state, it seems like low levels of SA are *potentially* indicative of it, but it also appears that not all cells in a particular area of the plant have SAR. There are not discrete states of immune/resistant but it also doesn't vary continuously- you can definitely state that some cells are not in an SAR state.

A **systemic infection** is just one in which the virus is no longer just locally spreading by cell-to-cell movement, but has accessed the vascular tissue (usually the phloem) and been transported across larger areas (Rodrigo et al., 2014).