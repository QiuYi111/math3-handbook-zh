---
title: 不会发生变化的数
---

## 纤维的Hilbert多项式

设$K$为域，$Z \subseteq \mathbb{P}^n_K$为闭子概形，由齐次理想$I$定义。当$m$充分大时，数$\dim_K(K[x_0, \dots, x_n]/I)_m$是多项式$P_Z(m)$（@thm:hsam-hilbert）的值。它不依赖于$I$的选择（@thm:prj-saturation）。这就是$Z$的希尔伯特多项式。它的次数是$Z$的维数，首项系数给出$Z$的度数（@sec:bzt-degree）。

对于族$Z \subseteq \mathbb{P}^n_S$，在$s$上的纤维是$\mathbb{P}^n_{\kappa(s)}$的一个闭子概形，并且我们在$K = \kappa(s)$上计算维数。

::: proposition prop:flm-limit-hilbert (极限具有相同的希尔伯特多项式) {lean="none: the proof is long and is left to a later pass"}
设$A$为一个离散赋值环，其分式域为$K$，且$J$和$J_o$如@cor:flm-limit-ideal所述。则对每个$m \ge 0$
$$ \dim_K\bigl(K[x_0, \dots, x_n]/JK[x_0, \dots, x_n]\bigr)_m = \dim_{\kappa(o)}\bigl(\kappa(o)[x_0, \dots, x_n]/J_o\bigr)_m . $$ {#eq:flm-limit-hilbert}
所以$Z^\ast$及其平坦极限具有相同的希尔伯特多项式。
:::

::: proof
若$\pi F \in J$，则由@eq:flm-saturation得$F \in J$。所以$A[x_0, \dots, x_n]/J$是无挠的，并且它在$A$上平坦（@prop:flt-pid）。现在可以应用@prop:flt-hilbert了。
:::

对于任意曲线$C$，我们使用$A = \mathcal{O}_{C,o}$：局部化既不改变一般纤维，也不改变极限。

对于@ex:flm-cubic中的扭曲三次曲线，两边都是$3m + 1$。平面节点三次曲线的希尔伯特多项式是$3m$（@fig:flm-hilbert）。所以嵌入点是必要的：它补上了缺少的$1$。

::: figure fig:flm-hilbert {fig=g13-flm-hilbert width=0.95}
度数为$m$的标准单项式个数，由程序计算。左：扭曲三次曲线与其平坦极限具有相同的值$3m + 1$，而平面三次曲线的值更少。右：两条异面直线与其平坦极限在$m \ge 1$时具有相同的值，而同一平面内两条相交直线的值更少。
:::

一般性结论无需曲线。

::: theorem thm:flm-hilbert (平坦族中的希尔伯特多项式) {lean="none: stated here, not proved"}
设$S$为连通的局部诺特概形，$Z$是$\mathbb{P}^n_S$的一个闭子概形，且在$S$上平坦。则所有纤维$Z_s \subseteq \mathbb{P}^n_{\kappa(s)}$的希尔伯特多项式都相等。
:::

当$S = \operatorname{Spec} A$中的$A$是诺特整环时，这就是@thm:flt-hilbert-polynomial的一半；A7 中没有证明地陈述了这一点 [@hartshorne1977，定理 III.9.9]。在那里逆命题也成立：如果希尔伯特多项式相等，那么该族是平坦的。一般情形可由整环的情形推出。如果$s'$在$s$的闭包中，那么我们在$s'$附近把该族限制到这个闭包上，并取约化结构。所以该多项式在$S$的每个不可约分支上都是常数。诺特开集只有有限多个分支，因此该多项式在$S$上是局部常值的。

在连通基底上的平坦射影族中，纤维的维数和次数是恒定的。对于曲线而言，$P_Z$的常数项也是恒定的，这个数值与亏格有关。

## 两条异面直线相交

::: example ex:flm-lines (两条直线及一个嵌入点)
在空间中，设$L$为直线$x = z = 0$，即$y$轴。设$L_t$为直线$y = z - t = 0$，它平行于$x$轴，高度为$t$。当$t \neq 0$时，它们不相交。当$t = 0$时，它们在原点相交。我们在$\mathbb{P}^3$中工作，域为$k$，坐标为$w, x, y, z$，其中$L$是$x = z = 0$，$L_t$是$y = z - tw = 0$。方程的乘积为
$$ xy, \quad x(z - tw), \quad yz, \quad z(z - tw) . $$ {#eq:flm-lines}
设$J$为这些形式在$k[t][w, x, y, z]$中的理想。与@ex:flm-cubic中一样，对$xy$、$xz$、$yz$和$z^2$的规则表明，商环$T$在$k[t]$上次数为$m \ge 1$的部分由下列单项式张成：
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - j}y^j \ (1 \le j \le m), \quad w^{m - 1}z . $$
这些是$2m + 2$个单项式。假设$F = \sum a_jw^{m - j}x^j + \sum b_jw^{m - j}y^j + cw^{m - 1}z$，其中$a_j, b_j, c \in k[t]$，在两条直线上都$0$。在$L$上得到$a_0w^m + \sum b_jw^{m - j}y^j = 0$，因此$a_0 = 0$，并且所有$b_j = 0$。在$L_t$上得到$a_0 + ct = 0$，并且对$j \ge 1$有$a_j = 0$。所以$F = 0$。因此$T$在$k[t]$上是自由的，而$J$是所有在两条直线上为零的形式的理想。平坦极限由下列式子定义
$$ J_0 = (xy,\ xz,\ yz,\ z^2) . $$ {#eq:flm-lines-limit}
两个希尔伯特多项式都是$2m + 2$，即一条直线的多项式$m + 1$的两倍。
:::

极限由平面$z = 0$中两条相交直线以及原点处的一个嵌入点构成（@fig:flm-lines）。平面曲线$xy = 0$的多项式为$2m + 1$。极限在原点处的一个切向量是从$\operatorname{Spec} k[\varepsilon]$出发的态射，由$x = \alpha\varepsilon$、$y = \beta\varepsilon$、$z = \gamma\varepsilon$给出，其中$\alpha, \beta, \gamma \in k$（@def:aff-thickening）。这些方程没有一次项，所以三个数都是自由的。此外，$z$的方向也是切方向，两条直线正是沿这个方向汇合的。

::: figure fig:flm-lines {fig=g13-flm-lines width=0.95}
左：直线$L$和高度为$t$的直线$L_t$。右：当$t \to 0$时的平坦极限。两直线相交，交点处的箭头表示一个指向它们所在平面之外的切方向。
:::

## 再谈吹胀

$\mathbb{A}^2_k$在原点的吹胀是$\mathbb{A}^2_k \times \mathbb{P}^1_k$的闭子概形$xv = yu$，其中$u, v$是$\mathbb{P}^1$上的坐标。所以它是连通概形$\mathbb{A}^2_k$上的射影族。在点$(a, b) \neq (0, 0)$上，纤维由线性形式$av - bu \ne 0$给出，其希尔伯特多项式为$1$。在原点上的纤维是$\mathbb{P}^1$，其多项式为$m + 1$。所以该族不是平坦的。

::: check chk:flm-hilbert
1. 设$\mathbb{A}^1_k$上的平坦族的一般成员是$\mathbb{P}^3$中的光滑二次曲线。在$0$上的纤维可以是两条异面直线的并吗？可以是二重直线$z = x^2 = 0$吗？
2. $\mathbb{P}^n(k)$中$r$个不同点的希尔伯特多项式是什么？对于点的平坦族，@thm:flm-hilbert说明了什么？
3. 设$Z^\ast$是$\mathbb{P}^2$中满足$t \neq 0$的三个点$(1 : 0 : 0)$、$(0 : 1 : 0)$和$(1 : 1 : t)$。当$t \neq 0$时，有多少个线性形式在这三点上为零？在平坦极限上又有多少个？这与@eq:flm-limit-hilbert矛盾吗？
4. $\{(x : y), t : tx = 0\} \subseteq \mathbb{P}^1_k \times \mathbb{A}^1_k$在$t$维直线上平坦吗？给出各纤维的希尔伯特多项式。
:::
