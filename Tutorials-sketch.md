# Intro tutorial

What is the point of all this?

Design principles of Pyro.

## Types of things in Pyro

- distributions: sample, score
- stochastic functions (SFs): 
  - pyro.sample + deterministic python
- model families:
  - pyro.param
- conditioned stochastic functions (CSF): 
  - observe(model, {name: val}) AKA pyro.sample(name, dist, observation=val)

SVI: divergence reduction (currently just ELBo)
  - guides: mean field, amortized
  - explicit mini-batching...

marking independence: irange, iarange
  - minibatches
  - other things that exploit independence

from CSFs back to explicit distributions: 
  - search+marginalize
  - importance+marginalize
  - (SVI+)importance+marginalize

## Things to know

- Generalized objective and the pain of reinforce
- Variance reduction: dependence tracking, baselines

## VAE


# Bayesian Regression

# [DMM](https://github.com/uber/pyro/blob/195984595a847580f326a7a9e6b1cd4eead66b53/tutorial/dmm/dmm_tutorial.ipynb)

# AIR

# SS-VAE


# Under the hood, and other advanced topics

## Poutines and implementation of objectives

