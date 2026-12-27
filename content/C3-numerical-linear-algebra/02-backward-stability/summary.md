---
title: 本章小结
---

- 两个在精确算术中结果一致的方差公式，在浮点运算中差别很大。Welford 更新法是稳定的，数据的条件数$\kappa$表明问题的难度（@prop:bks-welford、@alg:bks-variance、@eq:bks-variance-kappa）。
- 在没有溢出或下溢时，每个运算都满足$\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta)$且$\lvert \delta \rvert \le u$，适用于双精度、单精度、半精度和 bfloat16，且 FMA 只舍入一次（@eq:bks-model、@alg:bks-half、@eq:bks-fma）。这类因子的乘积是$1 + \theta_n$且$\lvert \theta_n \rvert \le \gamma_n$（@eq:bks-gamma、@lem:bks-gamma-rules）。
- 任意顺序的内积误差至多为$\gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$，成对求和时误差为$\gamma_{\lceil \log_2 n \rceil + 1}$（@prop:bks-dot-order）。矩阵乘积满足$\lvert C - \hat{C} \rvert \le \gamma_n \lvert A \rvert \, \lvert B \rvert$（@thm:bks-matmul）。Strassen 方法只有范数界，它随递归深度增长（@prop:bks-strassen）。
- 前向稳定和混合前向-后向稳定弱于后向稳定（@def:bks-mixed-stable）。一个后向误差 $\varepsilon$ 在一阶上给出前向误差 $\kappa \varepsilon$（@thm:bks-forward-from-backward）。外积是混合稳定的，但不是后向稳定的（@prop:bks-outer-product）。
- 范数型后向误差为$\lVert r \rVert / (\lVert E \rVert \, \lVert y \rVert + \lVert f \rVert)$（@def:bks-normwise-backward-error、@thm:bks-rigal-gaches）。分量型后向误差为$\max_i \lvert r_i \rvert / (E \lvert y \rvert + f)_i$（@def:bks-componentwise-backward-error、@thm:bks-oettli-prager）。两者都只需一次残差计算（@alg:bks-backward-error）。
- 代入法的分量型后向误差为$\gamma_n$，因此当$\gamma_n \operatorname{cond}(T) < 1$时，其相对前向误差至多为$\gamma_n \operatorname{cond}(T, x)/(1 - \gamma_n \operatorname{cond}(T))$；而当$\kappa(T)$很大时，$\operatorname{cond}(T, x)$可以很小（@eq:bks-triangular-backward、@prop:bks-triangular-componentwise）。
- 运行误差界与结果同时计算（@def:bks-running-bound、@prop:bks-running-dot）。当舍入误差随机时，常数$n$约为$\sqrt n$（@prop:bks-probabilistic）。在低精度下，舍入到最近时求和会停滞，而随机舍入消除了这种偏差（@fig:bks-stochastic）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\theta_n$ | 满足 $\lvert \theta_n \rvert \le \gamma_n$ 的任意数，它是 $n$ 个因子 $(1 + \delta_i)^{\pm 1}$ 的乘积减 1 | @sec:bks-model |
| $\eta(y)$ | $y$ 是 $Ax = b$ 的近似解，$\eta_{A, b}(y)$ 是它的范数型后向误差；而 $\eta_{E, f}(y)$ 是使用容差 $E$ 和 $f$ 的版本 | @sec:bks-backward-error |
| $\omega(y)$ | $y$ 的近似解的分量型后向误差 $\omega_{\lvert A \rvert, \lvert b \rvert}(y)$；以及使用容差 $E$ 和 $f$ 的 $\omega_{E, f}(y)$ | @sec:bks-backward-error |
