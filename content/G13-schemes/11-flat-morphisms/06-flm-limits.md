---
title: 平坦极限
---

## 问题

设$k$为一个域，并且对于$a \in k$、$a \neq 0$，设$C_a$是空间中的曲线，其点为
$$ x = s^2 - 1, \qquad y = s^3 - s, \qquad z = as . $$ {#eq:flm-cubic}
我们有$z/a = s$，所以$C_a$是一条被弯曲到空间中的曲线，由$x = (z/a)^2 - 1$和$y = x \cdot z/a$给出。对于较小的$a$，它被压入平面$z = 0$（@fig:flm-cubic）。当$a \to 0$时，它的极限是什么？

仅把$a = 0$代入方程是不够的。消去分母后，方程是$z^2 = a^2(x + 1)$和$xz = ay$。当$a = 0$时，我们得到$z^2 = xz = 0$，这是一整个平面。只看点也给不出完整答案。满足$a = 0$的点在@eq:flm-cubic中组成平面内的节点三次曲线$y^2 = x^2(x + 1)$，但我们将会看到极限包含更多内容。

平坦性告诉我们该怎么做。由@prop:flm-curve可知，每当可能时，我们必须将方程除以$a$。

## 存在性与唯一性

::: theorem thm:flm-limit (平坦极限存在且唯一) {lean="none: the proof is long and is left to a later pass"}
设$C$是维数为$1$的正则整诺特方案，$o \in C$是闭点，$C^\ast = C \setminus \{o\}$。设$X$是$C$上的方案，$Z^\ast$是$X^\ast = X \times_C C^\ast$的闭子方案，且它在$C^\ast$上是平坦的。那么在$X$中恰有一个闭子方案$Z$，它在$C$上是平坦的，并且满足$Z \cap X^\ast = Z^\ast$。
:::

::: proof
*局部情形。* $\mathcal{O}_{C,o}$的极大理想由一个元素生成。因此$o$有一个仿射开邻域$V = \operatorname{Spec} A$，其中有一个元素$\pi \in A$生成$o$的素理想。设$U = \operatorname{Spec} R$是$X$的仿射开集，且被映射到$V$中。那么$U \cap X^\ast = \operatorname{Spec} R_\pi$，并且$Z^\ast$在那里由$R_\pi$的理想$J^\ast$给出。$U$的闭子方案$Z$延拓$Z^\ast \cap U$，当且仅当它的理想$J$满足$J_\pi = J^\ast$。令
$$ J^{\mathrm{c}} = \{ g \in R : g/1 \in J^\ast \} . $$ {#eq:flm-closure-ideal}
那么$(J^{\mathrm{c}})_\pi = J^\ast$，并且$R/J^{\mathrm{c}}$是$R_\pi/J^\ast$的子环。我们证明，当且仅当$J = J^{\mathrm{c}}$时，$J$与$J_\pi = J^\ast$给出平坦的$Z$。

环$A$是戴德金整环，因此平坦就是无挠（@prop:flt-dedekind）。环$R_\pi/J^\ast$在$A_\pi$上是平坦的，因此它在$A_\pi$上和$A$上都是无挠的。所以它的子环$R/J^{\mathrm{c}}$在$A$上是无挠的。反过来，设$R/J$在$A$上是平坦的。则$\pi$不是$R/J$的零因子，因此$R/J \to (R/J)_\pi = R_\pi/J^\ast$是单射。这意味着$J = J^{\mathrm{c}}$。

*粘合。* 用$X^\ast$以及上述集合$U$覆盖$X$。在$X^\ast$上取$Z^\ast$，在$U$上取理想$J^{\mathrm{c}}$。两个这样的子方案在交集内的每个仿射开集上一致，因为在每个这样的仿射开集上，它们都在$C$上平坦，并且都延拓了$Z^\ast$，而局部情形给出了唯一性。因此它们粘合为$X$的一个闭子方案$Z$。$Z$的唯一性也由局部情形得出。
:::

由@eq:flm-closure-ideal可知，函数属于$Z$的理想，当且仅当它在$Z^\ast$上为$0$。态射$Z^\ast \to X$是拟紧的，因为$C^\ast \to C$是拟紧的。因此$Z$是它的方案论像（@prop:fpr-image），并且$Z$的点集是$Z^\ast$在$X$中的闭包。

::: definition def:flm-limit (平坦极限) {lean="none: the definition is left to a later pass, with the results that use it"}
在定理的情形下，$Z$在$o$处的纤维$Z_o \subseteq X_o$是$Z^\ast$在$o$处的**平坦极限**。
:::

平坦极限的理想是$J^{\mathrm{c}}$在$R/\pi R$中的像。对于射影空间，我们可以使用齐次理想。

::: corollary cor:flm-limit-ideal (射影空间中的极限的理想) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$C = \operatorname{Spec} A$，设$o$由理想$(\pi)$给出，并设$Z^\ast \subseteq \mathbb{P}^n_{A_\pi}$在$A_\pi$上平坦且由$A[x_0, \dots, x_n]$的齐次理想$I$定义。令
$$ J = (I : \pi^\infty) = \{ F \in A[x_0, \dots, x_n] : \pi^NF \in I \text{ for some } N \ge 0 \} . $$ {#eq:flm-saturation}
那么$J$定义了定理中$Z$作为$\mathbb{P}^n_A$的闭子方案。平坦极限由$J$在$\kappa(o)[x_0, \dots, x_n]$中的像$J_o$定义。
:::

::: proof
在$D_+(x_i)$上，令$R = A[x_0/x_i, \dots, x_n/x_i]$。设$g = F/x_i^m \in R$带有次数为$m$的形式$F$。那么$g/1 \in J^\ast$意味着对某些$N$和$l$有$\pi^Nx_i^lF \in I$。这就是存在某些$l$满足的条件$x_i^lF \in J$，也就是说，$g$属于$J$在$D_+(x_i)$上定义的理想。所以这个理想是$J^{\mathrm{c}}$。最后一个结论可通过除以$\pi$得到。
:::

## 平面中的扭结三次曲线

::: example ex:flm-cubic (一条扭结三次曲线变成一条平面三次曲线，并多出一个点。)
我们计算曲线$C_a$在$\mathbb{P}^3$中的平坦极限，其中$k$是任意域。取$C = \mathbb{A}^1_k$和坐标$a$，$C_a$的闭包是下面的映射的像：
$$ (u : s) \mapsto (w : x : y : z) = (u^3 : us^2 - u^3 : s^3 - su^2 : asu^2) . $$
有四个形式在它上面为零，也可把$a$看作变量：
$$ z^2 - a^2w(x + w), \quad xz - ayw, \quad yz - ax(x + w), \quad y^2w - x^2(x + w) . $$ {#eq:flm-cubic-forms}
设$J \subseteq k[a][w, x, y, z]$是它们生成的理想，$T$是商环。

*环 $T$ 在 $k[a]$ 上是自由的。* 我们把这四个式子当作规则：将 $z^2$、$xz$、$yz$ 和 $y^2w$ 替换为其他项。给 $w, x, y, z$ 赋权 $0, 2, 4, 3$。每条规则都把单项式替换为权重更小的单项式之和，所以这个过程会终止。因此，$T$ 在 $k[a]$ 上由那些不被 $z^2, xz, yz, y^2w$ 整除的单项式张成。在次数 $m \ge 1$ 时，这些单项式是
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - 1 - j}x^jy \ (0 \le j < m), \quad x^{m - i}y^i \ (2 \le i \le m), \quad w^{m - 1}z . $$ {#eq:flm-cubic-monomials}
代入参数化形式$u = 1$。我们得到关于$s$的多项式，次数分别为$2j$，然后是$2j + 3$，接着是$2m + i$，再是$1$。因此，从$0$到$3m$的每一个次数恰好出现一次，首项系数为$1$或$a$。因此，在代入后，这些单项式在$k[a]$上线性无关，也在$T$上线性无关。它们构成$T_m$的一组基，共有$3m + 1$个。

所以$T$是无挠的，且$J = (J : a^\infty)$。在$a$可逆的地方，首项系数都是单位。在那里，$T_m$被满射到$u$和$s$中次数为$3m$的所有形式，而$J$定义一条扭曲三次曲线（@ex:lbd-twisted-cubic）。由@cor:flm-limit-ideal，该平坦极限由满足$a = 0$的形式定义：
$$ J_0 = (z^2,\ xz,\ yz,\ y^2w - x^2(x + w)) . $$ {#eq:flm-cubic-limit}

*极限的形状。* 在仿射图$w = 1$中，这是理想$(z^2, xz, yz, y^2 - x^2(x + 1))$。函数$z$在极限上不为$0$，而$x$、$y$和$z$都把它消去。如果除以$z$，则平面$z = 0$中的节点三次曲线保留下来。所以极限是这条三次曲线，再加上节点$(0, 0, 0)$处的一个嵌入点。对于$w = 0$，这些形式给出$x = 0$和$z = 0$。这就是点$(0 : 0 : 1 : 0)$。在它附近$y$是单位，所以$yz = 0$给出$z = 0$，且在无穷远处没有嵌入点。
:::

::: figure fig:flm-cubic {fig=g13-flm-cubic width=0.98}
曲线$C_a$在$a = 1$、$a = 1/2$和$a = 1/5$时的情形及其平坦极限。该极限是平面$z = 0$中的节点三次曲线，且节点处有一个嵌入点。两个标记点分别在$s = 1$和$s = -1$上。节点处的箭头是$z$的方向。
:::

为什么该点会保留一些信息？当$s = 1$成立时，曲线$C_a$经过$(0, 0, a)$；当$s = -1$成立时，它经过$(0, 0, -a)$。它不自交。在极限中，这两个点沿$z$的方向汇合，而函数$z$仍能“看到”这个方向：$z \neq 0$ 但 $z^2 = 0$。在特征$2$下，有$1 = -1$，此时曲线$y^2 = x^2(x + 1)$是$(x + y)^2 = x^3$。于是奇点成为尖点，而不是节点。极限的计算过程相同。

::: check chk:flm-limits
1. 设$Z^\ast \subset \mathbb{A}^1 \times (\mathbb{A}^1 \setminus 0)$由$tx = 1$给出。它在$t = 0$处于$\mathbb{A}^1$中的平坦极限是什么？在$\mathbb{P}^1$中的平坦极限又是什么？
2. 求平面中直线$y = x/t$在$t \to 0$时的平坦极限。
3. 证明：族 $Z^\ast = Y \times C^\ast$ 在 $\mathbb{P}^n_k$ 中给定闭子概形 $Y$ 时的平坦极限为 $Y$（在基变换到 $\kappa(o)$ 后）。
4. 找出$(I : a^\infty)$中一个不在$I = (z^2 - a^2w(x + w),\ xz - ayw)$里的非零元素。
:::
