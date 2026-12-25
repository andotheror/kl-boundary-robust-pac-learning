# The Exponential KL Boundary in Robust PAC Learning

How many training examples does robust classification require when a test distribution can differ from the training distribution within a relative entropy ball?

[Full text](https://andotheror.github.io/p/the-exponential-kl-boundary-in-robust-pac-learning.pdf) | [Paper page](https://andotheror.github.io/p/the-exponential-kl-boundary-in-robust-pac-learning.html) | [DOI](https://doi.org/10.5281/zenodo.21827354)

## Abstract

Distributionally robust PAC learning under Cressie--Read balls has polynomial sample complexity for every fixed order above one. The Kullback--Leibler endpoint was left open because it amplifies rare events on a different scale. We determine that endpoint.

Let $\rho>0$ be fixed. For binary classification with zero-one loss, both realizable and agnostic KL-robust learning have sample complexity

$$\Theta_{\rho}\\!\left(\frac{e^{\rho/\epsilon}}{\epsilon}\bigl(d+\log(1/\delta)\bigr)\right)$$

samples, where $d$ is the VC dimension. The realizable statement is sharp without logarithmic factors. It follows from an exact reduction to ordinary PAC learning at the nominal accuracy $A_{\rho}(\epsilon)\sim e^{-1}\epsilon e^{-\rho/\epsilon}$. The agnostic result requires a different argument. Relative-VC control of ERM loses a factor of order $1/\epsilon$ at this singular endpoint. We combine a recent small-error improper learner with ERM. A new inverse-geometry dichotomy shows that multiplicative comparator slack is harmless exactly where the ERM logarithm is costly, and conversely. Validation between the two candidates gives the same sharp rate as in the realizable case.

We also resolve the singular transition from Cressie--Read to KL. If the order is $k=1+\lambda\epsilon/\rho$, the inverse nominal scale has exponent $(\rho/\epsilon)\log(1+\lambda)/\lambda$. This boundary layer interpolates continuously between KL and every near-KL polynomial regime, and shows that the limits $k\downarrow 1$ and $\epsilon\downarrow 0$ do not commute.

## Main results

**Theorem (Exact realizable reduction).** For every hypothesis class $\mathcal H$ and every $\epsilon,\delta\in(0,1)$,

$$M^{\mathrm{real}}_{\mathrm{KL}}(\epsilon,\delta,\mathcal H) = M^{\mathrm{real}}_{\mathrm{PAC}}(A_\rho(\epsilon),\delta,\mathcal H).$$

If $\mathrm{VC}(\mathcal H)=d<\infty$ and $|\mathcal H|\geq 3$, then for sufficiently small $\epsilon,\delta$,

$$M^{\mathrm{real}}_{\mathrm{KL}} = \Theta_\rho\\!\left(\frac{e^{\rho/\epsilon}}{\epsilon}\bigl(d+\log(1/\delta)\bigr)\right).$$

Robust realizable PAC at KL accuracy $\epsilon$ is exactly ordinary realizable PAC at the shrunken accuracy $A_\rho(\epsilon)$, with $A_\rho(\epsilon)\sim e^{-1}\epsilon e^{-\rho/\epsilon}$.

**Theorem (Agnostic KL complexity).** Fix $\rho>0$ and let $\mathrm{VC}(\mathcal H)=d<\infty$. There are $C_\rho,\epsilon_\rho>0$ such that

$$M^{\mathrm{agn}}_{\mathrm{KL}}(\epsilon,\delta,\mathcal H) \leq C_\rho\\,\frac{d+\log(1/\delta)}{A_\rho(\epsilon)}\qquad(0<\epsilon\leq\epsilon_\rho),$$

and if $|\mathcal H|\geq 3$ a matching lower bound holds. The agnostic exponent is therefore the same $\Theta_\rho\\!\left(e^{\rho/\epsilon}/\epsilon\right)$ as the realizable case, with no polynomial-prefactor gap.

The upper bound splits the sample into three constant fractions: a small-error improper learner on the first, ordinary ERM on the second, and relative validation on the third. A new inverse-geometry dichotomy shows that comparator slack is harmless exactly where the ERM logarithm is costly, and conversely.

**Theorem (KL inverse geometry).** The rare-event scale $A_\rho(q)$ (the smaller Bernoulli probability satisfying $\mathrm{kl}(q\\|p)=\rho$) obeys

$$e^{-1}q\\,e^{-\rho/q}\leq A_\rho(q)\leq q\\,e^{-\rho/q},\qquad A_\rho(q)\sim e^{-1}q\\,e^{-\rho/q}.$$

Multiplicative slack on the target scale $A_\rho(\epsilon)$ translates to constant slack on the robust accuracy $\epsilon$. This is the identity that makes both the realizable reduction and the agnostic dichotomy tight.

**Theorem (Near-KL boundary).** Fix $\rho>0$ and $\lambda>0$, and let $k_q=1+\lambda q/\rho$. As $q\downarrow 0$,

$$A_{k_q,\rho}(q) = e^{-1}q\\,\exp\\!\left\\{-\frac{\rho}{q}\\,h(\lambda)\right\\}(1+o(1)),\qquad h(\lambda)=\frac{\log(1+\lambda)}{\lambda}.$$

At the continuous endpoint $\lambda=0$, $h(0)=1$ and the identity reduces to the KL scale above. The boundary layer $k=1+\Theta(\epsilon/\rho)$ interpolates continuously between KL and every Cressie--Read polynomial regime, showing $k\downarrow 1$ and $\epsilon\downarrow 0$ do not commute.

## Keywords

distributionally robust learning, PAC learning, VC dimension, Kullback--Leibler divergence, Cressie--Read divergence, sample complexity, rare-event inflation, small-error learning, agnostic learning, boundary layer

## Files

- `main_2026-08-06.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-06.pdf.ots`.
- `supplement_2026-08-06.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_2026-08-06.pdf.ots`.
- source: `aistats2027.sty`, `main_2026-08-06.tex`, `references.bib`, `supplement_2026-08-06.tex`.
