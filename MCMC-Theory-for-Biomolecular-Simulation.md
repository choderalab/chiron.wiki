# Markov chain Monte Carlo (MCMC) Theory for Biomolecular Simulation

This page gives an overview of the relevant theoretical framework behind Markov chain Monte Carlo (MCMC) for biomolecular simulations.

## Probability density and the reduced potential

The fundamental goal of this package is the study of properties that depend on equilibrium probability densities of interest, $\pi(x ; \theta)$:

$$ \pi(x; \theta) \equiv Z(\theta)^{-1} q(x; \theta) \propto e^{-u(x; \theta)} $$

Here, $x$ denotes all **dynamical variables** in the system (which may include atomic positions, atomic velocities, and box vectors), while $\theta$ denotes the **thermodynamic parameters** that define the equilibrium probability density (which may include temperature, potential energy function, pressure, chemical potentials for different components, external fields, and so on).

$\pi(x; \theta)$ denotes the **equilibrium probability density** of the dynamical variables $x$ induced by the thermodynamic parameters $\theta$.

$q(x; \theta)$ denotes the **unnormalized probability density**. It is strictly positive ($q(x; \theta) > 0$) for the domain on which we model $x$, and this domain is the same for all thermodynamic parameters $\theta$. (If this is not the case, the statistical mechanics of reweighting becomes more complex.)

$Z(\theta)$ is the **normalizing constant** (or **partition function**) for thermodynamic parameters $\theta$.

$u(x; \theta)$ is the **reduced potential**, and has a general form that allows it to be constructed in a modular manner depending on which thermodynamic parameters are relevant. This general form is 

$$ u(x ; \theta) = \beta \left[ U_0(x) + U_1(x ;\lambda) + p V(x) + \sum_{l=1}^M \mu_l N_l(x) + \cdots \right] $$

Here, the thermodynamic parameter vector $\theta \equiv \\{ \beta, U_0, \lambda, p, \mu_1, \ldots, \mu_M, ... \\}$ represents a collection of thermodynamic parameters that are held constant. This can be any combination of
* Inverse thermal energy $\beta \equiv (k_B T)^{-1}$ or absolute temperature $T$
* Potential energy function $U_0(x)$ 
* Alchemical parameters $\lambda$ for an alchemical potential energy function $U_1(x;\lambda)$
* Pressure $p$
* Chemical potentials for one or more components of the system $\mu_1, \ldots, \mu_M$
* other thermodynamic parameters such as fields, or anything conjugate to functions of dynamic variables

Note that all important operations will involve differences in potential energy, such as $u(x_1; \theta) - u(x_2; \theta)$ or $u(x; \theta_1) - u(x; \theta_2)$. As a result, if a dynamic variable is always held constant (such as volume $V$, instead of conjugate thermodynamic parameter $p$), it can be omitted from the constructed $u(x; \theta)$ since it will never contribute to these differences, and acts just as an irrelevant additive constant to $u(x; \theta)$. As a result, we often omit terms that are not relevant in computing $u(x; \theta)$, mindful not to mix cases where the dynamical variable is held constant with cases where it is not, as this would violate the assumption that $q(x;\theta)>0$ over the same $x$ domain for all $\theta$ of interest.

Some common examples include
* NVT : $u(x;\theta) = \beta U(x)$
* NPT : $u(x;\theta) = \beta [ U(x) + p V(x) ]$
* $\mu$ PT : $u(x;\theta) = \beta [ U(x) + p V(x) + \mu N(x) ]$

## MCMC moves and composability

### MCMC moves

We consider MCMC chains that update the **sampler state** of the dynamic variable $x$ subject to fixed thermodynamic state $\theta$;

$$ x_{n+1} \sim T(x_{n+1} | x_{n}, \theta_{n}) $$

Here, the current sampler state is defined by the pair $(x_{n}, \theta_{n})$, and we generate a new MCMC sampler state $(x_{n+1}, \theta_{n+1})$ where $\theta_{n+1} = \theta_{n}$.

We can also envision MCMC moves that update *both* the dynamic variable $x$ subject to fixed thermodynamic state $\theta$;

$$ x_{n+1}, \theta_{n+1} \sim T(x_{n+1}, \theta_{n+1} | x_{n}, \theta_{n}) $$

To achieve this, we use the [Metropolis-Hastings](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) algorithm, which requires two components to each MCMC move:

1. A process for drawing a proposed sample sample from a **proposal density**
$$ x', \theta' \sim P(x', \theta' | x, \theta) $$
2. A means for computing the ratio of reverse to forward proposal probabilities:
$$ \frac{P(x, \theta | x', \theta')}{P(x', \theta' | x, \theta)} $$

With these two components, we can compute the **Metropolis-Hastings acceptance probability**:

$$ P_\textsf{accept} = \textsf{min} \left\\{ 1,  \frac{P(x, \theta | x', \theta')}{P(x', \theta' | x_{n}, \theta)} \frac{q(x'; \theta')}{q(x_{n}; \theta_{n})} \right\\} $$

The move is accepted if a uniform random variate $r \sim U[0,1]$ is found to be $r < P_\textsf{accept}$, assigning $(x_{n+1}, \theta_{n+1})$ to (x', \theta')$ if accepted, and $(x_{n}, \theta_{n})$ if rejected.

## Design considerations for MCMC code




