---
title: 利普希茨函数几乎处处连续可微
---

我们可以去掉一个测度很小的集合，使利普希茨映射成为$C^1$类映射。导数是可测函数，因此在一个大的紧集上连续。差商在一个大的紧集上一致收敛。再由惠特尼定理延拓该映射。

## 鲁津定理的测度版本

N6 对于一个实值函数有这类定理（@thm:mfn-lusin和@prop:rmk-lusin）。我们需要在一个给定集合内找到紧集以及映射。

::: lemma lem:lipf-lusin-measure (有限测度集上的鲁津定理)
设$\mu$是定义在$\mathbb{R}^n$上的博雷尔测度，且在紧集上有限。设$A \subseteq \mathbb{R}^n$是满足$\mu(A) < \infty$的博雷尔集，设$h \colon A \to \mathbb{R}^k$是博雷尔映射，且$\varepsilon > 0$。存在一个紧集$K \subseteq A$，满足$\mu(A \setminus K) < \varepsilon$，使得$h$在$K$上的限制是连续的。
:::

::: proof
对$j \ge 1$，用在$2^{-j} \mathbb{Z}^k$中的点作顶点的边长为$2^{-j}$的半开立方体将$\mathbb{R}^k$分割。设$h_j(x)$为包含$h(x)$的立方体的下角点。则$|h_j - h| \le \sqrt k \, 2^{-j}$，且$h_j$只有可数多个值。因此$A$是可数多个互不相交的博雷尔集$A_{j,1}, A_{j,2}, \dots$的并集，在每个这样的集合上$h_j$为常数。

由于$\mu(A) < \infty$，存在数$m$，使得满足$i > m$的集合$A_{j,i}$的并集测度小于$2^{-j-1} \varepsilon$。由@thm:rmk-regular，测度$\mu$在博雷尔集上是内正则的。因此对$i \le m$，存在紧集$K_{j,i} \subseteq A_{j,i}$满足$\mu(A_{j,i} \setminus K_{j,i}) < \frac1m 2^{-j-1} \varepsilon$。令$K_j$为其并集。它是紧集，且满足$\mu(A \setminus K_j) < 2^{-j} \varepsilon$。集合$K_{j,1}, \dots, K_{j,m}$是互不相交的紧集，因此它们之间的距离为正，且$h_j$在$K_j$上连续。

集合$K = \bigcap_j K_j$是紧集，且$\mu(A \setminus K) < \sum_j 2^{-j} \varepsilon = \varepsilon$。在$K$上，连续函数$h_j$一致收敛于$h$，所以$h$在$K$上连续。
:::

若$A$和$h$仅在$\mu$完成时可测，则该引理仍然成立。存在一个贝尔集$A' \subseteq A$，在其上$\mu(A \setminus A') = 0$成立，且$h$是贝尔映射。

## 近似值

::: theorem thm:lipf-lusin (用光滑函数逼近利普希茨函数)
设$f \colon \mathbb{R}^n \to \mathbb{R}^N$是利普希茨连续且$\varepsilon > 0$。存在一个属于类$C^1$的映射$g \colon \mathbb{R}^n \to \mathbb{R}^N$，使得点集$x$，其中$f(x) \ne g(x)$，或$f$不可导，或$Df(x) \ne Dg(x)$，的测度小于$\varepsilon$。
:::

这是利普希茨映射的**鲁津逼近**。

::: proof
设$D$为$f$可微的点集。由@thm:lipf-rademacher和@lem:lipf-borel，它是博雷尔集，其补集测度为$0$，且$Df$在$D$上是博雷尔映射。对$j \in \mathbb{N}$和$x \in D$，设
$$ \eta_j(x) = \sup \Big\{ \frac{|f(x + v) - f(x) - Df(x) v|}{|v|} : 0 < |v| \le \tfrac1j \Big\} . $$ {#eq:lipf-lusin-remainder}
商在$v$处连续，所以坐标为有理数的向量$v$给出相同的上确界。因此$\eta_j$是博雷尔函数。由$D$上导数$\eta_j \to 0$的定义。

*每一层中的一个紧集。* 对$i \ge 1$设$A_i = \{x \in D : i - 1 \le |x| < i\}$。这些集合互不相交且有界，其并集为$D$。由叶戈罗夫定理（@thm:mfn-egorov），存在可测集$A_i' \subseteq A_i$，满足$|A_i \setminus A_i'| < 2^{-i-1} \varepsilon$，在其上$\eta_j \to 0$一致收敛。我们可以取博雷尔集，因为可以去掉一个零测集。由@lem:lipf-lusin-measure，存在紧集$K_i \subseteq A_i'$，满足$|A_i' \setminus K_i| < 2^{-i-1} \varepsilon$，在其上$Df$连续。令$F$为所有$K_i$的并集。则$|\mathbb{R}^n \setminus F| \le \sum_i |A_i \setminus K_i| < \sum_i 2^{-i} \varepsilon = \varepsilon$。

*惠特尼条件。* 有界集只与有限多个$K_i$相交。所以$F$是闭集，且非空，因为它的补集测度有限。集合$K_i$互不相交且紧致。所以$K_i$中每一点都有一个邻域不与其它$K_l$相交，且$Df$在$F$上连续。紧集$K \subseteq F$只与有限多个$K_i$相交，所以$\eta_j \to 0$在$K$上一致成立。对满足$0 < |b - a| \le \frac1j$的$a, b \in K$，有$\frac{|f(b) - f(a) - Df(a)(b - a)|}{|b - a|} \le \eta_j(a)$。所以对每个坐标中的$t \to 0$有$\rho_K(t) \to 0$，且$L = Df$。由@thm:lipf-whitney，存在$C^1$类映射$g$，满足$g = f$，且在$F$上$Dg = Df$。这些坏点包含在$\mathbb{R}^n \setminus F$中。
:::

该证明对每一个在几乎每一点可微的连续映射都成立。由@thm:lipf-stepanov可知，只要连续映射在几乎每一点附近的差商有界即可。

::: example ex:lipf-lusin (把角磨圆)
设$f(x) = |x|$在直线上且$0 < \delta \le 1$。设
$$ g(x) = \frac{x^2 + \delta^2}{2\delta} \text{ for } |x| < \delta , \qquad g(x) = |x| \text{ for } |x| \ge \delta . $$
在$x = \pm\delta$处，函数值与其导数都吻合，因此$g \in C^1(\mathbb{R})$。当$|x| < \delta$时，我们有$g(x) - f(x) = \frac{(\delta - |x|)^2}{2\delta} > 0$。所以$\{f \ne g\} = (-\delta, \delta)$的测度为$2\delta$。@fig:lipf-lusin展示了五个拐角的情形。

属于$C^1$类的函数$g$不可能几乎处处等于$f$。两个连续函数若几乎处处相等，则处处相等，而$f$有一个拐角。因此，定理中的数$\varepsilon$不能是$0$。
:::

::: figure fig:lipf-lusin {fig=n20-lipf-lusin width=0.9}
一个带五个拐角的利普希茨函数（细线）和一个$C^1$类函数（粗线）。它们在五个标记区间之外相等，在区间内则由抛物线将拐角磨圆，如@ex:lipf-lusin所示。
:::

::: check chk:lipf-lusin
1. 为什么证明用壳层，而不是为整个$\mathbb{R}^n$用一个紧集？
2. 集合$\{f \ne g\}$是开的。对于一个不是$C^1$类的函数$f$，它可以是空集吗？
3. 设$g$如定理中对$f$和$\varepsilon$所述，且$N = 1$。$g$在每一点附近是否为利普希茨的？按定理的陈述，它是否必须在$\mathbb{R}^n$上为利普希茨的？
:::
