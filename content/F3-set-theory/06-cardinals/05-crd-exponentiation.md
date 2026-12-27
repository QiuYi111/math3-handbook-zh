---
title: 指数运算
---

从有$\lambda$个元素的集合到有$\kappa$个元素的集合的函数，要做出$\lambda$个选择，每个选择有$\kappa$种取值。有限集合时，这样的函数共有$\kappa^\lambda$个。本节由此定义任意两个基数的幂，证明其运算法则，并计算$\mathbb{R}$的基数。

## 定义

由@prop:zrel-functions-set，从$B$到$A$的全体函数构成一个集合。第二章把它记作$A^B$。本节把它记作${}^{B}A$，以便把$\kappa^\lambda$留给基数使用。

从本节起，我们采用第7章证明的选择公理形式：每个集合都有良序。由二进制序列组成的集合${}^{\omega}2$与$\mathbb{R}$等势，但ZF不能证明它有良序。所以即使$\kappa = 2$且$\lambda = \aleph_0$，基数的幂也要用到选择公理。

::: definition def:crd-power (基数的幂)
对于基数$\kappa$和$\lambda$，其幂是$\kappa^\lambda = |{}^{\lambda}\kappa|$，即从$\lambda$到$\kappa$的函数集合的大小。这种运算称为**基数指数运算**。
:::

::: lean def:crd-power
:::

和加法一样，基数幂不依赖于所用的集合：如果$A \approx \kappa$且$B \approx \lambda$，那么$|{}^{B}A| = \kappa^\lambda$。双射$g \colon A \to \kappa$和双射$h \colon \lambda \to B$给出双射$f \mapsto g \circ f \circ h$。

当$m$和$n$有限时，从$n$到$m$的函数是$n$个值排成的列表，每个值取自$m$，所以共有$m^n$个，见F1。@fig:crd-exponent-tree画出了从$3$到$2$的$2^3 = 8$个函数。当$\lambda = 0$时，$\kappa^0 = 1$，因为从$\emptyset$出发的函数只有空函数这一个。若$\lambda \ge 1$，则$0^\lambda = 0$。

::: figure fig:crd-exponent-tree {fig=f3-crd-exponent-tree width=0.7}
把从$3$到$2$的函数看作二叉树的叶子。树先选$f(0)$，再选$f(1)$，最后选$f(2)$。每个叶子对应一个函数，用它的取值串表示。共有$2^3 = 8$个叶子。
:::

## 幂集

$A$的子集$S$由它的特征函数唯一确定：这个函数在$S$上取$1$，在其余地方取$0$。把$S$映到其特征函数的映射，是从$\mathcal{P}(A)$到${}^{A}2$的双射。所以

$$
|\mathcal{P}(A)| = 2^{|A|}.
$$

康托尔定理@thm:cantor-power-set现在可以写成：对每个基数$\kappa$，$\kappa < 2^\kappa$。因此没有最大的基数，而幂集给出越来越大的基数。哈托格斯定理给出下一个基数$\kappa^+$，并且有$\kappa^+ \le 2^\kappa$，即$2^\kappa > \kappa$。

::: pitfall
作为序数，由第5章可知$2^\omega = \omega$。作为基数，由康托尔定理可知$2^{\aleph_0} > \aleph_0$。序数幂$2^\omega$所计数的，是从$\omega$到$2$的函数中除有限个位置外都取$0$的那些函数。基数幂则计数所有函数。
:::

## 运算法则

::: proposition prop:crd-power-laws (幂的法则)
对所有基数 $\kappa$、$\lambda$ 和 $\mu$：

1. $\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$;
2. $(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$;
3. $(\kappa \cdot \lambda)^\mu = \kappa^\mu \cdot \lambda^\mu$;
4. 如果$\kappa \le \kappa'$和$\lambda \le \lambda'$，且非$\kappa = \lambda = 0$，则$\kappa^\lambda \le \kappa'^{\lambda'}$。
:::

::: proof
1. 设$B$与$C$互不相交。定义在$B \cup C$上的函数就是一对函数：一个定义在$B$上，另一个定义在$C$上。映射$f \mapsto (f \restriction B, f \restriction C)$是从${}^{B \cup C}A$到${}^{B}A \times {}^{C}A$的双射。
2. 一个从$C$到${}^{B}A$的函数$F$给出了在$B \times C$上的函数$(b, c) \mapsto F(c)(b)$。每个在$B \times C$上的函数都恰好来自一个$F$，因此这是一个从${}^{C}({}^{B}A)$到${}^{B \times C}A$的双射。
3. 按两个坐标来看，映射到$A \times A'$的函数就是一对函数：一个映射到$A$，另一个映射到$A'$。
4. 若$\kappa = 0$，则$\lambda \ge 1$且$\kappa^\lambda = 0$。否则取定$a_0 \in \kappa$。把$f \in {}^{\lambda}\kappa$映成在$\lambda'$上定义的函数：它在$\lambda$上取$f$，在$\lambda$之外取$a_0$。这是到${}^{\lambda'}\kappa'$的单射。
:::

::: lean prop:crd-power-laws
:::

第二部分就是F1中那条规则：二元函数是一元函数，只是它的值本身是函数。程序员把这叫作“柯里化”。

## 实数的大小

::: proposition prop:crd-continuum (连续统的基数)
$|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0}$。这个基数记作$\mathfrak{c}$，称为连续统的基数。
:::

::: proof
每个实数$x$都由集合$\{q \in \mathbb{Q} : q < x\}$唯一确定，这个集合是$x$的一个分割。因此$\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$，且由$|\mathbb{Q}| = \aleph_0$，$|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0}$。反过来，把集合$S \subseteq \omega$映到实数

$$
x_S = \sum_{n \in S} \frac{2}{3^{n + 1}}.
$$

两个不同的集合$S$和$T$对应不同的实数。设$n$属于其中一个集合而不属于另一个，取其中最小的这样一个元素，比如$n \in S$。在$n$之前的各项都相同。于是$n$对应的项给$x_S$加上$2/3^{n + 1}$，而$x_T$的所有后续项加起来至多加上$1/3^{n + 1}$。所以$x_S > x_T$，且$\mathcal{P}(\omega) \preceq \mathbb{R}$。由@thm:schroeder-bernstein，$|\mathbb{R}| = 2^{\aleph_0}$。

要证明第二个等式，只需注意$2 \le \aleph_0 \le 2^{\aleph_0}$。由@prop:crd-power-laws的第4部分和第2部分得

$$
2^{\aleph_0} \le \aleph_0^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = 2^{\aleph_0},
$$

其中$\aleph_0 \cdot \aleph_0 = \aleph_0$由@sec:crd-arithmetic得到。
:::

::: lean prop:crd-continuum
:::

同样的计算给出$n \ge 1$时的$|\mathbb{R}^n| = \mathfrak{c}^n = 2^{\aleph_0 \cdot n} = \mathfrak{c}$，以及$|\mathbb{R}^{\omega}| = \mathfrak{c}^{\aleph_0} = \mathfrak{c}$。因此，平面和全体实数序列构成的空间，点的个数都与直线一样多。康托尔在1878年证明了其中第一个事实。

根据康托尔定理，$\aleph_0 < \mathfrak{c}$，因此$\aleph_1 \le \mathfrak{c}$。连续统假设指出$\mathfrak{c} = \aleph_1$。第八章表明$\mathfrak{c} \ne \aleph_\omega$，这是ZFC体系中关于$\mathfrak{c}$值的少数几个被证明的结果之一。

::: example ex:crd-finite-powers ($\aleph_0^n$ 和 $n^{\aleph_0}$)
对每个自然数$n \ge 1$，由@thm:crd-hessenberg得$\aleph_0^n = \aleph_0$。对每个自然数$n \ge 2$，由$2^{\aleph_0} \le n^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$得$n^{\aleph_0} = 2^{\aleph_0}$。由$0$到$9$的数字组成的序列，与二进制序列一样多。
:::

::: check chk:crd-exponentiation
1. 把$3^2$、$2^3$、$1^{\aleph_0}$和$\aleph_0^2$作为基数来计算。
2. 证明$(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_1}$。
3. 第5章中的序数$2^\omega$与基数$2^{\aleph_0}$，哪个更大？
:::
