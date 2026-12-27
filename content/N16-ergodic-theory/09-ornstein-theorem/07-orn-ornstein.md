---
title: 奥恩斯坦定理
---

设$p$和$q$是两个具有相同熵的规律。由@thm:orn-sinai可知，这两个移位彼此是对方的因子。这尚不足以得出同构关系，因为两个因子映射都不必是一一对应的。但证明发现这些因子映射是稠密开集的公共点，我们可以同时考虑两个方向。

::: theorem thm:orn-ornstein (奥恩斯坦)
设$p$和$q$是有限集上的规律。移位$p$和$q$同构，当且仅当$H(p) = H(q)$。
:::

我们证明该条件充分性的依据是@lem:orn-approximation，本书给出它而没有证明。

::: proof
同构系统具有相同的熵，由@prop:kse-invariant可知，$p$的平移具有熵$H(p)$，由@cor:kse-bernoulli可知。因此该条件是必要的。

现在设 $H(p) = H(q)$。如果这个数是 $0$，则两个系统有一个公共点。设该点为正的，且设 $p$ 和 $q$ 是定义在 $A$ 和 $B$ 上的规律。设 $J$ 为 $p^{\mathbb{Z}}$ 与 $q^{\mathbb{Z}}$ 的连接集合，设 $J_e$ 为其中的遍历元素集合，设 $K$ 为 $J_e$ 的闭包。如同在 @thm:orn-sinai 的证明中一样，存在 $J$ 的开集 $U_j$ 满足 $J_e = \bigcap_j U_j$。除了 $V_m$ 外，我们还使用一些 $n$ 和一些 $g : B^{2n+1} \to A$ 的连接集合 $\lambda$ 与 $\lambda \{ x_0 \ne g(y_{-n}, \dots, y_n) \} < \frac1m$ 构成的集合 $V'_m$。

$x$与$y$的交换将$J$映到$q^{\mathbb{Z}}$与$p^{\mathbb{Z}}$的联合空间，将遍历联合映到遍历联合，将开集映到开集。因此我们可以两次使用@lem:orn-approximation：一次用于$\nu = p^{\mathbb{Z}}$和规律$q$，一次用于$\nu = q^{\mathbb{Z}}$和规律$p$。$V_m$和$V'_m$在$K$上的迹在$K$中是开且稠密的。由@cor:baire-category可知，存在一个$\lambda \in J_e$，它同时属于所有$V_m$和所有$V'_m$。

依该证明的第6步，存在因子映射$\varphi$和$\psi$，其满足$y = \varphi(x)$和$x = \psi(y)$，对$\lambda$-几乎处处成立的$(x, y)$。因此，$\psi(\varphi(x)) = x$对几乎每一个$x$成立，且$\varphi(\psi(y)) = y$对几乎每一个$y$成立。令$X'$为具有$\psi(\varphi(x)) = x$的$x$的集合，$Y'$为具有$\varphi(\psi(y)) = y$的$y$的集合。则$\varphi$是从$X'$到$Y'$的双射，其逆映射为$\psi$，且这两个映射均与$\sigma$相容。所以$\varphi$是同构。
:::

证明并未给出具体的同构。它表明在$K$中，同构构成一个稠密交集的开集，但并未指出具体是哪一个。对于@sec:orn-opening中的法则$p$和$q$，我们可以进行比较：@thm:orn-meshalkin给出了该集合中的一个显式点。

## 该定理给出的内容

*每个移位一个数。* @sec:orn-opening末尾的两个来源是同构的。对每个$h > 0$，熵为$h$且字母表有限的伯努利移位在同构意义下至多只有一个。

*幂与根。* 每隔一个时刻观察的$p$的移位仍是伯努利移位，熵为$2H(p)$（@exr:orn-square）。若$H(r) = \frac12 H(p)$，则$r$的移位的平方同构于$p$的移位。因此每个伯努利移位都有平方根：存在映射$R$，满足$R \circ R = \sigma$几乎处处成立（@exr:orn-roots）。

*乘积。* 移位$p$与移位$q$的乘积是规律$p \times q$的移位（@exr:orn-product）。例如，两个独立的公平硬币是$(\frac14, \frac14, \frac14, \frac14)$的移位，且这两个硬币各自都是因子。

::: check chk:orn-ornstein
1. $(\frac14, \frac14, \frac14, \frac14)$ 的平移是否同构于 $(\frac12, \frac12)$ 平移的平方？
2. 为什么$J_e$在引理的两种使用中是同一个集合？
3. 兰兰是否总能通过一个几乎处处单射的映射达到$p$的相同熵的平移？该定理对此有何说明？
:::
