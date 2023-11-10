## Design, modularity and stepwise implementation

We aim to design an API that offers robust and composable abstractions, clear modularity mirroring these abstractions, and requires a minimal initial framework to start implementing helpful functionality. 
Our design aims to enable rapid implementation of the initial core infrastructure and amortize the cost of implementing features we want to build over time in a stepwise process without significantly modifying the rest of the code. 
Ideally, this would allow multiple researchers to work on different features (or research projects) completely independently and enable these features to be combined straightforwardly when pulled into the main branch. 

## Molecular Simulations

### Molecular Topology

The molecular topology is able to describe the following molecular systems:
* molecules with defined and fluctuating protonation/tautomeric states
* covalent binding events between molecules
* alchemical mixture of molecules, expended ensemble representation of molecules

and implements the following features
* changes in the number of atoms
* Multiple positions per atom

Since there are no bonds and residue information, we will restrain the corresponding bonds if we want to avoid topology changes.
We will use substructure matching to distance-based bond inference to do that efficiently.


