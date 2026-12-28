---
layout: archive
title: "Research"
permalink: /research/
author_profile: false
---

Currently, I work with Dr. Kelly Zhang on statistical inference for bandits and on applied problems, both motivated by healthcare. During my master's at the University of Michigan, I worked with Dr. Raed Al Kontar on Bayesian optimization with external knowledge, and before that, I worked with Dr. Ming-Chung Chang on the foundations of statistical learning.

## Bandits and reinforcement learning for healthcare

In healthcare, bandit and reinforcement learning algorithms adapt treatments as data come in, for example in adaptive clinical trials. Afterwards we want to know how well a treatment policy works, but the data were collected adaptively, so standard confidence intervals can be invalid. The usual fix reweights the logged data with importance weights. With S. Praharaj, K. Khamaru and K. W. Zhang, I take a different route: **Bandit Simulation for Inference (BSI)** fits a simulator of the environment from the logged data and runs the policy of interest in it. This gives confidence intervals for the policy's mean reward, even when the policy is itself an adaptive algorithm such as Thompson sampling.

- [Bandit Simulation for Average Reward Inference](https://arxiv.org/abs/2606.00913) (arXiv, 2026)

## Bayesian optimization with external knowledge

Sequential decision making is hardest at the start, when little data have been collected. More and more external knowledge can help at this stage, such as large language models or other clients solving the same decision making problem. The challenge is to use this external information safely and efficiently. In Bayesian optimization, **LLINBO** lets an LLM guide early exploration while a Gaussian process keeps the search reliable, and **CCBO** lets heterogeneous clients learn from each other with regret guarantees. This is joint work with R. A. Kontar and collaborators at the University of Michigan.

- [LLINBO: Trustworthy LLM In-the-Loop Bayesian Optimization](https://arxiv.org/abs/2505.14756) (arXiv, 2026) · [code](https://github.com/UMDataScienceLab/LLM-in-the-Loop-BO)
- [Collaborative Contextual Bayesian Optimization](https://arxiv.org/abs/2604.18912) (arXiv, 2026) · [code](https://github.com/cchihyu/Collaborative-Contextual-Bayesian-Optimization)

## Foundations of statistical learning

Many machine learning tools rely on simple estimators. Bagging combines its base predictors by a simple average, and accumulated local effects (ALE) estimate the increments of a main effect by pointwise differences. Both are natural but naive, and statistics offers better tools for each. With M.-C. Chang, I replace the simple average with **generalized least squares**, which accounts for the correlation between base predictors, and the pointwise differences with a **D-optimal design**, which minimises the variance of the estimated increments. Main effects also matter when a model is compressed: we are developing a **main-effect-preserving post-training quantization** method, so that a quantized model keeps the main effects of the original.

- [Bootstrap Aggregation for Regression Problems via Generalized Least Squares](https://link.springer.com/article/10.1007/s11222-026-10893-x) (*Statistics and Computing*, 2026) · [code](https://github.com/cchihyu/GLSA)
- [Accumulated Aggregated D-Optimal Designs for Estimating Main Effects in Black-Box Models](https://arxiv.org/abs/2510.08465) (arXiv, 2026) · [code](https://github.com/cchihyu/A2D2E) · [slides](/files/A2D2E_slides.pdf)
- Main-Effect-Preserving Post-Training Quantization (in preparation)

For the full list of papers, see [Publications](/publications/).
