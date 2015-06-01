### Using CRISPR to target viruses = creates indels

* HepB Paper, Dong et al., Seeger & Sohn
* Paper demonstrating that messing w/ P6 can slow viral spread (Love et al.)

### NHEJ Models / why NHEJ is source of 

* Time dynamics (i.e Ku80)
* Existing models

## Cas9 dynamics 

Include:
* Searches for PAM sites, then binds guide (Sternberg et al.)
* Binding to sequences that are somewhat off-target (http://crispr.mit.edu/about)
* Cas9 protein stays bound after cutting to transcript

### Proposed Model Overview

* **OUTPUT** = valid genomic transcripts created over time (include valid in terms of which genes)
* Start with a viral genome with all proteins functional. By putting the viral through 
* Hand off abundance of functional mRNA transcripts. Could either hand off **average** effects of CRISPR (time it takes for genome to lose functionality) or can actually simulate both at the same time with fun stochasticity

Some assumptions/notes:
* Plant cell in steady-state w.r.t. Cas9 and sgRNA and Ku80 pathway members, so assume all relevant concentrations (except of genomic transcripts) are fixed
* Viral genomes are not in steady-state, may need to look at them discreetly
* Given steady state, there is some probability that Cas9-sgRNA complex will cut the target. Need to consider whether changes to the target (i.e. natural mutations over time, mutations caused by previous cuts/joins)
* Should check off-targeting on the viral genome. Off-targeting on plant genome is insignificant enough that we don't need to consider losing Cas9 to binding off-target DNA in the plant. However, may need to consider off-targeting in less deadly areas of viral genome.
* Following a cut: how long to repair? Does deletion occur? Repair = indel histogram, on a particular timescale
* Continuous process -> poisson distribution