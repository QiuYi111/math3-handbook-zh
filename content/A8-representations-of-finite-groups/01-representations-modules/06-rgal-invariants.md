---
title: 不变向量和线性特征
---

::: definition def:rgal-invariants (不变向量)
表示$V$的**不变向量**是这样的向量：$V^G = \{v \in V : \rho(g)v = v \text{ for all } g \in G\}$。
:::

::: lean def:rgal-invariants
:::

$V^G$是一个子表示，每个$g$在此子表示上作用为恒等变换。对于一个置换表示$k^X$，向量$v = \sum_x a_x e_x$具有$\rho(g)v = \sum_x a_{g^{-1}x} e_x$。因此，$v$在每个轨道上保持不变当且仅当$a$在每个轨道上为常数。轨道上的$e_x$之和构成$(k^X)^G$的一个基，而$\dim (k^X)^G$是轨道的个数。对于正则表示，$k[G]^G$是$\sum_{g} g$的直线。

::: theorem thm:rgal-hom-invariants (缠结算子是不变量)
对于$G$的表示$V$和$W$，$\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$。因此$\operatorname{Hom}_G(V, W) \cong (V^{*} \otimes W)^G$。
:::

::: proof
线性映射$f$称为不变的，是指对所有$g$都有$\sigma(g)f\rho(g)^{-1} = f$，也就是对所有$g$都有$\sigma(g)f = f\rho(g)$，这正是交织映射的定义。由$\Phi$可知，等价@prop:rgal-dual-tensor-hom是一个交织映射，因此它把$V^{*} \otimes W$的不变向量映射到$\operatorname{Hom}(V, W)$的不变向量。
:::

::: lean thm:rgal-hom-invariants
:::

$V = k$显然成立，映射$f: k \to W$由$w = f(1)$确定，且它是一个 intertwining 映射当且仅当$w \in W^G$。因此$\operatorname{Hom}_G(k, W) \cong W^G$。第二章通过迹计算$\dim V^G$，第三章以相同方式计算$\dim \operatorname{Hom}_G(V, W)$。

## 一维特征标

::: definition def:rgal-linear-character (线性特征)
$G$在$k$上的**一维特征标**是同态$\chi: G \to k^{\times}$，也就是次数为$1$的表示。
:::

::: lean def:rgal-linear-character
:::

平凡表示与符号表示、映射$g^j \mapsto \zeta^{mj}$的$C_n$，以及任一表示$\rho$（@exr:rgal-determinant）的$g \mapsto \det\rho(g)$，都是一维特征标。由于$k^{\times}$是阿贝尔群，一维特征标看不出$G$中交换子的作用。设$G'$为交换子群。

::: proposition prop:rgal-linear-abelianization (一维特征标与阿贝尔化)
$G$的每个一维特征标$\chi$都满足$G' \subseteq \ker \chi$。映射$\bar\chi \mapsto \bar\chi \circ \pi$（其中$\pi: G \to G/G'$是商映射）是从$G/G'$的一维特征标到$G$的一维特征标的一一对应。
:::

::: proof
对于$x, y \in G$、$\chi(xyx^{-1}y^{-1}) = \chi(x)\chi(y)\chi(x)^{-1}\chi(y)^{-1} = 1$，由于$k^{\times}$是阿贝尔群。因此每一个交换子都属于$\ker \chi$，也属于$G'$，即它们生成的子群。由A3，@prop:hom-abelianization是满同态，其核包含$G'$，可表示为$\chi = \bar\chi \circ \pi$，其中$\bar\chi: G/G' \to k^{\times}$是某个同态。这给出了逆映射，且$\bar\chi$是唯一的，因为$\pi$是满射。
:::

::: lean prop:rgal-linear-abelianization
:::

取$A_4$在$\mathbb{C}$上的一个一维特征标$\chi$。$V_4$中三个阶为$2$的元素在$(1\ 2\ 3)$的作用下互相共轭，所以$\chi$在它们上都取同一个值$\varepsilon$。由$(1\ 2)(3\ 4) \cdot (1\ 3)(2\ 4) = (1\ 4)(2\ 3)$得$\varepsilon^2 = \varepsilon$，因此$\varepsilon = 1$且$V_4 \subseteq \ker\chi$。商群$A_4/V_4$是$3$阶循环群，所以$A_4$有三个一维特征标，且$\chi((1\ 2\ 3)) = 1$、$\omega$或$\omega^2$。

::: proposition prop:rgal-sign-standard (符号表示与标准表示)
设$n \ge 2$，并设$k$是特征满足$1 + 1 \ne 0$的域。

1. $S_n$在$k$上的一维特征标只有平凡表示和符号表示两种，而且二者不同。
2. 若$k$的特征不整除$n$，则$k^n = L \oplus V_0$。其中$L$是由$(1, \dots, 1)$张成的直线，它是平凡表示，$V_0$是标准表示。
:::

::: proof
1. 设$\chi$是一维特征标。对任一换位$t$，有$\chi(t)^2 = \chi(t^2) = 1$，所以$\chi(t) = \pm 1$。所有换位在$S_n$中共轭（A3，@thm:alt-conjugacy），且$\chi(xtx^{-1}) = \chi(t)$，所以$\chi$在所有换位上取同一个值$\varepsilon$。换位生成$S_n$（A3，@prop:alt-transpositions-generate），所以当$\varepsilon = 1$时$\chi = 1$，当$\varepsilon = -1$时$\chi = \operatorname{sgn}$。由于在$k$中$-1 \ne 1$，这两个特征标不同。
2. $L$和$V_0$都是子表示。$L$中的向量$a(1, \dots, 1)$坐标之和为$na$。因为$k$中$n \ne 0$，所以只有$a = 0$时它才等于$0$。因此$L \cap V_0 = 0$，且$\dim L + \dim V_0 = 1 + (n - 1) = n$。
:::

::: lean prop:rgal-sign-standard
:::

这解释了@fig:rgal-matrices。$P(g)$的迹是作用在$L$上的迹，即$1$，加上作用在$V_0$上的迹，即三角形所在的平面。当特征整除$n$时，向量$(1, \dots, 1)$位于$V_0$中，且和不是直和。

::: check chk:rgal-invariants
1. 求$S_3$作用在由$\{1, 2, 3\}$中不同元素组成的有序对$(i, j)$（共$6$个）上时，$\dim (k^X)^G$的值。
2. 求三角形所在平面的$V^G$。
3. $C_2 \times C_2$ 在 $\mathbb{C}$ 上有多少个线性特征？
:::
