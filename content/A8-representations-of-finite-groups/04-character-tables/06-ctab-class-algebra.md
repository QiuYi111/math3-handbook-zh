---
title: 类代数
---

## 类常数

对一个类$C$，记$z_C = \sum_{x \in C} x$为它在$\mathbb{C}[G]$中的类和。由@prop:chor-class-sums可知，类和构成$\mathbb{C}[G]$中心的一组基，且它们的乘积是类和的整数线性组合。我们把各个类编号为$C_1, \dots, C_r$，其中$g_k \in C_k$，并用$z_i$表示$z_{C_i}$。

::: definition def:ctab-class-constants (类代数常数)
**类代数常数**$a_{ijk}$是满足$xy = g_k$的数对$(x, y) \in C_i \times C_j$的个数。
:::

::: lean def:ctab-class-constants
:::

这个数不依赖于$C_k$中$g_k$的选取。若$g_k' = hg_kh^{-1}$，则$(x, y) \mapsto (hxh^{-1}, hyh^{-1})$是两个数对集合之间的双射。$g_k$在$z_iz_j$中的系数是$a_{ijk}$，所以
$$ z_iz_j = \sum_{k=1}^{r} a_{ijk}z_k . $$
这些是@prop:chor-class-sums的常数$a_{CDE}$。弗罗贝尼乌斯于1896年从这些常数开始建立他的理论。下表给出了它们。

::: theorem thm:ctab-class-constants (由表格求类常数) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
对所有类$C_i, C_j, C_k$，都有
$$ a_{ijk} = \frac{|C_i|\,|C_j|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(g_i)\chi(g_j)\overline{\chi(g_k)}}{\chi(1)} . $$
:::

::: proof
设$\omega_\chi$为$\chi$的中心特征（@def:chor-central-character）。它是一个代数同态，满足$\omega_\chi(z_i) = |C_i|\chi(g_i)/\chi(1)$。把它作用于$z_iz_j = \sum_l a_{ijl}z_l$："
$$ \frac{|C_i||C_j|\chi(g_i)\chi(g_j)}{\chi(1)^2} = \sum_{l} a_{ijl}\frac{|C_l|\chi(g_l)}{\chi(1)} . $$
乘以$\chi(1)\overline{\chi(g_k)}$并对$\chi \in \operatorname{Irr}(G)$求和。右边由@thm:ctab-column-orthogonality得$\sum_\chi \chi(g_l)\overline{\chi(g_k)} = \delta_{lk}|G|/|C_k|$。于是右边变为$a_{ijk}|G|$，再除以$|G|$即得该公式。
:::

@fig:ctab-class-algebra给出了$S_3$的类和乘积，其中$1$、$t$是三个对换所在的类，$c$是两个$3$-循环所在的类。

::: figure fig:ctab-class-algebra {fig=a8-ctab-class-algebra width=0.95}
左：$S_3$的类和之积。乘积$z_tz_t = 3z_1 + 3z_c$已标出。右：两个对换的九个乘积$xy$。对角线上的三个是$1$，每个$3$-循环都出现三次。
:::

这个公式验证了这一点。$S_3$的表格各行为$1, 1, 1$，然后是$1, -1, 1$，然后是$2, 0, -1$。对$a_{ttc}$，和为$1 + 1 + 0 = 2$，且$\frac{3 \cdot 3}{6} \cdot 2 = 3$。对$a_{ccc}$，和为$1 + 1 + \frac{(-1)^3}{2} = \frac{3}{2}$，且$\frac{2 \cdot 2}{6} \cdot \frac{3}{2} = 1$。因此$z_cz_c = 2z_1 + z_c$，因为$(1\ 2\ 3)^2 = (1\ 3\ 2)$且$(1\ 2\ 3)(1\ 3\ 2) = 1$。

在$A_5$中，设$C_i = C_j$为$15$个对合所在的类，$C_k$为$(1\ 2\ 3\ 4\ 5)$的类$K$。五行之和为$1 + \frac{\varphi}{3} + \frac{1 - \varphi}{3} + 0 + 0 = \frac{4}{3}$，所以
$$ a_{ijk} = \frac{15 \cdot 15}{60} \cdot \frac{4}{3} = 5 . $$
因此，一个$5$-循环恰好可以按五种方式写成两个$A_5$中对合的乘积。这五对可以逐一看到。若$s$是一个对合且满足$sgs^{-1} = g^{-1}$，则$(sg)^2 = 1$且$g = s \cdot (sg)$。对$g = (1\ 2\ 3\ 4\ 5)$，可以取五边形顶点依次为$1, \dots, 5$时的五个反射作为这样的$s$，它们都是偶置换。

## 可交换数对

这些常数计数的是一族方程在$G$中的解的个数。最简单的计数是可交换数对的个数。

::: proposition prop:ctab-commuting-pairs (可交换数对)
设$G$有$k$个类。满足$xy = yx$的数对$(x, y) \in G \times G$的个数是$k|G|$。
:::

::: proof
对固定的$x$，满足条件的$y$的个数是$|C_G(x)|$。由@prop:act-class-size可知，包含$x$的类$C$有$|G|/|C_G(x)|$个元素，所以每个类贡献$|C| \cdot |G|/|C| = |G|$。一共有$k$个类。
:::

::: lean prop:ctab-commuting-pairs
:::

表格给出了第二种证明。由@thm:ctab-column-orthogonality得$|C_G(x)| = \sum_\chi |\chi(x)|^2$。对$x$求和得$\sum_\chi |G|\langle \chi, \chi \rangle = k|G|$。@exr:ctab-commuting-proof则借助Burnside引理给出第三种证明。因此，$S_3$有$18$个可交换数对，$D_4$和$Q_8$各有$40$个，$S_4$有$120$个，$A_5$有$300$个。

商$k/|G|$表示随机选取的两个元素可交换的概率。对$A_5$，这个值是$5/60 = 1/12$。对非交换群，它至多为$5/8$，而$D_4$能达到这个上界。

::: check chk:ctab-class-algebra
1. 用公式计算$a_{tt1}$在$S_3$中的值，并用直接计数来检验。
2. 在$S_4$中，为什么$(1\ 2\ 3\ 4)$不能写成两个对换的乘积？
3. $A_4$有多少个可交换数对？
:::
