# Research agenda

## Central question
Which aesthetic properties of color compositions can be mathematically described, and under which transformations do they remain invariant?

ColorGen originated as a 3D extension of geometric harmony templates in CIELAB using Delta E76. Rigid rotations preserve Euclidean distances; uniform scaling preserves distance ratios. Neither guarantees harmony. This is the starting hypothesis, not a result.

## Research program
1. Chromatic geometry: compare CIELAB, OKLab, CAM16-UCS and CIEDE2000; distinguish coordinate geometry from perceptual metrics.
2. Chromatic intervals: study directed differences, magnitude, orientation, absolute color and viewing conditions.
3. Harmony: reproduce published pair and multi-color models; compare geometric rules, empirical potentials and learned models.
4. Invariance: compare geometric, perceptual and aesthetic transformations. Define composition C in a 3n-dimensional configuration space and candidate descriptor vector Phi(C) (harmony, tension, balance, unity, complexity, contrast). These dimensions require operational definitions and validation.
5. Transformation: investigate constrained paths tangent to the null space of the Jacobian of Phi, with iterative correction, gamut constraints and explicit target changes. Local first-order preservation is not global invariance. Compare pairwise matrices and higher-order descriptors; identical scores need not imply equivalent compositions.
6. Syntax and notation: explore reusable interval structures, transformation composition and medium-independent scores. Do not assume a group structure or musical equivalence without proof.

## First experiment
Randomize in-gamut color pairs across interval lengths, orientations, centers and spaces. Compare rigid rotations and model-preserving transformations against published baselines and controls. Separate harmony, preference, tension and perceived similarity. Control background, size, viewing conditions and order; avoid clipping. Pilot online, then calibrated validation. Preregister hypotheses, power analysis, exclusions and analysis; hold out observers and stimuli. Report uncertainty, failures and negative results. No participant collection without maintainer approval.

## Prior art and scope
See [bibliography](BIBLIOGRAPHY.md). Empirical harmony fields, geometric rules and learned compatibility manifolds already exist. Harmonic invariance and composition algebra are candidate research gaps, not established novelty.

## Later extensions
Contextual induction (Albers), spatial area and adjacency (Gartside), joint gamut mapping, temporal harmony, culturally situated aesthetics, evolutionary optimization and reproducible AI benchmarks. These support the central question rather than competing with it.