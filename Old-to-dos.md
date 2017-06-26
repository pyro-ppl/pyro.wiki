* [ ] Hygiene, stability, polish
* * [ ] Code review and cleanup. (JP)
* * [ ] Development pipeline (lint and tester, requirements.txt) (JP)

* [ ] Unit tests. (JP)
* * [X] Dist sampling tests.
* * [ ] Port unit tests from webppl.
* * [ ] map_data tests. - (use models that have both local and global var, e.g. global normal, local normal for obs)
* * [ ] Hex VAE test.
* * [ ] Speed unit tests? - unit tests that warn when you make something that blows up runtime

* [ ] Documentation, project landing page. (JP) - should we get a website?

* [ ] Examples:
* * [ ] include viz + criticism example (vizdom? - document usage)
* * [ ] DMM, LDA
* * [ ] PCFG. AIR? Omniglot?
* * [ ] RSA?
* * [ ] stochastically add # of layers in VAE? (Theo) or 

* [ ] Open source.
* * [X] Open source approval. 
* * [X] add mit license
* * [ ] move off of jenkins, etc
* * [ ]  move to github, private
* * [ ]  get input from outsiders (collab Stanford, Columbia, etc)
* * [ ]  polish codebase

* [ ] Immediate refinements
* * [ ] Rename map_data to map_indep?
* * [ ] Implement names (for multiple)
* * [ ] Vectorized mapdata when data is tensor.
* * [ ] Possibly have a different call with contract that obs_fn be independent and data parallel?
* * [ ] CUDA
* * [ ] typechecking a global state. handle at param store level ?
* *   - have to type dist variables, data, params
* * [ ] Helpers to make code cleaner: 
* * [ ] pyro.ones etc st don't need Variable.
* * [ ] something like the stats operator ~, ie sample+assign.
* * [ ] pyro.params initialization options. see torch.nn.init...
* * [ ] automatically untape/tape constant init.
* * [ ] should pyro param be more tightly integrated with torch.nn.Parameter?

* [ ] Clean trace data structure. Part of Poutine?
* * [ ] refactor kl_qp based on trace data structure.
* * [ ] Support model inspection

* [X] Implement enumeration (~~[ ] Replay-trace Poutine layer, return version of fn that captures any sample statements in trace (otherwise relies on next layer to handle).~~)
* * [X] Poutine that pushes traces onto queue for each elmnt of support.
* * [X] Infer class handles queue and collection.
* [ ] Implement different queue policies, including beam search.
* [ ] Implement Monte Carlo techniques
* * [ ] SMC (just a stochastic policy for beam search).
* * [ ] MCMC
* *   [ ] trace-kernel abstraction
* *   [ ] HMC kernel
* *   [ ] single-site MH kernel

* [ ] Reduce variance for LR.
* * [ ] running average baseline.
* * [ ] state-dependent baselines.

* [ ] Test and finish IW-ELBo. 
* * [ ] Figure out math for LR case.
* * [ ] Re-write using nested IW infer??
* * [ ] make uniform with PF case?

* [ ] Normalizing flows - use TF impl. higher order fn: dist -> dist.
* [ ] Model criticism framework (Eli)

* [ ] Fun with layerable Poutines:
* * [ ] Make Poutines layerable (allow fall through this.next_layer?).
* * [ ] pyro.do: set rvs to values by name, return new fn.
* * [ ] pyro.inspect: return new fn that returns named rvs.

* [ ] Other VI methods:
* * [ ] Implement Chi objective? 
* * [ ] Hierarchical variational families?
* * [ ] Or other interesting objectives or estimators?
* * [ ] Implememt GAN estimator / objective?

* [ ] Storyboarding use cases for abstractions: 
* * [ ] infer/marginal interface. 
* * [ ] nested inference: inference as part of model.
* * [ ] inference in inference: inference as part of objective / alg.
* * [ ] param scoping issues.