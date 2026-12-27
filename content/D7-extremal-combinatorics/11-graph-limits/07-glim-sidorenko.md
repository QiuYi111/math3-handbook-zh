---
title: 西多连科猜想
---

## 对所有图式的不等式

在@ex:glim-product中，图式$xy$的4-圈数比同边密度的常数图式多。这对每个图式都成立。两次应用柯西-施瓦茨不等式，得
$$ t(C_4, W) = \int \Big( \int_0^1 W(x, z) W(y, z) \, dz \Big)^2 dx \, dy \ge \Big( \int_0^1 d_W(z)^2 \, dz \Big)^2 \ge \Big( \int_0^1 d_W(z) \, dz \Big)^4 = t(K_2, W)^4 . $$ {#eq:glim-four-cycle}
@fig:glim-sidorenko展示了许多图式。还有哪些图$H$具有这一性质？

::: figure fig:glim-sidorenko {fig=d7-glim-sidorenko width=0.7}
边密度$p$（向右）和4-圈密度（向上），对应 400 个随机阶梯函数（块数为 2 到 5），以及$W(x, y) = xy$在$(\frac{1}{4}, \frac{1}{81})$处、图$K_2$在$(\frac{1}{2}, \frac{1}{8})$处。所有点都位于曲线$p^4$上或上方，该曲线对应常数图式。
:::

::: definition def:glim-sidorenko (西多连科性质)
图$H$具有**西多连科性质**，如果对每个图式$W$
$$ t(H, W) \ge t(K_2, W)^{e(H)} . $$ {#eq:glim-sidorenko}
这里$0^0 = 1$，所以没有边的图具有这一性质。
:::

对常数$p = t(K_2, W)$，右边是$t(H, p)$。因此该性质是说：在所有边密度为$p$的图式中，常数图式的$H$密度最小。$H$的孤立顶点对两边都没有影响。当$p = 0$或$e(H) \ge 1$时，不等式是平凡的。由@thm:glim-sampling和@thm:glim-counting，该性质对所有图式成立，当且仅当对所有至少有一个顶点的有限图$G$都有$t(H, G) \ge t(K_2, G)^{e(H)}$。

含奇圈的图不具有这一性质：图式$K_2$的边密度为$\frac{1}{2}$，而对每个非二部图$H$，其密度为0（@exr:glim-bipartite）。A. Sidorenko 猜想没有其他障碍@sidorenko1993。这就是**西多连科猜想**：每个二部图都具有西多连科性质。@sec:glim-status介绍了该猜想的现状。

::: example ex:glim-path-holder (三条边构成的路径)
设$L$是三条边构成的路径，$W$是图式，满足$p = t(K_2, W) > 0$，$d = d_W$。对路径的两个端点积分，得$t(L, W) = \int d(x) W(x, y) d(y) \, dx \, dy$。现在写成$W = f g$，其中
$$ f = \big( d(x) W(x, y) d(y) \big)^{1/3} , \qquad g = \Big( \frac{W(x, y)^2}{d(x) d(y)} \Big)^{1/3} , $$
且$g = 0$，这里$d(x) d(y) = 0$。除零测集外处处有$W = 0$。以指数$3$和$\frac{3}{2}$应用赫尔德不等式（@thm:lsp-holder），得$p = \int W \le t(L, W)^{1/3} \big( \int g^{3/2} \big)^{2/3}$。这里$g^{3/2} = \frac{W(x, y)}{\sqrt{d(x) d(y)}}$，再由柯西-施瓦茨不等式
$$ \int \frac{W(x, y)}{\sqrt{d(x) d(y)}} \, dx \, dy \le \Big( \int \frac{W(x, y)}{d(x)} \, dx \, dy \Big)^{1/2} \Big( \int \frac{W(x, y)}{d(y)} \, dx \, dy \Big)^{1/2} \le 1 , $$
其中积分区域为满足$d(x) d(y) > 0$的点。因此$t(L, W) \ge p^3$。
:::

这个技巧对每个图都需要新想法。下面的方法则是系统的。

## 对数

我们把积分$t(H, W)$与一个可自由选择的概率密度$f$作比较。$[0, 1]^m$上的*概率密度*是指满足$\int f = 1$的博雷尔函数$f \ge 0$。

::: lemma lem:glim-log (对数的两个事实)
设$f$和$g$是定义在$[0, 1]^m$上的概率密度函数。

1. $\int_{\{g > 0\}} g \log g$存在，且属于$[0, \infty]$。
2. 设$F \ge 0$是$[0, 1]^m$上的博雷尔函数，满足$\int F < \infty$，且在$\{f > 0\}$上$F > 0$。则右边的积分在$[-\infty, \infty)$中存在，且
$$ \log \int F \ge \int_{\{f > 0\}} f \log \frac{F}{f} . $$ {#eq:glim-log}
:::

::: proof
我们用$\log u \le u - 1$表示$u > 0$。以$\frac{1}{u}$代替$u$时，得到$u \log u \ge u - 1$。

*第1部分。* 在$\{g > 0\}$上，有$g \log g \ge g - 1$。所以负部分的积分有限，且积分至少为$1 - \lvert \{g > 0\} \rvert \ge 0$。

*第2部分。* 令$c = \int F$，它是正的。在$\{f > 0\}$上，有$f \log \frac{F}{c f} \le f \big( \frac{F}{cf} - 1 \big) = \frac{F}{c} - f$。右边的积分至多为$1 - 1 = 0$。所以$\int_{\{f > 0\}} f \log \frac{F}{f} - \log c \le 0$。
:::

第二部分是对数的詹森不等式。

设$W$是图式，满足$p = t(K_2, W) > 0$。函数$m(x) = \frac{d_W(x)}{p}$是$[0, 1]$上的概率密度。我们随机取一条边：点对$(x, y)$的密度为$\frac{W(x, y)}{p}$。于是$x$和$y$的密度都为$m$，给定$x$时，点$y$的密度为
$$ \kappa(y \mid x) = \frac{W(x, y)}{d_W(x)} \quad \text{if } d_W(x) > 0 , \qquad \kappa(y \mid x) = 0 \quad \text{if } d_W(x) = 0 . $$ {#eq:glim-kernel}

::: proposition prop:glim-sidorenko-basic (树、偶数环、完全二部图)
这些图具有西多连科性质：每个森林、每个偶长圈，以及每个完全二部图$K_{r,s}$（$r, s \ge 1$）。具有该性质的图的不相交并也具有该性质。
:::

::: proof
最后一个结论由@eq:glim-disjoint-union得出。设$p = t(K_2, W) > 0$。

*树。* 由上一结论，只需对树证明森林的情形。设$T$是至少有一条边的树，$D(v) \ge 1$是顶点$v$的度数。在所有$m(x_v)$都为正的集合上，令
$$ f(x) = p^{-e(T)} \prod_{uv \in E(T)} W(x_u, x_v) \prod_{v \in V(T)} m(x_v)^{1 - D(v)} , $$
并在其余处令$f = 0$。对叶$l$及其邻点$u$关于$x_l$积分。只有$W(x_u, x_l)$依赖于$x_l$，其积分为$d_W(x_u) = p \, m(x_u)$。所得结果是树$T - l$的函数$f$。可以不断删去叶子，直到只剩一个顶点$v$，而$v$可以是任意顶点。单顶点树的函数$f$为$m(x_v)$。所以$f$是概率密度，每个$x_v$的密度为$m$。在$\{f > 0\}$上，有$\frac{F}{f} = p^{e(T)} \prod_v m(x_v)^{D(v) - 1}$（$F = \prod_{uv} W(x_u, x_v)$）。由@lem:glim-log
$$ \log t(T, W) \ge e(T) \log p + \sum_{v} \big( D(v) - 1 \big) \int_{\{m > 0\}} m \log m \ge e(T) \log p . $$

*偶圈。* 对$k \ge 2$，令$W_k(x, y)$为从$x$到$y$、含$k$条边的路径上，各边上的$W$之积对其内顶点的积分。两条这样的路径构成圈$C_{2k}$。由路径的结论，$t(C_{2k}, W) = \int W_k^2 \ge \left( \int W_k \right)^2 \ge (p^k)^2$。

*完全二部图。* 固定一侧的点$x_1, \dots, x_r$。另一侧的$s$个点相互独立，所以
$$ t(K_{r,s}, W) = \int \Big( \int_0^1 \prod_{i=1}^r W(x_i, y) \, dy \Big)^s dx \ge \Big( \int_0^1 d_W(y)^r \, dy \Big)^s \ge p^{rs} . $$
这两步都是对函数$u^s$和$u^r$应用詹森不等式。
:::

## 一个顶点与另一侧的所有顶点都相邻

::: theorem thm:glim-cfs (康伦、福克斯和苏达科夫)
设$H$是二部图，两部分为$A$和$B$，顶点$a_0 \in A$与$B$的所有顶点相邻。则$H$具有西多连科性质。
:::

@fig:glim-dominating-vertex展示了这样的图。

::: figure fig:glim-dominating-vertex {fig=d7-glim-dominating-vertex width=1}
在证明@thm:glim-cfs时，选取$A = \{a_0, a_1, a_2\}$和$B = \{b_1, b_2, b_3, b_4\}$中的点，其中$a_1$与$b_1, b_2, b_3$相邻，$a_2$与$b_3, b_4$相邻。（a）选取$x_{a_0}$。（b）对给定的$x_{a_0}$，独立地选取$B$中的点。（c）对其余每个顶点$a$，在给定其邻居$N(a)$中的点的情况下，选取$x_a$，作为$x_{a_0}$的一个新副本。新边为红色，尚未选取的点为灰色环。
:::

::: proof
计划：按图中顺序选取点$x_a$、$y_b$，使$H$的每条边都是$W$的随机边，得到密度$f$。然后@lem:glim-log将$f$与$W$的值的乘积相比较，每个剩下的项都有一个符号。

*准备。* 可删去$H$中的孤立顶点，并设$B$非空。于是每个集合$N(a)$非空，且$N(a_0) = B$。令$n_a = \lvert N(a) \rvert$，使得$e(H) = \sum_a n_a$。令$W$为图元，满足$p = t(K_2, W) > 0$，并令$m$和$\kappa$如上。对非空集合$S \subseteq B$和$y \in [0, 1]^S$，令
$$ g_S(y) = \int_0^1 m(x) \prod_{b \in S} \kappa(y_b \mid x) \, dx . $$
这是当$x$以密度$m$选取，然后所有$y_b$独立地以密度$\kappa(\cdot \mid x)$选取时的密度$(y_b)_{b \in S}$。特别地，$\int g_S = 1$。若$S \subseteq S'$，并在满足$b \notin S$的$y_b$上对$g_{S'}$积分，则得$g_S$。

*密度。* 对$x \in [0, 1]^A$和$y \in [0, 1]^B$，令$y_{N(a)}$为$y$中下标在$N(a)$内的部分，令
$$ f(x, y) = m(x_{a_0}) \prod_{b \in B} \kappa(y_b \mid x_{a_0}) \ \prod_{a \ne a_0} \frac{m(x_a) \prod_{b \in N(a)} \kappa(y_b \mid x_a)}{g_{N(a)}(y_{N(a)})} . $$ {#eq:glim-coupling}
分母为0的商计为0。商$a$在$x_a$上的积分为1当且仅当$g_{N(a)}(y_{N(a)}) > 0$。第一部分在$x_{a_0}$上的积分为$g_B(y)$。满足$g_{N(a)}(y_{N(a)}) = 0$的$y$在$g_B$上的积分为0，因为$g_{N(a)}$是$g_B$对其余变量积分后的剩余部分。所以$\int f = 1$。同理可得：若$(x, y)$的密度为$f$，则$y$的密度为$g_B$，$y_{N(a)}$的密度为$g_{N(a)}$，且对$(x_a, y_{N(a)})$的密度为$m(x_a) \prod_{b \in N(a)} \kappa(y_b \mid x_a)$。所以每个$x_a$的密度为$m$。

*比较。* 令$F(x, y) = \prod_{ab \in E(H)} W(x_a, y_b)$，则$\int F = t(H, W)$。假设$f(x, y) > 0$，则对所有$a \in A$有$m(x_a) > 0$，对所有边$ab$有$W(x_a, y_b) = p \, m(x_a) \, \kappa(y_b \mid x_a) > 0$。所以
$$ F = p^{e(H)} \prod_{a \in A} \Big( m(x_a)^{n_a} \prod_{b \in N(a)} \kappa(y_b \mid x_a) \Big) , \qquad \frac{F}{f} = p^{e(H)} \prod_{a \in A} m(x_a)^{n_a - 1} \prod_{a \ne a_0} g_{N(a)}(y_{N(a)}) . $$
取对数，并以密度$f$积分。由@lem:glim-log的第1部分，对$m$和$g_{N(a)}$，除常数$e(H) \log p$外，每一项在$[0, \infty]$中都有积分。因此和的积分等于各积分之和，第2部分给出
$$ \log t(H, W) \ge e(H) \log p + \sum_{a \in A} (n_a - 1) \int_{\{m > 0\}} m \log m + \sum_{a \ne a_0} \int_{\{g_{N(a)} > 0\}} g_{N(a)} \log g_{N(a)} \ge e(H) \log p . $$
这就是@eq:glim-sidorenko。
:::

证明在哪里用到了$a_0$？没有它，我们需要有一种密度，使$B$中的点对每个群$y_{N(a)}$都有密度$g_{N(a)}$。对于与$B$的所有点都相邻的顶点$a_0$，密度$g_B$同时对所有的$a$都做到了这一点。对三维立方体，没有顶点与另一侧的所有顶点相邻。那里有另一种方法可行（@exr:glim-cube）。

::: check chk:glim-sidorenko
1. 下列哪些图由@prop:glim-sidorenko-basic或@thm:glim-cfs可知具有Sidorenko性质：10条边的路径、5圈、$K_{3,3}$去掉一条边、以及带一条长对角线的6圈？
2. 设$W$是图元，其所有度$d_W(x)$都等于$p$。证明对每棵树$T$，有$t(T, W) = p^{e(T)}$。
3. 设$G$是有100个顶点和1000条边的图。给出$t(K_{2,3}, G)$的下界，以及从$K_{2,3}$到$G$的同态数的下界。
:::
