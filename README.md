# Two-Chirality Twistor Correspondences for Einstein Geometry

**This four-paper series answers the central question of Penrose’s gravitational googly problem in two settings. How can twistor data encode both interacting chiralities of gravity and recover the Einstein geometry?**

- **Analytic Einstein geometry (Papers 1–2).** A convergent nonlinear twistor correspondence recovers every marked local analytic Einstein germ for any cosmological constant and every Weyl type. Compatible source atlases extend the correspondence to global holomorphic spin Einstein four-manifolds.
- **Smooth Lorentzian gravity (Papers 3–4).** Every marked smooth vacuum germ at $\Lambda=0$, including every nonanalytic germ, admits a presentation by two CR cohomology classes on a hypersurface twistor space. The correspondence extends to globally hyperbolic vacuum spacetimes and, under the stated hypotheses, to smooth families and spacetime bundles.

In both settings, twistor data determine the geometry, and the inverse correspondence recovers the data up to the specified comparisons.

**Lean 4.** The main local analytic correspondence of Paper 1, culminating in Theorem 9.12, has been formalized and machine-verified.

## Start with the illustrated overviews

Each PDF introduces the construction through examples and links the main claims to their proofs in the full paper.

| Setting | Local geometry | Global geometry |
| --- | --- | --- |
| **Analytic Einstein**<br>Any fixed $\Lambda$ | **[Paper 1 · PDF · 9 pages](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/main/overview/analytic-einstein-overview-v1.0.pdf)**<br>Two twistor classes and analytic Einstein germs | **[Paper 2 · PDF · 8 pages](https://github.com/lioristhmus/global-twistor-sources/blob/main/overview/global-twistor-sources-overview-v1.0.pdf)**<br>Null monodromy and global twistor sources |
| **Smooth Lorentzian**<br>$\Lambda=0$ | **[Paper 3 · PDF · 9 pages](https://github.com/lioristhmus/smooth-twistor-germs/blob/main/overview/smooth-twistor-germs-overview-v1.0.pdf)**<br>Hypersurface twistor classes and smooth vacuum germs | **[Paper 4 · PDF · 10 pages](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/main/overview/smooth-global-twistor-sources-overview-v1.0.pdf)**<br>Global wave kernels and smooth twistor sources |

[Full papers and supplements](#the-four-paper-series) · [Lean 4](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean) · [Proof blueprint](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean/blob/main/BLUEPRINT-9.12.md)

---

## The Four-Paper Series

The global constructions use one pair of classes per chart, together with compatible comparisons on overlaps.

| # | Scope | Paper & Links | Construction and result |
| --- | --- | --- | --- |
| **1** | **Local · Analytic**<br>Any fixed $\Lambda\in\mathbb{C}$ | **A projective twistor correspondence for local analytic Einstein germs** *(v1.2)*<br>**[Overview · 9 pp.](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/main/overview/analytic-einstein-overview-v1.0.pdf)** · [Full PDF](https://github.com/lioristhmus/projective-twistor-einstein-germs/releases/download/paper-v1.2/projective-twistor-einstein-germs-v1.2.pdf) · [Repo](https://github.com/lioristhmus/projective-twistor-einstein-germs) · [Hexagon v3](https://hexagonmath.org/2611.00123v3) · [Zenodo](https://doi.org/10.5281/zenodo.25309051) · [Lean 4](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean) · [Computations](#paper-1-local-analytic-einstein-germs) | Given the marking and cosmological constant, two analytic Čech classes of weights $+2$ and $-6$ on the fixed flat twistor germ determine each finite reconstruction step ([Prop. 5.9](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L1171)). Comparison with the Cartan construction proves convergence of the contact and optical transition maps and their inverses ([Thm. 6.3](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L1301)). The construction recovers every marked local analytic Einstein germ, of any Weyl type ([Thm. 2.4](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L229)). |
| **2** | **Global · Analytic**<br>Any fixed $\Lambda\in\mathbb{C}$ | **Global twistor sources for analytic Einstein spacetimes** *(v1.0.1)*<br>**[Overview · 8 pp.](https://github.com/lioristhmus/global-twistor-sources/blob/main/overview/global-twistor-sources-overview-v1.0.pdf)** · [Full PDF](https://github.com/lioristhmus/global-twistor-sources/releases/download/v1.0.1/global-twistor-sources-en-v1.0.1.pdf) · [Repo](https://github.com/lioristhmus/global-twistor-sources) · [Hexagon v2](https://hexagonmath.org/2611.00425v2) · [Zenodo](https://doi.org/10.5281/zenodo.24239028) · [Computations](#paper-2-global-analytic-einstein-spacetimes) | The atlas supplies a complex point manifold, local pairs from Paper 1, and overlap comparisons with spin lifts ([Def. 5.1](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L1349)). Gluing the local geometries along these comparisons gives the global Einstein metric ([Thm. 5.6](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L1527)). These atlases, two null-monodromy descriptions, and holomorphic spin Einstein four-manifolds form four equivalent categories. |
| **3** | **Local · Smooth**<br>$\Lambda=0$ | **A two-chirality twistor correspondence for smooth Lorentzian Ricci-flat germs** *(v1.1)*<br>**[Overview · 9 pp.](https://github.com/lioristhmus/smooth-twistor-germs/blob/main/overview/smooth-twistor-germs-overview-v1.0.pdf)** · [Full PDF](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/smooth-twistor-germs-en-v1.1.pdf) · [Repo](https://github.com/lioristhmus/smooth-twistor-germs) · [Hexagon v3](https://hexagonmath.org/2611.00698v3) · [Zenodo](https://doi.org/10.5281/zenodo.24498374) · [Computations](#paper-3-smooth-lorentzian-vacuum-germs) | Two admitted CR classes on the fixed space $\mathbb{R}^3\times\mathbb{CP}^1$ ([Def. 3.11](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2195)) supply the free data. Three negative contact responses yield the flat scalar and York inverses ([Thm. 4.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3375)). Using these operators, the construction computes the nonlinear correction that produces vacuum initial data $(h,K)$ ([Thm. 4.18](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3984)). Classical Cauchy development then gives the metric at its physical scale. Conversely, every marked smooth vacuum germ admits such a presentation ([Thm. 5.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4615)). |
| **4** | **Global · Smooth**<br>$\Lambda=0$ | **Global wave completion and recognition of smooth twistor sources** *(v1.1)*<br>**[Overview · 10 pp.](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/main/overview/smooth-global-twistor-sources-overview-v1.0.pdf)** · [Full PDF](https://github.com/lioristhmus/smooth-global-twistor-sources/releases/download/v1.1/smooth-global-twistor-sources-en-v1.1.pdf) · [Repo](https://github.com/lioristhmus/smooth-global-twistor-sources) · [Hexagon v2](https://hexagonmath.org/2611.00888v2) · [Zenodo](https://doi.org/10.5281/zenodo.24498661) · [Computations](#paper-4-global-wave-completion) | Paper 3 constructs the local metrics from the class pairs in each chart. An atlas supplies their overlap and spin comparisons and must pass the quotient and global hyperbolicity tests ([Def. 11.2](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L2580)). The atlas admits a global completion ([Thm. 1.4](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L156)). The wave construction on a given metric ([Thm. 1.1](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L97)) and recognition of an independently supplied source ([Thm. 1.2](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L115)) are separate results. Recognition and atlas completion extend to finite-dimensional families on locally common-Cauchy vacuum spin spacetime bundles ([Thm. 1.5](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L189)). |

---

## Where to Start

- **Twistor gravity — From free curvature data to convergent reconstruction.** [Paper 1, Thm. 3.1](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L278) identifies the two classes with the free curvature data at a point. [Lemma B.3](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L2575) controls nonlinear insertions in the curvature recursion. [Theorem B.4](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L2703) bounds the coefficients at every order. These bounds give convergence of the curvature flows ([Thm. 3.3](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L397)). [Section 5](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L662) constructs the contact and optical transition maps from the original pair. [Theorem 6.3](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L1301) proves that these maps and their inverses converge on a common domain. For Penrose’s active patching, see the projective Heisenberg operator model in [Thm. 9.12](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L2043).
- **Schwarzschild — Horizon-crossing optics and the comparison with Adamo et al.** [Paper 1, Prop. 10.5](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L2221) gives piecewise finite-readout optical bounds for a compact family of nonradial trajectories crossing the future horizon. [Appendix K.5](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/release/paper-v1.2/manuscript.md?plain=1#L6951) fixes the projector and residue conventions for comparing local primitives. [Paper 4, §17.3](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L4502) compares the solution-generating criterion of Adamo et al. with the goals and inputs of the two-chirality correspondence.
- **Global twistor geometry — Null monodromy and the Nariai obstruction.** Null monodromy and parametrized incidence give an equivalence between four descriptions of global holomorphic Einstein geometry, from atlases of two-class data to oriented spin Einstein four-manifolds ([Paper 2, Thm. 1.1](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L449)). Nariai spacetime shows why the choice of description matters. No Hausdorff contact space carries the full complex skies over all its real points ([Thm. 8.2](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L1986)), and in the product complexification each real point sky has nonclosed saturation ([Thm. 8.6](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L2170)).
- **Smooth vacuum gravity — Two-class presentations of every marked Lorentzian vacuum germ.** For the local correspondence, see [Paper 3, Thm. 1.1](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L48). To see why the constructed data satisfy the vacuum constraints, follow the [vanishing of the constraint defect](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4038) and the [identification of the resulting correction](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4049) in the proof of Theorem 4.18. For the inverse operators, see [Thm. 4.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3375) and the [computational check](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/computations/green.py). In the converse direction, a relative extension based on Czimek’s exterior construction gives a presentation for every such germ ([Thm. 5.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4615), [App. B](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L8083)).
- **Microlocal analysis / AQFT — Four Cauchy traces determine the global Hadamard singularity class.** Among scalar bisolutions modulo smooth kernels, the four traces on the entire product of one Cauchy hypersurface with itself characterize the canonical class ([Paper 4, Thm. 4.4](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L843) and [Thm. 4.5](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L901)). A flat-torus example shows why the full product matters. Its bisolution vanishes near the diagonal yet has singularities at distant pairs of points ([Ex. 4.7](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L952), [code](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/main/computations/check.py)).
- **Families of spacetimes and smooth base change.** On a spacetime bundle over a finite-dimensional base with locally common Cauchy hypersurfaces, the scalar wave kernels define one class modulo kernels smooth jointly in the parameter and both spacetime variables. Forming this class commutes with every smooth base change ([Paper 4, Thm. 14.13](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L3570)). Compact Cauchy hypersurfaces guarantee the local common-Cauchy condition ([Cor. 14.16](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L3753)). A flat torus family over the circle illustrates the construction with nontrivial monodromy ([Ex. 14.17](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L3761)).
- **Mathematical GR / PDE — Analytic persistence for compact Cauchy data.** Every smooth globally hyperbolic vacuum development of compact connected analytic Cauchy data admits a unique compatible real-analytic structure in which the metric and initial embedding are analytic ([Paper 4, Appendix A, Thm. A.4](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L4743)). The proof uses no twistor-correspondence inputs. Theorem 16.8 uses this result to identify the smooth and analytic maximal developments.
- **Category theory — Descent and terminal developments.** Compatible local twistor atlases descend under the global admission conditions, and global completion is fully faithful. For fixed marked vacuum initial data, the maximal globally hyperbolic development corresponds to a terminal object in the category of twistor source developments ([Paper 4, Thms. 1.3–1.4](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L132)).

---

## Computational Supplements

Each supplement includes the inputs, software environment, negative controls, recorded results, and checksums needed to reproduce its calculations. The checks cover selected identities and examples. The arguments for analytic convergence, topology, and categorical equivalence are given in the manuscripts.

### Paper 1. Local analytic Einstein germs

The 28 records include exact checks of twistor formulas and numerical diagnostics for the record recursion. The `independent/` directory contains cross-checks using a second implementation. [Check index](https://github.com/lioristhmus/projective-twistor-einstein-germs/blob/paper-v1.2/computations/CHECKS.md) · [Supplement ZIP](https://github.com/lioristhmus/projective-twistor-einstein-germs/releases/download/paper-v1.2/local-einstein-computations-0.2.0-r3.zip)

### Paper 2. Global analytic Einstein spacetimes

The 68 symbolic checks cover Nariai curvature, null and conic geometry, tractor normalizations, and curvature and contracted Bianchi identities in Gaussian coordinates. [Check index](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/computations/CHECKS.md) · [Source ZIP including the supplement](https://github.com/lioristhmus/global-twistor-sources/releases/download/v1.0.1/global-twistor-sources-v1.0.1-source.zip)

### Paper 3. Smooth Lorentzian vacuum germs

The additional experiments test York inversion, free-space transport, and reconstruction and extension of a smooth nonanalytic vacuum plane wave. [Original checks](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/computations/README.md) ([ZIP](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.0/smooth-twistor-germs-computations-v1.0.zip)) · [Additional experiments](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/additional-computations/paper3-smooth-twistor-additional-computations-2026-11-24-r2/README.md) ([ZIP](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/paper3-smooth-twistor-additional-computations-2026-11-24-r2.zip)).

### Paper 4. Global wave completion

The additional experiments follow wave kernels on Kasner and torus backgrounds, including Cauchy-surface transport and singularities away from the diagonal. [Original checks](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/computations/README.md) ([ZIP](https://github.com/lioristhmus/smooth-global-twistor-sources/releases/download/v1.0/smooth-global-twistor-sources-computations-v1.0.zip)) · [Additional experiments](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/additional-computations/paper4-global-wave-additional-computations-2026-11-24-r2/README.md) ([ZIP](https://github.com/lioristhmus/smooth-global-twistor-sources/releases/download/v1.1/paper4-global-wave-additional-computations-2026-11-24-r2.zip)).

---

## Logical Architecture & Modularity

The smooth Lorentzian construction in Papers 3–4 is independent of the analytic construction in Papers 1–2. The two branches meet in the comparisons on the analytic locus (Paper 3 §9 and Paper 4 §§15–16). Paper 4 Appendix A proves analytic persistence directly for compact analytic Cauchy data. Theorem 16.8 and Corollary 16.9 use it to compare marked developments.

```mermaid
---
config:
  theme: neutral
  block:
    padding: 20
  themeCSS: |
    .flowchart-link[id$="-P1-P3"], .flowchart-link[id$="-P2-B4"], .flowchart-link[id$="-P4-B4"] {
      stroke-dasharray: 5 4 !important;
    }
---
block-beta
    columns 3
    Analytic["Analytic Branch<br/>(arbitrary Λ ∈ ℂ)"] space Smooth["Smooth Lorentzian Branch<br/>(Λ = 0, independent of 1–2)"]
    P1["Paper 1: Local Analytic<br/>(T₀ Čech pairs, optical bundle,<br/>Heisenberg operator model,<br/>Schwarzschild)"] space P3["Paper 3: Local Smooth<br/>(CR pairs on ℝ³×ℂℙ¹,<br/>3-response York inverse,<br/>Czimek exterior extension,<br/>covariant wave kernel)"]
    P2["Paper 2: Global Analytic<br/>(Source atlases, null monodromy,<br/>parametrized incidence,<br/>Nariai obstructions)"] space P4["Paper 4: Global Smooth<br/>(4-trace global wave class,<br/>causal embeddings,<br/>atlas completion,<br/>maximal developments, families)"]
    A4["Paper 4, Appendix A<br/>(Thm. A.4)<br/>(No twistor inputs: analytic<br/>persistence for compact Cauchy data)"] space B4["Paper 4, §§15–16<br/>(Thm. 16.8, Cor. 16.9)<br/>(Analytic–smooth maximal<br/>source comparison)"]
    P1 --> P2
    P3 --> P4
    P1 -- "Analytic locus<br/>(Paper 3 §9)" --> P3
    P2 --> B4
    P4 --> B4
    A4 --> B4
    classDef paper fill:#f5f5f5,stroke:#000000,stroke-width:1px,color:#111111
    class P1,P2,P3,P4,A4,B4 paper
    style Analytic fill:transparent,stroke-width:0px
    style Smooth fill:transparent,stroke-width:0px
```

---

## Preprint Status & Lean Formalization

All four manuscripts are unrefereed preprints on classical four-dimensional gravity. For the scope of the classical wave and operator constructions, see [Paper 4, §17.2](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.md?plain=1#L4490). Critical scrutiny, counterexamples, and independent verification of the manuscripts are welcome.

**What Lean verifies in Paper 1.** Theorem 2.4 gives the geometric correspondence. Theorem 6.3 proves that the prescribed finite reconstructions agree at every order with the Taylor jets of a common analytic representative and that the series converge at ε = 1. Theorems 9.10–9.12 relate the geometry to independently specified operator data. A single family of comparison maps preserves the two original classes in both directions. [Guide to the correspondence](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean/blob/main/CORRESPONDENCE.md)

The Lean proofs and blueprint refer to manuscript v1.1. The current paper (v1.2) retains the theorem and equation numbers and clarifies the hypotheses on families and both inverse comparisons. The formalization excludes the Schwarzschild application in §10 and Appendix K. It uses some auxiliary results in the specific forms needed for the main correspondence.

The [44 checked declarations](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean/blob/main/blueprint/dependencies.md) have a combined import graph of 9,397 project modules. Axiom checks for all 44 reported only `propext`, `Classical.choice` and `Quot.sound`. [Build and verification instructions](https://github.com/lioristhmus/projective-twistor-einstein-germs-lean#main-formalization)

---

**Licenses:** Manuscripts, documentation, and recorded data are **CC BY 4.0**; code is **Apache-2.0**.
