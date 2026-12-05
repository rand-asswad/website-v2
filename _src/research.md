---
layout: page
ref: research
title: Research
nav_title: Research
nav_order: 3
permalink: /research/
---

My research revolves around three closely related questions: how to reconstruct
the state of a dynamical system from limited measurements, how to determine its
optimal operating conditions, and how to design feedback control strategies that
remain effective in the presence of uncertainties.

## State estimation

The design of state observers for nonlinear systems is one of my main research
interests. In the context of microbial consortia, a particularly challenging
problem is the online estimation of individual microbial populations. While
optical density measurements provide information on the overall biomass, they do
not distinguish between the different species. Fluorescent reporter proteins
offer an alternative means of monitoring individual strains, although their
measurements are indirect, noisy, and often sampled at relatively low
frequencies.

During my PhD, I developed Kalman-based estimation approaches that exploit the
structural properties of bioreactor models, notably conservation relations, to
reformulate nonlinear estimation problems as linear time-varying ones. For known
growth kinetics, I established the convergence of an observer in the absence of
measurement noise, while for unknown kinetics, I investigated state estimation
through a Bayesian regularization approach. I also extended the analysis
to a competitive exclusion model involving two bacterial strains, for which
I studied observability and adapted the estimation method for known kinetics.

More recently, at GIPSA-lab, I have been extending this work to systems with
unknown and time-varying resource allocation between biomass growth and
fluorescent protein synthesis. This involves studying the identifiability of the
system, designing asymptotic observers, and investigating interval estimation in
the presence of uncertain growth kinetics.

Furthermore, I am currently investigating adaptive observers for uncertain
consortium dynamics.

### Related publications

- [Kalman-based approaches for online estimation of bioreactor dynamics from fluorescent reporter measurements](https://doi.org/10.23919/ECC64448.2024.10591076) — ECC 2024
- [Optimization and control of synthetic microbial consortium dynamics in bioreactors](https://hal.science/tel-05894391) — PhD thesis, Chapter 3
- Bioreactor state estimation from fluorescence measurements with unknown resource allocation — Preprint, 2026

## Optimization and optimal control

I am interested in the mathematical characterization of optimization and optimal
control problems for nonlinear dynamical systems, both at steady state and over
finite time horizons. In particular, I enjoy investigating the structure of
optimization problems and exploiting it to characterize their solutions.

A large part of my PhD work focused on a synthetic algal-bacterial consortium in
which engineered bacteria synthesize a vitamin necessary for microalgal growth.
An optogenetic control allows us to regulate the allocation of bacterial
resources between growth and vitamin synthesis, while the bioreactor dilution
rate determines the rate at which biomass is harvested.

We investigated the maximization of microalgal productivity through static and
dynamic optimal control problems. Our contributions include the convexity
analysis of the steady-state optimization problem and the characterization of
singular control arcs using Pontryagin's Maximum Principle, complemented by
numerical optimization through direct collocation methods. Interestingly,
numerical solutions reveal the spontaneous emergence of coupled oscillations in
the control inputs, which can lead to higher productivity than constant optimal
controls.

Another part of this work focuses on multi-objective optimization at steady state.
Beyond productivity, we investigated criteria such as process yield and economic
profit, and formulated a multi-objective problem accounting for the trade-off
between biomass production and nutrient consumption.
Much of this work was devoted to the analysis of the feasible sets and the
objective functions, in particular their convexity properties.
For a fixed inlet substrate concentration, we constructed a Pareto front through
weighted scalarization and established the global Pareto optimality of the
resulting solutions by exploiting weaker notions of convexity, such as
quasiconcavity. We also investigated how these properties change when the inlet
concentration is introduced as an additional decision variable.

More generally, I am particularly interested in the analysis of nonconvex
optimization problems, the characterization of Pareto-optimal solutions, and the
construction of Pareto fronts. I am currently exploring these questions for the
steady-state optimization of bioreactor systems accounting for mutation
dynamics.

### Related publications

- [Optimization of microalgae biosynthesis via controlled algal-bacterial symbiosis](https://doi.org/10.1109/CDC56724.2024.10886300) — CDC 2024
- [Optimal Control of Vitamin-Mediated Algal-Bacterial Co-Cultures under Optogenetic Regulation](https://doi.org/10.1016/j.automatica.2026.112997) — Automatica, 2026
- [Single- and multi-objective performance optimization of an algal-bacterial synthetic process](https://doi.org/10.1109/CDC57313.2025.11312718) — CDC 2025
- [Optimization and control of synthetic microbial consortium dynamics in bioreactors](https://hal.science/tel-05894391) — PhD thesis, Chapter 4

## Feedback control of uncertain systems

Finding an optimal control strategy based on a mathematical model is one thing;
implementing it on a real system is another. Biological uncertainties and
experimental constraints can significantly affect the performance of open-loop
control strategies, which motivates my interest in feedback control of uncertain
nonlinear systems.

During my PhD, I developed a nonlinear model predictive control (NMPC) strategy
tailored to bioreactor settings with infrequent measurements and control
updates. The strategy exhibited surprisingly robust behavior in simulations of a
bacterial consortium model, despite measurement noise and parameter mismatch.
These observations have motivated further numerical and analytical
investigations, which are currently ongoing.

I am currently exploring feedback control strategies for uncertain bioreactor
systems, including extremum seeking control in the presence of mutation
dynamics. More generally, I am interested in feedback control strategies that
achieve satisfactory performance without requiring perfect knowledge of the
system dynamics. Among the approaches I would like to explore further are robust
adaptive and stochastic model predictive control, as well as control of linear
parameter-varying (LPV) systems.

### Related publications

- [Optimization and control of synthetic microbial consortium dynamics in bioreactors](https://hal.science/tel-05894391) — PhD thesis, Chapter 5
