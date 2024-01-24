This document describes the key components of and ideas behind **chiron**.

## Theory

Sampling in molecular simulation can be considered a form of Markov chain Monte Carlo (MCMC), where the goal is to sample from a conditional or joint distribution with MCMC moves that preserve this density.
The joint distribution is defined over dynamic variables (atomic positions, box vectors, variable particle numbers) and thermodynamic states (potential, temperature, pressure, chemical potentials of various components, and alchemical states) embedded in an expanded ensemble framework.
An example of a conditional distribution that can be targeted from this joint distribution is e.g. the Boltzmann distribution in the `NpT` ensemble, i.e. $(x, V) \propto p(x, V | N, p, T, µ, λ, g)$.

This is reflected in the implementation of the `MCMCSampler`, which chains different `MCMoves` and propagates the Markov chain. The probability density it is sampling from is defined by the `ThermodynamicState` object, and the current state of the chain is saved in the `SamplerState`.  

Some examples of MCMC move classes that can be combined:

- Molecular dynamics like moves that update positions for all particles $x$ using a Langevin-like integrator with all other thermodynamic parameters fixed
- Monte Carlo barostats that scale atoms or molecules to sample the volume (and scaled positions) with all other thermodynamic parameters fixed
- [[Local dynamics resampling trick](https://arxiv.org/abs/2305.05475)](https://arxiv.org/abs/2305.05475), which focused on only simulating particles around a given molecule of interest (eg, a ligand) and does not need to compute all interactions every timestep, saving a potentially large amount of computational effort
- GCMC water insertion/deletion, where a water molecule is inserted or deleted and accepted/rejected with respect to a chemical potential
- Tautomer sampling, where protons are relocated to other sites with a Monte Carlo move.
- Constant pH proton sampling, where protons are added/removed with respect to a chemical potential calibrated via the pH
- NCMC counterion insertion/deletion, where ion pairs are inserted/deleted with nonequilibrium candidate Monte Carlo with respect to a calibration potential

The probability of any given state can be written as

$$
p(\vec{x}, k) \propto exp(-\beta_k U_k + g_k)
$$

where $g_k$ is a weight factor corresponding to the $k$th state. If all states $k$ are sampled uniformly, $g_k$ is equal to the free energy.

We can formulate joint distributions $p(\vec{x}, \Lambda)$ for
- dynamic variables, $X = { x, V, N }$, represented in the `SamplerState` class:
  - x : instantaneous configuration
  - V : box volume / geometry
  - n : protonation states, number of counterion pairs, etc
- thermodynamic state parameters, $\Theta = { p, T, \mu, \lambda, g }$ , represented in the `ThermodynamicState` class
  - p : pressure
  - T : temperature
  - $\mu$ : chemical potential
  - $\lambda$ : alchemical parameter
  - g : bias for chemical states
  - N : number of atoms

 
