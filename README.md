# Entropy loss at sparse random times

**Zhouding Liu** · Research preprint · 28 December 2026

[Read the paper](Sparse_Entropy.pdf) · [LaTeX source](Sparse_Entropy.tex)

## The Rudolph–Weiss conjecture on quasi-spread sets

D. J. Rudolph and B. Weiss, [Entropy and mixing for amenable group actions](https://doi.org/10.2307/121130), *Annals of Mathematics* **151** (2000), 1119–1150. See [p. 1125, between Definitions 2.8 and 2.9](https://arxiv.org/pdf/math/0005304#page=7).

If a factor chooses the times at which we observe a relatively K system, does large separation alone guarantee that the joint conditional entropy is close to the sum of the individual conditional entropies? The authors conjectured that it does not. The question concerns the extension of Theorem 2.7 to variable sets of times. Their Theorems 2.12 and 2.13 assume uniformity.

## Results in this manuscript

- **Example 1.1 confirms the conjecture.** With two independent fair-bit sequences, a factor can select a random translate of an arithmetic progression of any length and gap so that every observation reads the same bit. The loss per observation attains its binary maximum.
- **Theorem 1.2 computes the worst asymptotic loss.** For a fixed quasi-spread sequence over a free ergodic probability-preserving action of a countably infinite amenable group, count the visits to a small set beyond the first visit in each sample. Normalize by sample size, take the upper limit of the maximum expected fraction and then let the measure budget go to zero. Multiplying by log q gives the exact worst loss for q labels. A single partition of one Bernoulli extension attains it.
- **Corollary 1.3 gives a necessary and sufficient condition** for entropy mixing in all relative CPE extensions. Testing binary observations on the fair Bernoulli product suffices. Equation (2.2) expresses the small-set condition by counting how many samples contain each orbit point.

This preprint addresses the sampling question. It does not assume that every choice of observation times is measure preserving.

## Build

Run `pdflatex Sparse_Entropy.tex` twice with a standard TeX Live installation.

**Keywords** · Daniel J. Rudolph, Benjamin Weiss, quasi-spread, quasi spread sets, uniformity, relative K, completely positive entropy, entropy mixing, conditional entropy, amenable groups, Bernoulli shifts, orbit equivalence.
