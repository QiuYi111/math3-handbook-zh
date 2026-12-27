---
title: 黎曼-希尔伯特定理
---

本节的定理都来自前几章的两个工具：整函数的刘维尔定理，以及在基本平行四边形边界上的留数定理。全文中，$\Lambda$是以$(\omega_1, \omega_2)$为基的格，$P_a$是@def:ell-fundamental-parallelogram的基本平行四边形。

## 没有极点，没有变化

::: theorem thm:ell-liouville-constant (刘维尔第一定理)
没有极点的椭圆函数是常数。
:::

::: proof
设$f$为无极点的椭圆函数。则$f$是整函数，特别地，在紧集$\bar P_0$上连续，因此在$|f| \le C$处有定义。$f$的每一个值都是$P_0$上的一个值，故$|f| \le C$在$\mathbb{C}$上成立。由利奥维尔定理（@thm:cif-liouville）可知，$f$为常数。
:::

::: lean thm:ell-liouville-constant
:::

::: corollary cor:ell-same-poles (相等的主部)
如果$\Lambda$的两个椭圆函数有相同的极点，且主部相同，那么它们相差一个常数。
:::

::: proof
它们的差是椭圆函数，且在每个极点处主部相互抵消，所以差只有可去奇点（@thm:laur-riemann-removable）。由@thm:ell-liouville-constant知它是常数。
:::

::: lean cor:ell-same-poles
:::

## 留数之和为零

设$f$是椭圆函数。它的极点是孤立的（@def:laur-meromorphic），所以闭平行四边形$\bar P_a$只包含有限多个极点。我们可以选取$a$，使没有极点落在$P_a$的边界上。事实上，$\bar P_0$中的极点位于有限多条平行于$\omega_1$的直线上，也位于有限多条平行于$\omega_2$的直线上，而一个小的平移$a$就能使边界避开所有这些直线。于是$\partial P_a$是依次经过$a$、$a + \omega_1$、$a + \omega_1 + \omega_2$、$a + \omega_2$的闭多边形，当$\operatorname{Im}(\omega_2 / \omega_1) > 0$时沿逆时针方向。从现在起，我们假定采用这个方向；否则交换$\omega_1$和$\omega_2$。@fig:ell-parallelogram-contour展示了这个围道。

::: figure fig:ell-parallelogram-contour {fig=n5-ell-parallelogram-contour width=0.55}
$P_a$的边界按逆时针方向，内部有三个极点。$\omega_2$的平移把底边变为顶边，而边界沿顶边的方向相反。$\omega_1$的平移对左边和右边也是如此。
:::

::: lemma lem:ell-opposite-sides (相反的边相互抵消)
设$g$在$\partial P_a$上连续，并且在$\Lambda$下周期，凡在$\partial P_a$附近有定义处亦然。则$\int_{\partial P_a} g(z) \, dz = 0$。
:::

::: proof
如@fig:ell-parallelogram-contour所示，底边是$z = a + t \omega_1$，$0 \le t \le 1$，顶边是同一路径平移$\omega_2$后反向运行。所以两个积分分别是$\int_0^1 g(a + t\omega_1) \omega_1 \, dt$和$-\int_0^1 g(a + \omega_2 + t\omega_1) \omega_1 \, dt$。它们相互抵消，因为$g(z + \omega_2) = g(z)$。左边和右边也以同样方式抵消，只需把$\omega_2$换成$\omega_1$。
:::

::: lean lem:ell-opposite-sides
:::

::: theorem thm:ell-residue-sum (刘维尔第二定理) {lean="none: rests on thm:res-residue-theorem"}
设$f$是椭圆函数，且$f$的任何极点都不在$\partial P_a$上。则$f$在其位于$P_a$内的极点处的留数之和为$0$。
:::

::: proof
由留数定理（@thm:res-residue-theorem），$2\pi i$乘内部留数之和等于$\int_{\partial P_a} f(z) \, dz$，而由@lem:ell-opposite-sides，这个积分为$0$。
:::

::: corollary cor:ell-no-order-one (没有单一的简单极点) {lean="none: rests on thm:ell-residue-sum"}
没有椭圆函数在$P_a$处恰好有一个极点，且该极点是单极点。
:::

::: proof
一个简单极点的留数是$\ne 0$（@prop:res-simple-pole），因此留数之和不会是$0$。
:::

@thm:ell-residue-sum中的和与$a$无关。$P_a$中每个极点恰好与$P_b$中一个极点同余，且同余极点处的留数相同，因为$f(z + \omega) = f(z)$给出了关于$z_0$和$z_0 + \omega$的相同洛朗级数。

## 阶

::: definition def:ell-order (椭圆函数的阶数)
**椭圆函数的阶** $f$ 是它在一个基本平行四边形$P_a$内极点的个数，每个极点按阶数计（@def:laur-order）。
:::

::: lean def:ell-order
:::

阶与$a$无关，理由同留数。常数的阶为$0$，由@thm:ell-liouville-constant知它是阶为$0$的唯一一类椭圆函数。由@cor:ell-no-order-one知不存在阶为$1$的椭圆函数。所以非常数椭圆函数的阶至少为$2$。

::: theorem thm:ell-zeros-poles (刘维尔第三定理) {lean="none: rests on thm:argp-argument-principle"}
设$f$是阶为$n$的非常数椭圆函数，且$c \in \mathbb{C}$。则方程$f(z) = c$在$P_a$中恰好有$n$个解，每个解按重数计。
:::

::: proof
函数$g = f - c$是椭圆函数，具有与$f$相同的极点及其阶数，且不是零函数。因此$g'/g$是椭圆函数。选择$a$，使得$g$的任何零点或极点都不落在$\partial P_a$上；该计数不依赖于$a$，由留数的论证可知。由幅角原理（@thm:argp-argument-principle），
$$ \frac{1}{2\pi i} \int_{\partial P_a} \frac{g'(z)}{g(z)} \, dz = Z - N , $$
其中$Z$是$P_a$中的零点个数，$N = n$是极点个数，均按重数计算。该积分等于$0$，可由@lem:ell-opposite-sides得到，因此$Z = n$。
:::

## 阿贝尔关系

::: theorem thm:ell-abel (阿贝尔关系) {lean="none: rests on thm:argp-argument-principle"}
设$f$是非恒定椭圆函数。它在$P_a$中的零点为$a_1, \dots, a_n$，极点为$b_1, \dots, b_n$；每个零点或极点都按其重数重复列出，且都不在$\partial P_a$上。那么
$$ a_1 + \dots + a_n - (b_1 + \dots + b_n) \in \Lambda . $$ {#eq:ell-abel}
:::

::: proof
函数$z f'(z) / f(z)$在阶数为$\pm k$的零点或极点$z_0$处的留数为$k z_0$，因为$f'/f$在此处的留数为$\pm k$（@prop:argp-log-derivative-residues）。所以根据留数定理
$$ \frac{1}{2\pi i} \int_{\partial P_a} z \frac{f'(z)}{f(z)} \, dz = \sum_j a_j - \sum_j b_j . $$
因子$z$不是周期函数，因此两条边不再抵消。在底边和顶边上，$z$与$z + \omega_2$相差$\omega_2$，而$f'/f$取相同的值。两个积分相加得到
$$ -\omega_2 \int_a^{a + \omega_1} \frac{f'(z)}{f(z)} \, dz . $$
在线段$a$到$a + \omega_1$上，$f'/f$的积分等于$f$的一个连续对数的变化量。$f(a)$和$f(a + \omega_1)$相等，因此这个变化量是$2\pi i k$，其中$k$是整数。左、右两边同理得到$2\pi i l \, \omega_1$，其中$l$是整数。除以$2\pi i$，和$\sum a_j - \sum b_j$等于$l \omega_1 - k \omega_2 \in \Lambda$。
:::

::: example ex:ell-order-two (二阶)
设$f$在$P_a$内有两个单极点$b_1, b_2$，阶数为$2$。由@thm:ell-residue-sum知，其留数分别为$r$和$-r$。由@thm:ell-zeros-poles可知，对每个$c$，方程$f = c$有两个解$z_1, z_2$，且由@thm:ell-abel得$z_1 + z_2 \equiv b_1 + b_2$。因此解成对出现$z$和$b_1 + b_2 - z$，且对所有$z$有$f(b_1 + b_2 - z) = f(z)$。
:::

::: check chk:ell-liouville
设$f$为阶数为$3$的椭圆函数。（a）$f(z) = 5$在$P_a$中有多少个解？（b）若$P_a$中的极点是位于$b$处的三阶极点，那么三个零点之和能说明什么？（c）$f$能否在$b_1$处有二阶极点、在$b_2$处有单极点，且在$b_2$处留数为$1$、在$b_1$处留数为$0$？
:::
