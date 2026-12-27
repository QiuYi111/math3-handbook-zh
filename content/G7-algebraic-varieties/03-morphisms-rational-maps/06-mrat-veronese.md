---
title: 韦罗内塞嵌入
---

超平面截面比次数为 $d$ 的超曲面截面更容易理解。Veronese 嵌入把第二种化为第一种：它用所有次数为 $d$ 的单项式作为新坐标。

写出$x^\alpha = x_0^{\alpha_0} \cdots x_n^{\alpha_n}$作为指数向量$\alpha = (\alpha_0, \dots, \alpha_n)$，并令$|\alpha|$为其各分量之和。共有$\binom{n + d}{n}$个次数为$|\alpha| = d$的单项式。令$N = \binom{n + d}{n} - 1$，并设$\mathbb{P}^N$的坐标$z_\alpha$的向量以$|\alpha| = d$为下标。

::: proposition prop:mrat-veronese (韦罗内塞嵌入) {lean="none: Mathlib has no Veronese map of projective spaces, and the isomorphism onto its image needs morphisms of quasi-projective varieties that Mathlib does not have"}
设$d \ge 1$。映射
$$ \nu_d : \mathbb{P}^n \to \mathbb{P}^N , \qquad \nu_d([x]) = [x^\alpha]_{|\alpha| = d} $$ {#eq:mrat-veronese}
是一个从$\mathbb{P}^n$到项目ive变种$V$的同构，其满足方程
$$ z_\alpha z_\beta = z_\gamma z_\delta \quad \text{for all } \alpha, \beta, \gamma, \delta \text{ with } \alpha + \beta = \gamma + \delta . $$ {#eq:mrat-veronese-equations}
:::

::: proof
幂$x_i^d$没有公共零点，所以由@prop:mrat-forms知$\nu_d$是态射。它的像落在$V$中，因为$x^\alpha x^\beta = x^\gamma x^\delta$当且仅当$\alpha + \beta = \gamma + \delta$。设$e_i$是$x_i$的指数向量。

*某个坐标$z_{de_i}$不为$0$。* 设$z \in V$。在所有满足$z_\alpha \ne 0$的$\alpha$中，选出一个$\alpha_i$最大的，于是$\alpha_i \ge 1$。假设$\alpha \ne de_i$。则对某个$j \ne i$有$\alpha_j \ge 1$。方程
$$ z_\alpha^2 = z_{\alpha + e_i - e_j}\, z_{\alpha - e_i + e_j} $$
表明$z_{\alpha + e_i - e_j} \ne 0$。这个下标有更大的$\alpha_i + 1$，矛盾。

*反函数。* 在开集 $V_i = \{ z \in V : z_{de_i} \ne 0 \}$ 上定义
$$ \psi_i(z) = [\, z_{(d - 1)e_i + e_0} : \dots : z_{(d - 1)e_i + e_n} \,] \in \mathbb{P}^n . $$
它是态射，因为下标为$(d - 1)e_i + e_i$的坐标不为$0$。若$z = \nu_d([x])$且$x_i \ne 0$，则$\psi_i(z) = [x_i^{d - 1}x_0 : \dots : x_i^{d - 1}x_n] = [x]$。

还需证明对$z \in V_i$有$\nu_d(\psi_i(z)) = z$。令$c = z_{de_i}$，$x_j = z_{(d - 1)e_i + e_j}$。取$|\beta| = m < d$。由@eq:mrat-veronese-equations
$$ z_{(d - m)e_i + \beta}\, x_j = c\, z_{(d - m - 1)e_i + \beta + e_j} , $$
因为下标之和相等。对于单项式$x^\alpha$中$|\alpha| = d$的每个因子（第一个因子除外），我们各用一次这个等式，得到$x^\alpha = c^{d - 1}z_\alpha$。所以$\nu_d(\psi_i(z)) = z$。因此$\nu_d$是到$V$上的双射，其逆映射在每个$V_i$上都是态射$\psi_i$。
:::

映射$\nu_d$是次数为$d$的**韦罗内塞嵌入**。对于$n = 2$和$d = 2$，六个坐标是@fig:mrat-veronese中的单项式，其像是$\mathbb{P}^5$中的*韦罗内塞曲面*。

::: figure fig:mrat-veronese {fig=g7-mrat-veronese width=0.6}
$x, y, z$ 中次数为 $2$ 的六个单项式，按其指数排列。中点相同的两对单项式，其乘积相同。标出的两对给出 $x^2 \cdot y^2 = (xy)^2$ 和 $xz \cdot yz = xy \cdot z^2$。这样的方程共有六个，它们定义 Veronese 曲面。
:::

## 超曲面变为超平面

设$F = \sum c_\alpha x^\alpha$是次数为$d$的非零型，设$H_F$是$\mathbb{P}^N$中的超平面$\sum c_\alpha z_\alpha = 0$。则
$$ \nu_d(V(F)) = \nu_d(\mathbb{P}^n) \cap H_F . $$ {#eq:mrat-hyperplane-section}
所以$\nu_d$把$\mathbb{P}^n \setminus V(F)$映为$\mathbb{P}^N \setminus H_F$的闭子集。超平面的补集是一个$\mathbb{A}^N$。因此，$\mathbb{P}^n$中超曲面的补集是仿射的。这在$\mathbb{P}^n$的坐标中看不出来，因为该集合通常不包含在一个标准坐标片内。@exr:mrat-complement给出它的正则函数。

::: example ex:mrat-veronese-degree (二次曲线与韦罗内塞曲面的次数)
由@eq:mrat-hyperplane-section知，$\mathbb{P}^2$中的每条二次曲线都是韦罗内塞曲面的超平面截线。两个超平面$H_F$和$H_G$截曲面于点$\nu_2(p)$，其中$p$是二次曲线$F = 0$和$G = 0$的公共点。曲面在$\mathbb{P}^5$中的*次数*是它与两个一般位置超平面的公共点的个数。在$\mathbb{C}$上，@ex:pvar-two-ellipses的椭圆$x^2 + 4y^2 = 4z^2$和$4x^2 + y^2 = 4z^2$恰有四个公共点，即满足$x^2 = y^2 = \tfrac45z^2$的点$[x : y : z]$。第七章证明两条没有公共分量的二次曲线总共有四个公共点（计重数）。所以韦罗内塞曲面的次数是$4$。
:::

塞格雷嵌入与韦罗内塞嵌入相配合。设$\delta : \mathbb{P}^n \to \mathbb{P}^n \times \mathbb{P}^n$为对角映射$p \mapsto (p, p)$。则$\sigma(\delta([x]))$是对称矩阵$(x_ix_j)$。其元素是次数为$2$的单项式。由此得到@fig:mrat-square的平方，在其中$\iota$把坐标$z_\alpha$写成一个对称矩阵。于是像$\nu_2(\mathbb{P}^n)$就是所有秩为$1$的对称矩阵（差一个因子）组成的集合，而$d = 2$的方程@eq:mrat-veronese-equations正是它的$2 \times 2$阶子式。

::: figure fig:mrat-square {fig=g7-mrat-square width=0.72}
塞格雷嵌入与韦罗内塞嵌入的两种方式合在一个方阵中，其中$M = (n + 1)^2 - 1$。从$\mathbb{P}^n$到$\mathbb{P}^M$的两种映射都把$[x]$送到矩阵$(x_ix_j)$。当$n = 1$时，这个矩阵的两行分别是$(x^2, xy)$和$(xy, y^2)$。
:::

## 有理正规曲线

当$n = 1$时，$\nu_d$的像是曲线
$$ \{ [s^d : s^{d - 1}t : s^{d - 2}t^2 : \dots : t^d] : [s : t] \in \mathbb{P}^1 \} \subseteq \mathbb{P}^d . $$ {#eq:mrat-normal-curve}
$\mathbb{P}^d$中的**有理正规曲线**是这样的曲线：它由这条曲线经射影映射得到。根据@prop:mrat-veronese，它与$\mathbb{P}^1$同构。当$d = 2$时，它是二次曲线，即$xz = y^2$；当$d = 3$时，它是扭三次曲线（@def:pvar-twisted-cubic）。$V$的方程表明，下列矩阵的所有$2 \times 2$阶子式
$$ \begin{pmatrix} z_0 & z_1 & \dots & z_{d - 1} \\ z_1 & z_2 & \dots & z_d \end{pmatrix} $$
都是$0$，其中$z_i$是$s^{d - i}t^i$的坐标。超平面$\sum c_iz_i = 0$与曲线相交于二元形式$\sum c_is^{d - i}t^i$等于$0$的点。因此它与曲线的交点至少有1个，至多有$d$个。

::: check chk:mrat-veronese
1. 对于$\nu_3 : \mathbb{P}^2 \to \mathbb{P}^N$，$N$等于多少？哪些超曲面是超平面截口？
2. $\mathbb{P}^5$中哪个超平面截出韦罗内塞曲面的$\nu_2$在直线$x = 0$上的像？
3. 在$\mathbb{C}$上，平面$z_0 = z_3$中包含扭三次曲线的多少个不同点？
:::
