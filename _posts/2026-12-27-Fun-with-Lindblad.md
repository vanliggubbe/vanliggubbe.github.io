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
Let's split full Liouvillian as $\mathcal L = \mathcal A + \mathcal J$, where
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
where $\zeta$ is an arbitrary number. If series converge, this method provides an efficient way to calculate resolvent applied to a density operator. Calculation of $(\zeta + \mathcal J) \hat \rho$ is trivial, evaluation of $(z + \zeta - \mathcal A)^{-1} \hat \rho$ is equivalent to solving Sylvester equation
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

To analyze convergence of the series, let's find an upper bound for the operator in Neumann series.
Fix some density operator $\hat \rho$ and consider
\\[
    \left(\zeta + \mathcal J\right)
    \left(z + \zeta - \mathcal A\right)^{-1} \hat \rho = 
    \int\limits_0^{+\infty} e^{-(z + \zeta) s} \left [
        \zeta e^{\hat A s} \hat \rho e^{\hat A^\dagger s} + 
        \sum\limits_{j=1}^m \hat L_j
        e^{\hat A s} \hat \rho e^{\hat A^\dagger s}
        \hat L_j^\dagger
    \right ] \; \mathrm d s .
\\]
For an arbitrary $\zeta \geqslant 0$ and $\operatorname{Re} z > -\zeta$, the following inequality holds
\\[
    \left \\| \left(\zeta + \mathcal J\right)
    \left(z + \zeta - \mathcal A\right)^{-1} \hat \rho \right \\|\_1
    \leqslant 
    \operatorname{tr}
    \int\limits_0^{+\infty} \left[
        \left(
            1 - e^{\hat A^\dagger s} e^{\hat A s}
        \right) \operatorname{Re} z
        + \zeta
    \right] e^{-(\operatorname{Re} z + \zeta) s}
    \left | \hat \rho \right | \; \mathrm ds,
\\]
where $| \hat \rho |$ is an absolute value function of a self-adjoint operator. Notice, that
\\[
    1 - e^{\hat A^\dagger s} e^{\hat A s} = 
    \int\limits_0^s e^{\hat A^\dagger u} \hat \Gamma e^{\hat A u}
    \; \mathrm du, \quad \text{ hence } \quad
    \left \\|1 - e^{\hat A^\dagger s} e^{\hat A s}\right \\|\_\infty \leqslant 
    \min\left (1, s \left \\| \hat \Gamma \right \\|\_\infty\right).
\\]
Finally, 
\\[
    \left \\| \left(\zeta + \mathcal J\right)
    \left(z + \zeta - \mathcal A\right)^{-1} \hat \rho \right \\|\_1
    \leqslant 
    \frac{
        \zeta + \varphi_1 \left(
            -\frac{\zeta + \operatorname{Re} z}
            {\\| \hat \Gamma \\|\_\infty}
        \right) \max \left (0, 
        \operatorname{Re} z\right)
    }{\zeta + \operatorname{Re} z}
    \left \\| \hat \rho \right \\|\_1,
    \quad
    \text{where}
    \quad
    \varphi_1(x) = \frac{e^{x} - 1}{x}.
\\]

This proves convergence of the series for $\operatorname{Re} z > 0$. One can also prove a strict inequality
\\[
    \left \\| \left(\zeta + \mathcal J\right)
    \left(z + \zeta - \mathcal A\right)^{-1} \hat \rho \right \\|\_1 <
    \left \\| \left(\zeta + \mathcal J\right)
    \left(\operatorname{Re} z + \zeta - \mathcal A\right)^{-1} \hat \rho \right \\|\_1 ,
\\]
which provides convergence of the series if $\operatorname{Re} z = 0$, $\operatorname{Im} z \ne 0$ in case of finite-dimensional Hilbert space. In infinite dimensions, since unit sphere is not a compact, the above inequality is insufficient to bound the norm of the operator.

## First-order integration scheme

Authors of Ref.[^beugnot2026] suggest to use implicit Euler method for solving Lindblad equation in real time. For real positive $z$, the resolvent $(z - \mathcal L)^{-1}$ is positive and trace preserving, and can be conveniently applied using Neumann series. Here, I propose even a simple version.

Fix $t > 0$ and consider
\\[
   \mathcal U^{(1)}(t) := (1 + t \mathcal J)(1 - t \mathcal A)^{-1}.
\\]
To prove $\\| \mathcal U^{(1)}(t) \\| \leqslant 1$, one can use the above bound for Neumann series with $z = 0$ and $\zeta = 1 / t$. Sylvester equation for evaluation of $(\zeta - \mathcal A)^{-1} \hat \rho$ turns into Lyapunov equation, hence operator $(\zeta - \mathcal A)^{-1}$ preserves positivity. Trace preservation follows from
\\[
    \operatorname{tr} (\zeta - \mathcal A) \hat \rho = 
    \operatorname{tr} (\zeta + \mathcal J) \hat \rho
\\]
for any $\hat \rho$. Finally, for small $t$ the evolution operator expands as
\\[
    \mathcal U^{(1)}(t) = 1 + (\mathcal J + \mathcal A)t+  
    o(t) = \exp(\mathcal L t) + o(t).
\\]

## Steady state

Since operator $\mathcal U^{(1)}(t)$ is trace preserving for any $t > 0$, it has a stationary point
\\(
    \mathcal U^{(1)}(t) \hat w_t = \hat w_t.
\\)
Then, $\hat \rho_\infty := (1 - t \mathcal A)^{-1} \hat w_t$ is also a stationary point, but of another operator
\\[
    (1 - t \mathcal A)^{-1} (1 + t \mathcal J) \hat \rho_\infty = \hat \rho_\infty
\\]
Applying $(1 - t \mathcal A)$ to both sides, one finds that $\mathcal L \hat \rho_\infty = 0$.

What is all this good for? At least, the steady state and the response functions are relatively easy to compute. Benefit for evolution is not so obvious, there are also other schemes of the same order[^chen2026]. Would be cool to have a second order PTP scheme, maybe one can merge together multiple different first order schemes.

## References

{:footnotes}

[^beugnot2026]: [G. Beugnot, P. Gregory, R. Robin, and A. Tilloy, Well-conditioned iterative methods for large open quantum systems,	arXiv:2608.30860](https://doi.org/10.48550/arXiv.2608.30860)
[^chen2026]: [H. Chen, A. Borzì, D. Janković, J.-G. Hartmann, and P.-A. Hervieux, Full- and Low-Rank Exponential Euler Integrators for the Lindblad Equation, SIAM Journal on Scientific Computing, *48*, A1–A26 (2026)](https://doi.org/10.1137/24m1690795)
  
 
