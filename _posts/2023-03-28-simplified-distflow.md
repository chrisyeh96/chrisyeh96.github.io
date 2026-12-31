---
title: Simplified DistFlow Equations
layout: post
use_math: true
use_toc: true
last_modified_at: 2026-12-30
tags: [control, energy]
pin: true
excerpt: Recently, I worked on the voltage control problem for radial distribution grids (see [here](https://dl.acm.org/doi/10.1145/3538637.3538853)). More simply, the problem is to keep voltages in an electric grid within a fixed range at all locations in the grid, under the assumption that the grid is radial, meaning tree-structured. Like most other voltage control algorithms, I used the linear "simplified DistFlow" model. It took me a while to understand the math behind this model, and I hope this post demystifies some of that complexity.
---

<div class="mathjax-macros">
$$
\newcommand{\i}{\mathbf{i}}  % complex number i
\renewcommand{\Re}{\mathsf{Re}}  % real component
\renewcommand{\Im}{\mathsf{Im}}  % imaginary component
\newcommand{\Imax}{I_\max}  % current amplitude
\newcommand{\Vmax}{V_\max}  % voltage amplitude
\newcommand{\uref}{u_{\mathrm{ref}}}  % reference voltage magnitude
$$
</div>

This post assumes familiarity with:

- complex numbers and trigonometry
- basic electromagnetism physics (*e.g.*, [Fundamentals of Physics](https://en.wikipedia.org/wiki/Fundamentals_of_Physics))
- basic linear algebra (*e.g.*, [Linear Algebra Done Right, 3e](https://doi.org/10.1007/978-3-319-11080-6))

This post is based on excellent lecture notes on power systems by Prof. Steven Low, found here: [http://netlab.caltech.edu/book/book.html](http://netlab.caltech.edu/book/book.html).


## Review of complex numbers

Here is a quick refresher on complex numbers. Let $$\i = \sqrt{-1}$$, and let $$x,y \in \C$$, with $$x = a + \i b$$.
- The real component is denoted $$\Re(x) := a$$.
- The imaginary component is denoted $$\Im(x) := b$$.
- The magnitude is $$\abs{x} := \sqrt{a^2 + b^2}$$.
- The complex conjugate is $$x^* := a - \i b$$.
- The angle of $$x$$ is $$\angle x := \tan^{-1}(b/a)$$
- Euler's formula: $$e^{\i \theta} = \cos\theta + \i \sin\theta$$
  - If $$\theta = \angle x$$, then $$x = \abs{x} e^{\i \theta}$$.
  - $$\abs{e^{\i \theta}} = \sqrt{\cos^2 \theta + \sin^2 \theta} = 1$$ for all $$\theta$$
- Useful identities:
  - binomial expansion: $$\abs{x+y}^2 = \abs{x}^2 + 2 \Re(xy^*) + \abs{y}^2$$
  - complex conjugation is distributive: $$(xy)^* = x^* y^*$$

**Lemma (equivalent complex numbers):** Let $$c_1 = a_1 + \i b_1$$ and $$c_2 = a_2 + \i b_2$$ be two complex numbers, and let $$\omega \in \R \setminus \{0\}$$ be any nonzero scalar. $$c_1 = c_2$$ if and only if $$\forall t \in \R:\ \Re(c_1 e^{\i \omega t}) = \Re(c_2 e^{\i \omega t})$$.

<details markdown="block" class="proof"><summary>Proof</summary>

Clearly, if $$c_1 = c_2$$, then $$\forall t \in \R:\ \Re(c_1 e^{\i \omega t}) = \Re(c_2 e^{\i \omega t})$$.

For the reverse direction, suppose that $$\forall t \in \R:\ \Re(c_1 e^{\i \omega t}) = \Re(c_2 e^{\i \omega t})$$. Since this holds for all $$t$$, we can pick $$t = 0$$. Then, we see $$a_1 = \Re(c_1) = \Re(c_2) = a_2$$. Likewise, we can pick $$t = \pi / (2 \omega)$$, so $$e^{\i \omega t} = e^{\i \pi / 2} = \cos(\pi/2) + \i \sin(\pi/2) = \i$$. Then

$$
    \Re(c_1 e^{\i \omega t})
    = \Re((a_1 + \i b_1) \i)
    = -b_1
$$

and similarly $$\Re(c_2 e^{\i \omega t}) = -b_2$$. These two expressions are equal, meaning $$b_1 = b_2$$. We have shown $$a_1 = a_2$$ and $$b_1 = b_2$$, so $$c_1 = c_2$$. $$\blacksquare$$

</details>

We also note the following notation and properties for complex vectors and matrices.
- For a complex matrix $$C$$, we use $$C^*$$ to denote _entrywise_ complex conjugation.
- For a complex vector $$c$$ or complex matrix $$C$$, $$\Re(c)$$ and $$\Re(C)$$ denote entrywise extraction of the real component.
- For a real matrix $$A$$ and a complex vector $$c$$, $$\Re(Ac) = A \Re(c)$$.
- For real matrices $$A,B$$ and a complex matrix $$C$$, $$(ACB)^* = A C^* B$$.


## Phasors

Consider a sinusoidal voltage $$v(t) = \Vmax \cos(\omega t + \theta_v)$$ where $$\Vmax$$ is the **amplitude**, $$\omega$$ is the **angular frequency**, and $$\theta_v$$ is the **phase**. The units of each variable are as follows:

variable(s)         | units
--------------------|------
$$v(t)$$, $$\Vmax$$ | volts (V)
$$\omega$$          | radians/sec (often written s$$^{-1}$$ without the radians)
$$t$$               | seconds (s)
$$\theta_v$$        | radians (often written without units)

We will make the **steady-state assumption** that the frequency $$\omega$$ at all points in the electric grid is *nominal*, and that this nominal frequency is known to everyone. One **period** is $$T = \frac{2\pi \ \text{rad}}{\omega}$$ seconds. In the USA, the nominal frequency of electricity is 60Hz, so

$$
\begin{aligned}
\omega &= 60 \cdot 2\pi = 120\pi \ \text{s}^{-1} \\
T &= \frac{2\pi}{120\pi} = \frac{1}{60} \ \text{s}
\end{aligned}
$$

In reality, all electrical measurements such as voltage are real-valued. However, when working with AC power, it is often convenient to use complex-valued **phasor** representations of electrical quantities. For the sinusoidal voltage above, its phasor representation is defined as

$$ V := \frac{\Vmax}{\sqrt 2} e^{\i \theta_v} \in \C. $$

The phasor $$V$$ has the same units (volts) as $$v(t)$$ in the time domain. The **magnitude** of the phasor is the coefficient $$\abs{V} = \frac{\Vmax}{\sqrt 2}$$.

Note that the phasor representation does not encode frequency information, which is fine because we know the nominal frequency. The relationship between the phasor representation and the time-domain representation is given by

$$
\Re(\sqrt{2} V e^{\i \omega t})
= \Re(\Vmax e^{\i (\omega t + \theta_v)})
= \Vmax \cos(\omega t + \theta_v)
= v(t).
$$

Likewise, we can define a phasor representation for electrical current (in units of ampere):
- time domain: $$i(t) = \Imax \cos(\omega t + \theta_i)$$
- phasor representation: $$I := \frac{\Imax}{\sqrt 2} e^{\i \theta_i}$$


## Impedance

The classical dynamics equations for resistors, inductors, and capacitors can be written using phasor domain representations.

|           | time domain ($$\R$$)                | phasor domain ($$\C$$)       | complex impedance $$Z$$ ($$\C$$)
|-----------|-------------------------------------|------------------------------|---------------------------------
| resistor  | $$v(t) = R \cdot i(t)$$             | $$V = R \cdot I$$            | $$Z_R = R$$
| inductor  | $$v(t) = L \cdot \deriv{}{t} i(t)$$ | $$V = (\i \omega L) I$$      | $$Z_L = \i \omega L$$
| capacitor | $$i(t) = C \cdot \deriv{}{t} v(t)$$ | $$V = (\i \omega C)^{-1} I$$ | $$Z_C = (\i \omega C)^{-1}$$

The phasor descriptions of resistors, inductors, and capacitors obey **Ohm's law** in phasor form, $$V = Z \cdot I$$, where $$Z \in \C$$ is called the **impedance** (in Ohms $$\Omega$$) of the circuit element. (See proofs below.)

Re-arranging Ohm's law yields $$Z = \frac{V}{I} = \frac{\abs{V}}{\abs{I}} e^{\i (\theta_v - \theta_i)}$$, with $$\abs{Z} = \frac{\abs{V}}{\abs{I}}$$ and $$\angle Z = \theta_v - \theta_i$$.

Because impedance $$Z$$ is complex, it can be written as $$Z = r + \i x$$. The real and imaginary components are given names:
- **resistance** (in $$\Omega$$), the real component, $$r := \Re(Z)$$
- **reactance** (in $$\Omega$$), the imaginary component, $$x := \Im(Z)$$

The inverse of impedance is **admittance** (in siemens S, or equivalently $$\Omega^{-1}$$): $$Y = Z^{-1} \in \C$$. Likewise, the real and imaginary components of admittance $$Y = g + \i b$$ are given names:
- **conductance** (in siemens): $$g := \Re(Y)$$
- **susceptance** (in siemens): $$b := \Im(Y)$$

*Proof for resistor.* From classic Ohm's law, we have $$v(t) = R \cdot i(t)$$. Now, substitute in the phasor representations:

$$
\Re(\sqrt{2} V e^{\i \omega t})
= R \cdot \Re(\sqrt{2} I e^{\i \omega t}).
$$

The "equivalent complex numbers" lemma then implies $$V = R \cdot I$$. $$\blacksquare$$

*Proof for inductor.* Writing $$v(t)$$ in terms of its phasor representation $$V$$ gives

$$
    v(t) = \Re(\sqrt{2} V e^{\i \omega t}).
$$

Writing $$L \cdot \deriv{}{t} i(t)$$ in terms of the current phasor $$I$$, and using $$-\sin x = \cos(x + \pi/2)$$, we have

$$
\begin{aligned}
L \cdot \deriv{}{t} i(t)
&= L \cdot \deriv{}{t} \Imax \cos(\omega t + \theta_i) \\
&= -L \omega \Imax \sin(\omega t + \theta_i) \\
&= \omega L \Imax \cos\left(\omega t + \theta_i + \frac{\pi}{2}\right) \\
&= \Re\left(\omega L \Imax e^{\i \left(\omega t + \theta_i + \frac{\pi}{2}\right)}\right) \\
&= \Re(\sqrt{2} \omega L I e^{\i \omega t} e^{\i \pi / 2}) \\
&= \Re(\sqrt{2} (\i \omega L) I e^{\i \omega t}).
\end{aligned}
$$

Since $$v(t) = L \cdot \deriv{}{t} i(t)$$, we can apply the "equivalent complex numbers" lemma which implies $$V = (\i \omega L) I$$. $$\blacksquare$$

*Proof for capacitor.* Similar to the proof for the inductor. $$\blacksquare$$


## Complex power

Power is defined as voltage $$\times$$ current. In the time domain, **instantaneous power** (in watts W) is

$$
\begin{aligned}
p(t) &:= v(t) i(t)
= \Vmax \cos(\omega t + \theta_v) \cdot \Imax \cos(\omega t + \theta_i) \\
&= \frac{\Vmax \Imax}{2} [\cos(\theta_v - \theta_i) + \cos(2 \omega t + \theta_v + \theta_i)]
\end{aligned}
$$

where we use the identity $$\cos x \cos y = \frac{1}{2}[\cos(x-y) + \cos(x+y)]$$. Let $$\phi := \theta_v - \theta_i$$ represent the phase difference. Then, we define **complex power** as

$$
\begin{aligned}
S &:= V I^*
= \frac{\Vmax}{\sqrt 2} e^{\i \theta_v} \cdot \frac{\Imax}{\sqrt 2} e^{-\i \theta_i} \\
&= \frac{\Vmax \Imax}{2} e^{\i (\theta_v - \theta_i)}
= \abs{V} \abs{I} e^{\i \phi}.
\end{aligned}
$$

Complex power has units of volt-ampere (V·A), which is dimensionally equivalent to watt (W) but emphasizes that the quantity is complex power instead of instantaneous power. From complex power, we can define 3 quantities:
- **active power** (in W), the real component, $$P := \Re(S) = \abs{V} \abs{I} \cos\phi$$
- **reactive power** (in var), the imaginary component, $$Q := \Im(S) = \abs{V} \abs{I} \sin\phi$$
- **apparent power** (in V·A), the magnitude, $$\abs{S} = \abs{V} \abs{I}$$

Thus, we have $$S = P + \i Q$$. Note that $$S$$ is not a phasor, since $$\sqrt{2} \abs{S} \cos(\omega t + \phi) \neq p(t)$$.

The unit "var" is an abbreviation of volt-ampere reactive, which is also dimensionally equivalent to watt (W) but emphasizes that the quantity is reactive power.


## DistFlow Equations

Consider a radial electricity distribution network $$G = (\Ncal, \Ecal)$$ where $$\Ncal = \{0, 1, \dotsc, n\}$$ is a set of nodes (called **buses**) and $$\Ecal \subset \Ncal \times \Ncal$$ is a set of directed edges (called **lines**) that point away from bus 0. Let bus 0 (called the **slack bus**) be the root of the tree. Since the network is tree-structured, there are $$\abs\Ecal = n$$ lines because every bus has exactly 1 parent, except bus 0 which has no parent.

For every bus $$j \in \Ncal$$ and line $$j \to k \in \Ecal$$, we write:
- squared voltage magnitude $$v_j = \abs{V_j}^2 $$ (units V<sup>2</sup>)
- squared current magnitude $$l_{jk} = \abs{I_{jk}}^2$$ (units A<sup>2</sup>)
- complex impedance $$z_{jk} = r_{jk} + \i x_{jk}$$ (units $$\Omega$$)
- complex power flow $$S_{jk} = P_{jk} + \i Q_{jk}$$ (units V·A)
- complex power injection $$s_j = p_j + \i q_j$$ (units V·A)

Now, we are ready to write down the **nonlinear DistFlow model**, introduced by [Baran and Wu (1989)](#references). The DistFlow model comprises 3 equations, where bus $$i$$ is the parent of bus $$j$$:

$$
\boxed{\begin{aligned}
\sum_{k: j \to k} S_{jk} &= S_{ij} - z_{ij} l_{ij} + s_j
    && \forall j \in \Ncal & (1) \\
v_j - v_k &= 2 \Re(z_{jk}^* S_{jk}) - \abs{z_{jk}}^2 l_{jk}
    && \forall (j \to k) \in \Ecal & (2) \\
v_j l_{jk} &= \abs{S_{jk}}^2
    && \forall (j \to k) \in \Ecal & (3)
\end{aligned}}
$$

Equation (1) enforces power balance. The LHS is power leaving bus $$j$$. The RHS consists of three terms: power sent from the parent bus $$i$$ minus the power lost to transmission, and the power injected at bus $$j$$. When $$j = 0$$, since the slack bus has no parent, we omit all terms in Equation (1) involving the parent bus $$i$$, leaving

$$
\sum_{k:\, 0 \to k} S_{0k} = s_0.
$$

This is equivalent to defining $$S_{i0} := 0$$ and $$l_{i0} := 0$$.

Equation (2) gives the difference in squared voltage magnitudes between the two ends of a line in terms of the line's power flow, and it can be derived from the phasor form of Ohm's law and by using the definition of complex power ($$S_{jk} = V_j I_{jk}^*$$):

$$
\begin{aligned}
&& V_j - V_k &= I_{jk} z_{jk} \\
&\implies & V_k &= V_j - I_{jk} z_{jk} \\
&\implies & v_k &= \abs{V_k}^2 = \abs{V_j - I_{jk} z_{jk}}^2 \\
&&&= \abs{V_j}^2 - 2 \Re(V_j (I_{jk} z_{jk})^*) + \abs{I_{jk} z_{jk}}^2 \\
&&&= v_j - 2 \Re(V_j I_{jk}^* z_{jk}^*) + \abs{z_{jk}}^2 l_{jk} \\
&&&= v_j - 2 \Re(z_{jk}^* S_{jk}) + \abs{z_{jk}}^2 l_{jk}
\end{aligned}
$$

Equation (3) comes from the definition of complex power:

$$
\abs{S_{jk}}^2
= \abs{V_j I_{jk}^*}^2
= \abs{V_j}^2 \abs{I_{jk}^*}^2
= v_j l_{jk}.
$$

Equivalently, we can write the DistFlow equations in real form:

$$
\begin{aligned}
\sum_{k: j \to k} P_{jk} &= P_{ij} - r_{ij} l_{ij} + p_j
    && \forall j \in \Ncal & (a) \\
\sum_{k: j \to k} Q_{jk} &= Q_{ij} - x_{ij} l_{ij} + q_j
    && \forall j \in \Ncal & (b) \\
v_j - v_k &= 2 (r_{jk} P_{jk} + x_{jk} Q_{jk}) - (r_{jk}^2 + x_{jk}^2) l_{jk}
    && \forall (j \to k) \in \Ecal & (c) \\
v_j l_{jk} &= P_{jk}^2 + Q_{jk}^2
    && \forall (j \to k) \in \Ecal & (d)
\end{aligned}
$$

The **power flow problem** refers to solving for voltages and power flows (and optionally current), given impedances:

|                  | complex form                                                               | real form
|------------------|----------------------------------------------------------------------------|----------
| given parameters | $$z_{jk} \in \C$$                                                          | $$r_{jk}, x_{jk} \in \R$$
| variables        | $$s \in \C^{n+1}, v \in \R^{n+1}, l \in \R^\abs\Ecal, S \in \C^\abs\Ecal$$ | $$p,q,v \in \R^{n+1}$$, $$l, P, Q \in \R^\abs\Ecal$$
| typical problem  | given $$(s_{1:n}, v_0)$$, solve for $$(s_0, v_{1:n}, l, S)$$               | given $$(p_{1:n}, q_{1:n}, v_0)$$, solve for $$(p_0,q_0,v_{1:n},l,P,Q)$$

For the real form, the typical problem has exactly $$4n+2$$ unknowns, matching the $$4n+2$$ equations in the DistFlow model.

Sometimes, the current variable $$l$$ is eliminated by assuming that voltages at "parent" buses are nonzero, which then allows substituting Equation (3) into Equations (1) and (2):

$$\begin{aligned}
\sum_{k: j \to k} S_{jk} &= S_{ij} - z_{ij} \frac{\abs{S_{ij}}^2}{v_i} + s_j
    && \forall j \in \Ncal & (1') \\
v_j - v_k &= 2 \Re(z_{jk}^* S_{jk}) - \abs{z_{jk}}^2 \frac{\abs{S_{jk}}^2}{v_j}
    && \forall (j \to k) \in \Ecal & (2')
\end{aligned}$$

Equivalently, in real form, we can substitute Equation (d) into Equations (a), (b), and (c):

$$\begin{aligned}
\sum_{k: j \to k} P_{jk} &= P_{ij} - r_{ij} \frac{P_{ij}^2 + Q_{ij}^2}{v_i} + p_j
    && \forall j \in \Ncal & (a') \\
\sum_{k: j \to k} Q_{jk} &= Q_{ij} - x_{ij} \frac{P_{ij}^2 + Q_{ij}^2}{v_i} + q_j
    && \forall j \in \Ncal & (b') \\
v_j - v_k &= 2 (r_{jk} P_{jk} + x_{jk} Q_{jk}) - (r_{jk}^2 + x_{jk}^2) \frac{P_{jk}^2 + Q_{jk}^2}{v_j}
    && \forall (j \to k) \in \Ecal & (c')
\end{aligned}$$

For the typical problem, this leaves $$3n+2$$ nonlinear equations in $$3n+2$$ unknowns. Given a solution, the squared current magnitudes $$l$$ can then be recovered by

$$\begin{aligned}
    l_{jk} &= \frac{\abs{S_{jk}}^2}{v_j}
    = \frac{P_{jk}^2 + Q_{jk}^2}{v_j}
    && \forall (j \to k) \in \Ecal
\end{aligned}$$

The radial DistFlow equations are *nonlinear* in the variables listed above:
- complex form: Equation (3) $$v_j l_{jk} = \abs{S_{jk}}^2$$ is nonlinear, as are the substituted versions (1') and (2')
- real form: Equation (d) $$v_j l_{jk} = P_{jk}^2 + Q_{jk}^2$$ is nonlinear, as are the substituted versions (a'), (b'), and (c')

## Simplified DistFlow Model

It is reasonable to assume that the line losses $$z_{jk} l_{jk}$$ are small compared with the line power flows $$S_{jk}$$. Therefore, we can approximate $$z_{jk} l_{jk} \approx 0$$, which yields the **simplified DistFlow model**, which was first introduced in the same paper by [Baran and Wu (1989)](#references) that introduced the nonlinear DistFlow model.

In complex form:

$$\boxed{
\begin{aligned}
\sum_{k: j \to k} S_{jk} &= S_{ij} + s_j
    && \forall j \in \Ncal & (1_\text{lin}) \\
v_j - v_k &= 2 \Re(z_{jk}^* S_{jk})
    && \forall (j \to k) \in \Ecal & (2_\text{lin})
\end{aligned}
}$$

As in the nonlinear DistFlow model, Equation $$(1_\text{lin})$$ describes power balance, and Equation $$(2_\text{lin})$$ is the squared voltage magnitude difference equation.

Equivalently, in real form:

$$
\begin{aligned}
\sum_{k: j \to k} P_{jk} &= P_{ij} + p_j
    && \forall j \in \Ncal & (a_\text{lin}) \\
\sum_{k: j \to k} Q_{jk} &= Q_{ij} + q_j
    && \forall j \in \Ncal & (b_\text{lin}) \\
v_j - v_k &= 2 (r_{jk} P_{jk} + x_{jk} Q_{jk})
    && \forall (j \to k) \in \Ecal & (c_\text{lin})
\end{aligned}
$$

Note that the simplified DistFlow model does not include Equation (3) or Equation (d). That is, the model ignores the squared current magnitudes $$l_{jk}$$. The reason for this can be understood in two different ways:

1. Consider the typical problem in real form, where we are given the resistances and reactances $$r,x \in \R^\abs\Ecal$$, the squared voltage magnitude $$v_0 \in \R$$ at the slack bus, as well as the power injections $$p_{1:n}, q_{1:n} \in \R^n$$. The $$3n+2$$ equations are sufficient to solve for the $$3n+2$$ remaining variables $$(p_0, q_0 \in \R,\ v_{1:n} \in \R^n,\ P,Q \in \R^\abs\Ecal = \R^n)$$.

2. If we assume that all voltages at "parent" buses are nonzero, then by Equation (3), the approximation is equivalently written as $$z_{jk} \abs{S_{jk}}^2 / v_j \approx 0$$. Plugging this into Equations (1') and (2') yields the complex form of the simplified DistFlow model. Alternatively, by Equation (d), the approximation is equivalently written as $$r_{jk} (P_{jk}^2 + Q_{jk}^2)/v_j \approx 0$$ and $$x_{jk} (P_{jk}^2 + Q_{jk}^2)/v_j \approx 0$$. Plugging this into Equations (a'), (b'), and (c') yields the real form of the simplified DistFlow model.

Although the simplified DistFlow model neglects line losses, approximate squared current magnitudes can still be recovered from the resulting voltages and power flows using Equations (3) and (d).

Later, [Turitsyn et al. (Jul. 2010)](#references) coined the term "**LinDistFlow**," short for "linearized DistFlow," to refer to the simplified DistFlow model. The term "linear" refers to how the simplified DistFlow model is linear in the variables $$p, q, v, P, Q$$. Importantly, the simplified DistFlow model is linear in the _squared_ voltage magnitudes $$v$$, but not the voltage magnitudes $$\abs{V}$$.

**Matrix representation of simplified DistFlow**

Because the simplified DistFlow model is linear, it admits a convenient matrix representation. Order the $$\abs{\Ecal}$$ lines arbitrarily. Then, let $$C \in \{-1, 0, 1\}^{(n+1) \times n}$$ denote the bus-by-line incidence matrix, defined by

$$
C_{jl} := \begin{cases}
    1, & \text{if bus $j$ is the start of line $l$} \\
    -1, & \text{if bus $j$ is the end of line $l$} \\
    0, & \text{otherwise}.
\end{cases}
$$

Define the matrix $$D_z := \diag(z_l,\, l \in \Ecal) \in \C^{n \times n}$$. Then the simplified DistFlow equations can be written in complex form as

$$\boxed{\begin{aligned}
    s &= CS \\
    C^\top v &= 2 \Re(D_z^* S)
\end{aligned}}$$

For the matrix equations in real form, define matrices $$D_r := \diag(r_l,\, l \in \Ecal),\ D_x := \diag(x_l,\, l \in \Ecal) \in \R^{n \times n}$$, so $$D_z = D_r + \i D_x$$. Then the linear DistFlow equations can be written as

$$
\begin{aligned}
    p &= CP \\
    q &= CQ \\
    C^\top v &= 2 (D_r P + D_x Q)
\end{aligned}
$$

From the matrix form of the power balance equation, $$s = CS$$, it becomes clear that the sum of power injections across all buses must be zero. To see this, observe that $$\one^\top C = \zero^\top$$, since every column of $$C$$ has exactly one $$+1$$ entry and one $$-1$$ entry, and all other entries are 0. Thus, $$\one^\top s = \one^\top C S = \zero^\top S = 0$$.

**Explicit solution to simplified DistFlow**

From this matrix form, we can work out an explicit solution to the typical power flow problem, expressing $$(s_0, v_{1:n}, S)$$ in terms of $$(s_{1:n}, v_0)$$.

Let $$c_0^\top$$ denote the 1st row of the $$C$$ matrix and $$\hat C \in \{-1, 0, 1\}^{n \times n}$$ denote the remaining rows:

$$
C = \begin{bmatrix}
c_0^\top \\
\hat C
\end{bmatrix}
$$

Then we have

$$
\begin{aligned}
    s_0 &= c_0^\top S \\
    s_{1:n} &= \hat{C} S \\
    v_0 c_0 + \hat{C}^\top v_{1:n} &= 2 \Re(D_z^* S)
\end{aligned}
$$

For each bus $$j$$, let $$\Pcal_j \subseteq \Ecal$$ be the directed path from bus 0 to bus $$j$$. We now show that $$\hat{C}$$ is invertible.

**Lemma:** The inverse of $$\hat{C}$$ is given by

$$
[\hat{C}^{-1}]_{lj} = \begin{cases}
    -1, & \text{if } l \in \Pcal_j \\
    0, & \text{otherwise}.
\end{cases}
$$

<details markdown="block" class="proof"><summary>Proof</summary>

$$
[\hat{C} \hat{C}^{-1}]_{jk}
= \sum_{l \in \Ecal} \hat{C}_{jl} (\hat{C}^{-1})_{lk}
= \sum_{l \in \Pcal_k} -\hat{C}_{jl}
$$

Now, consider 3 cases.

1. Suppose $$j = k$$. Let bus $$i$$ be the parent of bus $$j$$. Then the only line in $$\Pcal_k$$ that $$j$$ is part of is $$l = (i \to j)$$. Since $$j$$ is the end of line $$l$$, $$\hat{C}_{jl} = -1$$. Thus, $$[\hat{C} \hat{C}^{-1}]_{jj} = - \hat{C}_{j, (i \to j)} = -(-1) = 1$$.

2. Suppose $$j \neq k$$, and $$j$$ is not on the path to $$k$$. Then $$\hat{C}_{jl} = 0$$ for every $$l \in \Pcal_k$$. Thus, $$[\hat{C} \hat{C}^{-1}]_{jk} = 0$$.

3. Suppose $$j \neq k$$, and $$j$$ is on the path to $$k$$. Then $$j$$ is part of 2 lines in $$\Pcal_k$$, once as the starting bus and once as the end bus. Thus, $$[\hat{C} \hat{C}^{-1}]_{jk} = -\hat{C}_{j,(\cdot \to j)} - \hat{C}_{j,(j \to \cdot)} = -(-1) - 1 = 0$$.

We have shown that $$[\hat{C} \hat{C}^{-1}]_{jk} = \one[j=k]$$ as desired. $$\blacksquare$$

</details>

Since $$\hat{C}$$ is invertible, we can directly solve for $$(v_{1:n}, S)$$ as

$$
\begin{aligned}
    S &= \hat{C}^{-1} s_{1:n} \\
    v_{1:n} &= \hat{C}^{-\top}(2 \Re(D_z^* S) - v_0 c_0)
\end{aligned}
$$

We have

$$
\begin{aligned}
    (\hat{C}^{-\top} c_0)_j
    &= \sum_{l \in \Ecal} (\hat{C}^{-\top})_{jl} (c_0)_l
    = \sum_{l \in \Ecal} (\hat{C}^{-1})_{lj} C_{0l} \\
    &= \sum_{(0 \to k) \in \Ecal} (\hat{C}^{-1})_{(0 \to k),j}
    = \sum_{(0 \to k) \in \Pcal_j} -1 \\
    &= -1
\end{aligned}
$$

since exactly one line of the form $$(0 \to k)$$ is part of $$\Pcal_j$$. Thus, $$\hat{C}^{-\top} c_0 = -\one$$. This yields

$$\begin{aligned}
    s_0 &= c_0^\top S = c_0^\top \hat{C}^{-1} s_{1:n} \\
    &= -\one^\top s_{1:n} \\
    v_{1:n} &= 2 \hat{C}^{-\top} \Re(D_z^* S) - v_0 \hat{C}^{-\top} c_0 \\
    &= 2 \hat{C}^{-\top} \Re(D_z^* \hat{C}^{-1} s_{1:n}) + v_0 \one \\
    &= 2 \Re(\hat{C}^{-\top} D_z^* \hat{C}^{-1} s_{1:n}) + v_0 \one \\
    &= 2 \Re((\hat{C}^{-\top} D_z \hat{C}^{-1})^* s_{1:n}) + v_0 \one \\
    &= 2 \Re(Z^* s_{1:n}) + v_0 \one
\end{aligned}$$

where we define $$Z := \hat{C}^{-\top} D_z \hat{C}^{-1} \in \C^{n \times n}$$. Collecting the results above gives the solution to the simplified DistFlow equations:

$$\boxed{\begin{aligned}
    s_0 &= -\one^\top s_{1:n} \\
    S &= \hat{C}^{-1} s_{1:n} \\
    v_{1:n} &= v_0 \one + 2 \Re(Z^* s_{1:n}).
\end{aligned}}$$

The top two equations collectively enforce power balance. Specifically, the first equation describes our earlier result that power injections across all buses sum to 0. The second equation describes power flows in terms of power injections. Finally, the third equation relates squared voltage magnitudes to power injections.

In real form, we define

$$\begin{aligned}
    R &:= \Re(Z) = \hat{C}^{-\top} \Re(D_z) \hat{C}^{-1} \\
    &= \hat{C}^{-\top} D_r \hat{C}^{-1} \\
    X &:= \Im(Z) = \hat{C}^{-\top} \Im(D_z) \hat{C}^{-1} \\
    &= \hat{C}^{-\top} D_x \hat{C}^{-1}.
\end{aligned}$$

so

$$\begin{aligned}
\Re(Z^* s_{1:n})
&= \Re((R - \i X) (p_{1:n} + \i q_{1:n})) \\
&= \Re(R p_{1:n} + X q_{1:n} + \i (R q_{1:n} - X p_{1:n})) \\
&= R p_{1:n} + X q_{1:n}.
\end{aligned}$$

Thus, the complete solution in real form is

$$\begin{aligned}
    p_0 &= -\one^\top p_{1:n} \\
    q_0 &= -\one^\top q_{1:n} \\
    P &= \hat{C}^{-1} p_{1:n} \\
    Q &= \hat{C}^{-1} q_{1:n} \\
    v_{1:n} &= v_0 \one + 2(R p_{1:n} + X q_{1:n}).
\end{aligned}$$

Since every $$r_{jk}, x_{jk} > 0$$, the matrices $$D_r, D_x$$ are symmetric positive definite. Thus, $$R, X \succ 0$$, since

$$
\forall u \neq \zero:\quad
u^\top R u
= u^\top \hat{C}^{-\top} D_r \hat{C}^{-1} u
= (\hat{C}^{-1} u)^\top D_r (\hat{C}^{-1} u)
> 0.
$$

Finally, we show that the entries of $$R$$ and $$X$$ have a simple interpretation in terms of the resistance and reactance of the lines.

$$
\begin{aligned}
    R_{jm} &= [\hat{C}^{-\top} D_r \hat{C}^{-1}]_{jm}
    = (\hat{C}^{-\top})_{j,:} D_r (\hat{C}^{-1})_{:,m} \\
    &= \sum_{l \in \Ecal} r_l (\hat{C}^{-\top})_{j,l} (\hat{C}^{-1})_{l,m} \\
    &= \sum_{l \in \Ecal} r_l (\hat{C}^{-1})_{l,j} (\hat{C}^{-1})_{l,m} \\
    &= \sum_{l \in \Pcal_j \cap \Pcal_m} r_l (-1) (-1) \\
    &= \sum_{l \in \Pcal_j \cap \Pcal_m} r_l
\end{aligned}
$$

and likewise, $$X_{jm} = \sum_{l \in \Pcal_j \cap \Pcal_m} x_l$$.

Note that it is equivalent to move the factor of 2 into the definition of the $$R$$ and $$X$$ matrices so that

$$
\begin{aligned}
    v_{1:n} &= v_0 \one + R p_{1:n} + X q_{1:n} \\
    R_{jm} &:= 2 \sum_{l \in \Pcal_j \cap \Pcal_m} r_l \\
    X_{jm} &:= 2 \sum_{l \in \Pcal_j \cap \Pcal_m} x_l.
\end{aligned}
$$

## Linear voltage magnitude approximation

Assuming that line losses are negligible ($$z_{jk} l_{jk} \approx 0$$) gives us the simplified DistFlow model, which is linear in the squared voltage magnitudes $$v_j = \abs{V_j}^2$$. To obtain a model that is linear in the voltage magnitudes $$\abs{V_j}$$ themselves, we make one additional assumption. We assume that all bus voltage magnitudes, including the slack bus voltage magnitude $$\abs{V_0}$$, are close to a fixed **reference voltage magnitude** $$\uref > 0$$.

We can derive the resulting approximation in two equivalent ways.

1. **First-order Taylor expansion.** Consider the function $$f(x) = x^2$$. Since $$f'(x) = 2x$$, the first-order Taylor expansion of $$f$$ around $$x = \uref$$ gives

    $$
    \begin{aligned}
    x^2 &\approx f(\uref) + f'(\uref) (x - \uref) \\
    &= \uref^2 + 2 \uref (x - \uref).
    \end{aligned}
    $$

    For any line $$j \to k$$, applying this approximation at both ends of the line gives

    $$
    \begin{aligned}
    \abs{V_j}^2 &\approx \uref^2 + 2 \uref (\abs{V_j} - \uref) \\
    \abs{V_k}^2 &\approx \uref^2 + 2 \uref (\abs{V_k} - \uref).
    \end{aligned}
    $$

    Subtracting the second equation from the first yields

    $$
    \abs{V_j}^2 - \abs{V_k}^2 \approx 2 \uref (\abs{V_j} - \abs{V_k}).
    $$

2. **Small deviations from the reference voltage magnitude.** Alternatively, for each bus $$i$$, write $$\abs{V_i} = \uref + \delta_i$$, where $$\abs{\delta_i} \ll \uref$$. Then

   $$
   \begin{aligned}
   \abs{V_j}^2 - \abs{V_k}^2
   &= (\uref + \delta_j)^2 - (\uref + \delta_k)^2 \\
   &= 2 \uref (\delta_j - \delta_k) + (\delta_j^2 - \delta_k^2) \\
   &= 2 \uref (\abs{V_j} - \abs{V_k}) + (\delta_j^2 - \delta_k^2).
   \end{aligned}
   $$

   Dropping the quadratic terms $$\delta_j^2 - \delta_k^2$$ gives exactly the first-order approximation above.

Substituting this approximation into Equation $$(2_\text{lin})$$ and dividing both sides by $$2 \uref$$ gives the following model in complex form:

$$\boxed{\begin{aligned}
\sum_{k: j \to k} S_{jk} &= S_{ij} + s_j
    && \forall j \in \Ncal \\
\abs{V_j} - \abs{V_k} &= \frac{\Re(z_{jk}^* S_{jk})}{\uref}
    && \forall (j \to k) \in \Ecal
\end{aligned}}$$

Equivalently, in real form:

$$\begin{aligned}
\sum_{k: j \to k} P_{jk} &= P_{ij} + p_j
    && \forall j \in \Ncal \\
\sum_{k: j \to k} Q_{jk} &= Q_{ij} + q_j
    && \forall j \in \Ncal \\
\abs{V_j} - \abs{V_k} &= \frac{r_{jk} P_{jk} + x_{jk} Q_{jk}}{\uref}
    && \forall (j \to k) \in \Ecal
\end{aligned}$$

Since $$\uref$$ is a known constant, these equations are linear in the voltage magnitudes and power flows.

Two common choices for $$\uref$$ are:
1. **Nominal voltage.** If we express voltages in per unit (p.u.), we can set $$\uref = 1$$ p.u. We can use this approximation even if the slack bus voltage magnitude differs slightly from 1 p.u.

2. **Slack bus voltage magnitude.** Since $$\abs{V_0}$$ is given in the typical power flow problem, we can choose $$\uref = \abs{V_0}$$, as in [Turitsyn et al. (Oct. 2010)](#references).

Confusingly, both the simplified DistFlow model and the linear voltage magnitude model are called **LinDistFlow** in the literature. Even the same authors use the term for both models! [Turitsyn et al. (Jul. 2010)](#references) use squared voltage magnitudes $$\abs{V_j}^2$$, whereas [Turitsyn et al. (Oct. 2010)](#references) use voltage magnitudes $$\abs{V_j}$$.

**Matrix representation**

Let $$\abs{V} \in \R^{n+1}$$ denote the vector of voltage magnitudes, i.e., $$\abs{V}_j = \abs{V_j}$$. Recall our first-order Taylor approximation

$$
\abs{V_j}^2
\approx \uref^2 + 2 \uref (\abs{V_j} - \uref)
= 2 \uref \abs{V_j} - \uref^2.
$$

In vector form, this is $$v \approx 2 \uref \abs{V} - \uref^2 \one.$$

Recall that the simplified DistFlow equations in matrix form are

$$\begin{aligned}
    s &= CS \\
    C^\top v &= 2 \Re(D_z^* S).
\end{aligned}$$

Since each column of the bus-by-line incidence matrix $$C$$ contains exactly one $$+1$$ and one $$-1$$, with all other entries equal to 0, we have $$C^\top \one = \zero$$. Thus,

$$
C^\top v
\approx C^\top (2 \uref \abs{V} - \uref^2 \one)
= 2 \uref C^\top \abs{V}.
$$

Substituting this approximation into the voltage equation and dividing both sides by $$2 \uref$$ gives the model in complex form:

$$\boxed{\begin{aligned}
    s &= CS \\
    C^\top \abs{V} &= \frac{1}{\uref} \Re(D_z^* S).
\end{aligned}}$$

Equivalently, in real form:

$$\begin{aligned}
    p &= CP \\
    q &= CQ \\
    C^\top \abs{V} &= \frac{1}{\uref} (D_r P + D_x Q).
\end{aligned}$$

We can also apply the Taylor approximation directly to the solution of the simplified DistFlow equations. Recall that

$$
v_{1:n} - v_0 \one = 2 \Re(Z^* s_{1:n}).
$$

Applying the same approximation to both $$v_{1:n}$$ and $$v_0$$ gives

$$\begin{aligned}
v_{1:n} - v_0 \one
&\approx (2 \uref \abs{V}_{1:n} - \uref^2 \one)
    - (2 \uref \abs{V_0} - \uref^2) \one \\
&= 2 \uref (\abs{V}_{1:n} - \abs{V_0} \one).
\end{aligned}$$

Thus, the reference voltage magnitude $$\uref$$ scales the voltage differences, while the slack bus voltage magnitude $$\abs{V_0}$$ gives the starting voltage for every path from bus 0.

Since the power balance equations are unchanged, the solutions for $$s_0$$ and $$S$$ are also unchanged. Thus, the complete solution in complex form is

$$\boxed{\begin{aligned}
    s_0 &= -\one^\top s_{1:n} \\
    S &= \hat{C}^{-1} s_{1:n} \\
    \abs{V}_{1:n} &= \abs{V_0} \one + \frac{1}{\uref} \Re(Z^* s_{1:n}).
\end{aligned}}$$

Equivalently, in real form:

$$\begin{aligned}
    p_0 &= -\one^\top p_{1:n} \\
    q_0 &= -\one^\top q_{1:n} \\
    P &= \hat{C}^{-1} p_{1:n} \\
    Q &= \hat{C}^{-1} q_{1:n} \\
    \abs{V}_{1:n} &= \abs{V_0} \one + \frac{1}{\uref} (R p_{1:n} + X q_{1:n}).
\end{aligned}$$

where we use our original definitions of $$R$$ and $$X$$, without the factor of 2:

$$\begin{aligned}
    R_{jm} &= \sum_{l \in \Pcal_j \cap \Pcal_m} r_l \\
    X_{jm} &= \sum_{l \in \Pcal_j \cap \Pcal_m} x_l.
\end{aligned}$$

Finally, if $$\uref = 1$$ p.u., the voltage magnitude equation simplifies to

$$
\abs{V}_{1:n} = \abs{V_0} \one + R p_{1:n} + X q_{1:n}.
$$

If $$\uref = \abs{V_0} = 1$$ p.u., then:

$$
\abs{V}_{1:n} = \one + R p_{1:n} + X q_{1:n}.
$$


## References

* M. Baran and F. F. Wu, "Optimal sizing of capacitors placed on a radial distribution system," in _IEEE Transactions on Power Delivery_, vol. 4, no. 1, pp. 735-743, Jan. 1989, doi: 10.1109/61.19266. [https://ieeexplore.ieee.org/document/19266](https://ieeexplore.ieee.org/document/19266)
  - This paper introduced both the nonlinear DistFlow and the simplified DistFlow models for radial distribution grids.

* M. E. Baran and F. F. Wu, “Network reconfiguration in distribution systems for loss reduction and load balancing,” _IEEE Transactions on Power Delivery_, vol. 4, no. 2, pp. 1401–1407, Apr. 1989, doi: 10.1109/61.25627. [https://ieeexplore.ieee.org/document/25627](https://ieeexplore.ieee.org/document/25627)
  - This paper, also by Baran and Wu, is often mistakenly cited as the origin of the nonlinear and/or simplified DistFlow models for radial distribution grids, even though it was published 3 months after the original.
  - This paper is also (in my view) mistakenly cited as a source of the $$v_i \approx 1$$ p.u. approximation. This paper does indeed mention this approximation in the context of calculating active power line losses:

      $$ \mathrm{loss}_{jk} = r_{jk} l_{jk} = r_{jk} \frac{P_{jk}^2 + Q_{jk}^2}{v_j} \approx r_{jk} (P_{jk}^2 + Q_{jk}^2). $$

    However, this paper never uses this approximation in the simplified DistFlow model itself.

* K. Turitsyn, P. Šulc, S. Backhaus, and M. Chertkov, "Distributed control of reactive power flow in a radial distribution circuit with high photovoltaic penetration," in _IEEE PES General Meeting_, Jul. 2010, pp. 1–6. doi: 10.1109/PES.2010.5589663. [https://ieeexplore.ieee.org/document/5589663](https://ieeexplore.ieee.org/document/5589663)
  - According to [Google Scholar](https://scholar.google.com/scholar?q=lindistflow&hl=en&as_ylo=1989&as_yhi=2010), this paper was the first to use the term "LinDistFlow" to refer to the simplified DistFlow model.

* K. Turitsyn, P. Sulc, S. Backhaus, and M. Chertkov, “Local Control of Reactive Power by Distributed Photovoltaic Generators,” in _2010 First IEEE International Conference on Smart Grid Communications_, Oct. 2010, pp. 79–84. doi: 10.1109/SMARTGRID.2010.5622021. [https://ieeexplore.ieee.org/document/5622021](https://ieeexplore.ieee.org/document/5622021)
  - This paper introduces the approximation that all voltage magnitudes are close to the slack bus voltage magnitude, leading to an approximate DistFlow model that is linear in the voltage magnitudes. Confusingly, this paper calls this approximate model "LinDistFlow."
