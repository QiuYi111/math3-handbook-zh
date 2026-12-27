---
title: 练习
---

::: exercise exr:msrd-cubic {level=1}
求 $f(x, y) = x^3 - 3x + y^2$ 的临界点和临界值。对哪些 $c$，集合 $f \leq c$ 由 @prop:msrd-sublevel 可知是带边流形？
:::

::: exercise exr:msrd-constant {level=1}
设 $f \colon M \to N$ 为常数，$M \neq \varnothing$。求临界点和临界值，对 $\dim N = 0$ 也求。请问 $f$ 是否具有 @thm:msrd-morse-sard 所要求的类别？
:::

::: exercise exr:msrd-saddle {level=1}
求$f(x, y) = x^2 - y^2$的正则值，并描述每一级集。临界值的水平集是否是流形？
:::

::: exercise exr:msrd-determinant {level=1}
设$\det \colon \mathbb{R}^{2 \times 2} \to \mathbb{R}$。求临界点与临界值。对哪些$c$，由正则水平集定理可知$\det^{-1}(c)$是子流形？其维数是多少？
:::

::: exercise exr:msrd-line {level=2}
设$f \colon \mathbb{R} \to \mathbb{R}$在每一点可导。导数不必连续。证明满足$f(x)$且$f'(x) = 0$的取值构成一个零测集。
:::

::: exercise exr:msrd-square-curve {level=2}
1. 设$\gamma \colon [0, 1] \to \mathbb{R}^2$属于$C^1$类。通过方格计数证明它的像测度为零。
2. 把$\sum_j 2b_j 3^{-j} \in K$映射到点$\bigl( \sum_j b_{2j-1}2^{-j}, \sum_j b_{2j}2^{-j} \bigr)$。将此映射延拓为$[0, 1]$到$[0, 1]^2$的连续满射。
:::

::: exercise exr:msrd-middle-parts {level=2}
设$0 < r < \frac12$。从$[0, 1]$开始，对每个长度为$\ell$的区间，保留其首段和末段，每段长度为$r\ell$。设$K_r$为剩下的康托集，因此$K_{1/3} = K$。证明：若$r \geq \frac13$，则$K_r + K_r = [0, 2]$；若$r < \frac13$，则$K_r + K_r$的测度为零。
:::

::: exercise exr:msrd-onto {level=2}
设$\dim M < \dim N$且$N \neq \varnothing$。证明不存在$M \to N$的$C^1$类满射。举例说明：若$M$不是第二可数的，此结论不成立。
:::

::: exercise exr:msrd-polynomial {level=2}
证明：一元$d \geq 1$次实系数多项式至多有$d - 1$个临界值。对哪些$d$，每个$d$次多项式恰有一个临界值？找出一个$4$次、有三个临界值的多项式。
:::

::: exercise exr:msrd-shifts {level=2}
设$f_j \colon M_j \to \mathbb{R}^n$（$j = 1, 2, \dots$）为光滑流形之间的光滑映射。证明存在$a \in \mathbb{R}^n$，使$a + q$对所有$f_j$及所有$q \in \mathbb{Q}^n$都是正则值。这对一个函数及其水平集$a + j$（$j \in \mathbb{Z}$）说明了什么？
:::

::: exercise exr:msrd-sum-of-m {level=3}
设$m \geq 2$。对$0 \leq i \leq m - 1$，令$K_i$为所有和$\sum_{n \geq 1} \varepsilon_n 2^{i - mn}$的集合，其中$\varepsilon_n \in \{0, 1\}$。

1. 证明$K_0 + K_1 + \dots + K_{m-1} = [0, 1]$。
2. 设$C$为@sec:msrd-sharp的集合。构造一个$g_i \colon \mathbb{R} \to \mathbb{R}$，它属于$C^{m-1}$类，满足$g_i(C) = K_i$，且其$1, \dots, m - 1$阶导数在$C$上恒为$0$。
3. 找出一个在$\mathbb{R}^m$上属于$C^{m-1}$类的函数，其临界值包含$[0, 1]$。
:::

::: exercise exr:msrd-planes {level=3}
设$S \subseteq \mathbb{R}^3$为嵌入的光滑曲面。平面由方程$x \cdot a = c$给出，其中$(a, c) \in S^2 \times \mathbb{R}$。

1. 固定$a$。证明：对几乎每个$c$，该平面要么与$S$截出一条光滑曲线，要么不相交。
2. 证明：使平面与$S$在某点相切的$(a, c)$，在$S^2 \times \mathbb{R}$中测度为零。
:::

::: exercise exr:msrd-one-more {level=3}
1. 设$F \colon M \to \mathbb{R}^N$为单射浸入。证明$M$可嵌入$\mathbb{R}^{N+1}$，且像为闭集，其前$N$个坐标恰为$F$。
2. 证明$\mathbb{R}^2 \setminus \{0\}$可嵌入$\mathbb{R}^2$，但不存在像为闭集的嵌入。
:::

::: exercise exr:msrd-dense-embeddings {level=3}
设$M$为紧致光滑$n$维流形，$N \geq 2n + 1$，$f \colon M \to \mathbb{R}^N$光滑，且$\varepsilon > 0$。证明存在光滑嵌入$F \colon M \to \mathbb{R}^N$，使对所有$p$都有$|F(p) - f(p)| < \varepsilon$。
:::

::: exercise exr:msrd-connected {level=3}
设$U \subseteq \mathbb{R}^m$为开集，$f \colon U \to \mathbb{R}$为一个函数，$A \subseteq U$是$f$的一个连通的临界点集合。

1. 设$f$属于类$C^m$，且具有$m \geq 1$。证明$f$在$A$上为常数。
2. 设$f$仅属于类$C^1$，且$A$是有限长度连续曲线的像。证明$f$在$A$上为常数。
:::

::: exercise exr:msrd-hoelder {level=4 source=norton1986}
设$k \geq 1$且$0 < \beta \leq 1$。若一个函数属于$C^k$类，且每一点都有一个邻域，使对每个阶数为$k$的偏导数$D$都满足$|D(x) - D(y)| \leq c|x - y|^\beta$（常数$c$），则称之为$C^{k,\beta}$类。设$f \colon U \to \mathbb{R}$在开集$U \subseteq \mathbb{R}^m$上属于$C^{k,\beta}$类，$A$为$f$的临界点集。假设对每个$\varepsilon > 0$，存在可数个$D_j$覆盖$A$，且$\sum_j (\operatorname{diam} D_j)^{k+\beta} < \varepsilon$。证明$f(A)$的测度为零。
:::

::: exercise exr:msrd-random {level=2 compute=true}
设$f(x, y)$为对整数$k, l$（满足$0 < |k| + |l| \leq 3$）、从$(k, l)$与$(-k, -l)$中每对取一项的项$a_{kl} \cos(kx + ly) + b_{kl} \sin(kx + ly)$之和。$24$个系数是相互独立的正态随机数。对环面上$100$个这样的函数，使用@alg:msrd-critical-values。

1. 这些函数有多少个临界点？
2. 同一函数的两个临界值之间的最小差是多少？
3. 若所有临界点都是非退化的，为什么临界点的个数是偶数？
:::

::: exercise exr:msrd-lean {level=2 lean=true}
Mathlib 有@thm:msrd-morse-sard在$m = n$情形的结果，名为`addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`。用它证明：一元函数把其导数的零点映为零测集。

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  sorry
```
:::

## 谈谈它

1. 向一个学过微积分的朋友解释：路径的等高（水平）高度为何填不满一个区间。用短步的图示说明。
2. 临界点的集合可能很大，而临界值的集合总是很小。本章哪些例子最能体现这种差异？
3. 惠特尼的函数沿一条临界点弧上升（@fig:msrd-whitney-arc）。人沿这条弧在图上走，会察觉到吗？弧的长度说明了什么？

项目：编写程序，画出@fig:msrd-whitney-arc的路径，直到第$6$步，按函数值着色。计算不同方格中点对之间的商$|f(x) - f(y)|/|x - y|$，并与@sec:msrd-sharp的上界比较。
