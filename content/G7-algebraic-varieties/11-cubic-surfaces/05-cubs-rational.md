---
title: 两条异面直线
---

## 五条公共截线

设$l$和$m$为光滑三次曲面$S$上的两条异面直线。由@cor:cubs-skew知它们存在。与两者都相交的直线称为$l$和$m$的一条*截线*。

::: proposition prop:cubs-transversals (与两条异面直线相交的直线) {lean="none: the Lean files state the configuration of the 27 lines, but the lines of a smooth cubic surface that meet two skew lines need the five planes theorem, which is not there"}
$S$中恰好有五条直线同时与$l$和$m$相交。这五条直线中任意两条都不相交。
:::

::: proof
设$H_1, \dots, H_5$是经过$l$的三切平面，其中的直线为$l_i, l_i'$，它们位于@thm:cubs-five-planes中。直线$m$不在$H_i$内，因为它不与$l$相交。所以它与$H_i$交于一点$p$，而$p$位于$l_i$或$l_i'$上。如果$p$同时在这两条线上，那么$m$、$l_i$、$l_i'$就是经过$p$的三条直线，它们都在$S$中。由@prop:cubs-three-lines知，它们位于一个平面内，而这个平面是$H_i$。这就矛盾了。所以$m$与每一对直线恰好各交一条。所有经过$l$的$S$中直线都在这些配对中，所以共有五条公共截线。不同配对中的直线互不相交。
:::

## 到二次曲面的映射

取一点$p$，该点不在$S$上，也不在$l$或$m$上。过$p$恰好有一条直线与$l$和$m$相交。若此直线不在$S$内，则它与$S$相交于$l$上的一个点，与$m$相交于$p$上的一个点。因此，$S$上的一个点对应于$l$上的一个点和$m$上的一个点。反之，若有两个点，其中一个在$l$上，另一个在$m$上，则它们确定一条直线，若此直线不在$S$内，则其在$S$上的第三个交点是$p$（@fig:cubs-skew）。两条直线上的两点构成$\mathbb{P}^1 \times \mathbb{P}^1$上的一个点。我们现在用方程来表示这一点。

::: figure fig:cubs-skew {fig=g7-cubs-skew width=0.78}
光滑三次曲面上的两条异面直线$l$和$m$，以及曲面上它们的五条截线$n_1, \dots, n_5$。虚线连接$l$上一点与$m$上一点，$p$是这条直线与曲面的第三个交点。
:::

我们选取坐标，使$l$为$z = w = 0$，$m$为$x = y = 0$。由于$F$在两条直线上都等于$0$，$F$的每一项都含有$x, y$中的一个和$z, w$中的一个。所以
$$ F = P + R , $$ {#eq:cubs-pr}
其中$P$关于$x, y$的次数为$2$，关于$z, w$的次数为$1$；$R$关于$x, y$的次数为$1$，关于$z, w$的次数为$2$。我们记作
$$ P = zP_1(x, y) + wP_2(x, y) , \qquad R = xR_1(z, w) + yR_2(z, w) . $$ {#eq:cubs-pr-parts}
在$l$上一点$[x : y : 0 : 0]$处，$F$的导数为$0, 0, P_1, P_2$。由于$F$光滑，$P_1$和$P_2$在$\mathbb{P}^1$中没有公共零点。同理，$R_1$和$R_2$也没有公共零点。

对于$\mathbb{P}^1 \times \mathbb{P}^1$上一点$q = ([x : y], [z : w])$，对应于$q$的直线上的点为$[\sigma x : \sigma y : \tau z : \tau w]$，且
$$ F(\sigma x, \sigma y, \tau z, \tau w) = \sigma\tau \, \big( \sigma P(x, y, z, w) + \tau R(x, y, z, w) \big) . $$ {#eq:cubs-third-point}
零点$\tau = 0$和$\sigma = 0$是$l$和$m$上的点。第三个零点是$[\sigma : \tau] = [R : -P]$。

::: theorem thm:cubs-rational (光滑三次曲面是理性的) {lean="none: Mathlib has no morphisms of a cubic surface to P^1 x P^1 and no birational equivalence of varieties, so this theorem has no statement there"}
设$S$为光滑三次曲面，它包含两条异面直线$l$、$m$，坐标如上。

1. 存在态射$\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$，满足：在$l$和$m$之外，$\varphi([x : y : z : w]) = ([x : y], [z : w])$成立。
2. $\varphi$是双有理等价，其逆映射为
$$ \psi : \mathbb{P}^1 \times \mathbb{P}^1 \dashrightarrow S , \qquad ([x : y], [z : w]) \mapsto [xR : yR : -zP : -wP] . $$ {#eq:cubs-psi}
3. $S$是有理簇。
:::

::: proof
*第一部分.* 映射$[x : y : z : w] \mapsto [z : w]$在$S \setminus l$上是态射。在$l$附近需要另一个公式。$R$的每一项都含有两次$z$或两次$w$，所以$R = zU + wV$，其中$U$、$V$是$2$次形式，它们的项都含有$z$或$w$。在$S$上，有
$$ 0 = P + R = z(P_1 + U) + w(P_2 + V) . $$
所以$[z : w] = [-(P_2 + V) : P_1 + U]$在$S$的所有两边都有定义的点上成立。在$l$上有$U = V = 0$，且$P_1$、$P_2$不同时$0$。所以右边在$l$的每一点都有定义，两个公式合起来定义一个态射$S \to \mathbb{P}^1$。由对称性，$[x : y]$也延拓为一个态射。

*第二部分。* $\psi$的各个分量关于$x, y$的次数为$2$，关于$z, w$的次数为$2$。由@eq:cubs-third-point可知，其值属于$S$。$P$和$R$都不为$0$，因为$P_1, P_2$没有公共零点，$R_1, R_2$也没有公共零点。所以$\psi$是有理映射，在$P$和$R$不同时为$0$的地方有定义。当$P$和$R$都不同于$0$时，有$\varphi(\psi(q)) = q$。现设$p = [x : y : z : w] \in S$是$l$和$m$之外满足$R(p) \ne 0$的点。则$P(p) = -R(p)$，所以
$$ \psi(\varphi(p)) = [xR : yR : -zP : -wP] = [xR : yR : zR : wR] = p . $$
这样的点是存在的。$S$不可约且不在任何平面上，而$R$不是$0$在$S$上的，因为$R$不是$F = P + R$的倍数。因此我们所使用的开集是稠密的，且$\varphi$与$\psi$作为有理映射互为逆映射。

*第三部分。* $\mathbb{P}^1 \times \mathbb{P}^1$包含开集$\mathbb{A}^1 \times \mathbb{A}^1 = \mathbb{A}^2$（@prop:mrat-product）。因此它与$\mathbb{P}^2$双有理等价，$S$也是如此。
:::

在$l$的点处，该映射也有几何意义。对于$p = [x : y : 0 : 0] \in l$，切平面的方程为$zP_1(x, y) + wP_2(x, y) = 0$。它包含$l$，并与$m$相交于点$[z : w] = [-P_2 : P_1]$。因此，$\varphi$的第二个分量将$p$映射到点$\mathbb{T}_pS \cap m$。

::: example ex:cubs-fermat-map (费马曲面)
设$\operatorname{char} k \ne 3$，设$\zeta \ne 1$为$1$的立方根，因此有$1 + \zeta + \zeta^2 = 0$。对于费马曲面，我们取$m$作为$x + y = z + w = 0$，取$l$作为$x + \zeta y = z + \zeta w = 0$。形式$u_1 = x + y$、$u_2 = z + w$、$v_1 = x + \zeta y$、$v_2 = z + \zeta w$是坐标。我们有$x + \zeta^2y = -\zeta(u_1 + \zeta v_1)$，同样地，对于$z$和$w$也成立。所以
$$ x^3 + y^3 + z^3 + w^3 = -\zeta u_1v_1(u_1 + \zeta v_1) - \zeta u_2v_2(u_2 + \zeta v_2) = -\zeta(P + R) $$
利用$P = u_1^2v_1 + u_2^2v_2$和$R = \zeta(u_1v_1^2 + u_2v_2^2)$。由@eq:cubs-psi可知，表面对应于$([u_1 : u_2], [v_1 : v_2])$这一对点的新坐标为$u_1R$、$u_2R$、$-v_1P$、$-v_2P$。这给出了所有位于$27$线以外的点的多项式表达。截线属于$P$与$R$的五个公共零点：具有$u_1 = v_2 = 0$和$u_2 = v_1 = 0$的配对，以及具有$[u_1 : u_2] = [v_1 : v_2]$和$u_1^3 = -u_2^3$的三组配对。
:::

::: check chk:cubs-rational
1. 哪些$S$的曲线会被$\varphi$映射到一个点？
2. 设 $q \in \mathbb{P}^1 \times \mathbb{P}^1$，并已知 $P(q) = 0$ 和 $R(q) \ne 0$。$\psi(q)$ 是多少？
3. 有多少条$S$既不经过$l$也不经过$m$？
:::
