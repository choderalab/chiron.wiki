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

We will need ways to use the molecular topology description to “condition” the potential energy and disfavor or eliminate chemical species that don’t match the desired constraints on molecular topology. 
We will need a way to compose arbitrary potentials with topologies to condition them and produce useful potentials we can sample, or distributions we can sample / generate conformations from.



### Markov Chain Monte Carlo framework

Sampling in molecular simulation can be considered a form of Markov chain Monte Carlo (MCMC), where we aim to sample from a conditional or joint distribution with MCMC moves that preserve this density.
MCMC move classes can be combined into sequential passes through different move types (as in Gibbs sampling) or randomly selected. Parameters can also be hyper tuned or tuned on the fly (provided caution is exercised to make sure the influence of this becomes asymptotically small). 
Even the MCMC move types used to efficiently sample can be autotuned to identify the move classes that most efficiently cause mixing for the problem at hand.

While we must include at least one class of MCMC move that uniquely supports the density of interest, there is wide latitude in defining other classes of MCMC moves. We aim to provide infrastructure to make it easy to implement new instances of different classes to try new ideas. These MCMC moves should all be easily composable by using the same objects to describe the joint sampler and thermodynamic states.

Sampling in molecular simulation can be considered a form of Markov chain Monte Carlo (MCMC), where we aim to sample from a conditional or joint distribution of some parameters with MCMC moves that preserve this density. MCMC move classes can be combined into sequential passes through different move types (as in Gibbs sampling) or randomly selected. Parameters can also be hyper tuned or tuned on the fly (provided caution is exercised to make sure the influence of this becomes asymptotically small). Even the MCMC move types used to efficiently sample can be autotuned to identify the move classes that most efficiently cause mixing for the problem at hand. 

While we must include at least one class of MCMC move that uniquely supports the density of interest, there is wide latitude in defining other classes of MCMC moves. We aim to provide infrastructure to make it easy to implement new instances of different classes to try new ideas. These MCMC moves should all be easily composable by using the same objects to describe the joint sampler and thermodynamic states.

Some examples of MCMC move classes:

- Molecular dynamics like moves that update positions for all particles $x$ using a Langevin like integrator with all other thermodynamic parameters fixed
- Monte Carlo barostats that scales atoms or molecules to sample the volume (and scaled positions) with all other thermodynamic parameters fixed
- [[Local dynamics resampling trick](https://arxiv.org/abs/2305.05475)](https://arxiv.org/abs/2305.05475), which focused on only simulating particles around a given molecule of interest (eg a ligand) and does not need to compute all interactions every timestep, saving a potentially large amount of computational effort
- GCMC water insertion/deletion, where a water molecule is inserted or deleted and accepted / rejected with respect to a chemical potential
- Tautomer sampling, where protons are relocated to other sites with a Monte Carlo move.
- Constant pH proton sampling, where protons are added/removed with respect to a chemical potential calibrated via the pH
- NCMC counterion insertion/deletion, where ion pairs are inserted/deleted with nonequilibrium candidate Monte Carlo with respect to a calibration potential

### System and State descriptions

We will implement objects that describe the simulation **System** and instantaneous sampled **State** that allows us to flexibility define joint distribution of interest and slice various ways to update state with modular Gibbs samplers. 

We want to specify a joint distribution over both traditional dynamic variables (atomic positions, box vectors, variable particle numbers) and traditional thermodynamic states (potential, external fields, temperature, pressure, chemical potentials of various components, alchemical states, biases over many molecules, etc), embedded in an expanded ensemble framework.
The probability of any given state can be written as

$$
p(\vec{x}, k) \propto exp(-\beta_k U_k + g_k)
$$

where $g_k$ is a weight factor corresponding to the $k$th state. If all states $k$ are sampled uniformly $g_k$ is equal to the free energy.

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

This can be "sliced" into conditional distributions in different ways so that we can “plug in” various MCMC samplers to sample from conditional distributions. For example, we may want to sample 
x, V ~ p(x, V | N, p, T, µ, λ, g)
N ~ p(N | x, V, p, T, µ, λ, g)
etc.

 
