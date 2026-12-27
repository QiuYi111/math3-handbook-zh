---
title: 例子
---

@sec:rng-rings中的数环都是交换的，而且非零数的乘积仍非零。大多数环没有这么规整。本节汇集了全书后面要用到的例子：矩阵、多项式、函数、代数整数环、四元数，以及一个集合的子集。

## 矩阵环

设$R$为交换环，$n \geq 1$。$M_n(R)$是所有元素属于$R$的$n \times n$矩阵构成的集合，在通常的矩阵加法和乘法下构成一个环，
$$ (A + B)_{ij} = A_{ij} + B_{ij}, \qquad (AB)_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj} . $$
零是零矩阵，单位元是$I_n$。A1证明了实矩阵的结合律和分配律（@prop:product-rules），其证明仅使用了矩阵元素的环公理。因此，这些性质在每一个交换环$R$上都成立，例如$\mathbb{Z}$或$\mathbb{Z}/n$。

当$n \geq 2$时，只要$1 \neq 0$在$R$中成立，环$M_n(R)$就是不可交换的。设$E_{ij}$是位置$(i, j)$处为$1$、其余位置为$0$的矩阵。那么
$$ E_{ij} E_{kl} = \begin{cases} E_{il} & \text{if } j = k, \\ 0 & \text{if } j \neq k . \end{cases} $$ {#eq:rng-matrix-units}
所以 $E_{12} E_{21} = E_{11}$ 但 $E_{21} E_{12} = E_{22}$。这条规则还给出了非零矩阵的乘积为零的情况，例如 $E_{12} E_{12} = 0$。

## 多项式环

设$R$为一个交换环。系数在$R$中的多项式是形如$a_0 + a_1 x + \dots + a_m x^m$的表达式，其中每个$a_i$属于$R$。当两个多项式的系数相同时，它们相等。这些多项式构成的集合$R[x]$是一个具有通常加法和乘法的交换环。
$$ \Big( \sum_i a_i x^i \Big) \Big( \sum_j b_j x^j \Big) = \sum_k c_k x^k, \qquad c_k = \sum_{i + j = k} a_i b_j . $$ {#eq:rng-poly-product}
A2用$F[x]$表示域$F$上的多项式环。这里系数可以来自任意交换环，于是会出现新现象。在$(\mathbb{Z}/4)[x]$中，
$$ (2x + 1)^2 = 4x^2 + 4x + 1 = 1 , $$
所以一次多项式的平方可以是零次多项式，而且$2x + 1$有逆元。第五章详细研究多项式环。本章只需要定义和规则@eq:rng-poly-product。

## 函数环

设$X$为一个集合，设$R$为一个环。函数$f : X \to R$构成一个环$R^X$，其运算为逐点运算。
$$ (f + g)(x) = f(x) + g(x), \qquad (fg)(x) = f(x)g(x) . $$
零是常值函数$0$；恒等函数就是恒等映射，它是常值函数$1$。每个公理在每一点上都成立$x$。所有实值函数构成的环$\mathbb{R}^{\mathbb{R}}$是一个例子。在$[0, 1]$上的连续函数构成一个环$C[0, 1]$，因为连续函数的和与积仍是连续函数。

环$C[0, 1]$中，非零函数的乘积可以是零。设$f(x) = \max(0, \tfrac12 - x)$和$g(x) = \max(0, x - \tfrac12)$。那么$f$和$g$都连续且非零，并且在每一点上其中一个等于$0$。所以$fg = 0$。

## 高斯整数及其他数环

高斯整数是实部和虚部均为整数的复数$a + bi$，即$a$与$b$属于$\mathbb{Z}$。它们构成环$\mathbb{Z}[i]$。两个高斯整数的和仍是高斯整数，其积也是高斯整数：
$$ (a + bi)(c + di) = (ac - bd) + (ad + bc)i . $$
环公理成立，因为它们在$\mathbb{C}$中成立。在平面上，$\mathbb{Z}[i]$是由整数坐标的点构成的格点，如图@fig:rng-gaussian-lattice所示。乘以$i$把$a + bi$变成$-b + ai$，这相当于绕$0$把点按顺时针方向旋转四分之一周（90°），因此这个变换把格点映射到它自身。

::: figure fig:rng-gaussian-lattice {fig=a4-rng-gaussian-lattice width=0.6}
高斯整数是平面上整数点构成的格点。四个带环的点是$1, i, -1, -i$。点$z = 2 + i$绕四分之一圈变为$iz = -1 + 2i$，点$z, iz, -z, -iz$是关于$0$的正方形的四个顶点。
:::

同样地，$\mathbb{Z}[\sqrt{2}] = \{a + b\sqrt{2} : a, b \in \mathbb{Z}\}$是$\mathbb{R}$的一个环，因为
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
第三章研究这些环 $\mathbb{Z}[\sqrt{d}]$ 及其单位。一个已可见的事实是：$(1 + \sqrt{2})(-1 + \sqrt{2}) = 1$，所以 $1 + \sqrt{2}$ 在 $\mathbb{Z}[\sqrt{2}]$ 中有逆元。

## 四元数

A3 把八个四元数$\pm 1, \pm i, \pm j, \pm k$当作一个群（@def:cos-quaternion）。哈密顿的环包含它们所有实系数的线性组合。四元数是如下形状的表达式：
$$ q = a + bi + cj + dk, \qquad a, b, c, d \in \mathbb{R} , $$
把这些表达式按项相加；乘法用分配律以及下面的规则来算。
$$ i^2 = j^2 = k^2 = ijk = -1, \qquad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik , $$ {#eq:rng-hamilton-rules}
其中实数与$i$、$j$和$k$可交换。我们用$\mathbb{H}$表示这个集合。

这些规则看不出结合律。A3 用$2 \times 2$个复矩阵解决了$Q_8$的结合律问题；同样的矩阵在这里也解决了问题。把$a + bi + cj + dk$对应到
$$ \begin{bmatrix} a + bi & c + di \\ -c + di & a - bi \end{bmatrix} = \begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}, \qquad z = a + bi, \quad w = c + di . $$
$i$、$j$和$k$的像分别是矩阵$\mathbf{i}$、$\mathbf{j}$和$\mathbf{k}$，它们是A3的满足@eq:rng-hamilton-rules的矩阵。两个这种形式的矩阵的和与积仍然是这种形式。因此$\mathbb{H}$是一个复矩阵集合的副本，该集合在加法和乘法下封闭，且其中满足结合律和分配律。因此$\mathbb{H}$是一个环，且它不是可交换的。

对于$q = a + bi + cj + dk$，其共轭是$\bar q = a - bi - cj - dk$。利用@eq:rng-hamilton-rules进行一段简单计算得
$$ q \bar q = \bar q q = a^2 + b^2 + c^2 + d^2 . $$ {#eq:rng-quaternion-norm}
这是矩阵$q$的行列式，即$|z|^2 + |w|^2$。它是一个实数，且仅当$0$时为$q = 0$。因此每个$q \neq 0$都有逆矩阵$q^{-1} = \bar q / (a^2 + b^2 + c^2 + d^2)$。@exr:rng-quaternions-division要求详细说明。

## 一个集合的所有子集构成的环

设$S$为一个集合，其幂集为$\mathcal{P}(S)$。对于子集$A$和$B$，定义
$$ A + B = (A \setminus B) \cup (B \setminus A), \qquad AB = A \cap B . $$
这里的“和”是对称差：恰好属于$A$和$B$中一个的元素组成的集合。在这些运算下，$\mathcal{P}(S)$构成交换环。它的零元是$\emptyset$，单位元是$S$，并且$-A = A$，因为$A + A = \emptyset$。每个元素都满足$A^2 = A$。@fig:rng-subset-ring画出了含三个元素的集合的环的结构。

::: figure fig:rng-subset-ring {fig=a4-rng-subset-ring width=0.95}
$S = \{1, 2, 3\}$的子集环。左图：八个子集，从最底下的$\emptyset$到最顶上的$S$，每个子集都连向多含一个元素的子集。中图：两个子集$A$和$B$；它们的和$A + B$是阴影部分，即恰好属于它们中一个的元素。右图：它们的积$AB = A \cap B$，用阴影标出。
:::

公理通过指示函数更容易验证。将$A$映射到其指示函数$\chi_A : S \to \mathbb{Z}/2$，在$s \in A$时取值为$\chi_A(s) = 1$。然后计算$\chi_{A + B} = \chi_A + \chi_B$和$\chi_{AB} = \chi_A \chi_B$，在每一点上对$2$取模。因此$\mathcal{P}(S)$是函数环$(\mathbb{Z}/2)^S$的一个副本，其中公理成立。

## 环的乘积

对于环$R$和$S$，积$R \times S$是数对$(r, s)$的集合，其运算逐分量进行：
$$ (r, s) + (r', s') = (r + r', s + s'), \qquad (r, s)(r', s') = (rr', ss') . $$
它的零元是$(0, 0)$，单位元是$(1, 1)$。在$\mathbb{Z} \times \mathbb{Z}$中，非零元素$(1, 0)$和$(0, 1)$的乘积是$(0, 0)$。第 7 章将用中国剩余定理说明$\mathbb{Z}/6$和$\mathbb{Z}/2 \times \mathbb{Z}/3$是同一种环的新形式。

::: check chk:rng-examples
1. 计算 $(1 + 2i)(3 - i)$ 在 $\mathbb{Z}[i]$ 中，以及 $(1 + \sqrt{2})^2$ 在 $\mathbb{Z}[\sqrt{2}]$ 中。
2. 计算$\mathbb{H}$中的$(1 + i)(1 + j)$和$(1 + j)(1 + i)$。
3. 在$\mathcal{P}(\{1, 2, 3\})$中，求$\{1, 2\} + \{2, 3\}$和$\{1, 2\}\{2, 3\}$。哪一个集合$X$满足$\{1, 2\} + X = \{3\}$？
4. 在$M_2(\mathbb{Z})$中找出两个非零矩阵$A$和$B$，使$AB = 0$成立而$BA \neq 0$。
:::
