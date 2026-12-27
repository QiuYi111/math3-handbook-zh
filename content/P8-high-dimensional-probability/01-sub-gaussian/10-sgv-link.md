---
title: C5 的方差代理
---

## 一个具有两个参数的类 {#sec:sgv-c5-link link=C5}

C5 第10章使用次高斯变量进行随机投影。其定义是陈述 (4)，只是常数的字母不同 (@def:jll-subgaussian)：若对所有$\lambda \in \mathbb{R}$有$\mathbb{E}[e^{\lambda X}] \le e^{\sigma^2\lambda^2/2}$，则$X \in \operatorname{subG}(\sigma^2)$。数$\sigma^2$是方差代理。这两个参数通过@thm:sgv-equivalence与$K^2 = \frac{\sigma^2}{2}$相互转换：

| 从 | 到 |
| --- | --- |
| $X \in \operatorname{subG}(\sigma^2)$ | $\lVert X \rVert_{\psi_2} \le \sqrt{8/3}\,\sigma$ |
| $\mathbb{E}[X] = 0$ 且 $\lVert X \rVert_{\psi_2} \le K$ | $X \in \operatorname{subG}(2K^2)$ |

独立变量的方差代理相加时没有系数（@thm:jll-subgaussian-sum），这正是@eq:sgv-sum-mgf。范数满足三角不等式，且无需独立性。
