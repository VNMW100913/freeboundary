# Vacuum Interfaces and Asymptotic Decay for the 1D Damped Euler Equations

This repository collects four preprints developing a geometric and asymptotic theory of free boundaries for weak entropy solutions to the one-dimensional isentropic Euler equations with linear damping ($`\gamma \gt 1`$):

```math
\begin{cases}
\rho_t + (\rho u)_x = 0, \\
(\rho u)_t + (\rho u^2 + \kappa\rho^\gamma)_x = -\alpha \rho u.
\end{cases}
```

Allowing large initial data, shock waves, internal vacuum formation, and unbounded support, this series bridges classical $`L^\infty`$ weak-solution diffusion limits and free-boundary tracking of real gas support edges.

---

## Preprints

### 1. Global existence and vacuum interfaces for the one-dimensional damped Euler equations
* **File:** [PDF](./01-existence-vacuum-interfaces.pdf)
* **MSC (2020):** `35L65`, `35L67`, `35R35`, `76N10`
* **Summary:** Constructs global finite-energy entropy solutions for $`\gamma \gt 1`$ without positive spatial moment assumptions, and develops the geometric theory of vacuum interfaces in a damping-adapted time coordinate. Proves convexity of open vacuum components, finite lifetime for interior gaps separating positive masses, Hausdorff-Lipschitz continuity of bounded supports, and gives counterexamples showing that finite energy alone can fail to preserve a finite outer edge.

### 2. Sharp decay at three centers for damped Euler flow with free boundaries
* **File:** [PDF](./02-sharp-decay-three-centers.pdf)
* **MSC (2020):** `35L65`, `35B40`, `35R35`, `35Q31`, `76N15`
* **Summary:** Establishes sharp $`L^1`$ convergence rates to the Barenblatt profile at diffusion scale $`D = (1+t)^{1/(\gamma+1)}`$ across three centers (prescribed center, limiting center of mass, and optimal translation). Obtains a two-sided characterization of all subcritical decay rates $`D^{-r}`$ ($`0 \lt r \lt \gamma+1`$) and the critical $`(1+t)^{-1}\log(1+t)`$ rate in terms of initial tail mass and truncated moments, along with lossless transfer of density bounds to normalized finite support endpoints.

### 3. Boundary regularity, position errors and optimal translations for damped Euler flow
* **File:** [PDF](./03-boundary-regularity-optimal-translations.pdf)
* **MSC (2020):** `35R35`, `35L65`, `35B40`, `35Q31`, `76N15`
* **Summary:** Proves local BV regularity of finite vacuum interface speeds and bounds normal momentum flux traces via interface trajectory curvature. Investigates edge prediction under $`L^1`$-optimal Barenblatt translations, uncovering a critical tail transition at $`r = \gamma - 2`$ ($`\gamma \gt 2`$) that governs first-order cancellation across best and worst exact minimizers, and provides trace criteria for immediate vacuum opening at an initial cut.

### 4. Affine density fitting and vacuum boundaries for the one-dimensional damped Euler equations
* **File:** [PDF](./04-affine-density-fitting-vacuum-boundaries.pdf)
* **MSC (2020):** `35L65`, `35B40`, `35R35`, `76N10`
* **Summary:** Studies instantaneous $`L^1`$-optimal affine Barenblatt fitting (eliminating both translation and dilation modes) to capture third-mode asymptotics ($`3\gamma`$) and finite exterior boundaries. Establishes the sharp class order $`D^{-\min(r, 3\gamma)}`$ for normalized finite-edge position errors under $`r`$-th spatial moments, together with general and conditional full-density bounds for unbounded states (with the sharp pointwise full-line rate at $`\gamma=3, r=8`$ remaining open).

---

## Status, AI Disclosure & Copyright

* **Status:** These manuscripts are preprints made available for academic reading, discussion, and independent peer verification.
* **AI Usage Disclosure:** Generative AI tools (e.g., [ChatGPT / Gemini, 2025–2026]) were used as assistive tools for English language polishing, literature comparison, preliminary consistency checking of intermediate arguments, and preparing this repository's documentation. All core mathematical ideas, theorem formulations, and proofs are the original work of the author. Every mathematical statement, proof step, and primary-source reference has been independently reviewed by the author, who assumes sole responsibility for all contents.
* **Copyright:** Preprint versions are shared by the author for non-commercial academic use. All rights reserved unless otherwise specified upon formal publication.
