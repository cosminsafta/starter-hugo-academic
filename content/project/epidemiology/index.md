---
title: "Outbreak Detection and Calibration of Epidemiological Models"
summary: "Bayesian methods for epidemic forecasting, outbreak detection, and the calibration of stochastic agent-based disease models."
tags:
date: "2026-12-02"

# Optional external URL for project (replaces project detail page).
external_link: ""

links:
- icon: github
  icon_pack: fab
  name: PRIME
  url: https://github.com/sandialabs/PRIME
---
Emergent and re-emergent outbreaks must be detected early from noisy and spatially sparse case counts, while stochastic agent-based disease models are too expensive for conventional Bayesian calibration. Building on our forecasting work for the COVID-19 epidemic, we formulate outbreak detection as the Bayesian estimation of a latent spatial infection-rate field, with a scalable variational method for its solution. In collaboration with Argonne National Laboratory, we construct random forest and Gaussian process surrogates and employ Stein variational inference to calibrate stochastic agent-based models. The inference capabilities are available in the [PRIME](https://github.com/sandialabs/PRIME) toolkit.

Related publications: [detecting outbreaks using a spatial latent field](/publication/safta-2025/), [a scalable variational method for the latent infection-rate field](/publication/bridgman-2026/), [Bayesian calibration of a stochastic agent-based model via random forest](/publication/robertson-2025/), [calibration verification for agent-based disease spread models](/publication/horii-2024/), [forecasting multi-wave epidemics](/publication/blonigan-2021/), [characterization of partially observed epidemics](/publication/safta-2020/).
