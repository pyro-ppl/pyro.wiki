# Announcing Pyro, a tool for deep probabilistic programming

We are pleased to announce the open source release of the Pyro probabilistic programming language! Pyro is a tool for deep probabilistic modeling, unifying the best of modern deep learning and Bayesian modeling. The goal of Pyro is to accelerate research and applications of these techniques, and make them accessible to a broader community.

Uber doesn't have one AI problem it has thousands. Solving these problems will require bringing state-of-the-art AI techniques together with the rich expertise of data scientists, engineers, and users. That is why we are exploring a tool-first approach to development: make the tools that will enable us and others to make the next generation of AI solutions.

Uber AI labs is ecumenical both in terms of the applications we are exploring, and the techniques we use: we are bringing the tribes of AI together into one community. We have world-class experts in deep learning, Bayesian methods, evolutionary computation, and reinforcement learning. The Pyro PPL brings together the best of modern deep learning, Bayesian modeling, and software abstraction: it is a modern, universal, deep probabilistic programming language.

We are releasing Pyro as open source software because we believe that the ideas to solve AI will come from a collective effort: a world-wide community of people with diverse viewpoints. By open sourcing Pyro we hope not only to contribute our work to the world, but to encourage the scientific world to collaborate on making AI tools better, easier, and more open.

Pyro is very much a work in progress: both incomplete and unstable. We are releasing it now to engage with the probabilistic programming and deep learning communities, and because we have found that it is already useful for research, even in it's alpha state. We expect Pyro to currently be of most interest to probabilistic modelers who want to leverage large data sets and deep networks, to PyTorch users who want easy-to-use Bayesian computation, and to data scientists ready to explore the ragged edge of new tech.

## Why Pyro, why now?

Probability is the mathematics of reasoning under uncertainty (much a calculus is the mathematics for reasoning of rates of change). Models built in the language of probability can capture complex reasoning, can know what they don't know, and can uncover the the structure in data without supervision. Further, probability provides a way for human experts to provide knowledge to AI systems, in the form of *prior beliefs*.

Specifying probabilistic models directly can be cumbersome, and implementing them very error-prone. Probabilistic programming languages (PPLs) solve these problem by marrying probability with the representational power of programs. A probabilistic program is a mix of ordinary deterministic computation and values randomly sampled from distributions that represents a generative story about data. The probabilities are implicit in this representation; there is no need to derive formulas. And yet this specification is also universal: any computable probabilistic model can be written in this way. Pyro builds on full python as it's base language, making it clear and familiar.

By observing the outcome of a probabilistic program we can describe an inference problem, roughly "what must be true if this random choice had a certain observed value?" Probabilistic programming systems provide universal inference algorithms, that can perform inference with little intervention from the user. Think of this as the compiler for a PPL: it allows us to divide labor between the modeler and the inference expert.

Yet inference is the key challenge for probabilistic modeling, and non-scalable inference is the main failure mode of PPLs. Recent advances, leveraging the power of deep learning, have opened a new approach to probabilistic inference and PPL implementation. The key idea is to describe inference in a model as an *inference model*, called a *guide* in Pyro. (This is actually an old idea that goes back at least to the Helmholtz machine.) Just as a model is a generative story for the data, a guide is a generative story to go from the data to latent choices. Of course, we can't simply write down the correct guide (that's why inference is hard). Instead we use the *variational* approach: we specify a parameterized family of guides (and optionally models) and then solve an optimization problem: move the guide toward the posterior of the model. This optimization can be automated thanks to *automatic differentiation*, a technique for efficiently computing the gradient of a program, and several tricks for estimating the gradient of an expectation. Pyro builds on the awesome PyTorch library, which includes automatic differentiation using very fast, GPU accelerated, tensor math.

The result is automatic optimization-based inference that is flexible and scaleable to large data sets. There is also another pleasant effect: both the generative models and the inference guides can include deep neural networks as components. The resulting *deep probabilistic models* have shown great promise in recent work, especially for unsupervised and semi-supervised machine learning problems.

In summary:

- **Why probabilistic modeling?** To correctly capture uncertainty in models and predictions. For unsupervised and semi-supervised learning. To provide AI systems with declarative prior knowledge.
- **Why (universal) probabilistic programs?** To provide a clear and high-level, but complete, language for specifying complex models.
- **Why deep probabilistic models?** To learn generative knowledge from data. To reify knowledge of how to do inference.
- **Why inference by optimization?** To enable scaling to large data. To leverage advances in modern optimization and variational inference.

## A snapshot of the Pyro language

give a quick intro / hello world?

## Pyro design principles and key implementation ideas

In developing Pyro we've aimed to satisfy four principles:

- Universal: Pyro is a *universal* PPL -- it can represent any computable probability distribution. How? By starting from a universal language with iteration and recursion (Python), and then adding random sampling, observation, and inference.
- Scaleable: Pyro scales to large data sets with little overhead compare to hand-written code. How? By building modern black-box optimization techniques that use mini-batches to approximate inference.
- Minimal: Pyro is agile and maintainable. How? Pyro is implemented with a small core of powerful, composeable abstractions. Wherever possible the heavy lifting is delegated to Pytorch and other libraries.
- Flexible: Pyro aims for automation when you want it, control when you need it. How? Pyro uses high-level abstractions to express generative and inference models, while allowing experts easy-access to customize inference.

These principles often pull the implementation in opposite directions. We've borrowed a lot of techniques from previous PPL efforts, and found a few new ideas to help:

- Compositional effect handlers
- **What else should we highlight?**



# TODOS

- add links to web page, github repo, tutorials.
- add a hello world example? or perhaps just link to the tutorials?
- say more about design and lessons learned.
- other sections / content we need?
- add references throughout.
- add some pretty pictures?
- edit the whole thing, especially: uniform technical level, smooth out the story. 
