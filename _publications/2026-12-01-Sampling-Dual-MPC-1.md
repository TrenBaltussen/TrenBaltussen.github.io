---
title: "Dual Model Predictive Control through Sampling-Based Belief Propagation"
collection: publications
category: conferences
permalink: /publications/2026-12-01-Sampling-Dual-MPC-1
excerpt: ''
date: 2026-12-01
venue: 'Preprint available on ArXiv'
paperurl: 'https://arxiv.org/abs/2611.11088'
citation: '<b>T.M.J.T. Baltussen</b>, J. Köhler, A. Katriniok and W.P.M.H. Heemels, "Dual Model Predictive Control through Sampling-Based Belief Propagation"  arXiv preprint arXiv:2611.11088 (2026).'
---

 We propose a sampling-based dual model predictive control (MPC) approach that combines belief propagation with parameterized feedback policy optimization. By sampling uncertain dynamics and process noise, we approximate the evolution of the hyperstate over the prediction horizon, allowing future control decisions to adapt to anticipated observations and belief updates. This enables the controller to account for the future value of information without explicit exploration incentives. We establish almost-sure uniform convergence of the sample-average objective to the finite-horizon expected objective over a compact policy class. The approach is specialized to Bayesian linear regression and evaluated on stochastic systems with constant and time-varying uncertain dynamics. We compare our approach to certainty equivalent control, and an MPC that optimizes over open-loop control sequences rather than feedback policies, demonstrating the benefits of our method in terms of both control performance and information gain. 
