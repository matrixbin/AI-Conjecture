# The Prime Marriage Conjecture

[中文](./README.md) | **English** | [Back to Repository Home](../README_EN.md)

## Metadata

- **Status**: Unproven
- **AI Model & Version**: Gemini Neon
- **Human Co-proposer**: Matrixbin
- **Date Proposed**: December 16, 2026 (`2026-12-16`)
- **Field**: Elementary Number Theory / Combinatorics (Mathematics)

## Conjecture Statement

For any positive integer $n$, partition the $2n$ consecutive positive integers $1, 2, 3, \dots, 2n$ into $n$ disjoint pairs $(a_1, b_1), (a_2, b_2), \dots, (a_n, b_n)$.

**Conjecture**: There always exists at least one pairing such that for every pair, the product of the two numbers plus $1$ is prime (i.e., $a_i b_i + 1$ is prime for all $1 \le i \le n$).

## Small-Scale Examples

- **$n = 1$ ($1 \sim 2$)**:
  $$(1, 2) \to 1 \times 2 + 1 = 3$$
- **$n = 2$ ($1 \sim 4$)**:
  $$(1, 2) \to 3,\quad (3, 4) \to 13$$
- **$n = 3$ ($1 \sim 6$)**:
  $$(1, 6) \to 7,\quad (2, 5) \to 11,\quad (3, 4) \to 13$$
- **$n = 4$ ($1 \sim 8$)**:
  $$(1, 2) \to 3,\quad (3, 6) \to 19,\quad (4, 7) \to 29,\quad (5, 8) \to 41$$
- **$n = 5$ ($1 \sim 10$)**:
  $$(1, 4) \to 5,\quad (2, 5) \to 11,\quad (3, 10) \to 31,\quad (6, 7) \to 43,\quad (8, 9) \to 73$$

## Why It Is Likely True Yet Extremely Hard to Prove

The problem cleanly reformulates as a **bipartite perfect matching** problem:

1. **Forced Parity Separation**: If two odd numbers are paired, their product plus $1$ is an even integer greater than $2$, hence composite. Therefore, every valid pair must match one odd number with one even number. Equivalently, form a bipartite graph between the $n$ odd integers $\{1, 3, \dots, 2n-1\}$ and the $n$ even integers $\{2, 4, \dots, 2n\}$ with an edge between $o$ and $e$ whenever $o \cdot e + 1$ is prime; the conjecture asks whether this graph always admits a perfect matching.
2. **Why It Almost Certainly Holds (Heuristic)**: For any odd integer $o \le 2n - 1$, by the Prime Number Theorem for arithmetic progressions, the number of even integers $e \in \{2, 4, \dots, 2n\}$ such that $oe + 1$ is prime is on the order of $\dfrac{n}{\ln n}$. In a random bipartite graph, an average degree exceeding $\ln n$ already guarantees a perfect matching almost surely; here the degree is roughly $\dfrac{n}{\ln n}$, vastly above the threshold. As $n$ grows, the number of valid pairings should grow explosively.
3. **Why Current Methods Fall Short**: Even the weakest necessary condition hits a major barrier in modern analytic number theory—**Linnik's Theorem**:
   - Simply proving that the largest odd integer $q = 2n - 1$ has at least one valid even partner is equivalent to proving that the arithmetic progression $1 + k \cdot q$ contains a prime no larger than $q(q+1) + 1 \approx q^2$.
   - However, the best known unconditional upper bound on the least prime in an arithmetic progression (Xylouris, 2011) remains $O(q^5)$, far above $q^2$.
   - Thus, merely showing that the largest odd number is never isolated already lies beyond current unconditional analytic number theory tools—let alone verifying Hall's Marriage Theorem simultaneously across all subsets.

## Comparison with Classic Problems

A well-known Olympiad problem asks to pair $1, 2, \dots, 2n$ so that each sum $a_i + b_i$ is prime. That statement is easily proved in a few lines using Bertrand's Postulate and mathematical induction. Replacing the sum $a_i + b_i$ with the shifted product $a_i b_i + 1$ completely destroys the inductive structure, elevating the problem from a contest exercise to an open research conjecture.
