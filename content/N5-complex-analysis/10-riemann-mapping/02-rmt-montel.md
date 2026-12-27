---
title: 蒙特尔定理
---

在$\mathbb{C}$中，每个有界序列都有收敛的子序列。在$C(U)$中这不成立：区间上的函数$\sin(k x)$被$1$所界控，但没有子序列一致收敛。对于全纯函数，有界就足够了。由柯西估计，全纯函数族的界可以推出它们在小集合上的导数的界，剩下的由阿尔泽拉-阿斯科利定理完成。

## 局部有界与正规族

::: definition def:rmt-locally-bounded (局部有界族)
设$U$为开集。函数族$\mathcal{F}$在$U$上是**局部有界的**，如果对每个紧集$K \subseteq U$，存在一个数$M_K$，使得对所有$f \in \mathcal{F}$和所有$z \in K$，都有$|f(z)| \le M_K$。
:::

::: lean def:rmt-locally-bounded
:::

在每一点附近寻求有界性是相同的：每个 $a \in U$ 都有一个 $D(a, r)$，使得 $\mathcal{F}$ 中的所有成员在该圆盘上都被同一个数所有界。确实，一个紧集可以被有限多个这样的圆盘覆盖。在整个 $U$ 上被同一个数所有界的族称为**局部有界族**，但其逆命题不成立。族 $\{ n z^n : n \ge 1 \}$ 在 $\mathbb{D}$ 上被 $\max_n n r^n$ 在 $\bar D(0, r)$ 上有界，但它在 $\mathbb{D}$ 上无界。

::: definition def:rmt-normal-family (正常族)
若$\mathcal{F}$中的每个序列都有子序列在$U$上局部一致收敛，则称族$\mathcal{F} \subseteq H(U)$为**正规族**。
:::

::: lean def:rmt-normal-family
:::

极限不一定属于$\mathcal{F}$，但由@thm:cif-weierstrass可知它属于$H(U)$。用度量空间的语言来说，$\mathcal{F}$是正规的，当且仅当它在$H(U)$中的闭包是紧的。有些书还允许子序列局部一致地趋于$\infty$，我们不采用这种做法。

::: example ex:rmt-powers (z 的幂)
设$f_n(z) = z^n$。在$\mathbb{D}$上，该族被$1$界控，并且$f_n \to 0$，因为$|z^n| \le r^n$在$\bar D(0, r)$上成立。因此该族在$\mathbb{D}$上是正规的。在含有满足$|a| = 1$的点$a$的区域上，它不是正规的。局部一致收敛的子序列会在以$a$为中心的圆盘上收敛。该圆盘包含满足$|z| > 1$的点$z$，在这些点上$|z^n| \to \infty$。@fig:rmt-montel展示了函数在实轴上的情形。
:::

::: figure fig:rmt-montel {fig=n5-rmt-montel width=0.5}
函数$x^n$在$[0, 1.25]$上，$n = 1, 3, 8, 20, 50$，高度截断于$1.25$。在$1$左侧，它们在每个满足$r < 1$的区间$[0, r]$上一致趋于$0$。在$1$右侧，它们无界增长。
:::

## 由柯西估计得出的一致连续性

::: proposition prop:rmt-equicontinuous (局部有界的族是等度连续的)
设$\mathcal{F} \subseteq H(U)$在局部有界，$K \subseteq U$为紧集。则存在数$L$，使得对所有$f \in \mathcal{F}$和所有满足$|z - w| < r$的$z, w \in K$，都有$|f(z) - f(w)| \le L |z - w|$，其中$r > 0$只依赖$K$和$U$。特别地，$\mathcal{F}$中各成员限制到$K$上，构成等度连续族（@def:asc-equicontinuous）。
:::

::: proof
从$K$到闭集$\mathbb{C} \setminus U$的距离$d$是正的，因为$K$是紧集。选取$r > 0$，使$3 r < d$，令$K' = \{ z : \operatorname{dist}(z, K) \le 2 r \}$。则$K'$是$U$的紧子集，且对所有$f \in \mathcal{F}$，在$K'$上$|f| \le M$成立。每个满足$\operatorname{dist}(\zeta, K) \le r$的点$\zeta$都有$\bar D(\zeta, r) \subseteq K'$，因此由柯西估计（@thm:cif-estimates）得$|f'(\zeta)| \le M/r$。设$z, w \in K$，使$|z - w| < r$。线段$[z, w]$位于$D(z, r)$中，且$|f'| \le M/r$，所以
$$ |f(z) - f(w)| = \Big| \int_{[w, z]} f'(\zeta) \, d\zeta \Big| \le \frac{M}{r} |z - w| . $$
所以$L = M/r$可用。给定$\varepsilon > 0$，数$\delta = \min(r, \varepsilon / L)$对$K$的每一点和每个$f$都适用。
:::

::: lean prop:rmt-equicontinuous
:::

## 蒙特尔定理

::: theorem thm:rmt-montel (蒙特尔定理) {lean="none: this library has only that the limits are holomorphic, not that a locally bounded family is normal"}
一个局部有界的族$\mathcal{F} \subseteq H(U)$是正规的。其收敛序列的极限在$U$上是全纯的。
:::

::: proof
设$(f_k)$是$\mathcal{F}$中的序列，$(K_n)$是$U$的一个穷竭。在紧集$K_1$上，函数$f_k$被同一个数界控，且由@prop:rmt-equicontinuous知它们等度连续。于是$K_1$上的实部$\operatorname{Re} f_k$在$C(K_1)$中构成有界且等度连续的族，因此由阿尔泽拉-阿斯科利定理（@thm:asc-arzela-ascoli），这些实部的某个子序列在$K_1$上一致收敛。再对这个子序列的虚部应用该定理。结果得到$(f_k)$的子序列$(f_{1, k})$，它在$K_1$上一致收敛。

同样地，$(f_{1, k})$有子序列$(f_{2, k})$在$K_2$上一致收敛，依此类推。对角序列$g_k = f_{k, k}$是$(f_k)$的子序列，并且从下标$n$起它是$(f_{n, k})$的子序列，如@prop:asc-diagonal所示。因此$(g_k)$在每个$K_n$上一致收敛。$U$的每个紧子集都包含于某个$K_n$中，所以$(g_k)$局部一致收敛。由@thm:cif-weierstrass可知它的极限是全纯的。
:::

我们称@thm:rmt-montel为**蒙特尔定理**。一旦知道一个界，它就直接给出紧性，而映射定理中的界来自圆盘：映入$\mathbb{D}$的映射族被$1$界控。反过来也成立：正规族是局部有界的（@exr:rmt-montel-converse）。因此在$H(U)$中，一个集合的闭包是紧的，当且仅当它是局部有界的，正如在$\mathbb{C}^n$中，一个集合的闭包是紧的，当且仅当它是有界的。

::: example ex:rmt-normal-families (正规与不正规)
所有全纯映射$f \colon \mathbb{D} \to \mathbb{D}$构成的族被$1$所界，因此它是正规族。族$\{ n z : n \ge 1 \}$在$\mathbb{D}$上不是正规族：在$z = 1/2$处，值$n/2$没有收敛的子列。满足$|p| \le 1$在$\mathbb{D}$上的多项式$p$构成的族是正规族，而它的极限包含$e^{z - 1}$，后者不是多项式。所以正规族的极限可以超出该族本身。
:::

最后一个结论容易验证。多项式$s_n(z) = e^{-1} \sum_{k = 0}^{n} \frac{z^k}{k!}$在$\mathbb{D}$上满足$|s_n(z)| \le e^{-1} \sum_{k} \frac{1}{k!} = 1$，且$s_n \to e^{z - 1}$局部一致。

::: check chk:rmt-montel
下列哪些族在$\mathbb{D}$上是正规族：(a) $\{ z^n + 1/n \}$；(b) $\{ e^{n z} \}$；(c) $\{ f \in H(\mathbb{D}) : |f(z)| \le \frac{1}{1 - |z|} \}$？
:::

