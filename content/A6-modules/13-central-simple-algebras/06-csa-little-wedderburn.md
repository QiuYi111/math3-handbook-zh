---
title: 韦德伯恩小定理
---

在$\mathbb{R}$上有一个非交换除环，即四元数。在有限域上则没有。本节用类方程和极大子域两种方法证明这一点，然后用算法将$\mathbb{F}_p$上的每个四元数代数分裂。

::: theorem thm:csa-little-wedderburn (韦德伯恩小定理)
每个有限除环都是可交换的，因此是一个域。
:::

::: lean thm:csa-little-wedderburn
:::

这是**韦德伯恩小定理**[@wedderburn1905]。A4 在@exr:rng-wedderburn中给出了引导式证明，下面的证明走同样的路线。

## 计数证明

设$D$是一个有限除环，其中心为$Z$。则$Z$是一个有$q \geq 2$个元素的域，且$D$是$Z$上的一个维数为$n$的向量空间，因此$|D| = q^n$。对于$x \in D$，它的中心化子$C_D(x) = \{ y \in D : xy = yx \}$是一个包含$Z$的除环，所以$|C_D(x)| = q^{d}$对某个$d = d(x)$成立。若$x \notin Z$，则$C_D(x)$包含$Z$和$x$，因此$d > 1$。此外$d < n$，因为$x$不是中心元。

**第一步：$d$整除$n$。** 环$D$是除环$C_D(x)$上的左向量空间，维度为$e$。因此$q^n = (q^d)^e$，且$n = de$。

**第二步：类方程。** 把@thm:act-class-equation用于群$G = D^\times$。它的中心是$Z^\times$，有$q - 1$个元素；$x$在$G$中的中心化子是$C_D(x)^\times$。所以
$$ q^n - 1 = (q - 1) + \sum_{i=1}^{m} \frac{q^n - 1}{q^{d_i} - 1} , $$ {#eq:csa-class-equation}
其中每个$d_i$都整除$n$，且$1 < d_i < n$。

**第三步：一个整除每一项的多项式。** 对$n \geq 1$，令
$$ \Phi_n(t) = \prod_{\zeta} (t - \zeta) , $$
$\zeta$取遍复平面单位圆上（乘法下）阶恰为$n$的数，取所有这些数的乘积。于是$t^n - 1$的每个根的阶整除$n$，所以$t^n - 1 = \prod_{e \mid n} \Phi_e(t)$。对$n$归纳，可得$\Phi_n$的系数为整数：它是$t^n - 1$除以首一整系数多项式$\prod_{e \mid n,\, e < n} \Phi_e$的商，而首一多项式的长除法仍在$\mathbb{Z}[t]$中进行。对素数$p$，有$\Phi_p(t) = t^{p-1} + \dots + t + 1$，如@prop:irrt-cyclotomic-prime所述。

设$d \mid n$且$d < n$。若因子$\Phi_e$整除$t^d - 1$，则$e \mid d$，所以它们是$t^n - 1$中除$\Phi_n$外的那些因子。因此
$$ \frac{t^n - 1}{t^d - 1} = \Phi_n(t) \cdot \prod_{e \mid n,\ e \nmid d,\ e < n} \Phi_e(t) , $$
$\Phi_n(q)$整除整数$(q^n - 1)/(q^d - 1)$。它也整除$q^n - 1$。由@eq:csa-class-equation，整数$\Phi_n(q)$整除$q - 1$。

**第4步：下界。** 设 $n \geq 2$，且设 $\zeta \neq 1$ 满足 $|\zeta| = 1$。则 $\operatorname{Re} \zeta < 1$，且 $|q - \zeta|^2 = q^2 - 2q \operatorname{Re}\zeta + 1 > (q - 1)^2$。所以 $|\Phi_n(q)|$ 是若干因子的乘积，每个因子都大于 $q - 1 \geq 1$ 和 $|\Phi_n(q)| > q - 1$。这与第3步矛盾。因此 $n = 1$ 且 $D = Z$。

::: example ex:csa-class-equation (不能成立的类方程)
假设一个除环的中心是$\mathbb{F}_2$，且有$2^6 = 64$个元素。可能的$d_i$只有$2$和$3$，所以@eq:csa-class-equation会写成$63 = 1 + 21a + 9b$，其中整数为$a, b \geq 0$。这里 $\Phi_6(t) = t^2 - t + 1$ 且 $\Phi_6(2) = 3$。数字$3$整除$63$、$21$和$9$，所以它也整除$1$。这样的环不存在。
:::

@fig:csa-class-equation在$q = 2, 3$和小$n$的情况下，比较$|\Phi_n(q)|$与$q - 1$。

::: figure fig:csa-class-equation {fig=a6-csa-class-equation width=0.95}
在对数尺度上，$\Phi_n(q)$随$n = 2, \dots, 6$变化的值：左侧为$q = 2$，右侧为$q = 3$。虚线表示$q - 1$。每个值都位于该线上方：对于$q = 2$，其值为$3, 7, 5, 31, 3$；对于$q = 3$，其值为$4, 13, 10, 121, 7$。
:::

## 借助极大子域的证明

设 $D$ 和 $Z = \mathbb{F}_q$ 如上。由@prop:csa-dimension-square可知 $\dim_Z D = n^2$。每个 $x \in D$ 都包含在某个极大子域中，因为 $Z[x]$ 是一个域（如@prop:csa-maximal-subfield的证明中那样），而包含它的最大维子域是极大的。由@prop:csa-maximal-subfield可知，每个极大子域 $K$ 都有 $[K : Z] = n$。因此其中两个 $K$ 和 $K'$ 是$t^{q^n} - t$在$Z$上的分裂域，并且它们在$Z$上同构。由@thm:csa-skolem-noether可知，存在一个单位 $u$，使得 $K' = uKu^{-1}$。所以群 $G = D^\times$ 是其子群 $H = K^\times$ 的各个共轭的并集。

若$n \geq 2$，则$H$在$G$中的下标为某个$m \geq 2$。共轭$uHu^{-1}$只依赖于陪集$uH$，因此至多有$m$个共轭，每个共轭有$|H|$个元素，且每个都包含$1$。它们的并集至多有$m(|H| - 1) + 1 = |G| - m + 1 < |G|$个元素，矛盾。所以 $n = 1$ 且 $D = Z$。

## 有限域的布雷尔群

$\mathbb{F}_q$上的中心除代数是有​​限除环，因此由@thm:csa-little-wedderburn可知它是一个域，并且等于其中心$\mathbb{F}_q$。因此
$$ \operatorname{Br}(\mathbb{F}_q) = 0 , $$
每一个在$\mathbb{F}_q$上的中心单代数都是一个矩阵环$M_n(\mathbb{F}_q)$。当$q = p$为奇数时，每一个$(a, b)_{\mathbb{F}_p}$都是$M_2(\mathbb{F}_p)$。$x + yi + j$的范数是$x^2 - ay^2 - b$由@eq:csa-norm得出。平方$x^2$带有$x \in \mathbb{F}_p$取$(p + 1)/2$个值，元素$b + ay^2$也是如此。由于$(p + 1)/2 + (p + 1)/2 > p$，这两个集合有交集，范数有一个零。下一个算法将其转化为矩阵。

::: algorithm alg:csa-split (将素域上的四元数代数分裂) {lean="none: the method needs a solution of a quadratic equation over a prime field and explicit matrices with the quaternion relations, a long computation that is not in Lean yet"}
输入：一个奇素数$p$以及满足$a, b \neq 0$的$a, b \in \mathbb{F}_p$。输出：满足$x^2 - ay^2 = b$的$x, y \in \mathbb{F}_p$，以及矩阵$I, J \in M_2(\mathbb{F}_p)$；它们给出同构$(a, b)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$，其中$i \mapsto I$，$j \mapsto J$。

1. 对 $x = 0, 1, \dots, p - 1$ 和 $y = 0, 1, \dots, p - 1$ 依次尝试：在第一个满足$x^2 - ay^2 = b$的数对处停止
2. 令 $I = \begin{bmatrix} 0 & a \\ 1 & 0 \end{bmatrix}$，$J = \begin{bmatrix} x & -ay \\ y & -x \end{bmatrix}$
3. 检查$I^2 = a$、$J^2 = b$和$IJ = -JI$；返回$x, y, I, J$
:::

第一步由计数论证结束，至多尝试$p^2$次。第二步中，$J^2 = (x^2 - ay^2) \cdot 1 = b$，且$IJ = \begin{bmatrix} ay & -ax \\ x & -ay \end{bmatrix} = -JI$。所以@lem:csa-quaternion-maps给出该映射，并由@prop:csa-quaternion-simple可知它是单射。当$a = b = -1$时，矩阵就是@eq:csa-fp-matrices中的矩阵。函数`Split`按照该算法处理输入`examples/A6/quaternion`。

它的测试对每个奇素数$p < 60$和许多数对$a, b$运行该算法，并给它传入错误的$I$、错误的$J$和一个不是零的数，以检查校验的每一项是否都会失败。@exr:csa-compute-split要求给出$p < 50$的零表。

::: check chk:csa-little-wedderburn
1. 求 $\Phi_4(t)$ 和 $\Phi_4(3)$。
2. 写出一个中心为$\mathbb{F}_3$、维度为$4$的除环的类方程@eq:csa-class-equation，并说明它不成立。
3. 求满足$x^2 - 2y^2 = 3$的$x, y \in \mathbb{F}_5$。
:::
