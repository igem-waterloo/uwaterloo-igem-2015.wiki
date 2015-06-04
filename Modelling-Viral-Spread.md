*things to fix*
* Use (lastname year) citations, easier to follow and edit later. We can ultimately switch to ordinal
* Wall of text! Break up with subheadings, use bolded text to highlight important sections, use bullets where appropriate

Most of the existing work on infection spread has focused on the cellular and population levels, leaving the middle ground of within-host spread relatively unexplored. However, the mechanisms discussed above, of both short- and long-range viral transport discussed above provide a basis for understanding, which has been mathematized by several papers from Santiago Elena’s lab. 

Rodrigo and colleagues in [1] explicitly consider these components, and in particular the relation between local cell-to-cell spread and systemic spread through the vascular system. In this model, the infection expands radially from the primary infection site, becoming systemic once it reaches the vasculature (and after an additional latency period for vascular movement). The area of local spread required before reaching the vascular system follows a normal distribution, which yields variable times to systemic infection. This model also incorporates multiple sites of initial infection, which operate independently. The crucial virus-dependent parameters influencing time to systemic infection are the two latency periods (for the initial infected cell and for vascular transport) and the diffusion rate for cell-to-cell viral infection. These models were validated by experimental trials with two variants (low and high diffusion constants) of Turnip Mosaic Virus in _nicotiana benthamiana_. Their parameters cannot directly translate to _adabidopsis_, but it is a useful framework for predicting variable times to systemic infection.

In [2], Tromas and colleagues take a different theoretical model: individual leaves are considered as metapopulation units of a susceptible-infectious model. Beyond the need to find different transmission parameters for each leaf, there are a few modifications to the standard SI model: a spatial aggregation parameter (accounting for the fact that plant cells are not subject to random mixing) and transmission from leaves further down the phloem.  The real strength of this work, however, is in the application of flow cytometry to measure the viral load of large numbers of plant cells, tracking over both time and space (although only at the scale of leaves). These experiments used Tobacco Etch Virus in _nicotiana tabacum_, and measured 50 000 cells per leaf for each sample, with 5 replicates. This allowed for the measurement of important parameters, such as the viral multiplicity of infection (which we know to be higher for CaMV [3]) and the cellular contagion rate – the number of secondary infections per infected cell per day. This highly informative parameter, which describes the dynamics of the infection over time, was found to be not large in magnitude, decreasing from 1.342 cells/cell/day at 3 days post-infection down to 0.196 7 days post-infection. These low values may, however, be characteristic of plant RNA viruses [2]. 

These two different modeling approaches both tackle the difficult issue of within-host virus spread. They are quite different, since each focuses on a different unit of spatial analysis. Neither incorporates mechanistic modeling of plant defenses – the first model only investigates up to the point of systemic infection (and includes no variable defenses against local spread), while the second model incorporates defense only indirectly via reductions in the cellular contagion rate (which could also be due to exhaustion of susceptibles, changing viral strategies, or other factors).  We will have to pick our unit of spatial analysis based on the measurements we can take and the research questions we wish to pursue. It might be interesting to incorporate modeling of the plant adaptive immune response into the viral spread model – beyond simply being useful, this could be new research. 


1.	Rodrigo, G., Zwart, M. P. & Elena, S. F. Onset of virus systemic infection in plants is determined by speed of cell-to-cell movement and number of primary infection foci. J. R. Soc. Interface 11, (2014).	

2.	Tromas, N., Zwart, M. P., Lafforgue, G. & Elena, S. F. Within-Host Spatiotemporal Dynamics of Plant Virus Infection at the Cellular Level. PLoS Genetics 10, (2014).

3.	Gutiérrez, S. et al. Dynamics of the Multiplicity of Cellular Infection in a Plant Virus. PLoS Pathogens 6, e1001113 (2010).



### Differences compared to CaMV and _arabidopsis_

(This section is more a compilation of rough notes, but it's important to track these differences. These quotes are all direct from [2] of 'Existing Models')

“Moreover, this array of plant immune mechanisms probably contributes to the relatively low between-host variation typically found in experimental settings [1]”.

“For Cauliflower mosaic virus (CaMV), MOI was reported to vary from 2 to 13 over time, and most cells were infected [3 in 'Existing Models']. Furthermore, for CaMV virion concentrations in vascular tissue are correlated to MOI [2]”

“On the other hand, in a similar model-selection-based analysis for TMV and CaMV MOI, two viruses that also move by cell-to-cell movement, spatial aggregation only marginally improved model fit for both datasets [3].”

4.	Zwart MP, Daròs JA, Elena SF. 2012 Effects of potyvirus effective population size in inoculated leaves on viral accumulation and the onset of symptoms. J. Virol. 86, 9737–9747. (doi:10.1128/JVI.00909-12)

5.	Gutierrez S, Yvon M, Pirolles E, Garzo E, Fereres A, et al. (2012) Circulating virus load determines the size of bottlenecks in viral populations progressing within a host. PLoS Pathog 8: e1003009.

6.	Zwart MP, Tromas N, Elena SF (2013) Model-selection-based approach for calculating cellular multiplicity of infection during virus colonization of multicellular hosts. PLoS ONE 8: e64657. 


[Home](https://github.com/igem-waterloo/uwaterloo-igem-2015/wiki) 