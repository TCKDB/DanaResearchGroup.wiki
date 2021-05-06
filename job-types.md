## Conformers

Before we discuss the levels of theory and the computational chemistry methods themselves, let's first consider what types of jobs we need to properly characterize a species or a reaction transition state (TS).

Consider ethanol (CH3CH2OH), a relatively "simple" species. As users, we demand from ARC that our input will be convenient, for example as SMILES (see the entry on 2D molecular representation). The SMILES for ethanol are `CCO`. Since the electronic structure calculations are done on a collection of atoms in 3D space, the first task we need to perform (or ARC automatically does for us) is to understand how our species looks like in 3D. But wait! the problem is that ethanol has several 3D *stable* configurations in space (called "conformers"):

![EtOH confs](https://github.com/TCKDB/DanaResearchGroup/blob/main/grf/EtOH.jpg)

Which of the conformers above is the correct one? How do we define "correct"?
The most apparent difference between these conformers is that the "OH" group is rotating - we call this **internal rotation** and the rotation angle is called a **torsional angle**. In addition to H number 9 moving around, another difference is in the CH3 (methyl) group - see how the indices sometimes change place. They are always in the same order, though. This is another internal rotor, but since its symmetric (a symmetry number of 3), we don't relate to it much when considering conformers.

We should consider that some of the above conformers will have a different potential energies since the forces between the atoms are different (but some will not - can you see which ones?) It's likely that most of the species population will be most of the time in the lowest potential energy state, and once in a while overcome the energetic barrier for internal rotation. So the conformer we care about the most is the lowest energy one. That's definitely not the entire story, since we need to somehow consider the conformers the species is in for less amount of the time. More on that later.

Typically, the first computational chemistry "jobs" we'll need to run are <u>optimizing the 3D geometry of different conformers</u> and <u>computing their respective energies</u>. Below we discuss these job types (refereed to as "opt" and "sp").

## Single-point energy

## 3D Geometry optimization

## Frequencies

## Internal rotor scans

## IRC

## stability









