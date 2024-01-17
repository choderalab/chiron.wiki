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

### The public API must be minimal, and confined to what we use in examples

While we are rapidly evolving the codebase, we must keep the public API as minimal as possible since it must remain static to prevent changes within a module from requiring changes outside the module. It is good practice to restrict this to only the essential components---usually what appears in our examples. For example
```python
move = LangevinDynamicsMove(...)
new_sampler_state, new_thermodynamic_state = move.apply(sampler_state, thermodynamic_state)
```
Here, the only public method is $apply(...)$.

The MCMC move `LangevinDynamicsMove` may have some class-specific properties or kwargs for the initializer, but it might be useful to initialize to sensible defaults if nothing is specified (e.g. propagate for 1 ps with auto-tuned timestep).

### Everything not in the public API should be non-public

Everything that is not part of the public API of a module should be private to that module.

The reason for this is that it confines refactoring to stay within the module, greatly reducing technical debt and cost for refactoring improvements.

To do this, we use the [non-public convention](https://peps.python.org/pep-0008/#designing-for-inheritance) in naming, documentation, implementation, and design.

### If we are making calls to non-public APIs in another module, something has gone wrong.

If we find ourselves making calls to non-public methods or accessing non-public attributes, we need to stop and fix the public API so that we are no longer doing this.

### We should use the reduced potential to simplify our computations in any ensemble.

The **reduced potential** $u(x;\theta)$ defined allows us to compute the log unnormalized probability $u(x;\theta) = - \ln q(x;\theta)$ for any ensemble. We should encapsulate the computation of the reduced potential in a *single place in the code* (such as the thermodynamic state object) and make sure we do not attempt to replicate this computation elsewhere. If we do try to replicate parts of it elsewhere, we risk multiple parts of code getting out of sync or creating ["spaghetti code"](https://en.wikipedia.org/wiki/Spaghetti_code) dependencies.

### To implement a new MC move, all code must be encapsulated in a single, simple subclass.

Each MCMC move requires we define both (1) the code to propose a new sampler state, and (2) the code to compute the numerically stable log ratio of proposal probabilities to include in the acceptance probability computation:

$$ \alpha \equiv \ln \frac{P(x, \theta | x', \theta')}{P(x', \theta' | x, \theta)} $$

These two *should not* be separated into different classes, or else modifying the behavior of one will immediately cause our code to behave erroneously unless we immediately modify the other. Best practice is to localize all functionality within a single class so it is impossible for this to happen---we can use the same code to compute both (1) and (2) consistently, always.

As a simple example, changing a Monte Carlo barostat from atomic scaling to molecular scaling proposal in (1) will require we also change (2) to account for the number of molecular centers being scaled instead of atomic centers. Failure to do so will result in extremely incorrect volumed densities being sampled.

It may be useful to separate (1) and (2) into different methods of the same class, since (2) may be useful on its own in computing or optimizing path probabilities, but this is an advanced feature we do not have need of right now. This may change later.

Note that we require $\alpha$ to always be finite and non-zero.

### Rejecting disallowed moves and handling proposed NaN energies

**TODO**

### Auto-tuning acceptance rates while still achieving asymptotic consistency

**TODO**

### Examples

**TODO**

