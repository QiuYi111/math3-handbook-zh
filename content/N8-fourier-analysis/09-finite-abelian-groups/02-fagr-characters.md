---
title: 特征
---

阿贝尔群是一个集合$G$，带有一个结合且交换的加法、一个零元$0$，以及每个$x$的负元$-x$。子群是包含$0$、并对加法和负元封闭的子集。本章中$G$总是有限的，有$|G|$个元素。三个例子最重要：

- $\mathbb{Z}/N\mathbb{Z}$，模$N$的加法剩余类（@def:residue-class）；
- 两个群的乘积$G \times H$，其中数对$(x, y)$逐分量相加；
- $(\mathbb{Z}/q\mathbb{Z})^\times$是乘法下有逆元的模$q$的类。对$q \ge 2$，它们是满足$\gcd(a, q) = 1$的类$a$（@prop:inverse-mod-n）。这里的运算写成乘积，群的零元是$1$的类，$a$的负元是$a^{-1}$。

同态是保持两个运算的群之间的映射。

::: definition def:fagr-character (特征)
有限阿贝尔群$G$的一个**特征**是函数$\chi : G \to \mathbb{C}$，满足$|\chi(x)| = 1$且
$$ \chi(x + y) = \chi(x) \chi(y) \quad \text{for all } x, y \in G . $$ {#eq:fagr-character}
:::

::: lean def:fagr-character
:::

所以特征是从$G$到模为$1$的数在乘法下的同态。由@eq:fagr-character得$\chi(0) = \chi(0)^2$，所以$\chi(0) = 1$，进而$\chi(-x) = \chi(x)^{-1} = \overline{\chi(x)}$。处处取值$1$的函数是一个特征。我们把它记作$\chi_0$，称为平凡特征。

对于$x \in G$，这些和$x, 2x, 3x, \dots$不可能都不同。若$jx = lx$与$j < l$，则$(l - j)x = 0$。最小的$m \ge 1$满足$mx = 0$是$x$的阶。因此$\chi(x)^m = \chi(mx) = 1$，所以特征的值是单位根（@def:uni-root-of-unity）。

::: proposition prop:fagr-cyclic-characters ($\mathbb{Z}/N\mathbb{Z}$的特征)
对每个$k \in \mathbb{Z}/N\mathbb{Z}$，函数
$$ \chi_k(j) = e^{2\pi i jk/N} $$ {#eq:fagr-cyclic}
是$\mathbb{Z}/N\mathbb{Z}$的一个特征。这$N$个特征互不相同，没有别的特征，并且$\chi_k \chi_l = \chi_{k+l}$。
:::

::: proof
当$j$或$k$改变$N$的倍数时，值$e^{2\pi i jk/N}$不变，所以$\chi_k$是$\mathbb{Z}/N\mathbb{Z}$上的函数，只依赖于$k$的类。指数律给出@eq:fagr-character和$\chi_k \chi_l = \chi_{k+l}$。对$k = 0, \dots, N - 1$的取值$\chi_k(1) = e^{2\pi i k/N}$互不相同，所以这些特征互不相同。

设$\chi$为任意特征，并令$z = \chi(1)$。则$z^N = \chi(N) = \chi(0) = 1$。$N$次单位根是数$e^{2\pi i k/N}$，所以对某个$k$有$z = e^{2\pi i k/N}$，且$\chi(j) = \chi(1)^j = e^{2\pi i jk/N} = \chi_k(j)$。
:::

::: lean prop:fagr-cyclic-characters
:::

$\mathbb{Z}/16\mathbb{Z}$的四个特征的实部画在@fig:fagr-characters中。$k$大的特征不一定是快波：$\chi_{13} = \chi_{-3} = \overline{\chi_3}$，而在$j$处它的实部与$\chi_3$相同。最快的波是$\chi_8(j) = (-1)^j$。

::: figure fig:fagr-characters {fig=n8-fagr-characters width=1.0}
数$\operatorname{Re} \chi_k(j) = \cos \frac{2\pi jk}{16}$对应$j = 0, \dots, 15$和$k = 1, 3, 8, 13$，并配上穿过它们的余弦曲线。对$k = 3$和$k = 13$，曲线不同，但在十六个点上的值相同。
:::

## 群的乘积

::: proposition prop:fagr-product (乘积的特征) {lean="none: Mathlib has no description of the characters of a product of finite abelian groups"}
设$G$和$H$是有限阿贝尔群。若$\chi$和$\psi$分别是$G$和$H$的特征，则
$$ (\chi \otimes \psi)(x, y) = \chi(x) \psi(y) $$ {#eq:fagr-product}
是$G \times H$的一个特征。$G \times H$的每个特征都恰好由一对$(\chi, \psi)$这样给出。
:::

::: proof
@eq:fagr-product的乘积的模是$1$，且它满足@eq:fagr-character，因为两个因子都满足。设$\eta$是$G \times H$的一个特征。则$\chi(x) = \eta(x, 0)$和$\psi(y) = \eta(0, y)$分别是$G$和$H$的特征。由于$(x, y) = (x, 0) + (0, y)$，我们得到$\eta = \chi \otimes \psi$。这一对是唯一的，因为$(\chi \otimes \psi)(x, 0) = \chi(x)$和$(\chi \otimes \psi)(0, y) = \psi(y)$。
:::

::: example ex:fagr-two-four (群$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$)
由@prop:fagr-cyclic-characters可知，$\mathbb{Z}/2\mathbb{Z}$的特征是$(-1)^{kx}$，而$\mathbb{Z}/4\mathbb{Z}$的特征是$i^{ly}$。因此，该群有八个特征$(-1)^{kx} i^{ly}$，满足$k \in \{0, 1\}$和$l \in \{0, 1, 2, 3\}$。它们是@fig:fagr-product的各行。表格显示，该群与$\mathbb{Z}/8\mathbb{Z}$不同：该群所有特征的值都在$1, i, -1, -i$之中，而$\chi_1$在$\mathbb{Z}/8\mathbb{Z}$上取值为$e^{2\pi i/8}$。
:::

::: figure fig:fagr-product {fig=n8-fagr-product width=0.95}
$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$的特征。第$(k, l)$行是$(-1)^{kx} i^{ly}$在八个元素$(x, y)$处的值。下半部分中，右边是左边取相反符号。
:::

## 正交性

对于函数$f, g : G \to \mathbb{C}$，我们使用内积
$$ \langle f, g \rangle = \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) , \qquad \lVert f \rVert_2^2 = \langle f, f \rangle . $$ {#eq:fagr-inner}
这是对群取平均，如同第三章中圆上的情形。

::: theorem thm:fagr-orthogonality (特征的正交性)
设$\chi$是$G$的一个特征。则
$$ \frac{1}{|G|} \sum_{x \in G} \chi(x) = \begin{cases} 1 & \text{if } \chi = \chi_0 , \\ 0 & \text{otherwise.} \end{cases} $$ {#eq:fagr-sum-rule}
因此，$G$的特征是正交归一的：$\langle \chi, \chi \rangle = 1$，且当$\chi \ne \psi$时$\langle \chi, \psi \rangle = 0$。
:::

::: proof
对于$\chi = \chi_0$所有项都是$1$。否则存在$a \in G$带有$\chi(a) \ne 1$。当$x$遍历$G$时，$x + a$也随之遍历，因为$x \mapsto x - a$是逆映射。所以$S = \sum_x \chi(x)$满足
$$ S = \sum_x \chi(x + a) = \chi(a) \sum_x \chi(x) = \chi(a) S , $$
并且$(1 - \chi(a)) S = 0$得到$S = 0$。

对于两个特征$\chi$和$\psi$，函数$\overline{\chi} \psi$是一个特征，$\langle \chi, \psi \rangle$是它的均值。恰好当对所有$x$都有$\psi(x) = \overline{\chi(x)}^{-1} = \chi(x)$时，它是平凡的。
:::

::: lean thm:fagr-orthogonality
:::

对于$G = \mathbb{Z}/N\mathbb{Z}$和$\chi = \chi_m$，求和法则@eq:fagr-sum-rule在$N$整除$m$时变为$\sum_j \omega^{jm} = N$，否则为$0$，其中$\omega = e^{2\pi i/N}$。这是S23（@prop:uni-power-sums）中幂的和；情形$m = 1$说明，当$N \ge 2$时，单位根的$N$次幂之和为零（@thm:uni-sum-zero）。S23第10章说，这条法则是离散变换的基础。下一节说明原因。

::: check chk:fagr-characters
1. 为什么对特征$\chi$有$\chi(-x) = \overline{\chi(x)}$？
2. $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$有多少个特征，它们取哪些值？
3. $\overline{\chi_2} \chi_5$在$\mathbb{Z}/8\mathbb{Z}$上的均值是多少？
:::
