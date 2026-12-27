---
title: 不相交系统
---

两个系统总至少有一个联合，即乘积联合（@def:orn-joining）。有些系统对没有别的联合。

::: definition def:edc-disjoint (不相交系统)
如果$\mu \times \nu$是两个系统$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$唯一的联合，就称它们是**不相交的**。
:::

本节中，$Y$不必是$X$的因子，映射不必可逆，空间也不必是标准空间。

::: theorem thm:edc-disjoint (不相交系统的两种情形)
1. 概率系统的恒等系统与每个遍历系统都不相交。
2. 具有离散谱的系统与每个弱混合系统都不相交。
:::

::: proof
设$\lambda$为一个联合。对$f \in L^2(\mu)$，映射$g \mapsto \int \overline{f(x)} \, g(y) \, d\lambda$是$L^2(\nu)$上的有界线性泛函，其范数至多为$\lVert f \rVert$，因为$\lambda$的两个边缘测度分别是$\mu$和$\nu$。因此存在唯一的$Pf \in L^2(\nu)$，使得
$$ \int f(x) \, \overline{g(y)} \, d\lambda(x, y) = \int (Pf) \, \overline{g} \, d\nu \qquad \text{for all } g \in L^2(\nu) . $$ {#eq:edc-coupling-operator}
映射$P$是线性的，满足$\lVert Pf \rVert \le \lVert f \rVert$，且由$g = 1$可得$\int Pf \, d\nu = \int f \, d\mu$。由于$T \times S$保持$\lambda$，有$\langle P U_T f, U_S g \rangle = \langle Pf, g \rangle$，即$U_S^* P U_T = P$。

*特征函数映为特征函数。* 设$U_T f = af$且$\lvert a \rvert = 1$。则$a U_S^* Pf = Pf$。算子$a U_S^*$是压缩算子$\overline{a} U_S$的伴随。由@lem:bkh-fixed，还有$\overline{a} U_S Pf = Pf$，故$U_S Pf = a Pf$。

*函数$Pf$是常数。* 第1部分中，每个$f \in L^2(\mu)$满足$U_T f = f$。所以$Pf$不变；由于$S$遍历，它是常数。第2部分中，设$f$是$T$的特征函数。则$Pf$是$0$或$S$的特征函数，所以由@thm:wmx-eigenfunctions它是常数。两种情形下都有$Pf = \int f \, d\mu$。此式关于$f$线性且连续。第2部分中特征函数张成稠密子空间，所以对所有$f \in L^2(\mu)$成立。

取$f = 1_A$和$g = 1_C$，可得对一切$A \in \mathcal{B}$和$C \in \mathcal{C}$都有$\lambda(A \times C) = \mu(A) \nu(C)$。所以$\lambda = \mu \times \nu$。
:::

::: example ex:edc-rotation-joinings (旋转与自身之间的所有联合)
设$R$为圆上的无理旋转，设$\lambda$为$R$与自身的联合。映射$(x, x') \mapsto (x, x' - x)$将$R \times R$映到$R \times \mathrm{id}$。它将$\lambda$映到$R$与$(\mathbb{T}, P)$上恒等映射的联合，其中$P$是$x' - x$的分布。由定理的第1部分，这等于$m \times P$。因此$\lambda = \int \lambda_c \, dP(c)$，其中$\lambda_c$是$(x, x + c)$在均匀$x$下的分布。测度$\lambda_c$支在斜率为$1$的一条直线上（@fig:edc-disjoint）。它是遍历的，因为它是$R$的副本。乘积是$P = m$的情形。它不是遍历的。
:::

::: figure fig:edc-disjoint {fig=n16-edc-disjoint width=0.95 panels=2}
左：无理旋转与自身的联合。斜率为$1$的每条直线承载一个遍历联合$\lambda_c$，每个联合都是这些联合的平均。右：旋转与一个弱混合映射的联合。只有乘积。
:::

熵给出了第三种情形。熵为$0$的系统与每个 K-自同构都不相交（@def:orn-k）。证明见 de la Rue [@delarue2006, 定理3.6]；@exr:edc-zero-entropy讨论了伯努利移位。两个不相交的系统，除点因子外没有公共因子（@exr:edc-common-factor）。逆命题不成立 [@delarue2006, 命题3.4]。

::: check chk:edc-joinings
1. 一个无理旋转与二倍映射是否不相交？
2. 长度分别为$2$和$3$的两个循环，在等权情形下是否不相交？长度分别为$2$和$4$的两个循环呢？
3. 对同一个无理旋转的两个副本，第2部分的证明在哪里失效？
:::
