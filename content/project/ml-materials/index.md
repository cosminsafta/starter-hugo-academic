---
title: "Machine Learning Surrogates for Materials Simulations"
summary: "Neural operator and convolutional surrogates for phase-field simulations, and surrogate constitutive models for viscoplastic creep."
tags:
date: "2026-12-04"

# Optional external URL for project (replaces project detail page).
external_link: ""

links:
- icon: github
  icon_pack: fab
  name: pypolymix
  url: https://github.com/sandialabs/pypolymix

---
Phase-field simulations of microstructure evolution and mechanistic constitutive models for the viscoplastic deformation of polycrystals are too expensive for the large domains, long time horizons, and many-query studies required for materials design under uncertainty. In collaboration with Los Alamos National Laboratory and UC Berkeley, we develop machine learning surrogates that reduce this cost: hybrid Fourier neural operator/U-Net models that advance phase-field simulations of liquid metal dealloying in time, convolution-only architectures that extrapolate in both space and time beyond the training data, and neural network and mixture-of-experts surrogate constitutive models for viscoplastic creep of HT-9 steel. The stochastic surrogate modeling capabilities developed in this project are available in the open-source [pypolymix](https://github.com/sandialabs/pypolymix) library.

Related publications: [hybrid Fourier neural operator with U-Net backbone](/publication/bonneville-2025/), [spatio-temporal extrapolation with convolution-only networks](/publication/bonneville-2026/), [surrogate constitutive models for HT-9 steel](/publication/robbe-2026/).
