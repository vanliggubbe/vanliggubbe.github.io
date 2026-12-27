---
layout: post
title: "Fun with Lindblad"
date: 2026-12-27
tags: [numerical methods, open quantum systems]
---

In finite dimensions \\(d\\), the generator of a Lindblad equation can be represented as a \\(d^2 \times d^2\\) matrix. Solving Lindblad equation using this full matrix is too expensive, especially given application of Liouvillian to a density matrix costs only \\(O(m d^3)\\) operations with \\(m\\) being the number of jump operators. Here, I want to share some of the ideas I came up (not without AI) over last few months. Most of the ideas are already presented in Ref.&nbsp;[^beugnot2026], but at least a couple of things are original.

<!--more-->
## Preliminaries

Let \\(\hat \rho\\) be density matrix, Lindblad equation reads as
\\[
	\frac{\mathrm d \hat \rho}{\mathrm dt} = \mathcal L \hat \rho = 
	-i \left [\hat H, \hat \rho \right] + \sum\limits_{j=1}^m \left(
		\hat L_j \hat \rho \hat L_j^\dagger - \frac 12
		\left \\{
			\hat L_j^\dagger \hat L_j,
			\hat \rho
		\right \\}
	\right).
\\]
Let's split full Liouvillian as \\(\mathcal L = \mathcal A + \mathcal J\\), where
\\[
    \mathcal A \hat \rho := 
    \hat A \hat \rho + \hat \rho \hat A^\dagger, \quad
    \hat A := 
    -i \hat H + \frac{\hat \Gamma}{2}, \quad
    \hat \Gamma := \sum\limits_{j=1}^m \hat L_j^\dagger \hat L_j, \quad
    \mathcal J \hat \rho := \sum\limits_{j=1}^m \hat L_j \hat \rho \hat L_j^\dagger.
\\]
Natural choice of norms is trace norm for density operator and induced norm for observables:
\\[
    \left \\| \hat \rho \right \\|\_1 := \operatorname{tr}
    \sqrt{\hat \rho^\dagger \hat \rho}
    , \quad
    \left \\| \hat A \right \\|\_\infty := \sup_{\psi \ne 0} 
    \sqrt{\frac{
        \left \langle \hat A \psi, \hat A \psi \right \rangle
    }{\langle \psi, \psi \rangle}}
\\]

## Resolvent
Resolvent of the Liouvillian can be expressed through Neumann series
\\[
    (z - \mathcal L)^{-1} = 
    \left [
        (z +\zeta - \mathcal A) - (\zeta + \mathcal J)
    \right ]^{-1} = 
    \left(z + \zeta - \mathcal A\right)^{-1}
    \sum\limits_{k=0}^{\infty} \left[
        \left(\zeta + \mathcal J\right)
        \left(z + \zeta - \mathcal A\right)^{-1}
    \right]^k,
\\]
where \\(\zeta\\) is an arbitrary number. If series converge, this method provides an efficient way to calculate resolvent applied to a density operator. Calculation of \\((\zeta + \mathcal J) \hat \rho\\) is trivial, evaluation of \\((z + \zeta - \mathcal A)^{-1} \hat \rho\\) is equivalent to solving Sylvester equation
\\[
    \left [
        i \hat H + \frac 12 \left(
            \hat \Gamma + z + \zeta
        \right)
    \right] \hat X + \hat X \left [
        -i \hat H + \frac 12 \left(
            \hat \Gamma + z + \zeta
        \right)
    \right] = \hat \rho.
\\]

The operator in Neumann series is a strict contraction if \\(\zeta \leqslant 0\\) and \\(\operatorname{Re} z > 0\\)[^beugnot2026]:
\\[
    \left \\| 
    (\zeta + \mathcal J) (z + \zeta - \mathcal J)^{-1} 
    \right \\|\_{1 \to 1} < 1.
\\]
Moreover, in finite dimensions strict contractivity holds if \\(\zeta > 0 \\), \\(\operatorname{Re} z = 0\\), and \\(z \ne 0\\). This establishes convergence of the series in the right complex half-plane.

Resolvent of the Liouvillian has a trace-scaling property
\\[
    \operatorname{tr} (z - \mathcal L)^{-1} \hat \rho = \frac{1}{z} \operatorname{tr} \hat \rho.
\\]
The partial sum of the series does not preserve it. Put \\(\mathcal R_0(z, \mathcal L) := 1 / z\\) and consider a recurrent relation
\\[
    \mathcal R_{n+1}(z, \mathcal L) := \left[ 1 + R_{n}(z, \mathcal L) (\zeta + \mathcal J) \right] (z + \zeta - \mathcal A)^{-1}.
\\]
For each \\(\hat \rho\\)
\\[
    \operatorname{tr} (z + \zeta + \mathcal J) \hat \rho = \operatorname{tr} (z + \zeta - \mathcal A) \hat \rho,
\\]
hence
\\[
    \operatorname{tr} (z + \zeta + J) (z + \zeta - \mathcal A)^{-1} \hat \rho = \operatorname{tr} \hat \rho
\\]
and
\\[
    \operatorname{tr} \mathcal R_{n+1} (z, \mathcal L) \hat \rho = \operatorname{tr} \mathcal R_{n} (z, \mathcal L) \hat \rho = \frac{1}{z} \operatorname{tr} \hat \rho.
\\]
If \\(\zeta + \mathcal J)(z + \zeta - \mathcal A)^{-1}\\) is a strict contraction, the sequence \\(\mathcal R_n (z, \mathcal L)\\) converges to the resolvent. Notice that
\\[
    (z + \zeta - \mathcal A)^{-1} \hat \rho = \int\limits_0^{+\infty}
    e^{-(z + \zeta) s} e^{\hat A s} \hat \rho e^{\hat A^\dagger s} \;\mathrm d s
\\]
and
\\[
    (\zeta + \mathcal J)(z + \zeta - \mathcal A)^{-1} \hat \rho = \int\limits_0^{+\infty}
    e^{-(z + \zeta) s} \left [
    \zeta e^{\hat A s} \hat \rho e^{\hat A^\dagger s}
    \sum\limits_{j=1}^m \hat L_j e^{\hat A s} \hat \rho e^{\hat A^\dagger s} \hat L_j^\dagger \right] \;\mathrm d s,
\\]
hence for real \\(z > \zeta\\), both these operators are positive, i.e. map positive semidefinite density operator to another positive semidefinite operator. Therefore, for real and positive \\(z\\), each \\(\mathcal R_n(z, \mathcal L)\\) is also a positive map. The recurrent relation can be resolved into
\\[
    \mathcal R_{n}(z, \mathcal L) = (z + \zeta - \mathcal A)^{-1} \sum\limits_{k=0}^{n-1} \left[
        (\zeta + \mathcal J)(z + \zeta - \mathcal A)^{-1}
    \right]^k + \frac{1}{z} \left[
        (\zeta + \mathcal J)(z + \zeta - \mathcal A)^{-1}
    \right]^n.
\\]
For a given density operator \\(\hat \rho\\), \\(\mathcal R_n(z, \mathcal L) \hat \rho\\) can also be easily evaluated.
## First-order integration scheme

Authors of Ref.[^beugnot2026] suggest to use implicit Euler method for solving Lindblad equation in real time. For real positive \\(z\\), the resolvent \\(z - \mathcal L)^{-1}\\) is positive and trace preserving, and can be conveniently applied using Neumann series. Here, I propose even a simple version.

Fix \\(t > 0\\) and consider
\\[
   \mathcal U^{(1)}(t) := (1 + t \mathcal J)(1 - t \mathcal A)^{-1}.
\\]
To prove \\(\\| \mathcal U^{(1)}(t) \\| \leqslant 1\\), one can use the above bound for Neumann series with \\(z = 0\\) and \\(\zeta = 1 / t\\). Sylvester equation for evaluation of \\((\zeta - \mathcal A)^{-1} \hat \rho\\) turns into Lyapunov equation, hence operator \\((\zeta - \mathcal A)^{-1}\\) preserves positivity. Trace preservation follows from
\\[
    \operatorname{tr} (\zeta - \mathcal A) \hat \rho = 
    \operatorname{tr} (\zeta + \mathcal J) \hat \rho
\\]
for any \\(\hat \rho\\). Finally, for small \\(t\\) the evolution operator expands as
\\[
    \mathcal U^{(1)}(t) = 1 + (\mathcal J + \mathcal A)t+  
    o(t) = \exp(\mathcal L t) + o(t).
\\]

## Steady state

Since operator \\(\mathcal U^{(1)}(t)\\) is trace preserving for any \\(t > 0\\), it has a stationary point
\\(
    \mathcal U^{(1)}(t) \hat w_t = \hat w_t.
\\)
Then, \\(\hat \rho_\infty := (1 - t \mathcal A)^{-1} \hat w_t\\) is also a stationary point, but of another operator
\\[
    (1 - t \mathcal A)^{-1} (1 + t \mathcal J) \hat \rho_\infty = \hat \rho_\infty
\\]
Applying \\((1 - t \mathcal A)\\) to both sides, one finds that \\(\mathcal L \hat \rho_\infty = 0\\).

What is all this good for? At least, the steady state and the response functions are relatively easy to compute. Benefit for evolution is not so obvious, there are also other schemes of the same order[^chen2026]. Would be cool to have a second order PTP scheme, maybe one can merge together multiple different first order schemes.

## References

{:footnotes}

[^beugnot2026]: [G. Beugnot, P. Gregory, R. Robin, and A. Tilloy, Well-conditioned iterative methods for large open quantum systems,	arXiv:2608.30860](https://doi.org/10.48550/arXiv.2608.30860)
[^chen2026]: [H. Chen, A. Borzì, D. Janković, J.-G. Hartmann, and P.-A. Hervieux, Full- and Low-Rank Exponential Euler Integrators for the Lindblad Equation, SIAM Journal on Scientific Computing, *48*, A1–A26 (2026)](https://doi.org/10.1137/24m1690795)
  
 
