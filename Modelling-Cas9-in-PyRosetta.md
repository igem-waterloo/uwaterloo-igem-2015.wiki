#Cas9 Details
Nishimasu et al. (2014) is the best paper to start breaking down the structure of the Cas9 protein and its binding domains. The authors used x-ray crystallography to experimentally determine the structure of the protein, and where it interacted with sgRNA and target DNA. Additionally, they performed several experiment with chimeric Cas9 proteins to determine if the PAM sequences worked independently.

Cas9 is divided into two overall sections; the REC (recognition) lobe and the NUC (nuclease, i.e. DNA cutting) lobe. Our primary concern is with the PI (PAM-interacting) domains, which is responsible for binding the PAM site on the non-complementary (target) strand. PAM site recognition is determined by the specific PI domain of the protein, as swapping PIs from SpCas9 and StCas9 swapped their recognition sequence. In spCas9, it consists of residues 1099-1368, and it found at the C-terminal (i.e. the "end") of the protein. The tertiary structure of the PI domain appears to be novel, and is only found in the Cas9 family. 

Two arginine residues in the PI at position 1333 and 1335 appear to bind directly to the two guanines (Gs) in the PAM site (Anders et al 2014). However, mutating these two amino acids to glutamine does not cause the Cas9 to recognize a NAA, nor does mutating one cause it to recognize an NAG or NGA site, respectively. 

A recent paper by Kleinstiver et al. (2015) showed that Cas9 PAM specificity could be altered using a bacterial cell selection system. Briefly, cell were subjected to a positive selection pressure by adding in a plasmid that would produce a toxin when exposed to a specific media. If the Cas9 mutated to bind a specific PAM site, the cell would survive. Kleinstiver et al. found Cas9 with NGA and NGCG specific PAM sites, which carried mutations at sites 1135, 1335, and 1337. The most common mutations for the NGA PAM were D1135V/Y/N/E (Aspartic acid at position 1135 to valine, tyrosine, asparagine, or glutamic acid), R1335Q (arginine at position 1335 to glutamic acid), and T1337R (threonine at 1337 to arginine). Two mutation in particular were highly specific for NGA, VQR (D1135V) and EQR (D1135E), though EQR was relatively specific for NGAG sequences, while VQR worked well with all NGAN sequences. 

Additionally, Kleinstiver et al. identified a NGCG specific Cas9, referred to as VRER (D1135V/G1218R/R1335E/T1337R). This mutant was isolated while searching for a NGC mutant. Interestingly, this mutant requires the 4 base PAM site in order to function, which the authors suggested is a feature of the T1337R mutation, which would also explain the preference of the EQR mutant for NGAG sequences. 

The Kleinstiver paper also provides significant insight into the residues of the PI domain that are directly involved in PAM site recognition (primarily the extended data figure #2). This figure indicates which residues were mutated in colonies that could survive the positive selection (i.e. that mutated Cas9 to successfully cleave the NGA or NGC target). By reviewing variant and invariant sites in the mutated PI domain, it might be possible to narrow down the number of possible variable sites. 

REC lobe is formed by AAs 60-713. REC1 (94-179 and 308-713) binds primarily to the backbone of the lower stem.

###Cas9 PDB files
**Anders et al (2014) - [Cas9 binding sgRNA and PAM-containing DNA](http://www.pdb.org/pdb/search/structidSearch.do?structureId=4un3)**

Mentioned by Jiang and Doudna (2015) - [Cas9 binding sgRNA and ssDNA](http://www.rcsb.org/pdb/explore.do?structureId=4QYZ)

Nishimasu et al. (2014) - [Cas9 binding sgRNA and ssDNA](http://www.rcsb.org/pdb/explore.do?structureId=4oo8)



#References

***

Anders, Carolin, Ole Niewoehner, Alessia Duerst, and Martin Jinek. 2014. “Structural Basis of PAM-Dependent Target DNA Recognition by the Cas9 Endonuclease.” Nature 513 (7519): 569–73. doi:10.1038/nature13579.

Jiang, Fuguo, and Jennifer A Doudna. 2015. “The Structural Biology of CRISPR-Cas Systems.” Current Opinion in Structural Biology, Folding and binding/Nucleic acids and their protein complexes, 30 (February): 100–111. doi:10.1016/j.sbi.2015.02.002.

Nishimasu, Hiroshi, F. Ann Ran, Patrick D. Hsu, Silvana Konermann, Soraya I. Shehata, Naoshi Dohmae, Ryuichiro Ishitani, Feng Zhang, and Osamu Nureki. 2014. “Crystal Structure of Cas9 in Complex with Guide RNA and Target DNA.” Cell 156 (5): 935–49. doi:10.1016/j.cell.2014.02.001.