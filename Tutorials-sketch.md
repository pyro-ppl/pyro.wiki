# Intro

Uber doesn't have one AI problem it has thousands. Solving these problems will require bringing state-of-the-art AI techniques together with the rich expertise of data scientists, engineers, and domain experts. That is why we are exploring a tool-first approach to development: make the tools that will enable us and others to make the next generation of AI solutions.

Uber AI labs is ecumenical both in terms of the applications we are exploring, and the techniques we use: we are bringing the tribes of AI together into one community. We have world-class experts in deep learning, Bayesian methods, evolutionary computation, and reinforcement learning. The Pyro PPL brings together the best of modern deep learning, Bayesian modeling, and software abstraction: it is a modern, universal, deep probabilistic programming language.

We are releasing Pyro as open source software because we believe that the ideas to solve AI will come from a collective effort: a world-wide community of people with diverse viewpoints. By open sourcing Pyro we hope not only to contribute our work to the world, but to encourage the scientific world to collaborate on making AI tools better, easier, and more open.

## Why Pyro, why now?

### Why probabilistic modeling?
### Why (universal) probabilistic programs?
### Why deep probabilistic models?
### Why inference by optimization?

## Pyro design principles

- Universal: Pyro is a *universal* PPL -- it can represent any computable probability distribution. How? By starting from a universal language with iteration and recursion (Python), and then adding random sampling, observation, and inference.
- Scaleable: Pyro scales to large data sets with little overhead compare to hand-written code. How? By building modern black-box optimization techniques that use mini-batches to approximate inference.
- Minimal: Pyro is agile and maintainable. How? Pyro is implemented with a small core of powerful, composeable abstractions. Wherever possible the heavy lifting is delegated to Pytorch and other libraries.
- Flexible: Pyro aims for automation when you want it, control when you need it. How? Pyro uses high-level abstractions to express generative and inference models, while allowing experts easy-access to customize inference.


## Who is Pyro for?

We expect Pyro to be especially useful to certain groups of users:

- Probabilistic modelers who want to leverage large data sets and deep networks.
- Torch users who want easy to use Bayesian computation.
- 


# Pyro basics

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

