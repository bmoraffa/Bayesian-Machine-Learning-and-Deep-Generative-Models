# Bayesian Machine Learning and Deep Generative Models

Course notes and syllabus for a graduate course on Bayesian inference and generative modeling.

The course starts with the measure-theoretic probability needed to state Bayes' theorem in full generality and ends with diffusion models and flow matching used as priors for Bayesian inverse problems. Measure theory and stochastic calculus are not assumed. The notes teach the parts we need, each one motivated by where it gets used later.

Once the posterior is defined precisely, the course covers Bayesian modeling, including nonparametric models whose complexity grows with the data, and three ways of computing with posteriors. The first is Monte Carlo: importance sampling, Markov chain Monte Carlo, Hamiltonian Monte Carlo and sequential Monte Carlo. The second is variational inference: the ELBO, reparameterization, variational autoencoders and normalizing flows. The third is transport by differential equations: score-based diffusion, probability-flow ODEs, flow matching and Schrödinger bridges. Results the course relies on are stated precisely and proved, and every chapter checks a key result numerically and ends with exercises.

## Topics

**Part I. Measure-theoretic foundations.** σ-algebras and measures, random variables and push-forwards, the Lebesgue integral, Radon–Nikodym derivatives, KL divergence and total variation, conditional expectation, Markov kernels, and Bayes' theorem in general form.

**Part II. Bayesian inference.** Exchangeability and de Finetti's theorem, conjugate and hierarchical models, choice of priors, decision theory and Bayes factors, posterior consistency and the Bernstein–von Mises theorem, Gaussian processes and Dirichlet processes.

**Part III. Monte Carlo.** Importance sampling and effective sample size, Markov chains on general state spaces, Metropolis–Hastings and Gibbs sampling, Langevin dynamics and Hamiltonian Monte Carlo, particle filters and SMC samplers.

**Part IV. Variational inference.** The ELBO and the geometry of KL, coordinate ascent and stochastic VI, score-function and reparameterization gradients, variational autoencoders, normalizing flows and continuous-time flows.

**Part V. Bayesian nonparametrics.** Dirichlet process mixtures and their inference by collapsed Gibbs, slice sampling and variational methods; Pitman–Yor processes; Poisson processes and completely random measures; the Indian buffet process and the hierarchical Dirichlet process; Gaussian processes with non-Gaussian likelihoods, sparse and variational approximations, and posterior contraction.

**Part VI. Diffusion and flows.** Brownian motion, Itô calculus, the Fokker–Planck equation and Girsanov's theorem; score-based diffusion and time reversal; probability-flow ODEs, samplers and guidance; flow matching, rectified flow and stochastic interpolants; optimal transport and Schrödinger bridges; diffusion priors for Bayesian inverse problems.

## Background

Students should have undergraduate probability, linear algebra and multivariable calculus, and an introductory machine learning course, and should be comfortable with Python and NumPy. Students new to Bayesian methods may want to start with the undergraduate notes, [Bayesian Models for Machine Learning](https://bmoraffa.github.io/bayesian-methods-for-machine-learning/).

## Texts

- B. Moraffah, *Geometry, Probability, and Learning: Foundations of Data Science and Machine Learning*, Vol. I.
- B. Moraffah, *Diffusion Generative Models: Theory, Dynamics, and Scale*, Springer, 2027.
- P. Billingsley, *Probability and Measure*, 3rd ed., Wiley, 1995.
- S. Ghosal and A. van der Vaart, *Fundamentals of Nonparametric Bayesian Inference*, Cambridge University Press, 2017.
- C. Robert and G. Casella, *Monte Carlo Statistical Methods*, 2nd ed., Springer, 2004.
- N. Chopin and O. Papaspiliopoulos, *An Introduction to Sequential Monte Carlo*, Springer, 2020.

Each chapter of the notes also ends with a list of papers for further reading.

## Instructor

Bahman Moraffah
