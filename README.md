# Surface-accessible attachment sites for xylanase immobilization

## Question
Which surface Lys, Asp and Glu residues on a GH11 xylanase are exposed
and far from the active site, making them reasonable candidates for
covalent attachment to nanoparticles?

## Motivation
In my B.Tech thesis I immobilized xylanase on Fe₃O₄ nanoparticles for the hydrolysis of lignocellulosic biomass and compared three preparations: glutaraldehyde-activated nanoparticles, non-activated nanoparticles, and free xylanase. The glutaraldehyde-activated preparation showed the most stable activity across temperature and pH ranges and the best reusability. 

Glutaraldehyde couples enzymes to the support mainly through primary amines (lysine side chains and the N-terminus), so the choice of attachment residue could affect how much activity is retained. This project uses a crystal structure of a GH11 xylanase (PDB 1XNB, used as a model enzyme) to identify surface lysine, aspartate and glutamate residues that are exposed and far from the catalytic site, as a structural way to consider where attachment is least likely to block catalysis.

## Method
- Structure: PDB 1XNB, chain A, waters and ligands removed
- Solvent accessibility: Shrake-Rupley (Biopython), probe radius 1.4 Å
- Relative SASA = SASA / theoretical maximum per residue type
- Candidate = relative SASA >= 0.30 and reactive atom >= 15 Å from the
  catalytic carboxyls (Glu78, Glu172)

## Results
Of 12 Lys/Asp/Glu residues analysed in 1XNB (chain A, catalytic Glu78 and Glu172 excluded), 6 met both criteria (relative SASA ≥ 0.30 and reactive atom ≥ 15 Å from the catalytic carboxyl carbons): four lysines (K95, K99, K135, K154) and two aspartates (D4, D121). Lys99 and Lys154 were the most favourable amine sites, being both well exposed and 20-24 Å from the active site. Three exposed Asp residues within about 10-12 Å of the catalytic Glu were excluded, which illustrates the risk of carboxyl-directed coupling blocking the active site. The enzyme has only four surface-exposed lysines, which limits the number of available amine coupling sites. 
![Candidate Attachment Sites](download.png).
| Residue | Chemistry | Rel. SASA | Distance (Å) | Note |
|---|---|---|---|---|
| Lys99 | Amine | 0.54 | 24.2 | Strongest candidate |
| Lys154 | Amine | 0.47 | 20.3 | Strong |
| Asp4 | Carboxyl | 0.50 | 20.0 | Strong |
| Lys95 | Amine | 0.34 | 17.6 | Borderline exposure |
| Lys135 | Amine | 0.40 | 15.3 | Borderline distance |
| Asp121 | Carboxyl | 0.70 | 15.7 | Borderline distance |

The structure shows four surface-exposed lysines far from the active site (K95, K99, K135, K154), which is consistent with amine-directed coupling being able to preserve activity. This is a hypothesis from a static structure of a model enzyme and was not tested against my thesis data.

## Limitations
- Static crystal structure; no flexibility or protonation states
- No nanoparticle size, curvature or surface chemistry modelled
- Thresholds are heuristic, not optimized
- Not validated against experimental activity retention



## Files
notebook, immobilization_candidates.csv, candidate attachment sites figure
