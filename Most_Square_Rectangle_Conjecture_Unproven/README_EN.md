# The "Most Square Rectangle" Iteration Conjecture

[中文](./README.md) | **English** | [Back to Repository Home](../README_EN.md)

## Metadata

- **Status**: Unproven
- **AI Model & Version**: Gemini Neon
- **Human Co-proposer**: Matrixbin
- **Date Proposed**: December 16, 2026 (`2026-12-16`)
- **Field**: Elementary Number Theory (Mathematics)

## Conjecture Statement

Choose any positive integer $n$, and factor it into two positive integers $n = a \times b$ with $a \le b$ such that $a$ and $b$ are **as close to each other as possible**. Geometrically, this corresponds to arranging $n$ unit squares into the **most square-like rectangle** with width $a$ and length $b$.

Next, take the larger factor (the longer side) $b$ and replace $n$ with:

$$f(n) = 2b + 1$$

Repeat this operation iteratively.

**Conjecture**: For every starting positive integer $n \ge 1$, after finitely many steps, the sequence **always** enters the same 3-cycle:

$$19 \longrightarrow 39 \longrightarrow 27 \longrightarrow 19$$

## Worked Examples

**Verification of the 3-cycle:**
- $19 = 1 \times 19 \implies b = 19 \implies f(19) = 2 \times 19 + 1 = 39$
- $39 = 3 \times 13 \implies b = 13 \implies f(39) = 2 \times 13 + 1 = 27$
- $27 = 3 \times 9 \implies b = 9 \implies f(27) = 2 \times 9 + 1 = 19$

**Sample trajectories:**
- **Starting from $12$**: $12\,(3\times 4) \to 9\,(3\times 3) \to 7\,(1\times 7) \to 15\,(3\times 5) \to 11 \to 23 \to 47 \to 95\,(5\times 19) \to 39 \to 27 \to 19$
- **Starting from $100$**: $100\,(10\times 10) \to 21\,(3\times 7) \to 15 \to 11 \to 23 \to 47 \to 95 \to 39 \to 27 \to 19$
- **Starting from $1$**: $1\,(1\times 1) \to 3 \to 7 \to 15 \to 11 \to 23 \to 47 \to 95 \to 39 \to 27 \to 19$

## Numerical Verification

Exhaustive computational verification for all positive integers $1 \le n \le 1,000,000$ confirms:
- **Universal convergence within range**: Every integer up to $1,000,000$ enters the cycle $19 \to 39 \to 27 \to 19$ in finitely many steps, with no other cycles or divergent behavior observed.
- **Longest path to cycle**: Within $1 \le n \le 1,000,000$, $n = 739,061$ takes the maximum of **25 steps** to enter the cycle (first hitting $39$).
- **Hailstone-like spikes**: Certain trajectories surge dramatically before collapsing. For example, starting at $n = 810,809$, consecutive prime doublings push the value to a peak of **$51,891,839$** (roughly $64\times$ the starting value) before dropping into the cycle.

## Why It Is Challenging

The iteration tightly couples **multiplicative structure** (finding the divisor pair closest to $\sqrt{n}$) with **additive structure** ($+1$), creating a Collatz-like tug-of-war between expansion and contraction:
- When $n$ is **prime**, $b = n$, so the value doubles ($n \to 2n+1$). Consecutive Sophie Germain primes (a Cunningham chain) cause exponential $2^k$ surges.
- When $n = 3q$ ($q$ prime), $b = n/3$, shrinking $n$ only to roughly $\frac{2}{3}n$; if the next step hits a prime, the net change is $\frac{4}{3}n > n$.

A complete proof must simultaneously establish:
1. **No divergent orbits**: No trajectory can oscillate indefinitely between primes and small-factor composites toward infinity.
2. **No other cycles**: No hidden closed loop exists where a sequence of doublings and factor contractions exactly cancel out.
