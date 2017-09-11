On this page we are collecting all the models we might want to use as "anchor models" for the first Pyro release -- that is, models / examples that must perform well before we are happy to release.

The goal is to initially make a tool that makes it easy to do VI with deep generative models. So most of these models should be examples from papers that use VI of one sort or another. (So models that we expect to only work with Monte Carlo methods aren't great candidates for the anchor set... but if we're not sure we should include in the brain storm list and we'll sort through later.)

# Brain storm

Some concepts / components to cover with the examples:

* Recognition models
* Local per data point (mean-field) params
* Reparam Elbo estimator
* Discrete variables and their estimators
* IID and time-series
* Non-elbo objectives
* Poisson process and extensions

## All the examples
Put any model / example that might be an anchor candidate here. We'll sort them out below.

Ideally each example is a model with a target data set and a reference result from a paper.

* VAE
  * [VLAE, LVAE, etc](https://hackmd.io/s/ryZo4rmZ-)
  * [Variational Inference with Normalizing Flows](https://arxiv.org/abs/1505.05770)
  * IW-ELBo eg [IWAE](https://arxiv.org/abs/1509.00519)
* [NADE](https://arxiv.org/abs/1605.02226) (or other scaleable density estimation models -- normalizing flows?)
* [Sigmoid belief net](https://arxiv.org/abs/1402.0030)
* Classifier
  * Bayesian linear/logistic regression; 
  * Bayesian neural net (paper with good VI BNN benchmark?)
* vanilla linear and logistic/[probit](https://arxiv.org/pdf/1611.00328.pdf) regression
* cute bayesian robust modeling example, e.g. something like the examples in https://arxiv.org/pdf/1510.05078.pdf
* [Semi-Supervised VAE](https://arxiv.org/abs/1406.5298) 
* Some mixture models (which?)
* A model with stochastic recursion ([AIR](https://arxiv.org/abs/1603.08575)? Grammar?)
* An inverse simulation model?
* LDA? (Could use same dataset as [AVITM](https://openreview.net/pdf?id=BybtVK9lg)? Their model looks similar to what we did for DAIPP.)
* [DMM](https://arxiv.org/abs/1609.09869) (DMM subsumes [DKF](https://arxiv.org/pdf/1511.05121.pdf)) / [DVBF](https://arxiv.org/abs/1605.06432)?
* VRNN / RVAE?
   * [Generating Sentences from a Continuous Space](https://arxiv.org/abs/1511.06349)
* Something on ImageNet (to verify scaling)
* Bayesian RL [survey](https://arxiv.org/pdf/1609.04436.pdf)
  * Policy gradient
* [DRAW](https://arxiv.org/abs/1502.04623)
* Some active learning example
  * [Deep Bayesian Active Learning with Image Data](https://arxiv.org/abs/1703.02910)
* Collaborative filtering
  * Probabilistic matrix factorization
    * Probabilistic PCA
  * [Collaborative filtering + deep regression](https://arxiv.org/abs/1611.00384)
* GP regression and classification on UCI datasets
  * [GPs in PyTorch](https://github.com/jrg365/gpytorch)
* log-Gaussian Cox process (Poisson process with GP intensity), maybe applied to basketball data? [ex](https://arxiv.org/abs/1611.00328)
* A state-of-the-art language model (even if it's not variational)
  * [AWD-LSTM](https://github.com/salesforce/awd-lstm-lm)
* Hierarchical models
* Weak labeling ala snorkel

# Prioritized anchor candidates

### Gold

* VAE (and friends? [IWAE](https://arxiv.org/abs/1509.00519), normalizing flows)
* [Semi-Supervised VAE](https://arxiv.org/abs/1406.5298)
* [AIR](https://arxiv.org/abs/1603.08575)
* [DMM](https://arxiv.org/abs/1609.09869) and/or [DVBF](https://arxiv.org/abs/1605.06432)
* Bayesian regression

### Silver

* Weak labeling
* Bayesian NN