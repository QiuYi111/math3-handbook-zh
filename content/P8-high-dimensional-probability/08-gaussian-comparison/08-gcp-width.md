---
title: 高斯宽度与随机子空间
---

均值$\mathbb{E} \sup_{t \in T} \langle g, t \rangle$是集合$T$的一个量度，像直径或体积一样。它有自己的名称和规则。

::: definition def:gcp-width (高斯宽度) {lean="none: not in Mathlib"}
设$T \subseteq \mathbb{R}^n$非空，且$g$是$\mathbb{R}^n$中的标准高斯向量。该数
$$ w(T) = \mathbb{E} \sup_{t \in T} \langle g, t \rangle \in [0, \infty] $$ {#eq:gcp-width}
它被称为$T$的**高斯宽度**。
:::

对于单位向量$\nu$，数值$\sup_{s, t \in T} \langle \nu, s - t \rangle$是$T$的两个支撑平面在法向量$\nu$方向上的距离，如@fig:gcp-width所示。根据下述规则3，$w(T)$是$\nu = g/\lvert g \rvert$在该距离上的平均值的一半，权重为$\lvert g \rvert$。

::: figure fig:gcp-width {fig=p8-gcp-width width=0.7}
一个凸集及其在方向$\nu$上的宽度，即双箭头的长度。虚线垂直于$\nu$。它们分别在$\langle \nu, t \rangle$最大的点$t$和$\langle \nu, s \rangle$最小的点$s$处接触该集合。
:::

::: proposition prop:gcp-width (宽度的规则) {lean="none: not in Mathlib"}
设$S, T \subseteq \mathbb{R}^n$非空，且$\Delta(T)$为$T$的直径。

1. 若$S \subseteq T$，则$w(S) \le w(T)$。$T$的闭包和凸包宽度都为$w(T)$。
2. 对每个正交矩阵$U$和每个$y \in \mathbb{R}^n$，都有$w(UT + y) = w(T)$。此外$w(S + T) = w(S) + w(T)$，对$a \in \mathbb{R}$有$w(aT) = \lvert a \rvert w(T)$。
3. $w(T) = \frac12 \mathbb{E} \sup_{s, t \in T} \langle g, s - t \rangle$.
4. $\frac1{\sqrt{2\pi}} \Delta(T) \le w(T) \le \frac{\sqrt n}2 \Delta(T)$. 所以 $w(T)$ 是有限的当且仅当 $T$ 有界。
5. 如果$\psi : T \to \mathbb{R}^k$对所有$s, t \in T$满足$\lvert \psi(s) - \psi(t) \rvert \le \lvert s - t \rvert$，则$w(\psi(T)) \le w(T)$。
:::

证明是@exr:gcp-width-rules。规则5是苏达科夫–费尼克不等式。

::: proposition prop:gcp-width-table (一些集合的宽度) {lean="none: not in Mathlib"}
1. 单位球和单位球体的宽度为$\mathbb{R}^n$，以及$a_n = \mathbb{E} \lvert g \rvert$和$\sqrt{n - 1} \le a_n \le \sqrt n$。
2. 立方体$[-1, 1]^n$的宽度为$n \sqrt{2/\pi}$。
3. $\ell^1$单位球$\{ x : \sum_i \lvert x_i \rvert \le 1 \}$的宽度为$\mathbb{E} \max_i \lvert g_i \rvert \le \sqrt{2 \log(2n)}$。它所有的$2n$个顶点组成的集合具有相同的宽度。
4. 至多有$s$个非零坐标的单位向量集合$1 \le s \le n$，其宽度至多为$\sqrt s + \sqrt{2 s \log(en/s)}$。
5. 半径为$r$的球内$N$个点组成的集合，其宽度至多为$r \sqrt{2 \log N}$。
:::

::: proof
1. 上确界是 $\lvert g \rvert$。下界见 @exr:gcp-mean-length。
2. 上确界是 $\sum_i \lvert g_i \rvert$，且 $\mathbb{E} \lvert g_i \rvert = \sqrt{2/\pi}$。
3. 对$\sum_i \lvert x_i \rvert \le 1$有$\langle g, x \rangle \le \max_i \lvert g_i \rvert$，在顶点$\pm e_i$处取等号。该界为@prop:sgv-maximum，其中$\sigma = 1$。
4. 这是@exr:gcp-sparse。
5. 由规则2，可把球心取为$0$。于是$\langle g, t \rangle \sim N(0, \lvert t \rvert^2)$，其中$\lvert t \rvert \le r$，且@prop:sgv-maximum适用。
:::

$\ell^1$的单位球很小。它的宽度量级为$\sqrt{\log n}$，尽管其直径为$2$。

## 避开一个集合的随机子空间 {#sec:gcp-escape}

设$E$是$\mathbb{R}^n$中的随机子空间，$T$是球面$S^{n-1}$上的一个集合。$E$何时避开$T$？高斯$m \times n$矩阵$G$（$m \le n$）的核就是这样的子空间。它的维数几乎必然是$n - m$，因为$G$的每一行几乎必然在其上方各行张成的空间之外。对正交矩阵$Q$，矩阵$GQ$与$G$同分布，其核为$Q^{\mathsf T} \ker G$。所以$\ker G$的分布具有旋转不变性，如第3.7节所述。

::: theorem thm:gcp-escape (戈登的逃逸定理) {lean="none: not in Mathlib"}
设$T \subseteq S^{n-1}$是闭的非空集合，$G$是$m \times n$矩阵，其$N(0, 1)$元素相互独立，且设$a_m = \mathbb{E} \lvert g^{(m)} \rvert$。则
$$ \mathbb{E} \min_{x \in T} \lvert Gx \rvert \ge a_m - w(T) . $$ {#eq:gcp-escape-mean}
如果 $w(T) < a_m$，那么
$$ \mathbb{P}( \ker G \cap T \ne \emptyset ) \le \exp\Big( - \frac{(a_m - w(T))^2}2 \Big) . $$ {#eq:gcp-escape}
:::

这是**戈登逃逸定理**。条件涉及余维数$m$，因为$a_m$是关于$\sqrt m$的。@fig:gcp-escape展示了最简单的情形。

::: figure fig:gcp-escape {fig=p8-gcp-escape width=0.55}
$\mathbb{R}^3$的单位球面上的一个闭集$T$，以及一条过$0$且避开它的直线。这里$m = 2$。线中的虚线部分位于球内或球后，点线曲线是赤道的背面。
:::

::: proof
不等式@eq:gcp-gordon-finite对每个有限集合$E \subseteq T$和每个有限集合$F \subseteq S^{m-1}$成立。令$E$和$F$分别递增到$T$和$S^{m-1}$的可数稠密子集。如同@thm:gcp-gaussian-matrix的证明中一样，我们得到
$$ \mathbb{E} \min_{x \in T} \langle g, x \rangle + a_m \le \mathbb{E} \min_{x \in T} \lvert Gx \rvert . $$
第一项是$-w(T)$，因为$-g$与$g$同分布。

函数$\Psi(G) = \min_{x \in T} \lvert Gx \rvert$满足$\lvert \Psi(G) - \Psi(G') \rvert \le \lVert G - G' \rVert \le \lVert G - G' \rVert_F$。集合$T$是紧的，所以$\ker G$与$T$相交当且仅当$\Psi(G) = 0$。这一事件包含在$\{ \Psi - \mathbb{E} \Psi \le -(a_m - w(T)) \}$中，由@thm:lsi-herbst可得@eq:gcp-escape。
:::

若$T$不是闭集，就对其闭包应用该定理，闭包的宽度相同。对于维数为$k$的子空间$L$中的球面$T = S^{n-1} \cap L$，该条件几乎是必要的。此处$w(T) = a_k$，而$a_k < a_m$表示$k < m$。当$k > m$时，每个维数为$n - m$的子空间都与$T$相交。

::: example ex:gcp-cap (一个避开$\mathbb{R}^{100}$中球冠的平面)
设$T$为所有与$e_1$夹角不超过$45^\circ$的点$x \in S^{99}$组成的球冠。点$T$可写成$x = x_1 e_1 + x'$，其中$x_1 \in [\frac{1}{\sqrt2}, 1]$，$\lvert x' \rvert \le \frac1{\sqrt2}$。于是有$g = g_1 e_1 + g'$
$$ w(T) \le \mathbb{E} \max\big( g_1, \tfrac{1}{\sqrt2} g_1 \big) + \tfrac1{\sqrt2} \, \mathbb{E} \lvert g' \rvert = \Big( 1 - \frac1{\sqrt2} \Big) \frac1{\sqrt{2\pi}} + \frac{a_{99}}{\sqrt2} = 7.13 . $$
随机平面是某个$98 \times 100$矩阵的核，且$a_{98} = 9.87$。所以它与球冠相交的概率至多为$e^{-2.73^2/2} \le 0.025$。真实概率为$2^{-49}$。事实上，$e_1$在平面上的投影的平方长度与$E_1/(E_1 + \cdots + E_{50})$同分布，其中$E_k$是均值为$1$的相互独立的指数变量。它大于$\frac12$的概率为$\mathbb{P}(E_1 > E_2 + \cdots + E_{50}) = (\mathbb{E} e^{-E_2})^{49} = 2^{-49}$。
:::

::: check chk:gcp-width
1. 为什么$w(T)$在平移后不变，而$\mathbb{E} \sup_T \lvert \langle g, t \rangle \rvert$会改变？
2. 闭集$T \subseteq S^{n-1}$满足$w(T) \le 5$。对哪些$m$，@eq:gcp-escape能说明$\ker G$以至少$0.99$的概率避开$T$？
:::
