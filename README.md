# Surface-accessible attachment sites for xylanase immobilization

## Question
Which surface Lys, Asp and Glu residues on a GH11 xylanase are exposed
and far from the active site, making them reasonable candidates for
covalent attachment to nanoparticles?

## Motivation
(2-3 sentences linking to your thesis: xylanase immobilized on iron
oxide nanoparticles for lignocellulose hydrolysis.)

## Method
- Structure: PDB 1XNB, chain A, waters and ligands removed
- Solvent accessibility: Shrake-Rupley (Biopython), probe radius 1.4 Å
- Relative SASA = SASA / theoretical maximum per residue type
- Candidate = relative SASA >= 0.30 and reactive atom >= 15 Å from the
  catalytic carboxyls (Glu78, Glu172)

## Results
Of 12 Lys/Asp/Glu residues analysed in 1XNB (chain A, catalytic Glu78 and Glu172 excluded), 6 met both criteria (relative SASA ≥ 0.30 and reactive atom ≥ 15 Å from the catalytic carboxyl carbons): four lysines (K95, K99, K135, K154) and two aspartates (D4, D121). Lys99 and Lys154 were the most favourable amine sites, being both well exposed and 20-24 Å from the active site. Three exposed Asp residues within about 10-12 Å of the catalytic Glu were excluded, which illustrates the risk of carboxyl-directed coupling blocking the active site. The enzyme has only four surface-exposed lysines, which limits the number of available amine coupling sites. 
<img width="686" height="490" alt="download" src="https://github.com/user-attachments/assets/5bf09544-ad97-4cdf-b5fd-049f5018b69b" />

Residue	Chemistry	Rel.SASA	Distance (Å)	Note
Lys99	  Amine	    0.54	    24.2	        Strongest candidate
Lys154	Amine	    0.47	    20.3	        Strong
Asp4	  Carboxyl	0.50	    20.0	        Strong
Lys95	  Amine	    0.34	    17.6          Borderline exposure
Lys135	Amine	    0.40	    15.3	        Borderline distance
Asp121	Carboxyl	0.70	    15.7	        Borderline distance





## Files
notebook, candidates CSV, figure
