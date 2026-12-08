# Lysozyme in Water 
## A simulation system containing a protein (lysozyme) in a box of water, with ions.
Protein PDB Code: 1AKI  
Force Field: charmm36-feb2026_cgenff-5.0.ff  
Tools:
- Python 3.12.16
- GROMACS version:     2026.4

### Step One: Prepare the Topology
**Striping out the crystal waters**
> grep "HOH" 1AKI.pdb > 1AKI_clean.pdb

Output: 1AKI_clean.pdb

**Topology generation** *Module: pdb2gmx*
> gmx pdb2gmx -f 1AKI_clean.pdb -o 1AKI_processed.gro -water tip3p

Output: 1AKI_processed.gro, topol.top, and posre.itp

### Step Two: Examine the Topology

