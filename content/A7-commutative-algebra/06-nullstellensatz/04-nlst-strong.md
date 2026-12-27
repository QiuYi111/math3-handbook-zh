---
title: 强零点定理
---

哪些多项式在$V(J)$上为零？与A4中一样，$I(X)$是在$X \subseteq k^n$的每一点处为零的多项式组成的理想。本节中$P = k[x_1, \dots, x_n]$，且$V(J)$是$k^n$中的点集，不是素理想集。

若$f^N \in J$对某个$N \geq 1$成立，则对每个$a \in V(J)$都有$f(a)^N = 0$，所以$f(a) = 0$。于是
$$ \operatorname{rad}(J) \subseteq I(V(J)) $$ {#eq:nlst-easy-inclusion}
这对任意域都成立。例如，设$J = (x^2 + y^2 - 1, y - 1)$，即一个圆和一条切线。那么
$$ x^2 = (x^2 + y^2 - 1) - (y + 1)(y - 1) \in J , $$
所以$x \in \operatorname{rad}(J)$。两条曲线只在$(0, 1)$处相交，在那里$x$为零。但$x \notin J$，因为$J = (x^2, y - 1)$。直线与圆的二重接触记录在$J$中，在$V(J)$中却丢失了。

## 再增加一个变量

要判断$f$是否属于$\operatorname{rad}(J)$，有一种 Rabinowitsch 的方法[@rabinowitsch1930]。引入一个新变量$t$，再添加方程$tf = 1$。在点$a \in V(J)$处，若$f(a) \neq 0$成立，则这个方程有解$t = 1/f(a)$。若$f$在$V(J)$上为零，则扩大后的方程组无解。从$J$到$P[t]$中的理想$(J, 1 - tf)$的这一步，称为 **Rabinowitsch 技巧**。

::: lemma lem:nlst-rabinowitsch (根式成员问题)
设$k$是任意域，$J$是$P$的理想，且$f \in P$。则$f \in \operatorname{rad}(J)$成立，当且仅当$1$属于$P[t]$中的理想$(J, 1 - tf)$。
:::

::: proof
如果 $f^N \in J$，那么
$$ 1 = t^N f^N + (1 - t^N f^N) , $$
且$1 - tf$整除$1 - (tf)^N$。所以$1 \in (J, 1 - tf)$。

反过来，设$1 = \sum_i g_i f_i + h\,(1 - tf)$，其中$f_i \in J$，且$g_i, h \in P[t]$。若$f = 0$，则$f \in \operatorname{rad}(J)$。设$f \neq 0$。代入$t = 1/f$，这是从$P[t]$到$P[1/f] \subseteq k(x_1, \dots, x_n)$的同态。最后一项变为$0$，且
$$ 1 = \sum_i g_i(x_1, \dots, x_n, 1/f)\, f_i . $$
令$N$至少为每个$g_i$关于$t$的次数。乘以$f^N$可以消去分母。所以有$f^N = \sum_i G_i f_i$，其中$G_i = f^N g_i(x_1, \dots, x_n, 1/f) \in P$，从而$f^N \in J$。
:::

::: lean lem:nlst-rabinowitsch
:::

在代数中，$tf = 1$的@fig:nlst-rabinowitsch是$P[t]/(1 - tf) \cong P[1/f]$的@prop:lclz-away-quotient。

::: figure fig:nlst-rabinowitsch {fig=a7-nlst-rabinowitsch width=0.75}
平面坐标$x$、$y$上对$f = x$的 Rabinowitsch 技巧。在每个满足$f \neq 0$的点上方，曲面$t f = 1$上有一个点，高度为$t = 1/f$。曲面在直线$f = 0$上方没有点，而且越靠近这条直线，它就越无界地上升或下降。
:::

## 定理

::: theorem thm:nlst-strong (强零点定理)
设$k$是一个代数闭域，$J$是$P = k[x_1, \dots, x_n]$的一个理想。则
$$ I(V(J)) = \operatorname{rad}(J) . $$
换句话说，如果$f$在$J$的每一个公共零点处为零，则$f^N \in J$对某个$N \geq 1$成立。
:::

::: proof
一个包含关系是 @eq:nlst-easy-inclusion。设 $f \in I(V(J))$。假设 $(a, c) \in k^n \times k$ 是理想 $(J, 1 - tf)$ 在 $P[t]$ 中的零点。则 $a \in V(J)$，所以 $f(a) = 0$，且 $1 - c f(a) = 1 \neq 0$，矛盾。因此该理想在 $k^{n+1}$ 中没有零点。由 @thm:nlst-weak 的第2部分可知它包含 $1$。由 @lem:nlst-rabinowitsch 得 $f \in \operatorname{rad}(J)$。
:::

::: lean thm:nlst-strong
:::

该定理在$\mathbb{R}$上不成立，例如在$J = (x^2 + y^2 + 1)$中，其中$V(J) = \emptyset$。对于任意域$k$，它以修改后的形式成立。如果$f \in P$在$J$的每一个零点处于$\overline{k}^n$上消失，则$f \in \operatorname{rad}(J)$。证明相同，只需将@cor:nlst-any-field的第2部分替换为@thm:nlst-weak。

由@cor:prsp-radical-primes可知，$\operatorname{rad}(J)$是包含$J$的所有素理想交集。此处满足$a \in V(J)$的极大理想$\mathfrak{m}_a$已足够。

## 理想与代数簇

::: proposition prop:nlst-varieties (根理想与仿射簇)
设$k$是一个代数闭域，$P = k[x_1, \dots, x_n]$。映射$X \mapsto I(X)$和$J \mapsto V(J)$是仿射簇$X \subseteq k^n$与$P$中素理想$J$之间的逆双射。它们保持包含关系的反向。在这些双射下：

1. 不可约变元对应于素理想；
2. 点对应于极大理想。
:::

::: proof
设 $X = V(S)$。则 $S \subseteq I(X)$，所以 $V(I(X)) \subseteq V(S) = X$，且 $X \subseteq V(I(X))$由定义成立。理想 $I(X)$是素理想，因为 $f(a)^N = 0$在 $k$中蕴含 $f(a) = 0$。若 $J$是素理想，则 $I(V(J)) = \operatorname{rad}(J) = J$由 @thm:nlst-strong得出。因此，这些映射互为逆映射。两者都反转包含关系，由其定义可知。

1. 设$X$不可约。则$X \neq \emptyset$，所以$1 \notin I(X)$。设$fg \in I(X)$。则$X$是变种$X \cap V(f)$与$X \cap V(g)$的并集，因此其中之一是$X$。故$f \in I(X)$或$g \in I(X)$，且$I(X)$是素变种。反之，设$I(X)$是素变种。则$X \neq \emptyset$。假设$X = W_1 \cup W_2$，其变种为$W_1, W_2 \neq X$。则$I(W_i) \neq I(X)$，所以存在$f_i \in I(W_i)$在$I(X)$之外。乘积$f_1 f_2$在$W_1$和$W_2$上消失，故$f_1 f_2 \in I(X)$，这与$I(X)$是素变种矛盾。
2. 这是@thm:nlst-weak的第一部分。极大理想是素理想，因此是根理想。
:::

::: lean prop:nlst-varieties
:::

在每一个域上，$X \mapsto I(X)$是单射的，且$X$不可约当且仅当$I(X)$是素数，由相同的论证可知。@fig:nlst-dictionary显示了词典中的四对词条。

::: figure fig:nlst-dictionary {fig=a7-nlst-dictionary width=0.85}
四个$k[x, y]$的根理想及其对应的代数簇，当$k$代数闭合时成立。左侧的理想从下到上逐渐增大。右侧的代数簇从平面逐渐缩小至空集。前三个理想是素理想，其对应的代数簇是不可约的。第三个理想是极大理想，其代数簇是一个点。
:::

A4把每个簇写成有限个不可约簇的并（A4，@prop:noeth-components）。对$X = V(J)$，该命题把它的分支变成在$J$上极小的素理想，即@prop:pdec-isolated-minimal的孤立素理想，且$\operatorname{rad}(J)$是它们的交。这与@cor:prsp-minimal-components一致。$J$的嵌入素理想（@def:pdec-embedded-prime）不给任何分支。

## 坐标环

::: definition def:nlst-coordinate-ring (坐标环)
设$k$为一个域，$X \subseteq k^n$为一个仿射簇。$X$的**坐标环**是
$$ k[X] = k[x_1, \dots, x_n]/I(X) . $$
:::

::: lean def:nlst-coordinate-ring
:::

两个多项式在$k[X]$中属于同一类，当且仅当它们在$X$上取相同的值。因此，$k[X]$是给定多项式所定义的函数环$X \to k$。$x_1, \dots, x_n$的每一类都是坐标函数，且由这些函数生成。环$k[X]$是一个约化仿射代数，当且仅当$X$不可约时，它是整环。

现在设$k$是代数闭的。每一个约化仿射代数$A$都是坐标环。确实$A \cong P/J$是$J$的根理想，且$J = I(V(J))$，因此$A \cong k[V(J)]$。$k[X]$的最大理想是最大理想$\mathfrak{m}_a \supseteq I(X)$的像，即那些满足$a \in X$的最大理想。所以$X$的点就是$k[X]$的最大理想。

::: example ex:nlst-coordinate-rings
设$k$是代数闭合的。

1. 抛物线$y = x^2$的坐标环$k[x, y]/(y - x^2) \cong k[x]$，与直线相同。
2. 双曲线 $xy = 1$ 的坐标环是 $k[x, y]/(xy - 1) \cong k[x, 1/x]$。它不与 $k[x]$ 作为 $k$-代数同构，因为它含有不是常数的单位元素。
3. 尖点$y^2 = x^3$的坐标环是$k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$，由@exr:intx-cusp-curve可知。它是一个整环，因此尖点是不可约的。
4. 两条坐标轴$xy = 0$具有坐标环$k[x, y]/(xy)$，该坐标环不是整环。

每种情况下，理想由一个无重因式的多项式生成。在唯一分解域$k[x, y]$中，这样的理想是素理想的，因此由强零点定理$I(X)$得出。
:::

代数$k$的同态$\varphi : k[Y] \to k[X]$给出一个相反方向的映射$X \to Y$，即$\mathfrak{n} \mapsto \varphi^{-1}(\mathfrak{n})$，由@prop:nlst-residue-fields的第2部分可知。若$Y \subseteq k^r$和$\varphi$将$y_j$的类映射到$p_j$，则该映射为$a \mapsto (p_1(a), \dots, p_r(a))$。下一节将对此进行应用，用于$Y = k^r$。

::: check chk:nlst-strong
1. 求 $I(V(J))$ 在 $J = (x^2 y^3)$ 中于 $\mathbb{C}[x, y]$ 的值。
2. 利用恒等式$1 = t^2 x^2 + (1 + tx)(1 - tx)$证明$x$属于$J = (x^2 + y^2 - 1, y - 1)$的根径。指数$2$来自何处？
3. 设$k$是代数闭域，设$f, g \in k[x, y]$是不可约的，且满足$V(f) = V(g)$。证明$g = cf$，其中$c \neq 0$为常数。
:::
