# Announcing Pyro, a tool for deep probabilistic programming

Uber doesn't have one AI problem it has thousands. Solving these problems will require bringing state-of-the-art AI techniques together with the rich expertise of data scientists, engineers, and users. That is why we are exploring a tool-first approach to development: make the tools that will enable us and others to make the next generation of AI solutions.

Uber AI labs is ecumenical both in terms of the applications we are exploring, and the techniques we use: we are bringing the tribes of AI together into one community. We have world-class experts in deep learning, Bayesian methods, evolutionary computation, and reinforcement learning. The Pyro PPL brings together the best of modern deep learning, Bayesian modeling, and software abstraction: it is a modern, universal, deep probabilistic programming language.

We are releasing Pyro as open source software because we believe that the ideas to solve AI will come from a collective effort: a world-wide community of people with diverse viewpoints. By open sourcing Pyro we hope not only to contribute our work to the world, but to encourage the scientific world to collaborate on making AI tools better, easier, and more open.

## Why Pyro, why now?

Probability is the mathematics of reasoning under uncertainty (much a calculus is the mathematics for reasoning of rates of change). Models built in the language of probability can capture complex reasoning, can know what they don't know, and can uncover the the structure in data without supervision. 

Specifying probabilistic models 



In summary:

- **Why probabilistic modeling?** To correctly capture uncertainty in models and predictions. For unsupervised and semi-supervised learning.
- **Why (universal) probabilistic programs?** To provide a clear and high-level, but complete, language for specifying complex models.
- **Why deep probabilistic models?** To learn generative knowledge from data. To reify knowledge of how to do inference.
- **Why inference by optimization?** To enable scaling to large data. To leverage advances in modern optimization and variational inference.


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
