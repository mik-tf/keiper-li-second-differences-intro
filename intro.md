---
title: 'Does the curve of the Li coefficients ever bend the other way? `\\[1.2ex]\large\itshape`{=latex} Introductory text to Sign changes of Keiper-Li second differences'
description: "An introduction, without needing equations, to the Li coefficients, a list of numbers built from the Riemann zeta function, and to the question of when their second differences change sign: the reader will understand what was proved and what is not claimed about the Riemann hypothesis. Version 1.0.3 corrects four statements of version 1.0.2."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "Does the curve of the Li coefficients ever bend the other way?"
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
---

DOI of this text: [doi:10.5281/zenodo.24577183](https://doi.org/10.5281/zenodo.24577183)

This is an introductory text to the research paper *Sign changes of Keiper-Li second differences* [[Per26]](https://doi.org/10.5281/zenodo.24447746), by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are proved, which are certified by computer with error bars, and which are only computed.

One caution comes first, because the paper itself says it plainly. The paper is about the sign of a certain sequence of numbers. It does not prove the Riemann hypothesis (RH) and it does not disprove it. Neither of its two results contradicts the Riemann hypothesis or Li's criterion, which concern the sign of the Li coefficients themselves, not of the sequence studied here.

> **Status as of 2 December 2026:** on 20 November 2026 Alpöge announced a proof of the Riemann hypothesis, together with a Lean 4 formalization. The Lean FRO and Mathlib Initiative report that the formal proof was checked by the Lean kernel and by independent third-party checkers, and Rubinstein reports that all modules compile, that the five main theorems use only the three standard axioms, and that the independent kernel nanoda found no error (21 November 2026), so, according to these two reports, RH is machine-checked. It is not yet refereed: as of 2 December 2026 the announcement has not been peer reviewed; a working draft by Rubinstein reduces the main inequality to numbered hypotheses that it does not prove, and a written proof of RH, following Alpöge's construction and claiming to be complete, not refereed, was posted on 27 November [[Liu26]](https://arxiv.org/abs/2611.38136), which the author of the paper has not checked. Both results of the paper are unconditional: they assume neither the Riemann hypothesis nor any independence hypothesis, so they do not depend on Alpöge's proof. This note says neither that RH is open nor that it is proved.

# A list of numbers that knows about the zeta function

The Riemann zeta function has famous zeros (the nontrivial ones), and the Riemann hypothesis (RH) says that they all lie on one straight line. A proof was announced on 20 November 2026 (see the status above). Over the years, many different statements have been shown to be equivalent to it. One of them, due to Xian-Jin Li, is about a list of numbers $\lambda_1, \lambda_2, \lambda_3, \dots$, the **Li coefficients**. Each one is computed from the zeros of zeta. **Li's criterion** says that RH is true if and only if every number in the list is at least zero.

The first values are small and positive, and they grow. Think of the list as the heights of points on a curve. To the eye, the curve climbs smoothly and bends upward like a bowl. Two things are worth keeping apart. The **sign of the numbers themselves** is what Li's criterion is about. The **bend of the curve** is a different question, and it is the one the paper studies.

# The bend of a curve

How do you measure the bend of a curve made of points? Take three neighbours. If the middle one lies below the straight line between the other two, the curve bends upward there, like a bowl. If it lies above, the curve bends downward, like a hill. The number that records this is the **second difference**: the right neighbour, plus the left neighbour, minus twice the middle one. The paper calls it $c_n$.

- If $c_n$ is positive, the curve bends upward at the point $n$.
- If $c_n$ is negative, the curve bends downward there.

The sequence $c_n$ is not new. Keiper studied it in 1992, and showed that if RH is true, then all the $c_n$ stay small, never larger than about $0.046$ in size. Conversely, if they stay bounded, RH is true. Keiper did not say anything about the **sign** of $c_n$. Later, Xiao studied the same sequence and made a natural conjecture: from the second term on, every $c_n$ is positive. In other words, the curve of Li coefficients always bends upward.

There was good reason to believe it. The first values $c_1, c_2, c_3, \dots$ are all positive, and a picture of the Li coefficients looks like a bowl.

# What is proved: the bend must flip, forever

The first result, Theorem 1 of the paper, is that Xiao's conjecture is false, and for a reason that does not need a computer. It is **proved** that $c_n$ is positive for infinitely many $n$ and negative for infinitely many $n$. The proof assumes nothing about where the zeros of zeta lie. It holds whether RH is true or not.

The idea fits in a few lines. Put all the numbers $c_n$ into one function, as the coefficients of a power series (an endless sum of powers of one variable). A power series lives on a disc, and the edge of the disc is set by the nearest singular point of the function (a point where it breaks down, for instance by blowing up). For this function the singular points come from the zeros of zeta, and they lie on or near a circle of radius one. Now suppose the $c_n$ were eventually all positive (or all negative). A classical theorem of Pringsheim says that a power series with positive coefficients must be singular at the point where its disc ends on the positive axis. Along the segment of the positive axis strictly between 0 and 1 (the red line in the figure below) the function has no singular point. If the disc ended before the point 1, Pringsheim's theorem would need a singular point on that red line, and there is none. If the disc reaches the circle of radius one, it ends on the positive axis at the point 1, where the function is singular, so Pringsheim's theorem alone gives no contradiction. For that case the paper compares how fast the function grows near a singular point on the circle (like 1 divided by the distance to it) with how fast it grows along the red line towards the point 1 (far more slowly, like a logarithm). The two do not match. Either way, the signs cannot settle down. The argument is classical, in the spirit of a theorem of Landau on sign changes, and the paper claims no novelty beyond the statement.

![The singular points of the function, one for each of the first ten zeros and their mirror images below the axis (blue dots), lie on a circle of radius one, because these zeros lie on the line of the Riemann hypothesis. They crowd towards the point $z = 1$ at the end of the red segment, as the right panel shows by magnifying the arc near that point. The proof compares the function near these points with its growth along the red segment. This is computed, and drawn to scale.](figures/intro_fig3_poles.png){width=92%}

The paper adds a second proof of the same statement, which splits into two cases, RH false and RH true, and reaches the same conclusion in each. So Theorem 1 holds on both sides of the great question. It does not tell us where the first negative value is. That is the second result.

# What is certified: the first flip is at $n = 118$

The second result, Theorem 2, is a finite computation, certified by computer. It says that $c_1, c_2, \dots, c_{117}$ are all positive, and that $c_{118}$ is negative, about $-0.000271$. So Xiao's conjecture holds up to $n = 117$ and then fails. (In Xiao's own numbering the first failure is at 119, because he counts one step later.)

![The second differences $c_n$ for $n$ from 1 to 300. Blue: positive, so the curve of Li coefficients bends upward. Red: negative, so it bends downward. The vertical dotted lines mark the five places where the sign changes, at $n = 118, 145, 200, 241$ and $293$. The values are floating-point numbers (ordinary computer decimals, with rounding) from a public table. The signs of $c_1, \dots, c_{118}$ are certified.](figures/intro_fig1_signs.png){width=92%}

The word **certified** means that every number in the computation is carried together with a rigorous band of error, a method called interval arithmetic. The computer does not print a decimal that looks right. It proves, step by step, that each value lies inside a stated interval. For $c_{118}$ the paper gives the interval between $-2.71044467117 \cdot 10^{-4}$ and $-2.71044467115 \cdot 10^{-4}$. In the first of the two runs, the error of the approximation the computation starts from is bounded by about $2 \cdot 10^{-160}$, before it is carried through the later steps. The final interval for $c_{118}$ is narrower than $10^{-100}$.

![A close-up of $c_n$ for $n$ from 100 to 130. The dots fall steadily and cross zero between $n = 117$ and $n = 118$. The circled red dot is $c_{118}$, the first negative value. These are table values in floating point. Only $c_{118}$ carries a certified interval, and the interval is far narrower than the circle that marks it.](figures/intro_fig2_zoom.png){width=92%}

The wave in Figure 2 is the whole story. Each zero of zeta contributes a small rotating term to $c_n$, and together these terms add up to a slowly oscillating sequence. At first the upward push wins. Then the oscillation drags the sequence below zero, and it keeps going up and down.

# How the result was checked

The certifying program uses only the standard library of Python. The first run takes about a second, and a second run with different settings agrees with it. The error bounds were derived by hand in an appendix of the paper, and the program adds them to its numbers before it uses those numbers any further.

A second, independent route uses the arbitrary-precision library Arb and a different way to reach the coefficients. It confirms that $c_{118}$ is negative and that $c_2, \dots, c_{117}$ are positive. It does not cover $c_1$. It finds the value of $c_{118}$ with an error smaller than $10^{-800}$.

A third check is not a proof but a comparison. A public table of Li coefficients, computed by Johansson, gives for $c_{118}$ the value $-2.7104446711617 \cdot 10^{-4}$. That agrees with the certified value to 13 significant digits.

The paper says plainly that the program has not been reviewed by a third party and has not been formalised in a proof assistant (a program that checks every step of a proof). The result is computer-assisted, and it is labelled so.

# Beyond the first flip

![What is established. Proved: infinitely many positive and infinitely many negative $c_n$, without assuming RH. Certified by computer: $c_1, \dots, c_{117}$ positive and $c_{118}$ negative. Computed, not certified: the many sign changes after that.](figures/intro_fig4_coverage.png){width=88%}

After $n = 118$ the paper does not claim proofs, but a numerical remark. This is **computed**, in floating point, from the public table, and it is not certified. Below $n = 3000$ the sign of $c_n$ changes 66 times. The first runs of constant sign begin at $n = 118$ (negative), $145$ (positive), $200$ (negative), $241$ (positive) and $293$ (negative). Over that range the largest value is about $0.046$, reached at $n = 1$, and the smallest is about $-0.017$.

# What this note does not claim

It does not prove RH and it does not disprove it. The sign of $c_n$ is not the sign of the Li coefficients, and Li's criterion is about the second one. The paper itself notes that neither of its results contradicts RH or Li's criterion. It does not claim anything about where the zeros of zeta lie.

It does not say that the sign changes continue forever with a pattern. What is proved is only that both signs occur infinitely often. The count of 66 changes below $n = 3000$ is a computed observation.

It does not claim a complete survey of the literature. The paper lists what it searched, among them the work of Keiper, Xiao, Bombieri and Lagarias, Arias de Reyna, Voros, Maślanka, and Merlini, Sala and Sala. None of these states the sign behaviour of $c_n$, so, to the author's knowledge, both results are new. The paper says that its search was not exhaustive. The method of the first result is classical and elementary.

# Where to go next

- The paper itself [[Per26]](https://doi.org/10.5281/zenodo.24447746), with the proofs, the error bounds, the certificates and the scripts.
- The public code and certificates, at [github.com/mik-tf/keiper-li-second-differences](https://github.com/mik-tf/keiper-li-second-differences).

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *Sign changes of Keiper-Li second differences*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24447746](https://doi.org/10.5281/zenodo.24447746)

# References {-}

[Liu26] B. Liu, *On a complete written proof of the Riemann Hypothesis*, preprint, arXiv:2611.38136 (v1, 27 November 2026), not peer reviewed. [arXiv:2611.38136](https://arxiv.org/abs/2611.38136)

[Per26] M. Perreault, *Sign changes of Keiper-Li second differences*, 2026, Zenodo. [doi:10.5281/zenodo.24447746](https://doi.org/10.5281/zenodo.24447746).

# Correction (v1.0.3) {#correction}

Version 1.0.2 made four statements that were not correct, and this version corrects them. The terms are explained in the sections below. In the idea of the first proof, it said that the function is perfectly smooth along the stretch of the positive axis in question, and that the paper checks this by comparing how fast the function can grow near a singular point and along that stretch. In the paper these are two different steps for two different cases. That the function has no singular point between 0 and 1 is a separate fact, which the paper gets from a positivity property and not from a comparison of growth, and it settles only the case where the disc ends before the point 1. When the disc reaches the circle of radius one, the disc ends on the positive axis at the point 1, where the function is singular, so Pringsheim's theorem alone gives no contradiction; that is the case where the paper compares the two rates of growth. This text now gives the two cases one after the other. Version 1.0.2 also said that the paper puts its caution about the Riemann hypothesis first. In the paper that sentence closes the Introduction, so this text now says that the paper says it plainly. Third, the status note of version 1.0.2, dated 27 November 2026, said that no complete human-readable proof had been published, although a written proof that claims to be complete, not refereed, was posted that day. The status note is now dated 2 December 2026 and says that this written proof was posted. The rest of the status note now follows the remark in the author's two companion papers. Fourth, version 1.0.2 said that the error of the approximation used in the computation is smaller than $10^{-160}$. The paper's bound for the first of its two runs is about $2 \cdot 10^{-160}$, which is larger than $10^{-160}$, and it bounds the approximation the computation starts from, not the whole computation. This text now gives that bound and adds that the final interval for $c_{118}$ is narrower than $10^{-100}$. No result of the paper changes. The other changes are small and make the wording more exact or explain a term, for example: the zeros are called the nontrivial ones, the caption of the first figure says why its points lie on the circle, the timing of about a second is that of the first run, the count of 66 sign changes is for $n$ below 3000, and four terms are explained at first use.
