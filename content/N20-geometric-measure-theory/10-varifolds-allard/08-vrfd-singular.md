---
title: 正则点与奇点
---

设$V$是平均曲率有界的整变分流形，$M$是$\lVert V \rVert$的支撑。若对某个$s > 0$，$M \cap B(x, s)$是$C^1$类、维数为$m$的子流形，则点$x \in M$称为*正则点*。$M$的其他点称为*奇点*。奇点集有多大？

::: corollary cor:vrfd-dense (正则点是稠密的) {lean="none: Mathlib has no varifolds"}
设$V$是$U$中的整变分流形，平均曲率不超过$\Lambda$，$M$是$\lVert V \rVert$的支撑。正则点集在$M$中是开的，在$M$中是稠密的。
:::

::: proof
这个集合由定义是开集。设$\mu = \lVert V \rVert$和$\Theta(x) = \Theta^m(\mu, x)$，并设$W \subset U$为一个与$M$相交的开集。则$\mu(W) > 0$。我们寻找$W$中的一个正则点。

*具有常重数的较小集合。* 密度在$\mu$-几乎处处是正整数。设$k$是使$\{ x \in W : \Theta(x) = k \}$具有正权重的最小整数。则$\Theta \ge k$在$W$中几乎处处成立，且由@cor:vrfd-density，它在$M \cap W$的每一点都成立。选取$x \in M \cap W$使$\Theta(x) = k$。密度是上半连续的，所以存在球$W' = B(x, s) \subset W$，使$\Theta < k + 1$在$W'$上成立。因此$\Theta = k$在$W'$中几乎处处成立。

*除以$k$。* $W'$中的变分流形$V' = \frac1k V$几乎处处密度为$1$，所以它是整的，并且有相同的支撑和相同的$\vec H$。由@cor:hcov-lebesgue-points，几乎每个$x' \in M \cap W'$都是$y \mapsto P_{T_yM}$的勒贝格点。对这样的$x'$，其密度为$1$且$T = T_{x'}M$，$V'$在$B(x', r)$中关于$T$的过剩量在$r \to 0$时趋于$0$。商$\frac{\lVert V' \rVert(B(x', r))}{\omega_m r^m}$趋于$1$，且$\Lambda r \to 0$。所以对小$r$，@thm:vrfd-allard可用于$B(x', r)$中的$V'$，故$x'$是正则点。
:::

稠密开集的测度可以很小。因此该推论并未说明几乎每一点都是正则点；平均曲率有界时，后者并不成立。

::: example ex:vrfd-big-singular (正测度的奇点集)
设$K \subset \mathbb{R}^m$是具有正测度且没有内点的紧集，例如正长度的康托集之积。存在$\mathbb{R}^m$上的$C^\infty$函数$u \ge 0$，其导数有界，且$\{ u = 0 \} = K$。构造方法是：用可数多个球$B_j$覆盖$K$的补集，取恰好在$B_j$上为正的光滑函数$b_j$，再分别乘以小系数后相加。令$T = \mathbb{R}^m \times \{0\}$，并令$V$为$\mathbf{v}(T)$与$\mathbf{v}(\operatorname{graph} u)$在$\mathbb{R}^{m+1}$中的和。

两部分平均曲率都有界，所以@eq:vrfd-bounded-curvature对$V$成立。两部分的切平面在$K$上一致，因为$u$在那里取到最小值。所以$V$是整的，在$K \times \{0\}$上重数为$2$，在其他地方重数为$1$。

$K \times \{0\}$的每一点$x$都是奇点。假设支撑$M$在$x$附近是$m$维子流形。它包含$m$维平面$T$，所以在$x$附近它等于$T$。但以$x$为心的每个球都含有图中满足$u > 0$的点。矛盾。奇点集的测度为$\mathcal{H}^m(K) > 0$。
:::

这个变分流形不是平稳的。正则点是附近两片彼此分开的点。

## 一点处的放大

设$V$平均曲率有界，且$x \in U$。对序列$r_j \to 0$，变分流形$(\eta_{x, r_j})_\# V$的极限称为$V$在$x$处的*切变分流形*。

::: proposition prop:vrfd-tangent-varifold (切变分流形的权重是锥形的) {lean="none: Mathlib has no varifolds"}
每个序列$r_j \to 0$都有子列，使$(\eta_{x,r_j})_\# V$在$\mathbb{R}^n$中收敛到变分流形$V_0$。它是平稳的，对所有$r > 0$有$\lVert V_0 \rVert(B(0, r)) = \Theta^m(\lVert V \rVert, x) \, \omega_m r^m$，且对所有博雷尔集$A$和$\lambda > 0$有$\lVert V_0 \rVert(\lambda A) = \lambda^m \lVert V_0 \rVert(A)$。
:::

::: proof
由@cor:vrfd-density，$V_j = (\eta_{x, r_j})_\# V$在$B(0, r)$中的质量收敛到$\Theta^m(\lVert V \rVert, x) \, \omega_m r^m$。$V_j$的平均曲率不超过$\Lambda r_j \to 0$。$V_j$位于趋于$\mathbb{R}^n$的开集上。所以由@thm:vrfd-compactness和对角线序列，得到平稳极限$V_0$。它的质量如此，因为$\Theta^m(\lVert V \rVert, x) \, \omega_m r^m$关于$r$连续。它的商为常数，由@thm:vrfd-monotonicity得$P_{S^\perp} y = 0$对$V_0$的几乎每个$(y, S)$成立。

设$\psi$是$\mathbb{R}^n \setminus \{0\}$上的$C^1$函数，满足$\psi(\lambda y) = \psi(y)$（$\lambda > 0$），并设$g \in C_c^1((0, \infty))$。对场$X = g(|y|) \psi(y) y$且$P_S y = y$，由$P_S y \cdot \nabla \psi = y \cdot \nabla \psi = 0$得$\operatorname{div}_S X = \psi \cdot (m g + |y| g')$。设$\nu$为测度$\psi \lVert V_0 \rVert$在$y \mapsto |y|$下的像。则$\int (m g + s g') \, d\nu(s) = 0$。取$g(s) = s^{-m} k(s)$，这对一切$k \in C_c^1((0, \infty))$就是$\int k'(s) s^{1-m} \, d\nu(s) = 0$。所以$d\nu = c \, s^{m-1} ds$，其中常数$c$。这对每个$\psi$都成立；对不含点$0$的集$A$，这就是最后一个断言。点$0$的权重为$0$。
:::

若$V$是整的，则由@thm:vrfd-integral-compactness，$V_0$也是整的。所以它的权重决定了它，而伸缩不改变它：它是一个锥。对一般的变分流形，平面可能随尺度改变。

在正则点，唯一的切变分流形是常重数的切平面。对三个半平面及其棱上的点，切变分流形就是$V$本身。Taylor在$\mathbb{R}^3$中研究了阿尔姆格伦所定义的一类集合中的皂膜。它们的奇异切锥只有两种：三个半平面，以及正四面体的棱上的锥[@taylor1976]。

## 未解决的问题

设$V$是*平稳*的整变分流形。它的奇点集的$\mathcal{H}^m$测度是否为零？2025年，Brena、Decio和De Lellis将其列为未解猜想，并把维数至多为$m - 1$列为更强的猜想[@brenadeciodelellis2025]。三个半平面的奇点集维数为$m - 1$，所以更好的上界不可能成立。OpenAI的两篇预印本声称给出了证明：2026年9月的预印本证明了测度为零[@openai2026sa]，2026年10月的预印本证明了维数上界[@openai2026sb]。它们尚未经过同行评审，本书不依赖它们。对于*最小*面积的曲面，已有更多结果。第11章讨论超曲面的情形。

::: check chk:vrfd-singular
1. 为什么@cor:vrfd-dense的证明要除以$k$，而不是除以每点的密度？
2. 设$V$是平面中交于$0$的两条直线。求奇点集以及$0$处的所有切变分流形。
3. 对平稳整变分流形，密度为$1$的每一点都是正则点吗？
:::
