Chiron can be used to perform Langevin dynamics simulations of systems, use different MCMC Moves to target the Boltzmann distribution more efficiently and use different enhanced sampling methods to converge faster. 
In the following examples are given to outline its functionality. 

## 

### Langevin dynamics of a test system in vacuum

In this example a lennard-jones fluid is simulated and the trajectory is reporter.

```
from chiron.potential import LJPotential
from openmmtools.testsystems import LennardJonesFluid

lj_fluid = LennardJonesFluid(reduced_density=0.8, n_particles=100)
lj_potential = LJPotential(lj_fluid.topology)

from chiron.integrators import LangevinIntegrator
from chiron.states import SamplerState, ThermodynamicState
from chiron.utils import PRNG

PRNG.set_seed(1234)

thermodynamic_state = ThermodynamicState(
        potential=potential, temperature=300 * unit.kelvin
    )

sampler_state = SamplerState(testsystem.positions, PRNG.get_random_key())
from chiron.reporters import LangevinDynamicsReporter
from chiron.reporters import BaseReporter

# set up reporter directory
BaseReporter.set_directory(prep_temp_dir.join(f"test_{i}"))

reporter = LangevinDynamicsReporter()
report_frequency = 100 # report every nth integration step
n_steps = 10_000 # simulation for nth steps (with timestep=1 fs)

integrator = LangevinIntegrator(reporter=reporter, report_frequency=report_frequency)
integrator.run(
        sampler_state,
        thermodynamic_state,
        n_steps=n_steps,
    )


### Free energy difference of harmonic oscillators
