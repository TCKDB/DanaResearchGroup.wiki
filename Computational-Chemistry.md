# _Computational Chemistry_
***
## _Index_
* 1 Introduction
* 2 Job types
* 2.1. 2D representation of a molecule
* 2.2. 3D Conformers
* 2.3. Geometry optimization
* 2.4. Frequencies calculation
* 2.5. Considering additional conformations
* 2.5.1. The multi-structure approach (MS)
* 2.5.2. The rotor scans approach
* 2.6. Single-point energy calculation
* 2.7. Transition state searches
* 2.8. Internal redundant coordinates (IRC)
* 3 Levels of theory
* 3.1. Methods
* 3.1.1. Molecular dynamics (MD)
* 3.1.2. Semi-empirical
* 3.1.3. Hartree-Fock
* 3.1.4. DFT
* 3.1.5. Wave function
* 3.1.5.1. Configuration Interaction (CI)
* 3.1.5.2. Coupled Cluster (CC)CCSD(T) and DLPNO-CCSD(T)
* 3.1.5.3.  Multi-reference
* 3.2. Basis sets
***
 
### _1.	 Introduction_

Computational chemistry is a branch of chemistry that uses computer simulation to assist in solving chemical problems. It uses methods of theoretical chemistry, incorporated into efficient computer programs, to calculate the structures and properties of molecules and solids. While computational results normally complement the information obtained by chemical experiments it can, in some cases, predict hitherto unobserved chemical phenomena. It is widely used in the design of new drugs and materials.

The methods used cover both static and dynamic situations. In all cases, the computer time and other resources (such as memory and disk space) increase rapidly with the size of the system being studied. That system can be one molecule, a group of molecules, or a solid. Computational chemistry methods range from very approximate to highly accurate; the latter are usually feasible for small systems.

### _2. Job types_
### _2.1. 2D representation of a molecule_
### _2.2. 3D Conformers_
### _2.3. Geometry optimization_
### _2.4. Frequencies calculation_
### _2.5. Considering additional conformations_
### _2.5.1. The multi-structure approach (MS)_
### _2.5.2. The rotor scans approach_
### _2.6. Single-point energy calculation_
### _2.7. Transition state searches_
### _2.8. Internal redundant coordinates (IRC)_
### _3. Levels of theory_
### _3.1. Methods_
### _3.1.1. Molecular dynamics (MD)_

The molecular structures, properties and energies of a molecule are better understood through the use of the “mechanical” molecular model. This model involves the development of a simple molecular mechanics energy equation representing the sum of various energy interaction terms comprised of bonds, angles, torsions of bonded, as well as, nonbonded atoms. Referred to as “force fields”, the model serves as a simple “descriptor” for vibrations in molecules. 



### _3.1.2. Semi-empirical_
### _3.1.3. Hartree-Fock_
### _3.1.4. Density Functional Theory (DFT)_
### _3.1.5. Wave function_
### _3.1.5.1. Configuration Interaction (CI)_
### _3.1.5.2. Coupled Cluster (CC)CCSD(T) and DLPNO-CCSD(T)_

To compute thermodynamic data of species and reaction rate coefficients, we’ll need to perform many types of computations; finding the correct 3D conformation of the molecule, geometry optimization, frequency calculations, various scans, and single-point energy calculations. All automated by ARC. 

Each of these computations has its own nuances and challenges. For now, let’s just focus on the single-point energy calculation. This calculation takes an arrangement of atoms in a 3D space (a molecule) and calculates its relative energy. There are many methods for conducting this computation. One is Molecular Dynamics _(Section 3.1.1.)_ and Semi-Empirical _(Section 3.1.2.)_ approaches. 

A more advanced method is Density Functional Theory (DFT) _(Section 3.1.4.)_. Which is a pure “ab initio” (from first principles) approaches. They use quantum mechanics theories and compute energies based on the electron density of a many-electron body (a molecule). There are many DFT methods. More accurate than DFT are “wave function” methods _(Section 3.1.5.)_. Two common wave functions are Configuration-Interaction (CI) _(Section 3.1.5.1)_ and Couple-Cluster (CC). 

The CC method tries to compute the electron correlation energy by exciting some of the electrons and calculating the resulting energy. If the user asks to only excite electrons one by one (called Singlets), then the method is abbreviated CCS. If the user asks to also excite pairs of electrons (called Doubles), then the method is abbreviated CCSD. If the user asks to also excite triplets of electrons, then the method is abbreviated CCSDT.
 
Now we have a problem of scalability. The advanced methods scale poorly with the system size (they become incredibly “expensive” in terms of the time it takes to solve the system and run the computation). For example, CCSD scales approximately as N6 (where N is the number of electrons), and CCSDT scales as N8. This makes CCSDT impractical for all but the very small molecules (you can do methane, but not hexane). So there are several approximations made in literature. The first is to estimate the effect of the triplets perturbation, and the resulting method is called CCSD(T), T in parentheses to show that it’s estimated. This method works well, especially since the assumptions cause a favorable “cancellation of errors”, and the results scales a bit better (N7) and is relatively accurate. The CCSD(T) method is widely used, and many call it “the gold standard of computational chemistry”. We can use it for small or medium systems. But for large systems it is impractical to use CCSD(T). 

Another assumption called Pair Natural Orbitals (PNO) comes into play, where selected pairs of electronic orbitals are used instead of all electrons together. A more developed method is called domain based local pair-natural orbital (or DLPNO), and we’ll therefore use DLPNO-CCSD(T) to calculate energies. DLPNO-CCSD(T) magically scales almost linearly with the system size (see Figure below). So we can use it on very large molecules and expect to get reasonably accurate energies.

![The scaling behavior of DLPNO-CCSD(T) and DLPNO-CCSD(T0) for linear alkane chains with def2-TZVP basis set. The timings for the (T)/(T0) steps and the overall DLPNO-CCSD(T)/(T0) calculations are plotted separately.](https://aip.scitation.org/na101/home/literatum/publisher/aip/journals/content/jcp/2018/jcp.2018.148.issue-1/1.5011798/20180104/images/large/1.5011798.figures.online.f2.jpeg)

_The scaling behavior of DLPNO-CCSD(T) and DLPNO-CCSD(T0) for linear alkane chains with def2-TZVP basis set. The timings for the (T)/(T0) steps and the overall DLPNO-CCSD(T)/(T0) calculations are plotted separately."https://aip.scitation.org/doi/full/10.1063/1.5011798"_

### _3.1.5.3.  Multi-reference_
### _3.2. Basis sets_