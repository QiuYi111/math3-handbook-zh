---
title: 一个层的上同调
---

## 全局截面

设$X$为一个拓扑空间，$\mathcal{F}$是定义在$X$上的阿贝尔群层。我们用$\Gamma(X, \mathcal{F}) = \mathcal{F}(X)$表示全局截面群。由层的短正合序列$0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$得到正合序列
$$ 0 \to \Gamma(X, \mathcal{F}) \to \Gamma(X, \mathcal{G}) \to \Gamma(X, \mathcal{H}) , $$
因为层态射的核是对截面取的（@thm:shv-abelian）。最后一个映射不一定是满射。$\mathcal{H}$的截面在每个点附近都能提升，但局部提升可能无法拼合。因此，$\Gamma(X, -)$是从$\mathsf{Sh}(X, \mathsf{Ab})$到阿贝尔群的左正合函子，且其源范畴有足够多的内射对象（@thm:resl-sheaves）。

::: definition def:drvf-sheaf-cohomology (层上同调)
空间 $X$ 上取值于阿贝尔群层 $\mathcal{F}$ 的**层上同调**是
$$ H^i(X, \mathcal{F}) = R^i\Gamma(X, -)(\mathcal{F}) . $$
对于阿贝尔群$A$，我们写作$H^i(X, A)$表示$H^i(X, \underline{A})$，其中$\underline{A}$是常层。
:::

::: lean def:drvf-sheaf-cohomology
:::

所以 $H^0(X, \mathcal{F}) = \mathcal{F}(X)$，且由 @thm:drvf-long-exact可知，层的短正合序列给出长正合序列
$$ 0 \to \mathcal{F}(X) \to \mathcal{G}(X) \to \mathcal{H}(X) \xrightarrow{\ \delta\ } H^1(X, \mathcal{F}) \to H^1(X, \mathcal{G}) \to H^1(X, \mathcal{H}) \xrightarrow{\ \delta\ } H^2(X, \mathcal{F}) \to \cdots . $$ {#eq:drvf-sheaf-long}

::: example ex:drvf-one-point (没有东西可粘合的空间)
假设$X$有一个点$x$，其唯一的开邻域是$X$。那么$\mathcal{F}(X) = \mathcal{F}_x$是一个茎，且这是$\mathcal{F}$的精确函子。因此$H^i(X, \mathcal{F}) = 0$对所有$i > 0$和所有层都成立。单点空间和Sierpiński空间，带有$x = 0$，都属于此类。
:::

## 对数

设 $X = \mathbb{C} \setminus \{0\}$。由@prop:shv-exponential可知，序列 $0 \to \underline{2\pi i\mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0$（含指数函数）在 $X$ 上正合。设 $g\colon X \to \mathbb{C}^\times$ 连续。由@eq:drvf-sheaf-long
$$ \delta(g) \in H^1(X, 2\pi i\mathbb{Z}) \quad \text{is } 0 \text{ exactly when } g = \exp \circ f \text{ for a continuous } f\colon X \to \mathbb{C} . $$
所以$\delta(g)$是$g$存在连续对数的障碍，它是某个群中的元素，而这个群完全不依赖于$g$。对于$g = z$，不存在对数。如果$z^k = \exp(f(z))$在$X$上成立，则$f(e^{it}) - ikt$是关于$t \in [0, 2\pi]$、取值于$2\pi i\mathbb{Z}$的连续函数。所以它是常数。它在$0$和$2\pi$处的值分别为$f(1)$和$f(1) - 2\pi i k$，所以$k = 0$。现在$\delta$是同态，且$\delta(z^k) = k\,\delta(z)$。所以$\delta(z)$具有无限阶，且$H^1(X, 2\pi i\mathbb{Z})$包含$\mathbb{Z}$的一个副本。@fig:drvf-logarithm显示了局部对数在哪里无法拼合。

::: figure fig:drvf-logarithm {fig=a10-drvf-logarithm width=0.95}
左：单位圆，分成四段弧。右： $z = e^{it}$ 的对数的虚部。我们从 $z = 1$ 出发，取值为 $0$，沿圆周走一圈。每段弧上都有连续对数，但走完一圈后，值是 $2\pi$。这个跳跃 $2\pi i$ 正是类 $\delta(z)$ 所记录的。
:::

## 拉回

连续映射 $f\colon Y \to X$ 拉回截面：$s \in \mathcal{F}(X)$ 给出 $f^{-1}\mathcal{F}$ 的全局截面（@def:shv-images），它在点 $y$ 处的芽是 $s_{f(y)}$，记号见 @eq:shv-inverse-stalk。由普遍性，这在所有次数上都成立。

::: proposition prop:drvf-pullback (类的拉回) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$f\colon Y \to X$连续。存在唯一一族在$\mathcal{F}$上自然的同态$f^\ast\colon H^i(X, \mathcal{F}) \to H^i(Y, f^{-1}\mathcal{F})$，它与$\delta$相容，并且是$i = 0$截面的拉回。对于$g\colon W \to Y$，有$(fg)^\ast = g^\ast f^\ast$。
:::

::: proof
由@eq:shv-inverse-stalk可知，函子$f^{-1}$保持茎。所以它是正合的（@thm:shv-abelian），且函子$\mathcal{F} \mapsto H^i(Y, f^{-1}\mathcal{F})$构成一个δ函子。函子$H^i(X, -)$构成一个普遍δ函子（@cor:drvf-universal）。因此，截面的拉回以唯一方式延拓。$(fg)^\ast$和$g^\ast f^\ast$都是沿$fg$的截面拉回的延拓，所以它们相等。
:::

对于子空间$Y \subseteq X$的包含，我们写$\mathcal{F}|_Y$表示$f^{-1}\mathcal{F}$，$\alpha|_Y$表示$f^\ast\alpha$，$H^i(Y, \mathcal{F})$表示$H^i(Y, \mathcal{F}|_Y)$。对于开集$U$，层$\mathcal{F}|_U$是限制在$U$的开子集上的。常层的逆像仍是常层，因此也有$f^\ast\colon H^i(X, A) \to H^i(Y, A)$。

::: proposition prop:drvf-locally-zero (正次数类局部为零) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
设$i > 0$和$\alpha \in H^i(X, \mathcal{F})$。$X$中的每一个点都有一个开邻域$U$，满足$\alpha|_U = 0$。
:::

::: proof
选取一个带有单射 $\mathcal{I}$ 的正合序列 $0 \to \mathcal{F} \to \mathcal{I} \to \mathcal{Q} \to 0$。由于 $H^i(X, \mathcal{I}) = 0$，存在某个 $q \in H^{i-1}(X, \mathcal{Q})$ 使得 $\alpha = \delta(q)$。令 $x \in X$。若 $i = 1$，则 $q$ 是 $\mathcal{Q}$ 的截面，且 $\mathcal{I} \to \mathcal{Q}$ 在 $x$ 处的茎上是满射。因此，在 $x$ 的某个开邻域 $U$ 上，截面 $q|_U$ 是 $\mathcal{I}$ 的某个截面的像，且 $\alpha|_U = \delta(q|_U) = 0$。若 $i > 1$，则由归纳可知，存在某个 $U$ 使得 $q|_U = 0$，且 $\alpha|_U = \delta(q|_U) = 0$。
:::

所以正次数的上同调类在一点的附近看不出来。它说明局部解为什么不能拼成一个整体解。

::: check chk:drvf-sheaf
1. 设 $H^1(X, \mathcal{F}) = 0$。这说明商层 $\mathcal{G}/\mathcal{F}$的各节有何特性？
2. 设 $U \subseteq \mathbb{C} \setminus \{0\}$ 为去掉满足 $t \leq 0$ 的数的射线后的平面。计算 $\delta(z)|_U$。
3. 为什么@prop:drvf-locally-zero对$i = 0$不成立？
:::
