# Lysozyme in Water 
## A simulation system containing a protein (lysozyme) in a box of water, with ions.
Protein PDB Code: 1AKI  
Force Field: charmm36-feb2026_cgenff-5.0.ff  
Tools:
- Python 3.12.16
- GROMACS version:     2026.4
- Xmgrace

### Step One: Prepare the Topology
**Striping out the crystal waters**
> grep "HOH" 1AKI.pdb > 1AKI_clean.pdb  

Output: 1AKI_clean.pdb

**Topology generation** *Module: pdb2gmx*
> gmx pdb2gmx -f 1AKI_clean.pdb -o 1AKI_processed.gro -water tip3p  

Output: 1AKI_processed.gro, topol.top, and posre.itp

### Step Two: Examine the Topology
### Step Three: Defining the Unit Cell & Adding Solvent
**Define the box dimensions** *Module: editconf*
> gmx editconf -f 1AKI_processed.gro -o 1AKI_newbox.gro -c -d 1.2 -bt cubic  

Output: 1AKI_newbox.gro  
**Filling the box with water** *Module: solvate (genbox)*  
> gmx solvate -cp 1AKI_newbox.gro -cs spc216.gro -o 1AKI_solv.gro -p topol.top  

Output: 1AKI_solv.gro, topol.top (updated), #topol.top.1# (backup topol.top)  
### Step Four: Adding Ions
**Produce .tpr file** *Module: grompp*
> gmx grompp -f inputs/ions.mdp -c 1AKI_solv.gro -p topol.top -o ions.tpr  

Output: ions.tpr, mdout.mdp, topol.top (updated)  

**Embedding ions** *Module: genion*
> gmx genion -s ions.tpr -o 1AKI_solv_ions.gro -p topol.top -pname NA -nname CL -neutral  

Output: 1AKI_solv_ions, topol.top (updated), #topol.top.2# (backup topol.top)

### Step Five: Energy Minimization
**Assembling the binary input** *Module: grompp*
> gmx grompp -f inputs/minim.mdp -c 1AKI_solv_ions.gro -p topol.top -o em.tpr  

Output: em.tpr, mdout.mdp (updated)

**Energy Minimization MD Run** *Module: mdrun*
> gmx mdrun -v -deffnm em  

Output: em.log, em.edr, em.trr, em.gro 

**Energy Analysis of em.edr File** *Module: energy*
> gmx energy -f em.edr -o potential.xvg  

Output: potential.xvg  

**Analyzing potential.xvg** *Tool: xmgrace*
> xmgrace potential.xvg  

### Step Six: Equilibration
**Phase-1: NVT ensemble**
**Preparing the binary input file for the NVT** *Module: grompp*
> gmx grompp -f inputs/nvt.mdp -c em.gro -r em.gro -p topol.top -o nvt.tpr  

Output: nvt.tpr (updated), mdout.mdp (updated)  

**NVT molecular dynamics equilibration simulation using nvt.tpr** *Module: mdrun*
> gmx mdrun -deffnm nvt  

Output: nvt.log, nvt.edr, nvt.gro, nvt.cpt, nvt.trr  

**Analyzing Temparature Progressiom** *Module: energy*
> gmx energy -f nvt.edr -o temperature.xvg

Output: temperature.xvg
