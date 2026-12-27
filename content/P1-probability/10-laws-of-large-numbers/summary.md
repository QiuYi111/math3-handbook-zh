---
title: 本章小结
---

- 序列 $X_n$ 依概率收敛于 $X$，是指对每个 $\varepsilon > 0$，$\mathbb{P}(|X_n - X| > \varepsilon) \to 0$。它几乎必然收敛，是指在概率为 0 的事件之外，$X_n(\omega) \to X(\omega)$。它依分布收敛，是指在 $F_X$ 的每个连续点处，$F_{X_n}(x) \to F_X(x)$（@def:convergence-in-probability，@def:almost-sure-convergence，@def:convergence-in-distribution）。
- 几乎必然收敛意味着概率收敛，而概率收敛意味着分布收敛（@prop:as-implies-probability，@prop:lln-probability-implies-distribution）。打字机和翻转的例子表明，反向蕴含关系不成立。如果对每个$\varepsilon$都有$\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$，则收敛是几乎必然的（@lem:lln-fast-convergence）。
- 弱大数定律：对于独立同分布的随机变量，其均值为 $\mu$，方差为 $\sigma^2$，$\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2}$，因此样本均值以概率收敛于 $\mu$（@thm:weak-law）。
- Chernoff 界 $\mathbb{P}(X \ge a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$ 对 $t \ge 0$ 给出随 $n$ 指数衰减的尾部（@thm:chernoff-bound）。对于取值在 $[a, b]$ 中的独立随机变量，Hoeffding 不等式给出 $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le 2e^{-2n\varepsilon^2/(b - a)^2}$（@thm:hoeffding），以及半宽为 $(b - a)\sqrt{\ln(2/\delta)/(2n)}$ 的误差条。
- 强定律：对于独立同分布的随机变量，若具有有限均值，则$\overline{X}_n \to \mu$几乎必然成立（@thm:strong-law）。当具有有限四阶矩时，证明使用马尔可夫不等式对$(S_n - n\mu)^4$，以及博雷尔-坎特利引理（@thm:strong-law-fourth-moment）。频率收敛于概率（@cor:lln-frequency）。
- 蒙特卡洛积分用 $(b - a)$ 乘以 $g$ 在 $n$ 个均匀点上的平均值，来估计 $\int_a^b g$，每个维度的误差为 $\frac{1}{\sqrt n}$ 阶（@alg:monte-carlo）。
- 伯恩斯坦多项式是一种平均：$B_n f(x) = \mathbb{E}[f(\frac{S_n}{n})]$与$S_n$的二项式。在$x$上的一致弱律证明了$B_n f \to f$一致地（@prop:bernstein-polynomials）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\xrightarrow{\mathbb{P}}$ | $X_n \xrightarrow{\mathbb{P}} X$: 序列 $X_n$ 以概率收敛于 $X$ | @sec:lln-modes |
| $\xrightarrow{\text{a.s.}}$ | $X_n \xrightarrow{\text{a.s.}} X$: 序列 $X_n$ 几乎必然收敛于 $X$ | @sec:lln-modes |
| $\xrightarrow{d}$ | $X_n \xrightarrow{d} X$: 序列 $X_n$依分布收敛于 $X$ | @sec:lln-modes |
| $\overline{X}_n$ | 前 $n$ 个变量的样本均值 $\frac1n (X_1 + \cdots + X_n)$ | @sec:lln-weak-law |
