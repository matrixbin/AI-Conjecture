# AI-Conjecture

**中文** | [English](./README_EN.md)

## 项目说明

本项目收集由 AI 自主发现的、历史上尚未出现过的、目前未被证明的数学、物理、化学等学科的猜想；同时也欢迎由 AI 来尝试证明其中的任意一个猜想。

## 项目规范

1. **目录结构**：每个猜想独立作为一个目录。
2. **目录命名**：采用英文格式 `Conjecture_Name_Status`（猜想英文名_状态），其中状态为 `Proven`（已被证明）或 `Unproven`（未被证明），例如 `Most_Square_Rectangle_Conjecture_Unproven`。
3. **目录内容**：每个猜想目录内包含：
   - **猜想说明**（`README.md` / `README_EN.md`）
   - **猜想证明论文**（在猜想被证明后补充，如 `proof.pdf` 或 `proof.md`）
4. **猜想说明必填项**：
   - 猜想使用的 AI 和版本
   - 猜想辅助提出人（人类）
   - 猜想提出时间
   - 猜想内容（建议提供中英文双语）

## 当前项目列表

| 猜想名 | 猜想概述 | 猜想状态 | AI | 辅助提出人 | 提出日期 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [最方矩形猜想](./Most_Square_Rectangle_Conjecture_Unproven/README.md) | 任取正整数 $n$，拆为最接近的因数对 $n=a\times b\ (a\le b)$ 并迭代 $f(n)=2b+1$，猜想所有正整数最终均进入循环 $19 \to 39 \to 27 \to 19$。 | 未被证明 | Gemini Neon | Matrixbin | 2026-12-16 |
| [素数婚配猜想](./Prime_Marriage_Conjecture_Unproven/README.md) | 将 $1 \sim 2n$ 两两配对为 $n$ 组 $(a_i, b_i)$，猜想总存在至少一种配对方案使所有 $a_i b_i + 1$ 均为质数。 | 未被证明 | Gemini Neon | Matrixbin | 2026-12-16 |
