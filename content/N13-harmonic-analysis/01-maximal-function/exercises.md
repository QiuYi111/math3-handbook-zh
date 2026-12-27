---
title: 练习
---

::: exercise exr:hmx-two-blocks {level=1}
设$f$为$[0, 1] \cup [2, 3]$在直线上的指示函数。证明$Mf(\frac74) = \frac35$和$\widetilde{M}f(\frac74) = \frac45$。
:::

::: exercise exr:hmx-root {level=1}
设$f(x) = |x|^{-1/2}$在$\mathbb{R}$上。求$d_f$和$\lVert f \rVert_{2,\infty}$。当$p$取何值时，$f \in L^p(\mathbb{R})$？
:::

::: exercise exr:hmx-dyadic-block {level=1}
设$f = 1_{[0, 1/8)}$在直线上。求$M_d f$、集合$\{M_d f > \frac14\}$以及在高度$\frac14$处的停止立方体。将集合的长度与弱上界比较。
:::

::: exercise exr:hmx-half-line {level=1}
设$f \in L^1(\mathbb{R})$在$(-\infty, 0)$上为$0$。证明在$(-\infty, 0)$上$M_d f = 0$。哪些$\mathbb{R}^n$中的二进立方体包含给定点$x$，并与所有坐标均为$\ge 0$的集合相交？
:::

::: exercise exr:hmx-holder {level=2}
设$0 < \gamma \le 1$，设$f$是$\mathbb{R}^n$上的有界函数，且对所有$x, y$有$|f(x) - f(y)| \le L |x - y|^\gamma$。证明$Mf$满足同样的不等式，且$L$相同。
:::

::: exercise exr:hmx-kolmogorov {level=2}
证明柯尔莫哥洛夫不等式，@prop:hmx-kolmogorov。
:::

::: exercise exr:hmx-weak-complete {level=2}
设$1 < p < \infty$，且设$\mu$是 σ-有限的。对$f \in L^{p,\infty}(\mu)$，令$N(f)$为$\mu(E)^{-1/p'} \int_E |f| \, d\mu$在所有满足$0 < \mu(E) < \infty$的可测集$E$上的上确界。证明$\lVert f \rVert_{p,\infty} \le N(f) \le p' \lVert f \rVert_{p,\infty}$，证明$N$是一个范数，并证明$L^{p,\infty}(\mu)$在$N$下完备。
:::

::: exercise exr:hmx-log {level=2}
设$f(x) = \log |x|$在$\mathbb{R}$上，并设$g = f \, 1_{[-1, 1]}$。证明对每个$x$都有$Mf(x) = \infty$。证明对每个$x \ne 0$都有$Mg(x) < \infty$，且$Mg(0) = \infty$。
:::

::: exercise exr:hmx-two-shifts {level=2}
设$n = 1$，设$\mathcal{D}^{1/3}$为第1.4节的平移网格，其最大函数为$M^{1/3}$。

1. 证明对$f \in L^1_{\mathrm{loc}}(\mathbb{R})$，每一点都有$\widetilde{M}f \le 6 \max(M_d f, M^{1/3} f)$。
2. 说明一个网格不够。对于$\mathcal{D}$，不存在常数$C$，使得每个有界区间$I$都包含在长度至多为$C|I|$的网格区间中。对于$\mathcal{D}^{1/3}$也是如此。
:::

::: exercise exr:hmx-dyadic-constant {level=3}
设$f = 1_{[0, 1)}$在直线上，且$1 < p \le 2$。计算$\lVert M_d f \rVert_p^p$。由此推出，不等式$\lVert M_d f \rVert_p \le C \lVert f \rVert_p$中的最佳常数$C$满足$C \ge \frac{1}{3(p - 1)}$。
:::

::: exercise exr:hmx-rising-sun {level=3}
证明升日引理，@lem:hmx-rising-sun。
:::

::: exercise exr:hmx-line-constant {level=3}
1. 设$I_1, \dots, I_m$为有界开区间。证明其中一些区间有相同的并集，且没有点属于其中三个。
2. 由此推出，对直线上的每个 Radon 测度$\mu$，都有$\mu\{\widetilde{M}_\mu f > \alpha\} \le \frac2\alpha \lVert f \rVert_{L^1(\mu)}$，其中$\widetilde{M}_\mu f(x)$是$|f|$关于$\mu$在满足$\mu(I) > 0$的有界开区间$I \ni x$上的平均值之确界。
:::

::: exercise exr:hmx-plane-measure {level=3}
找出平面的一个有限测度$\mu$，使得圆盘上的非中心最大函数没有弱型界：不存在常数$C$，使$\alpha$对所有$\mu\{\widetilde{M}_\mu f > \alpha\} \le \frac{C}{\alpha} \lVert f \rVert_{L^1(\mu)}$和$f$成立。然后找出一个函数$f \in L^1(\mu)$，满足$\sup_\alpha \alpha \, \mu\{\widetilde{M}_\mu f > \alpha\} = \infty$。
:::

::: exercise exr:hmx-llogl-converse {level=3}
1. 用$f$在高度$\alpha$处的停止立方体证明反向不等式@eq:hmx-reverse。
2. 设$Q$为二进立方体，且$|Q| = 1$；设$f$在$Q$外为$0$，且$\lVert f \rVert_1 \le 1$。证明$\int_Q |f| \log^+ |f| \, dx \le 2^n \int_Q M_d f \, dx$。
:::

::: exercise exr:hmx-melas {level=4 source=melas2003}
设$C$是直线上中心最大函数在$|\{Mf > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$中的最佳常数。证明$\frac32 \le C \le 2$。Melas 证明了$C = \frac{11 + \sqrt{61}}{12} = 1.5675$精确到小数点后四位。
:::

::: exercise exr:hmx-dimension {level=4 source=stein1982}
设$1 < p \le \infty$。证明存在常数$C$，它依赖于$p$而不依赖于$n$，使得对每个$n$和每个$f \in L^p(\mathbb{R}^n)$都有$\lVert Mf \rVert_p \le C \lVert f \rVert_p$。不加证明地使用 Stein 关于球面最大函数的定理：当$m \ge 3$且$p > \frac{m}{m-1}$时，$|f|$在球面$\{y : |y - x| = s\}$上的平均值关于$s > 0$的上确界在$L^p(\mathbb{R}^m)$上定义了一个有界算子。
:::

::: exercise exr:hmx-compute {level=2 compute=true}
设直线上的阶梯函数$f$，令$c(f) = \sup_\alpha \alpha \, |\{Mf > \alpha\}| / \lVert f \rVert_1$，并令$\tilde{c}(f)$为$\widetilde{M}f$的同一个数。证明对每个具有有界支撑的$f \ne 0$，都有$c(f) \ge 1$和$\tilde{c}(f) = 2$。对随机表，以及对在$m$个单元格中取值为$1$、彼此距离为$100$的表，计算$c(f)$，其中$m = 2, 5, 10, 20, 40$。你距离@exr:hmx-melas的常数有多近？
:::

::: exercise exr:hmx-lean {level=2 lean=true}
陈述并用 Lean 证明：两个端点为整数的二进区间$[k 2^{-i}, (k+1) 2^{-i})$和$[l 2^{-j}, (l+1) 2^{-j})$中，整数为$i, j, k, l$，它们要么嵌套，要么不相交。
:::

::: lean exr:hmx-lean
:::

## 谈谈它

- 向朋友解释为什么一个块的最大平均值只按$\frac1x$那样衰减，以及为什么这使$Mf$的积分发散。
- 小组讨论：本章哪些证明用到了立方体有$2^n$个测度相等的子立方体，哪些证明对每个测度都成立？
- 用一幅图教朝阳引理。让其他人找出阴影，然后测量它们。
- 项目：写一个程序，计算$64$乘$64$个单元格的表格的强最大函数，分别用@eq:hmx-iterate和按定义计算。两个结果的商有多大？
