---
title: "Uncertainty quantification of neural network models of evolving processes via Langevin sampling"
date: 2025-10-01
publishDate: 2026-12-12
authors: ["C. Safta", "R.E. Jones", "R.G. Patel", "R. Wonnacott", "D.S. Bolintineanu", "C.M. Hamel", "S.L.B. Kramer"]
publication_types: ["2"]
abstract: "We propose a scalable, approximate inference hypernetwork framework for a general model of history-dependent processes. The flexible data model is based on a neural ordinary differential equation (NODE) representing the evolution of internal states together with a trainable observation model subcomponent. The posterior distribution corresponding to the data model parameters (weights and biases) follows a stochastic differential equation with a drift term related to the score of the posterior that is learned jointly with the data model parameters. This Langevin sampling approach offers flexibility in balancing the computational budget between the evaluation cost of the data model and the approximation of the posterior density of its parameters. We demonstrate performance of the ensemble sampling hypernetwork on chemical reaction and material physics data and compare it to standard variational inference."
featured: false
publication: "*Probabilistic Engineering Mechanics*"
doi: "10.1016/j.probengmech.2025.103854"
---
