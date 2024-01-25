This document describes the key components of and ideas behind **chiron**.

## Sampling and thermodynamic states

Sampling in molecular simulation can be considered a form of Markov chain Monte Carlo (MCMC), where the goal is to sample from a conditional or joint distribution with MCMC moves that preserve this density.
The joint distribution is defined over dynamic variables (atomic positions, box vectors, variable particle numbers) and thermodynamic states (potential, temperature, pressure, chemical potentials of various components, and alchemical states) embedded in an expanded ensemble framework.
An example of a conditional distribution that can be targeted from this joint distribution is, e.g., the Boltzmann distribution in the `NpT` ensemble, i.e., $(x, V) \propto p(x, V | N, p, T, µ, λ, g)$.

## MCMC moves
This is reflected in the current implementation of the `MCMCSampler`, which chains different `MCMCMoves` and propagates the markov chain based on a given MCMC schedule. The probability density that is target is defined in the `ThermodynamicState` object, and the current state of the chain is saved in the fields of the `SamplerState`, which contains the current sample `x0` and the `current_seed` (which specifies its position in the pseudo-random number stream) as necessary fields (optional fields include `v0` as the velocities and `box_vectors` for periodic systems).

Initially, we are supporting metropolized and non-metropolized MCMC moves. 
An example of a non-metropolized MCMC move is Langevin dynamics; an example of a metropolized MCMC move is a Monte-Carlo displacement move that is accepted/rejected based on the log acceptance probability.
The MCMC moves that are currently implemented are:

- Molecular dynamics moves that update positions for all particles $x$ using a Langevin-like integrator with all other thermodynamic parameters fixed
- Monte-Carlo barostats that scale molecules to sample the volume (and scaled positions) with all other thermodynamic parameters fixed
- Monte-Carlo displacement moves that update positions for all particles $x$ using a random displacement

To provide the right level of abstraction, we implement a base class `MCMCMove`, which is inherited both by `MetropolizedMCMCMove` and `NonMetropolizedMCMCMove` and implements an abstract `_apply` method, that each MCMCMove needs to overwrite and which is called by the `MCMCSampler` (consuming both a `ThermodynamicState` and `SamplerState`). 
Each subclassed `MetropolizedMCMCMove` needs to provide a `_propose` method (which is called by the `_apply` method). `_propose` implements (1) a `_propose_new_state` method proposing a new state $$x_{new} = p(x_{new} | x_{old})$$ given $x_{old}$ and a proposal distribution $p$ and (2) calculates the log acceptance probability $\alpha$. `_propose()` returns the log acceptance probability and $x_{new}$, which are then passed to the `_accept_reject` method.
`_accept_reject` uses the Metropolis-Hasting criteria to either accept or reject $x_{new}$.

## Reporter

`chiron` hides much of the complexity of reporting behind the scenes. 
A single reporter implementation generically writes properties to a `hdf5` log file and positions to a `xtc` file. Every MCMCMove creates its reporter and writes coordinates and log files in the directory defined in the `BaseReporter` class. This is for debugging purposes, not production. 
A reporter is attached to the `MultistateSampler` (explained below), which periodically saves the current state of the sampler state and the energy matrix (n_replica, n_state, n_iterations) from predicting free energies.

 
## Multistate sampler and replica mixing

## Optimization protocols

The accuracy of a given free energy method with a low variance free energy estimator relies on the thermodynamic path and sampling of phase space used, as well as a Hamiltonian that can describe the energetics of the system with high accuracy.

