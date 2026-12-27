---
title: 练习
---

::: exercise exr:bkh-permutation {level=1}
设$T$是有限集上的一个置换。对每个点$x$，求$\lim_N A_N f(x)$。
:::

::: exercise exr:bkh-axis {level=1}
设$U$为$\mathbb{R}^3$绕通过单位向量$u$的轴旋转角度$\varphi \in (0, 2\pi)$的旋转。求$H^U$和$Pf$，并计算$\lVert A_N f - Pf \rVert$。
:::

::: exercise exr:bkh-no-limit {level=1}
在$[0, 1)$中找一个数，使它前$N$个二进制位中数字$1$所占的比例下极限为$0$，上极限为$1$。
:::

::: exercise exr:bkh-third {level=1}
求旋转$R_{1/3}$的$\mathcal{I}$和$\mathbb{E}[f \mid \mathcal{I}]$。$f = e_k$的结果是什么？
:::

::: exercise exr:bkh-lp {level=2}
证明 @cor:bkh-lp。
:::

::: exercise exr:bkh-zero {level=2}
设$f \ge 0$可积，且几乎处处$A_N f \to 0$。证明几乎处处$f = 0$。$f$是否必须可积？
:::

::: exercise exr:bkh-next-term {level=2}
设 $f \in L^1(\mu)$。证明对几乎每一个 $x$，有 $\frac1n f(T^n x) \to 0$。
:::

::: exercise exr:bkh-infinite {level=2}
设该系统是遍历的，且$f \ge 0$可测，满足$\int f \, d\mu = \infty$。证明$A_N f \to \infty$几乎处处成立。
:::

::: exercise exr:bkh-every-base {level=2}
证明几乎每一个数在所有进制下都是正常的$b \ge 2$。
:::

::: exercise exr:bkh-past {level=3}
设$T$可逆，且$f \in L^1(\mu)$。证明对几乎每个$x$，函数$f$沿$x, T^{-1}x, T^{-2}x, \dots$的平均值极限与$A_N f(x)$相同。
:::

::: exercise exr:bkh-transfer {level=3}
设$g$可测，且$f = g \circ T - g$可积。证明$\int f \, d\mu = 0$。函数$g$不一定可积。
:::

::: exercise exr:bkh-differences {level=3}
设$n_1 < n_2 < \dots$为正整数，$A \in \mathcal{B}$和$\varepsilon > 0$。证明存在$i < j$满足$\mu(A \cap T^{-(n_j - n_i)}A) > \mu(A)^2 - \varepsilon$。推导出@thm:bkh-khinchin。
:::

::: exercise exr:bkh-return-to-zero {level=3}
假设系统是遍历的，且$f : X \to \mathbb{Z}$可积，满足$\int f \, d\mu = 0$。证明对几乎每个$x$，$S_n f(x)$对无穷多个$n$都满足$0$。提示：令$A$为对所有$n \ge 1$都满足$S_n f \ne 0$的集合，并比较访问$A$的那些时刻的和。
:::

::: exercise exr:bkh-zero-exponent {level=3}
独立的随机矩阵以各$\frac12$的概率等于以下两个矩阵之一，它们的行分别为$(2, 0), (0, \frac12)$和$(0, 1), (1, 0)$。证明最大李雅普诺夫指数为$0$。
:::

::: exercise exr:bkh-no-rate {level=4 source=krengel1978}
设$\alpha$为无理数，且$a_N > 0$满足$a_N \to 0$。构造关于旋转$R_\alpha$的连续函数$f : \mathbb{T} \to \mathbb{C}$，满足$\int f \, dm = 0$，且对每个$x$都有$\limsup_N \frac{1}{a_N} \lvert A_N f(x) \rvert = \infty$。
:::

::: exercise exr:bkh-wiener-wintner {level=4 source=wienerwintner1941}
证明@thm:bkh-wiener-wintner对倍增映射成立。提示：当$\lvert u_n \rvert \le 1$且$1 \le H \le N$时，先证明
$$ \Big\lvert \frac1N \sum_{n=0}^{N-1} u_n \Big\rvert^2 \le \frac{N + H}{N} \bigg( \frac1H + \frac2H \sum_{h=1}^{H-1} \Big\lvert \frac1N \sum_{n=0}^{N-h-1} u_{n+h} \overline{u_n} \Big\rvert \bigg) . $$
:::

::: exercise exr:bkh-fibonacci-run {level=2 compute=true}
计算$10^7$步后矩阵的最高李雅普诺夫指数，这些矩阵来自由@ex:bkh-fibonacci定义的系统，所用种子不涉及@sec:bkh-computing。在不使用已知值的情况下估计误差。
:::

::: exercise exr:bkh-lean {level=2 lean=true}
用Lean配合Mathlib证明：若$a_n \ge 0$成立且对所有$m, n$有$a_{m+n} \le a_m + a_n$，则$\frac{a_n}{n}$收敛。
:::

## 谈谈它

朋友连续抛出十个正面。她说：“平均值趋向于$\frac12$，所以现在反面应该更频繁地出现。”强定律对接下来的抛掷说了什么？平均值是如何回归的？
