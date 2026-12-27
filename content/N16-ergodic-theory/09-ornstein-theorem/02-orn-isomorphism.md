---
title: 当两个系统相同时
---

在前几章中，若两个系统之间存在一个几乎是一一对应的映射，如同@eq:kpm-isomorphic所示，则称它们是同构的。这里是在@def:mps-factor的基础上给出完整的定义。

::: definition def:orn-isomorphism (同构)
设$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$为系统。**系统同构**是指因子映射$\varphi : X' \to Y$，它从$X'$到一个具有$\nu(Y') = 1$的集合$Y' \in \mathcal{C}$上是一一对应，且其逆映射$Y' \to X'$是可测的。若存在这样的映射，则这两个系统是同构的。
:::

集合$Y' = \varphi(X')$满足$SY' \subseteq Y'$，因为$S\varphi(x) = \varphi(Tx)$。所以$\varphi^{-1}$是从$Y$到$X$的同构。若$\psi : Y'' \to Z$是另一个同构，则$\psi \circ \varphi$是集合$\varphi^{-1}(Y'')$上的同构，且$T$将其映入自身。因此，“同构”是一种等价关系。在标准空间上，逆映射无需验证。设因子映射$\varphi$在$X'$上一一对应。则@lem:mps-inverse给出一个测度为$1$的集合$X_1 \subseteq X'$，使得$\varphi(X_1)$可测，且$\varphi^{-1}$在其上可测。集合$X_2 = \bigcap_{n \ge 0} T^{-n}X_1$的测度为$1$，且$\varphi$在其上是同构。

## 集合代替点

很多时候，我们先是知道集合如何移动，然后才知道点的映射。对于$B \in \mathcal{B}$，设$[B]$为$\mathcal{B}$中与$B$相差一个零测集的集合的类。这些类构成*测度代数*$\widehat{\mathcal{B}}$，带有集合的运算和数$\mu$。这些运算对可数多个集合同时有定义。

::: proposition prop:orn-measure-algebra (从集合到点)
设$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$为标准空间上的系统，无论遍历与否。设$\Phi : \widehat{\mathcal{C}} \to \widehat{\mathcal{B}}$为保持补集、可数并和测度的映射，且满足$\Phi \circ S^{-1} = T^{-1} \circ \Phi$。

1. 存在从$X$到$Y$的因子映射$\varphi$，对每个$C \in \mathcal{C}$都有$\Phi[C] = [\varphi^{-1}C]$。两个这样的映射几乎处处相等。
2. 若$\Phi$是满射，则$\varphi$在测度为$1$的集合上是同构。反之，每个同构$\varphi$都给出一个满射$\Phi$。
:::

我们在此证明第一部分。第二部分是@exr:orn-algebra。每个点$Y$都有一个由零和一组成的地址，我们从包含$x$的集合中读出$\varphi(x)$的地址。

::: proof
由@def:mps-standard可知，$\mathcal{C}$中存在集合$C_1, C_2, \dots$，它们生成$\mathcal{C}$并分离$Y$中的点。设$\kappa : Y \to \{0, 1\}^{\mathbb{N}}$的坐标为$1_{C_1}(y), 1_{C_2}(y), \dots$。该映射是一一对应且可测的。由@lem:mps-inverse可知，存在集合$Y_1$满足$\nu(Y_1) = 1$，使得$\kappa(Y_1)$是Borel集，且$\kappa^{-1}$在其上可测。

在类$\Phi[C_i]$中选取集合$B_i$，令$\psi(x)$的坐标为$1_{B_i}(x)$。固定有限多个指标$i$，并对每个指标选取$C_i$或其补集。这些集合的交集与对应的$B_i$的交集测度相同，因为$\Phi$保持运算和测度。所以$\kappa_*\nu$与$\psi_*\mu$在$\{0, 1\}^{\mathbb{N}}$的柱集上一致，由@thm:salg-uniqueness可知二者相等。因此，对几乎每个$x$有$\psi(x) \in \kappa(Y_1)$。在此集合上令$\varphi = \kappa^{-1} \circ \psi$，在其他地方令$\varphi$为常数。

*集合。* 我们有$\varphi(x) \in C_i$，当且仅当对几乎每个$x$有$x \in B_i$。所以$[\varphi^{-1}C_i] = \Phi[C_i]$。满足$[\varphi^{-1}C] = \Phi[C]$的集合$C$构成一个σ-代数，它包含$C_i$，所以它就是$\mathcal{C}$。特别地，$\varphi_*\mu = \nu$。

*映射。* 对每个$i$，$(\varphi \circ T)^{-1}C_i$的类是$T^{-1}\Phi[C_i]$，$(S \circ \varphi)^{-1}C_i$的类是$\Phi[S^{-1}C_i]$。由假设，二者相等。所以在一个零测集之外，点$\varphi(Tx)$和$S\varphi(x)$对所有的$i$都属于相同的集合$C_i$。这些集合分离点，所以$\varphi(Tx) = S\varphi(x)$几乎处处成立。根据@def:mps-factor之后的内容，$\varphi$在测度为$1$的集合$X'$上是因子映射。若$\varphi'$是关于$\Phi$的另一个映射，用集合$\varphi^{-1}C_i$和$\varphi'^{-1}C_i$作同样的论证，可得$\varphi = \varphi'$几乎处处成立。
:::

## 到目前为止的不变量

不变量是同构系统所共有的性质或数值。每一个仅使用集合、测度和$T^{-1}$的概念都是一个不变量。目前已列出的有如下内容。

- 遍历性、各种混合（@thm:wmx-forms），以及算子$U_T$在酉映射意义下的等价类（@thm:kpm-lebesgue）。它们能区分旋转和伯努利移位，但不能区分两个伯努利移位。
- 特征值。由@thm:kpm-halmos-von-neumann可知，它们能完全决定具有离散谱的遍历系统，但对伯努利移位无能为力。
- 熵（@prop:kse-invariant）。它对每一次旋转都是$0$。对于具有有限符号的双侧伯努利移位，本章从一个已陈述的引理出发，表明它能决定一切。

## 面包师映射是一枚硬币

面包师映射是正方形$[0, 1)^2$上的$B(x, y) = (2x - d, \frac{y + d}{2})$，其中$d = \lfloor 2x \rfloor$。由@prop:mps-baker可知，它是倍增映射的自然扩张。

::: proposition prop:orn-baker (作为移位的面包师映射)
以面积测度$m$计，面包师映射与$(\frac12, \frac12)$的移位同构。
:::

::: proof
对$z \in \{0, 1\}^{\mathbb{Z}}$，设$\varphi(z)$为坐标是$\sum_{i \ge 0} z_i 2^{-i-1}$和$\sum_{i \ge 1} z_{-i} 2^{-i}$的点。设$Z'$为这样的$z$的集合：它从某处起不恒为$1$，且在某处之前不恒为$1$。它的补集是可数个零测集之并，且$\sigma Z' = Z'$。$[0, 1)$中的每个数只有一个不以1结尾的二进制展开。所以$\varphi$是从$Z'$到$[0, 1)^2$的双射，其逆映射给出各位数字，这些数字是可测函数。$\varphi$的两个坐标相互独立，因为它们使用不同的符号。由@thm:fub-binary-digits可知，每个坐标都服从均匀分布。所以$\varphi$把移位的测度变成$m$。

设$(x, y) = \varphi(z)$。则$\lfloor 2x \rfloor = z_0$。$2x - z_0$的数字是$z_1, z_2, \dots$，$\frac{y + z_0}{2}$的数字是$z_0, z_{-1}, z_{-2}, \dots$。这些就是$\varphi(\sigma z)$的数字，因为$(\sigma z)_i = z_{i+1}$。所以$B\varphi(z) = \varphi(\sigma z)$。
:::

在@fig:orn-baker中，点具有$x = 0.1011_2 = \frac{11}{16}$和$y = 0.011_2 = \frac38$。它的像为$(\frac38, \frac{11}{16})$。

::: figure fig:orn-baker {fig=n16-orn-baker width=0.95}
把正方形上的点看作序列。$x$的数字是从第$0$位起的符号，$y$的数字是更早的符号，倒序排列。面包师映射只移动两者之间的标记。
:::

时间的两个方向都重要。由@sec:orn-opening中的规律得到的单侧移位也有相同的熵，但它们不同构：每个点在第一个变换下有$4$个原像，在第二个变换下有$5$个原像（@exr:orn-one-sided）。所以本章的定理讨论的是可逆系统。

::: check chk:orn-isomorphism
1. 面包师映射是否与其逆映射同构？
2. 为什么@prop:orn-measure-algebra的证明只用可数多个集合$C_i$，而不用$\mathcal{C}$中的所有集合？
3. 设$\varphi$是从$(\frac12, \frac12)$的移位到自身的因子映射。$\varphi$必为同构吗？想想$\varphi(z)_i = z_i + z_{i+1} \bmod 2$。
:::
