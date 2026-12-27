---
title: 环面
---

所谓环面，是指对某个$r \ge 0$，同构于$U(1)^r$的李群。由@thm:gexp-abelian可知，这些就是紧连通阿贝尔李群。平凡群是$r = 0$的环面。

## 格与特征

设$T$为一个环面，其李代数为$\mathfrak{t}$，维数为$r$。由@thm:gexp-abelian可知，映射$\exp \colon \mathfrak{t} \to T$是映射到$T$的同态，且核为离散群。对于酉矩阵群，$\mathfrak{t}$中的元素具有虚数特征值。因此，更宜使用实向量空间$i\mathfrak{t} \subset \mathfrak{t}_{\mathbb{C}}$，其中特征值为实数。定义
$$ X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \} , \qquad X^*(T) = \{ \lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{ for all } H \in X_*(T) \} . $$ {#eq:mtor-lattices}
这里$i\mathfrak{t}^*$是定义在$i\mathfrak{t}$上的实值线性映射空间$\lambda \colon \mathfrak{t}_{\mathbb{C}} \to \mathbb{C}$。对于$T = U(1)^r$，第一组由整数entry的对角矩阵构成。因此$X_*(T)$有一个基$H_1, \dots, H_r$，该基也是$i\mathfrak{t}$的一个基，而$X^*(T)$是具有整数值的$\lambda$的集合$m_j = \lambda(H_j)$。$X_*(T)$中的元素是$T$的[共特征]{.idx}：每一个这样的$H$给出从$U(1)$到$T$的同态$e^{is} \mapsto \exp(isH)$。

设$\chi \colon T \to U(1)$是一个连续同态。它由@thm:gexp-continuous-smooth知是光滑的，因此对$H \in \mathfrak{t}$有$\chi(\exp H) = e^{\lambda(H)}$，其中存在一个线性映射$\lambda$，该映射在$\mathfrak{t}$上取虚数值。我们将$\lambda$扩展为$\mathfrak{t}_{\mathbb{C}}$上的复线性映射。则$\lambda$在$i\mathfrak{t}$上是实值的。对于$H \in X_*(T)$，我们得到$e^{2\pi i\lambda(H)} = \chi(e) = 1$，所以$\lambda \in X^*(T)$。反之，每一个$\lambda \in X^*(T)$都以这种方式给出一个同态。我们将其记作$e^\lambda$。
$$ e^\lambda(\exp H) = e^{\lambda(H)} \;\; (H \in \mathfrak{t}) , \qquad e^\lambda\Big( \exp\Big( 2\pi i \sum_j x_jH_j \Big) \Big) = e^{2\pi i(m_1x_1 + \dots + m_rx_r)} . $$ {#eq:mtor-character}
$X^*(T)$的元素是$T$的整权，且$e^{\lambda + \mu} = e^\lambda e^\mu$。

::: example ex:mtor-diagonal (对角矩阵)
设$T$是$U(n)$中对角矩阵构成的群。那么$i\mathfrak{t}$由实对角矩阵$H$组成，我们把第$j$个元素记为$\theta_j(H)$。所以$\exp(iH) = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$。$X_*(T)$由元素为整数的$H$组成。$X^*(T)$由整数$m_j$的$m_1\theta_1 + \dots + m_n\theta_n$组成。对$SU(n)$，$H$的元素之和为$0$。于是$\theta_1 + \dots + \theta_n = 0$在$i\mathfrak{t}$上成立，所以不同的整数$m_j$可以给出相同的权。
:::

## 一个生成环面的元素

::: definition def:mtor-generator (拓扑生成元)
设$T$是一个环面。元素$t$称为$T$的**拓扑生成元**，如果它的幂构成的集合$t^n$，$n \in \mathbb{Z}$，在$T$中稠密。
:::

::: lean def:mtor-generator
:::

::: theorem thm:mtor-kronecker (克罗内克定理) {lean="none: Mathlib has no Kronecker theorem for tori"}
设$T$是维数为$r$的环面，设$t = \exp(2\pi i\sum_j x_jH_j)$，其中$x \in \mathbb{R}^r$。

1. 元素$t$是$T$的拓扑生成元，当且仅当$e^\lambda(t) \ne 1$对每个$\lambda \ne 0$∈$X^*(T)$成立。这成立当且仅当数$1, x_1, \dots, x_r$在$\mathbb{Q}$上线性无关。
2. 不是拓扑生成元的元素构成一个集合，它对$T$的哈尔测度测度为$0$。特别地，每个环面都有拓扑生成元，且拓扑生成元是稠密的。
:::

::: proof
*第一部分。* 设$S$是$t$的幂构成的集合的闭包。这是一个闭子群。若$e^\lambda(t) = 1$，其中$\lambda \ne 0$，则$e^\lambda = 1$在$S$上成立。但$e^\lambda$在$T$上不是常数，所以$S \ne T$。

现在设$S \ne T$。群$T/S$是紧连通阿贝尔李群（@cor:gsub-quotient-group），所以它是环面。它不是平凡群，所以同构于$U(1)^k$，其中$k \ge 1$，并且它有一个到$U(1)$的非常值连续同态。它与$T \to T/S$复合，得到一个$e^\lambda$，满足$\lambda \ne 0$和$e^\lambda(t) = 1$。

由@eq:mtor-character，$e^\lambda(t) = 1$的意思是一个整数$m_1x_1 + \dots + m_rx_r$。存在不全为$0$的整数$m_j$满足这样的关系，当且仅当$1, x_1, \dots, x_r$在$\mathbb{Q}$上线性相关。要看出这一点，只需把有理关系乘以公分母。在这个关系中，并非所有$x_j$的系数都是$0$。

*第二部分。* 设$\lambda \ne 0$。映射$e^\lambda \colon T \to U(1)$是满射，因为它的像连通，且不止一个点。对$k = 1, 2, 3, \dots$，取$c_k$使得$e^\lambda(c_k) = e^{2\pi i/k}$。陪集$c_k\ker e^\lambda$互不相交，且测度相同，因为$T$的测度是平移不变的。总质量为$1$，所以$\ker e^\lambda$的测度为$0$。集合$X^*(T)$是可数的。由第一部分，所讨论的集合是可数多个集合$\ker e^\lambda$的并，其中$\lambda \ne 0$。非空开集的测度为正（@thm:lhaa-haar），所以它包含一个拓扑生成元。
:::

对于$r = 1$，这是关于圆的一个事实：$e^{2\pi ix}$的幂稠密，当且仅当$x$是无理数。@fig:mtor-kronecker展示了隐藏关系的作用。

::: figure fig:mtor-kronecker {fig=g12-mtor-kronecker width=1.0}
环面$U(1)^2$中$t$的前$200$次幂，画成对边粘合的正方形。左图：$x = (\sqrt2, \sqrt3)$，一个拓扑生成元。右图：$x = (\sqrt2, \sqrt2 + \frac12)$。这里$2x_1 - 2x_2$是整数，所以这些幂停留在两条闭曲线上。
:::

如果$t$是拓扑生成元，那么对每个$k \ne 0$，$t^k$也是拓扑生成元，因为$1, kx_1, \dots, kx_r$也线性无关。我们将把这用于$k = 2$。

## 极大环面

设$G$为一个紧致李群。$G$中的一个环面是$G$的一个闭子群，且该子群是一个环面。

::: definition def:mtor-maximal-torus (极大环面)
紧群$G$的**极大环面**是环面$T \subseteq G$，使得$G$中除了$T$之外，没有环面包含$T$。
:::

::: lean def:mtor-maximal-torus
:::

::: proposition prop:mtor-maximal (极大环面与极大阿贝尔子代数) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
设$G$是一个紧致李群。

1. 如果$\mathfrak{a}$是$\mathfrak{g}$的极大阿贝尔子代数，那么$\exp\mathfrak{a}$是$G$的、李代数为$\mathfrak{a}$的极大环面。
2. 一个环面$T \subseteq G$是极大的，当且仅当$\mathfrak{t}$是$\mathfrak{g}$的一个极大的阿贝尔子代数。
3. $G$中的每个环面都包含在一个极大环面中，每个$X \in \mathfrak{g}$都包含在某个极大环面的李代数中。
:::

::: proof
*第一部分。* 由@lem:gexp-commuting，集合$\exp\mathfrak{a}$是一个阿贝尔子群，并且它是连通的。它的闭包$A$是紧连通阿贝尔群，由@thm:gsub-closed-subgroup可知它是李群。所以$A$是一个环面。它的李代数是阿贝尔的，并且包含$\mathfrak{a}$。由于$\mathfrak{a}$是极大的，两者相等。现在由@thm:gexp-abelian有$A = \exp\mathfrak{a}$，所以集合$\exp\mathfrak{a}$是闭的。若环面$T'$包含$A$，则它的李代数是阿贝尔的，并且包含$\mathfrak{a}$，所以它等于$\mathfrak{a}$。因此$T' = \exp\mathfrak{a} = A$。

*第二、三部分。* 若$\mathfrak{t}$是极大阿贝尔子代数，则由第一部分，$T = \exp\mathfrak{t}$是极大环面。设$T$是$G$中的任意环面。在所有包含$\mathfrak{t}$的阿贝尔子代数中，取维数最大的$\mathfrak{a}$。它是极大阿贝尔子代数，且$T = \exp\mathfrak{t} \subseteq \exp\mathfrak{a}$。这是极大环面。若$T$本身是极大的，则$T = \exp\mathfrak{a}$，且$\mathfrak{t} = \mathfrak{a}$。对$X \in \mathfrak{g}$，用阿贝尔子代数$\mathbb{R}X$代替$\mathfrak{t}$。
:::

::: example ex:mtor-classical-tori (经典群的环面)
下列群有极大环面：

- 在$U(n)$和$SU(n)$中，是对角矩阵；
- 在$SO(2n)$和$SO(2n + 1)$中，矩阵$R(\theta_1, \dots, \theta_n)$；
- 在$Sp(n)$中，元素$e^{i\theta_1}, \dots, e^{i\theta_n}$在$\mathbb{C} \subset \mathbb{H}$中的对角矩阵。

由@prop:mtor-maximal可知，只需证明：与$\mathfrak{t}$可交换的矩阵$X \in \mathfrak{g}$属于$\mathfrak{t}$。对于$U(n)$和$SU(n)$，设$D \in \mathfrak{t}$的对角元互不相同。与$D$可交换的矩阵保持其特征子空间，所以它是对角矩阵。对于$SO(m)$，设$D \in \mathfrak{t}$以不同的速度$\theta_j > 0$旋转坐标平面。则$X$保持$D^2$的特征子空间，即各个坐标平面；当$m$为奇数时，还保持最后一个坐标轴。斜对称的$2 \times 2$矩阵是$R(\theta)$的导数的倍数，斜对称的$1 \times 1$矩阵是$0$。因此$X \in \mathfrak{t}$。对于$Sp(n)$，设$D$的对角元为$i\theta_j$，其中各$\theta_j > 0$互不相同。矩阵$X$在第$p$行、第$q$列的元为$a + b\mathbf{j}$，其中$a, b \in \mathbb{C}$。由$\mathbf{j}i = -i\mathbf{j}$可知，方程$DX = XD$表示$\theta_pa = \theta_qa$和$\theta_pb = -\theta_qb$。因此$b = 0$；当$p \ne q$时，$a = 0$。
:::

$\mathfrak{so}(3)$的括号是叉积，因此两个元素可交换当且仅当它们平行。所以极大阿贝尔子代数是直线，$SO(3)$的极大环面是绕某一轴旋转的群。@fig:mtor-tori展示了其中三个。

::: figure fig:mtor-tori {fig=g12-mtor-tori width=0.75}
$SO(3)$的三个极大环面。绕单位向量$u$旋转$\theta$，表示为半径为$\pi$的球面上的点$\theta u$。球面上相对的两点表示相同的旋转，因此每条直径都是一条闭曲线。旋转$g$把轴线为$u$的环面映到轴线为$gu$的环面。
:::

::: pitfall pit:mtor-four-group (一个交换群不一定包含在某个环面中。)
行列式为$1$的四个矩阵$\operatorname{diag}(\pm1, \pm1, \pm1)$构成$SO(3)$的一个阿贝尔子群。其中不是$I$的三个矩阵，是绕三条坐标轴旋转$180^\circ$的旋转。每个$SO(3)$的极大环面含有一个旋转$180^\circ$的旋转，且不含其他这样的旋转。因此没有环面包含这个群，下面的定理对不连通的可交换子群不成立。
:::

::: check chk:mtor-tori
1. $(e^i, e^{2i})$是$U(1)^2$的一个拓扑生成元吗？$e^i$是$U(1)$之一吗？
2. 求$SU(2)$的对角环面的$X_*(T)$和$X^*(T)$。
3. 有限群的极大环面是什么，环面的极大环面是什么？
:::
