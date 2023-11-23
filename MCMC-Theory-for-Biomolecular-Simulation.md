# Markov chain Monte Carlo (MCMC) Theory for Biomolecular Simulation

This page gives an overview of the relevant theoretical framework behind Markov chain Monte Carlo (MCMC) biomolecular simulations.

## Probability density

The fundamental goal of this package is the study of properties that depend on equilibrium probability densities of interest, $\pi(x)$:

$$ \pi(x; \theta) \equiv Z(\theta)^{-1} q(x; \theta) \propto e^{-u(x; \theta)} $$
