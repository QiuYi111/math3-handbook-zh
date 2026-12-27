---
title: 练习
---

::: exercise exr:smo-seven {level=1}
对$f = x^7$和$f = x^7 - x$，对所有$a \in \mathbb{F}_7$，计算$f(a + \varepsilon)$。在$\mathbb{F}_7$上，$\mathbb{A}^1$的哪些点处两个态射$x \mapsto f(x)$是平展的？
:::

::: exercise exr:smo-double-point {level=1}
设$B = k[x]/(x^2)$。求$\Omega_{B/k}$及其在$k$上的维数，分别在$k$的特征为$2$时和特征为$3$时。在哪些特征下，$\Omega_{B/k}$是自由的$B$-模？
:::

::: exercise exr:smo-nodal-five {level=1}
设$X$是$\mathbb{F}_5$上的曲线$y^2 = x^3 + x^2$。求$\overline{\mathbb{F}}_5$上$X$中$X$不光滑的全部点。求$(0, 0)$处和$(-1, 0)$处的切向量。
:::

::: exercise exr:smo-cubic-quintic {level=1}
1. 求$\mathbb{P}^2_k$中光滑三次曲线和光滑五次曲线的典范层。
2. 对于哪些素数 $p$，曲线 $x_0^5 + x_1^5 + x_2^5 = 0$在 $\mathbb{F}_p$上是光滑的？
:::

::: exercise exr:smo-quadratic-rings {level=2}
设$d$是一个不是完全平方数的整数，且$B = \mathbb{Z}[\sqrt{d}]$。

1. 求$\Omega_{B/\mathbb{Z}}$、它的元素个数，以及它作为阿贝尔群的长度。
2. 在哪些素数上，$\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$是étale的？
3. 对$\mathbb{Z}[\frac{1 + \sqrt{5}}{2}]$做同样的讨论，并与$\mathbb{Z}[\sqrt{5}]$比较。
:::

::: exercise exr:smo-conic-three {level=2}
设$X \subset \mathbb{P}^2_{\mathbb{Z}}$是二次曲线$x^2 + y^2 = 3z^2$。求$X$及其仿射部分$z \neq 0$的坏素数，即纤维不光滑且相对维数为$1$的素数$p$。再求$X \to \operatorname{Spec}\mathbb{Z}$所有不光滑的点。
:::

::: exercise exr:smo-etale-field {level=2}
设$k$是域，$X \to \operatorname{Spec} k$是有限型态射。证明它是平展的，当且仅当$X$是有限个方案$\operatorname{Spec} K_i$的不交并，其中$K_i$是$k$的有限可分扩张。
:::

::: exercise exr:smo-composition {level=2}
证明@prop:smo-permanence的第2部分。
:::

::: exercise exr:smo-product-map {level=2}
设$k$是域，$m : \mathbb{A}^2_k \to \mathbb{A}^1_k$是映射$(x, y) \mapsto xy$。证明$m$在原点外是相对维数为$1$的光滑映射，而在原点处不光滑。再求$(x, y) \mapsto x^2y$光滑的点。
:::

::: exercise exr:smo-products {level=2}
设$X$和$Y$是$S$上的方案，$p$和$q$是$X \times_S Y$的投影。

1. 证明$\Omega_{X \times_S Y/S} \cong p^\ast\Omega_{X/S} \oplus q^\ast\Omega_{Y/S}$。
2. 设$X$和$Y$在域$k$上光滑，相对维数分别为$a$和$b$。证明$\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$。对$\mathbb{P}^1_k \times \mathbb{P}^1_k$，$\omega$是什么？
:::

::: exercise exr:smo-lean {level=2 lean=true}
陈述并用 Lean 证明：多项式环$R[x_i : i \in I]$在$R$上的微分模是自由的。
:::

::: lean exr:smo-lean
:::

::: exercise exr:smo-fifty {level=2 compute=true}
1. 求$50$条曲线$y^2 + y = x^3 + ax + b$的坏素数，其中$-2 \le a \le 2$且$0 \le b \le 9$。其中有多少条在$3$处是坏的？有多少条只有一个坏素数？
2. 证明$p$是坏的，当且仅当$p$整除$64a^3 + 27(4b + 1)^2$。
:::

::: exercise exr:smo-open-diagonal {level=3}
1. 设$f : X \to S$局部是有限型的。证明$f$是非分歧的，当且仅当对角线$\Delta : X \to X \times_S X$是开浸入。
2. 设$i : Y \to X$是平展的闭浸入。证明$i$也是开浸入。
:::

::: exercise exr:smo-etale-maps {level=3}
设$X$和$Y$在$S$上是平展的。证明每个$S$-态射$h : X \to Y$都是平展的。证明中用到关于$Y$的假设的哪个部分？
:::

::: exercise exr:smo-not-reduced {level=3}
设$k = \mathbb{F}_p(t)$，设$X = \operatorname{Spec} k[x, y]/(x^p - ty^p)$，并设$U \subset X$是开集$y \neq 0$。

1. 求$U$的局部环，并证明$U$是维数为$1$的正则环。$X$在原点处是正则的吗？
2. 设$k' = k(t^{1/p})$。证明$U \times_k \operatorname{Spec} k'$不是既约的，并且$X$在$k$上处处不光滑。
3. 现在设$k = \mathbb{F}_p(s, t)$。证明$\mathbb{P}^2_k$中的射影曲线$x^p + sy^p + tz^p = 0$是正则的，并且处处不光滑。
:::

::: exercise exr:smo-section {level=3}
设$X \to S$的相对维数为$d$，设$\sigma : S \to X$是截面，且设$x = \sigma(s)$。证明存在$x$的邻域$U$和$U$上的平展坐标$g_1, \dots, g_d$，使得$\sigma(S) \cap U$是$U$中的闭子方案$g_1 = \dots = g_d = 0$。
:::

::: exercise exr:smo-dense {level=3}
1. 设$k$是完美域，$X$是在$k$上局部有限型的既约方案。证明$X$在$k$上光滑的点构成稠密开集。
2. 给出一个在$\mathbb{F}_p(t)$上维数为$1$的既约方案，使这个集合为空。
:::

::: exercise exr:smo-minkowski {level=4 source=minkowski1891}
设$X$是一个非空的连通方案，$f : X \to \operatorname{Spec}\mathbb{Z}$是一个有限平展态射。

1. 设$x \in X$是$p$上的闭点。证明$\mathcal{O}_{X,x}$是离散赋值环，极大理想为$(p)$。用$n$个变量的$n$个方程在$x$附近描述$X$，并用正则环$\mathbb{Z}[x_1, \dots, x_n]$。
2. 证明对于数域$K$有$X = \operatorname{Spec}\mathcal{O}_K$，并且$K$中没有任何素数分歧。
3. 用数论的一个定理证明$f$是同构。所以$\operatorname{Spec}\mathbb{Z}$没有次数大于$1$的连通有限平展覆盖。
:::

## 谈谈它

1. “正则是空间的性质，光滑是族的性质。”用$\operatorname{Spec}\mathbb{Z}[i]$和$x^p = t$向朋友解释这句话。
2. 在特征$p$下，$x^p$的导数是$0$，但$x^p$不是常数。哪些分析中的命题因此失效？本章中哪些命题需要完美域？
3. 拓扑学家把这样的映射叫做覆盖映射：它在局部上是与离散空间的乘积。“平展”保留了这个概念的什么，又放弃了什么？

项目：选一条曲线$y^2 = x^3 + ax + b$，其中$a$和$b$是整数，并用程序找出它的坏素数。在每个奇点处，求出切向量，以及该点处方程中次数为$2$的齐次部分。它在$\mathbb{F}_p$上能分解成两个一次因子的乘积吗？在$\mathbb{F}_{p^2}$上呢？还是一个平方？为十条曲线做一张表。
