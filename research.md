---
layout: page
title: Research
subtitle: 
---

### Working Papers
<hr style="border: 2px solid #404040;">

<details>
<summary><strong>"Spooky Boundaries at a Distance: Inductive Bias, Dynamic Models, and Behavioral Macro"</strong><br><small>Accept subject to Major Revisions, <strong>Journal of Monetary Economics</strong></small></summary>
<p>With: <a target="_blank" href="https://www.sas.upenn.edu/~jesusfv/">Jesús Fernández-Villaverde</a>, <a target="_blank" href="https://sebastian-gomezcardona.com/">Sebastián Gómez-Cardona</a>, <a target="_blank" href="https://www.jesseperla.com/">Jesse Perla</a>, <a target="_blank" href="https://janrosa.org/">Jan Rosa</a></p>
<p><a target="_blank" href="https://mekahou.github.io/docs/Papers/SpookyBoundary.pdf">Download</a> &nbsp;|&nbsp; Slides (<a target="_blank" href="https://mekahou.github.io/docs/Slides/spooky_short.pdf">short</a>, <a target="_blank" href="https://mekahou.github.io/docs/Slides/spooky_long.pdf">long</a>) &nbsp;|&nbsp; <a target="_blank" href="https://github.com/Mekahou">Code</a> &nbsp;|&nbsp; <a target="_blank" href="https://cepr.org/voxeu/columns/spooky-boundaries-distance-inductive-bias-dynamic-models-and-behavioural-macro">VoxEU-CEPR Column</a></p>
<p>In the long run, we are all dead. Nonetheless, when studying the short-run dynamics of economic models, it is crucial to consider boundary conditions that govern long-run, forward-looking behavior, such as transversality conditions. We demonstrate that machine learning (ML) can automatically satisfy these conditions due to its inherent inductive bias toward finding flat solutions to functional equations. This characteristic enables ML algorithms to solve for transition dynamics, ensuring that long-run boundary conditions are approximately met. ML can even select the correct equilibria in cases of steady-state multiplicity. Additionally, the inductive bias provides a foundation for modeling forward-looking behavioral agents with self-consistent expectations.</p>
</details>

---

<details>
<summary><strong>"Solving Models of Economic Dynamics with Ridgeless Kernel Regressions"</strong><br><small>Revise and Resubmit, <strong>Quantitative Economics</strong></small></summary>
<p>With: <a target="_blank" href="https://www.jesseperla.com/">Jesse Perla</a> and <a target="_blank" href="https://geoffpleiss.com/">Geoff Pleiss</a></p>
<p><a target="_blank" href="https://mekahou.github.io/docs/Papers/qe_kernel_2.pdf">Download (Main)</a> &nbsp;|&nbsp; <a target="_blank" href="https://mekahou.github.io/docs/Papers/qe_kernel_supp_2.pdf">Download (Supplementary Material)</a> &nbsp;|&nbsp; <!-- <a target="_blank" href="https://mekahou.github.io/docs/Slides/kernel_short.pdf">Slides</a> &nbsp;|&nbsp; --> <a target="_blank" href="https://github.com/HighDimensionalEconLab/kernels">Code</a></p>
<p>This paper proposes a ridgeless kernel method for solving infinite-horizon, deterministic, continuous-time models in economic dynamics, formulated as systems of differential-algebraic equations with asymptotic boundary conditions (e.g., transversality). Traditional shooting methods enforce the asymptotic boundary conditions by targeting a known steady state---which is numerically unstable, hard to tune, and unable to address cases with steady-state multiplicity. Instead, our approach solves the underdetermined problem without imposing the asymptotic boundary condition, using regularization to select the unique solution fulfilling transversality among admissible trajectories. In particular, ridgeless kernel methods recover this path by selecting the minimum norm solution, coinciding with the non-explosive trajectory. We provide theoretical guarantees showing that kernel solutions satisfy asymptotic boundary conditions without imposing them directly, and we establish a consistency result ensuring convergence within the solution concept of differential-algebraic equations. Finally, we illustrate the method in canonical models and demonstrate its ability to handle problems with multiple steady states.</p>
</details>

---

<details>
<summary><strong>"Exploiting Symmetry in High-Dimensional Dynamic Programming"</strong></summary>
<p>With: <a target="_blank" href="https://www.sas.upenn.edu/~jesusfv/">Jesús Fernández-Villaverde</a>, <a target="_blank" href="https://www.jesseperla.com/">Jesse Perla</a>, <a target="_blank" href="https://arnavsood.com/">Arnav Sood</a></p>
<p><a target="_blank" href="https://mekahou.github.io/docs/Papers/symmetry_dynamic_programming.pdf">Download</a> &nbsp;|&nbsp; <a target="_blank" href="https://mekahou.github.io/docs/Slides/symmetry_dynamic_programming_presentation.pdf">Slides</a> &nbsp;|&nbsp; <a target="_blank" href="https://github.com/Mekahou">Code</a></p>
<p>We propose a new method for solving high-dimensional dynamic programming problems and recursive competitive equilibria with a large (but finite) number of heterogeneous agents using deep learning. We avoid the curse of dimensionality thanks to three complementary techniques: (1) exploiting symmetry in the approximate law of motion and the value function; (2) constructing a concentration of measure to calculate high-dimensional expectations using a single Monte Carlo draw from the distribution of idiosyncratic shocks; and (3) designing and training deep learning architectures that exploit symmetry and concentration of measure. As an application, we find a global solution of a multi-firm version of the classic Lucas and Prescott (1971) model of investment under uncertainty. First, we compare the solution against a linear-quadratic Gaussian version for validation and benchmarking. Next, we solve the nonlinear version where no accurate or closed-form solution exists. Finally, we describe how our approach applies to a large class of models in economics.</p>
</details>

---

<details>
<summary><strong>"Don't Differentiate Your Future Self: Deep Learning with Best-Response Gradients for a Markov Perfect Equilibrium"</strong></summary>
<p>With: <a target="_blank" href="https://lmaliar.ws.gc.cuny.edu/">Lilia Maliar</a></p>
<p><a target="_blank" href="https://mekahou.github.io/docs/Papers/paper_hyperbolic_v1.pdf">Download</a></p>
<p>We solve models with present-biased agents using deep neural networks. The current self plays a game against its future selves, and its equilibrium condition contains the derivative of the policy. We minimize the residual of this condition and, as the current self does, hold the future self's behavior fixed in the gradient. This best-response gradient recovers the closed-form solution where one exists. The standard full gradient often converges to wrong policies with equally small residuals. Polynomials and splines trained the same way oscillate, while neural networks do not. The same results hold in another dynamic game, the great fish war.</p>
</details>

---

<details>
<summary><strong>"Optimal Entry Decision with Correlated Variable Cost and Output Price"</strong></summary>
<p><a target="_blank" href="docs/Papers/input_output.pdf">Download</a></p>
<p>In models with irrecoverable investment and uncertainty in the output price it is a well-established result that uncertainty increases the output price that a firm starts investment. This paper studies a model of irrecoverable investment (entry) where the variable cost and output price are characterized by two correlated geometric Brownian motions. The numerical results indicate that in the presence of high levels of correlation the impact of uncertainty in output price is ambiguous and depends on the level of variable cost. Specifically, increasing uncertainty in output prices increases the entry output price for low levels of variable cost and the reverse happens for high levels of variable cost. Therefore, in the presence of high levels of correlation the conventional result does not hold anymore. Moreover, this study establishes that increasing the correlation level decreases the entry output price.</p>
</details>

---

### Work in Progress
<hr style="border: 2px solid #404040;">

<details>
<summary><strong>"The Blessings of Overparameterization: Applications in Solving Economic Models"</strong></summary>
<p>With: <a target="_blank" href="https://www.sas.upenn.edu/~jesusfv/">Jesús Fernández-Villaverde</a></p>
<p><a target="_blank" href="https://github.com/Mekahou/blessings-of-overparameterization">Code</a></p>
</details>

---

<details>
<summary><strong>"Perfect Foresight Is Almost Enough: Risk Corrections in Function Space for Nonlinear New Keynesian Models"</strong></summary>
<p>With: <a target="_blank" href="https://www.sas.upenn.edu/~jesusfv/">Jesús Fernández-Villaverde</a> and <a target="_blank" href="https://janrosa.org/">Jan Rosa</a></p>
</details>

---

<details>
<summary><strong>"Detecting Bifurcations in Technology Adoption Data: What Machine Learning and Early-warning Signals Can and Cannot Reveal?"</strong></summary>
<p>With: Omid Khajehdehi, <a target="_blank" href="https://alanhastings.ucdavis.edu/">Alan Hastings</a>, <a target="_blank" href="https://www.hastingssimon.com/">Sara Hastings-Simon</a></p>
</details>

---

### Publications
<hr style="border: 2px solid #404040;">

<details>
<summary><a target="_blank" href="https://iopscience.iop.org/article/10.1088/2634-4505/aea89b/meta"><strong>"Policy, Trade, and Opinion Dynamics in the Transition to Electric Vehicles in Canada"</strong></a><br><small><strong>Environmental Research: Infrastructure and Sustainability</strong> (2026)</small></summary>
<p>With: Omid Khajehdehi, <a target="_blank" href="https://alanhastings.ucdavis.edu/">Alan Hastings</a>, <a target="_blank" href="https://www.hastingssimon.com/">Sara Hastings-Simon</a></p>
</details>

---

<details>
<summary><a target="_blank" href="https://iopscience.iop.org/article/10.1088/2515-7620/ae2cf1/pdf"><strong>"Modelling the 'S Curve': Transition Dynamics in EV Adoption"</strong></a><br><small><strong>Environmental Research Communications</strong> (2025)</small></summary>
<p>With: Omid Khajehdehi, <a target="_blank" href="https://alanhastings.ucdavis.edu/">Alan Hastings</a>, <a target="_blank" href="https://www.hastingssimon.com/">Sara Hastings-Simon</a></p>
</details>

---

<details>
<summary><a target="_blank" href="https://www.sciencedirect.com/science/article/abs/pii/S1572308916302297"><strong>"Macroprudential Policy: A Review"</strong></a><br><small><strong>Journal of Financial Stability</strong> (2017)</small></summary>
<p>With: <a target="_blank" href="https://haskayne.ucalgary.ca/haskayne_info/profiles/alfred-lehar">Alfred Lehar</a></p>
</details>

---

<details>
<summary><a target="_blank" href="https://journals.aps.org/pra/abstract/10.1103/PhysRevA.88.032310"><strong>"Quantum Search with Interacting Bose-Einstein Condensates"</strong></a><br><small><strong>Physical Review A</strong> (2013)</small></summary>
<p>With: <a target="_blank" href="https://profiles.ucalgary.ca/david-lionel-feder">David L. Feder</a></p>
</details>
