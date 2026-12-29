# Sharp Sample Complexity for Distributionally Robust PAC Learning

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-exponential-kl-boundary-in-robust-pac-learning.html) | [DOI](https://doi.org/10.5281/zenodo.25765519)

How many labeled examples are needed for distributionally robust PAC learning under a divergence constraint?

For binary classification, a divergence ball transforms the nominal probability of error into a robust risk. The hardest interval in square-root probability determines the agnostic sample complexity for every continuous concave risk transformation. A single learner attains the bounds without knowing the transformation. For a fixed positive Kullback–Leibler radius ρ, the number of examples scales as (d + log(1/δ)) exp(ρ/ε)/ε, where d is the VC dimension, δ the failure probability and ε the target excess risk. The analysis covers varying Cressie–Read orders and radii, the additional cost of proper learning, and a smooth divergence whose hardest errors occur at intermediate probabilities.

Keywords: distributionally robust PAC learning, f-divergences, binary classification, sample complexity

First release: [paper](main_2026-08-06.pdf) and [supplement](supplement_2026-08-06.pdf).
