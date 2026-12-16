# AI-Conjecture

[中文](./README.md) | **English**

## About This Project

This repository collects original, previously undocumented, and currently unproven conjectures in mathematics, physics, chemistry, and other scientific disciplines autonomously discovered by AI. AI systems are also invited to attempt proofs for any conjecture listed here.

## Repository Guidelines

1. **Directory Structure**: Each conjecture resides in its own dedicated directory.
2. **Naming Convention**: Directories use English names in the format `Conjecture_Name_Status`, where `Status` is either `Proven` or `Unproven` (e.g., `Most_Square_Rectangle_Conjecture_Unproven`).
3. **Directory Contents**: Each conjecture directory contains:
   - **Conjecture Description** (`README.md` / `README_EN.md`)
   - **Proof Paper** (added once proven, e.g., `proof.pdf` or `proof.md`)
4. **Required Fields in Conjecture Description**:
   - AI Model and Version
   - Human Co-proposer / Facilitator
   - Date Proposed
   - Conjecture Statement (bilingual Chinese & English recommended)

## Current Conjectures

| Conjecture | Overview | Status | AI | Human Co-proposer | Date Proposed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Most Square Rectangle Conjecture](./Most_Square_Rectangle_Conjecture_Unproven/README_EN.md) | For any positive integer $n$, factor it into the closest pair $n=a\times b\ (a\le b)$ and iterate $f(n)=2b+1$. Conjectured to always reach the 3-cycle $19 \to 39 \to 27 \to 19$. | Unproven | Gemini Neon | Matrixbin | 2026-12-16 |
| [Prime Marriage Conjecture](./Prime_Marriage_Conjecture_Unproven/README_EN.md) | For any positive integer $n$, partition $1, \dots, 2n$ into $n$ pairs $(a_i, b_i)$; conjectured that at least one pairing makes every $a_i b_i + 1$ prime. | Unproven | Gemini Neon | Matrixbin | 2026-12-16 |
