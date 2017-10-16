
# Intro tutorial

## Types of things in Pyro

distributions: sample, score
stochastic functions (SFs): 
  pyro.sample + deterministic python,
  pyro.param: model families
conditioned stochastic functions (CSF): observe(model, {name: val}), pyro.sample(name, dist, observation=val)

SVI: divergence reduction
  guides: mean field, amortized
  explicit mini-batching...

from CSFs back to explicit distributions: 
  search+marginalize
  importance+marginalize
  (SVI+)importance+marginalize

marking independence: irange, iarange
  minibatches

## Things to know

- Generalized objective and the pain reinforce
- Variance reduction: dependence tracking, baselines

## VAE

## poutines??

# Bayesian Regression

# DMM

# AIR

# SS-VAE

