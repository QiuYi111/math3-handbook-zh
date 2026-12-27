---
title: 变量替换与 j-不变量
---

一条曲线有多个韦尔斯特拉斯方程：$y^2 + xy = x^3 - 1$变为$y^2 = x^3 - 27x - 46602$（@exr:glaw-xy-weierstrass）。本节寻找保持方程形式的代换，以及这些代换所保持的量。

## 可接受的变更

一个代换必须保持$O$以及经过它的直线。$x$和$y$的权重于是确定了因子$u^2$和$u^3$，其中$u \in K$非零。

::: definition def:glaw-change (可容许的变量替换)
域$K$上的一个**可容许变量替换**是一个代换：
$$ x = u^2x' + r , \qquad y = u^3y' + su^2x' + t , $$ {#eq:glaw-change}
利用$u, r, s, t \in K$和$u \neq 0$。它写成$[u, r, s, t]$。
:::

将@eq:glaw-change代入@eq:glaw-weierstrass，并除以$u^6$。结果是一个韦尔斯特拉斯方程，其中
$$
\begin{aligned} u a_1' &= a_1 + 2s , \\ u^2 a_2' &= a_2 - sa_1 + 3r - s^2 , \\ u^3 a_3' &= a_3 + ra_1 + 2t , \\ u^4 a_4' &= a_4 - sa_3 + 2ra_2 - (t + rs)a_1 + 3r^2 - 2st , \\ u^6 a_6' &= a_6 + ra_4 + r^2a_2 + r^3 - ta_3 - t^2 - rta_1 . \end{aligned}
$$ {#eq:glaw-change-a}
域$K$上的可容许变量替换在复合下构成一个群。

可容许变量替换把直线映为直线，并固定$O$，因此它给出群的同构$E(K) \to E'(K)$。如果两个韦尔斯特拉斯方程在$K$上由可容许变量替换相互联系，就称它们在$K$上同构。

::: example ex:glaw-change-37a (导子为 37 的曲线上的平移)
在$y^2 + y = x^3 - x$上，变化$[1, 0, 0, -\tfrac12]$产生$a_3' = 0$和$a_6' = \tfrac14$。因此曲线变为$y'^2 = x^3 - x + \tfrac14$，而$(0, 0)$变为$(0, \tfrac12)$。
:::

## 判别式的变化

::: proposition prop:glaw-delta-scale (不变量如何变化)
在可容许的变化$[u, r, s, t]$下，
$$ u^4c_4' = c_4 , \qquad u^6c_6' = c_6 , \qquad u^{12}\Delta' = \Delta . $$
特别地，$\Delta' \neq 0$当且仅当$\Delta \neq 0$。
:::

::: proof
每一个可容许的变换都是一个缩放$[u, 0, 0, 0]$、平移$[1, r, 0, 0]$和剪切$[1, 0, s, t]$的组合。

对于缩放，$a_i' = u^{-i}a_i$，而$c_4$、$c_6$、$\Delta$的权重分别为 4、6 和 12。

剪切保持$\eta = 2y + a_1x + a_3$，因此也保持$b_i$。在平移下，$r$中的各项在$c_4$和$c_6$中相互抵消，然后$\Delta$被@eq:glaw-identities保持不变。这些是整数系数恒等式，因此在任意特征（@exr:glaw-delta-scale）下都成立。
:::

在特征不是 2 或 3 的情况下，两个短形式之间的可容许变换具有$s = 0$、$t = 0$和$r = 0$，由@eq:glaw-change-a得出。因此，它是一个缩放，且
$$ a' = u^{-4}a , \qquad b' = u^{-6}b . $$ {#eq:glaw-short-scaling}

## j-不变量

两个权重相同的量之比在缩放下不变，而$c_4^3$和$\Delta$的权重都是 12。

::: definition def:glaw-j-invariant (j-不变量)
设$E$是一个韦尔斯特拉斯方程，且$\Delta \neq 0$。韦尔斯特拉斯方程的**j-不变量**是
$$ j = \frac{c_4^3}{\Delta} . $$ {#eq:glaw-j}
:::

由@prop:glaw-delta-scale，$j' = (u^{-4}c_4)^3/(u^{-12}\Delta) = j$。因此同构的曲线有相同的 j-不变量。对于短形式，
$$ j = \frac{(-48a)^3}{-16(4a^3 + 27b^2)} = 1728 \, \frac{4a^3}{4a^3 + 27b^2} . $$ {#eq:glaw-j-short}

这是N5的j不变量。利用$a = -g_2/4$和$b = -g_3/4$，如同@sec:glaw-formulas所示，@eq:glaw-j-short变为$1728 g_2^3/(g_2^3 - 27g_3^2)$，得到@def:ell-j-invariant的值$j(\Lambda)$。

文中反复出现的曲线具有$j = 0$、$1728$和$110592/37$（@fig:glaw-j-line），而$y^2 + xy = x^3 - 1$具有$j = -1/431$。

::: figure fig:glaw-j-line {fig=t4-glaw-j-line width=0.95}
j-直线。定义在$\mathbb{C}$上的每条椭圆曲线给出一个点$j$，同构的曲线给出同一个点。标出了数值 0 和 1728，文中反复出现的曲线$y^2 = x^3 + 1$和$y^2 = x^3 - 2$位于 0，曲线$y^2 = x^3 - x$位于 1728，导子为 37 的曲线位于$110592/37$。
:::

::: theorem thm:glaw-j-classifies (代数闭域上 j-不变量对曲线的分类)
设$K$是特征不为 2 和 3 的域。在$K$上的两条椭圆曲线若在$K$上同构，则有相同的 j-不变量。若$K$是代数闭域，则在$K$上的两条椭圆曲线若有相同的 j-不变量，就在$K$上同构。此外，每个$j_0 \in K$都是$K$上某条椭圆曲线的 j-不变量。
:::

::: proof
第一个断言由@prop:glaw-delta-scale得到。对于第二个断言，由@alg:glaw-short-form将两条曲线化为短形式$y^2 = x^3 + ax + b$和$y^2 = x^3 + a'x + b'$。由@eq:glaw-j-short，j-不变量相等可推出$a^3b'^2 = a'^3b^2$。

若$a = 0$，则$a' = 0$，且以$u^6 = b/b'$进行缩放是通过@eq:glaw-short-scaling实现的。情形$b = 0$，其中$j = 1728$，与$u^4 = a/a'$相同。若$ab \neq 0$，则$a'b' \neq 0$，且@exr:glaw-j-classifies利用$u^4 = a/a'$和$u^6 = b/b'$求得$u$。

对于给定的$j_0$：曲线$y^2 = x^3 + 1$具有$j = 0$，曲线$y^2 = x^3 - x$具有$j = 1728$，而对于$j_0 \neq 0, 1728$，曲线
$$ y^2 + xy = x^3 - \frac{36}{j_0 - 1728}x - \frac{1}{j_0 - 1728} $$
有$j = j_0$，正如$c_4$和$\Delta$的计算所示。
:::

在$\mathbb{Q}$上，j-不变量相等还不够。$E$的一个*扭*是$K$上的一条曲线，它在$K$的一个代数闭包上与$E$同构，但在$K$上未必同构。

::: example ex:glaw-twists-j-zero (两条j = 0的曲线)
曲线$E_1 : y^2 = x^3 + 1$和$E_2 : y^2 = x^3 - 2$都有$j = 0$。在$\bar{\mathbb{Q}}$上，以$u^6 = -\tfrac12$进行的缩放把$E_1$变为$E_2$，这由@eq:glaw-short-scaling及$b = 1$、$b' = -2$得出。在$\mathbb{Q}$上，没有可容许变量替换能做到这一点：它必是一个缩放，而$u^6 = -\tfrac12$没有有理解，因为$u^6 \geq 0$。群也不同：$E_1(\mathbb{Q})$是有限的，而$(3, 5)$在$E_2$上有无限阶。
:::

曲线$y^2 = x^3 + k$都有$j = 0$，且两条曲线在$\mathbb{Q}$上同构当且仅当$k$的值之比是一个六次幂。第 11 章的同余数曲线$y^2 = x^3 - n^2x$都有$j = 1728$。

## 从展开形式到简写形式

当 2 和 3 都可逆时，@sec:glaw-weierstrass中的代换构成一个可容许变量替换。取$u = 1$时，它给出$y^2 = x^3 + a_4'x + a_6'$，其中$a_4' = -c_4/48$、$a_6' = -c_6/864$，而$u = 1/6$给出@eq:glaw-short-from-long。

::: algorithm alg:glaw-short-form (韦尔斯特拉斯方程的短形式)
输入：域$K$中的系数$a_1, a_2, a_3, a_4, a_6$，其中$2, 3 \neq 0$。
1. $s \gets -a_1/2$; $r \gets -b_2/12$; $t \gets -(a_3 + ra_1)/2$
2. 由@eq:glaw-change-a应用$[1, r, s, t]$
3. 返回曲线$y^2 = x^3 + a_4'x + a_6'$和变量替换$[1, r, s, t]$
:::

`examples/T4/ellcurve/invariants.go`中的方法`ShortForm`返回新曲线和变量替换。其测试检查一般替换使$\Delta$乘以$u^{-12}$并保持$j$。

::: check chk:glaw-j-invariant
1. $y^2 = x^3 + 17$的j-不变量是什么？
2. 求一个可容许变量替换，将$y^2 = x^3 + 1$变为$y^2 = x^3 + 64$。
3. 为什么$u^6 = -\tfrac12$在$\mathbb{C}$中有解，而在$\mathbb{R}$中没有解？
:::
