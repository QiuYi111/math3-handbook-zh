---
title: 答案与解法
---

## 自我检测

::: answer chk:nlst-opening
1. 两个多项式的差是 $3$。所以 $1 = \tfrac13 (x^2 + y^2 - 1) - \tfrac13 (x^2 + y^2 - 4)$。
2. 在公共零点 $x = 2$ 和 $y^2 = -3$ 处，这对实数 $y$ 是不可能的。不存在实系数证书：因为 $(2, i\sqrt 3)$ 是 $\mathbb{C}^2$ 中的公共零点，@eq:nlst-certificate 在该点不成立。
3. 例如，$(x^2 - 2)$ 在 $\mathbb{Q}[x]$ 中，$(x^2 + x + 1)$ 在 $\mathbb{F}_2[x]$ 中。第二个多项式在 $0$ 和 $1$ 处的值都是 $1$。
:::

::: answer chk:nlst-zariski
1. 令 $y = x$，得到 $\mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}(i)$，它是 $\mathbb{Q}$ 上的 $2$ 次域扩张。
2. 把 $x$ 在 $k[x]_{(x)}$ 中取逆，得到域 $k(x)$。如果 $k[x]_{(x)}$ 是仿射代数，那么 $k(x) = k[x]_{(x)}[1/x]$ 也是仿射代数。由扎里斯基引理，它应是 $k$ 的有限扩张，但 $x$ 在 $k$ 上不是代数的。
3. 它用来证明 $P[1/f]$ 是域。对整环的整扩张，@prop:intx-field 把上方的域 $K$ 对应到下方的一个域。
:::

::: answer chk:nlst-weak
1. 这两个方程的解是 $x = 2$，$y = 1$。所以它就是点 $(2, 1)$。
2. 这四个点 $(\pm\sqrt 2, \pm\sqrt 3)$，符号各自独立。
3. $(y^2 + 1, x - y - 1)$。两个生成元在这两点处都为零。商环是 $\mathbb{R}[y]/(y^2 + 1) \cong \mathbb{C}$，所以该理想是极大理想。
:::

::: answer chk:nlst-strong
1. $\operatorname{rad}(x^2y^3) = (xy)$，因为 $\mathbb{C}[x, y]$ 是唯一分解整环。由强零点定理，这等于 $I(V(J))$。
2. 我们有 $x^2 \in J$。因此，这个恒等式表明 $1 \in (J, 1 - tx)$，再由 @lem:nlst-rabinowitsch 得到 $x \in \operatorname{rad}(J)$。代入 $t = 1/x$ 并乘以 $x^2$，得到 $x^2 \in J$。指数是 $x^2$ 的系数 $t^2$ 关于 $t$ 的次数。
3. 不可约元 $f$ 生成一个素理想，而素理想是根理想。所以 $(f) = I(V(f)) = I(V(g)) = (g)$。整环中同一主理想的两个生成元相差一个单位，而 $k[x, y]$ 的单位是非零常数。
:::

::: answer chk:nlst-normalization
1. 是的。方程 $x^3 - y^2 = 0$ 关于 $x$ 是首一的，所以 $1, x, x^2$ 是 $k[y]$ 上的基。
2. 次数为 $3$ 的部分是 $x^2y + xy^2$，它在 $(c, 1)$ 处的值为 $c^2 + c$。所以 $c = 1$ 可行。作代换 $x \mapsto x + y$ 得到 $2y^3 + 3xy^2 + x^2y + 1$，再除以 $2$。
3. 该环是 $k[y]$ 上的有限扩张，基为 $1, x$，且 $y$ 在 $k$ 上是超越的。所以 $d = 1$。该代数簇由直线 $x = 0$ 和 $x = 1$ 组成，每个 $b$ 上方都有两个点 $(0, b)$ 和 $(1, b)$。
:::

::: answer chk:nlst-dimension
1. 多项式 $xz - y^2$ 不可约，所以由 @cor:nlst-polynomial-dimension，维数是 $2$。$(xz - y^2) \subsetneq (x, y) \subsetneq (x, y, z)$ 中各理想的类构成一条长度为 $2$ 的链，它是最长的。
2. 它就是一个点。维数为 $0$ 的整环是域，而 $\mathbb{C}$ 上为域的仿射代数就是 $\mathbb{C}$。所以 $I(X)$ 是极大理想。
3. 由 @eq:nlst-height-dim，$\dim A/\mathfrak{p} = 5 - 2 = 3$；并且 $A/\mathfrak{p}$ 的每条极大链长度都是 $3$。
:::

::: answer chk:nlst-jacobson
1. 是的，因为 $\mathbb{Z}[1/6]$ 作为 $\mathbb{Z}$ 上的代数由一个元素生成。环 $\mathbb{Z}_{(2)}[x]/(2x - 1) \cong \mathbb{Z}_{(2)}[1/2] = \mathbb{Q}$ 是域。它的极大理想 $(0)$ 在 $\mathbb{Z}_{(2)}$ 中的原像是 $(0)$，它不是极大理想。所以由 @prop:nlst-jacobson 的第 2 部分，$\mathbb{Z}_{(2)}$ 不是雅各布森环。
2. 例如 $(3, x^2 + 1)$ 和 $(2, x^3 + x + 1)$。这两个多项式的次数分别为 $2$ 和 $3$，在模 $3$ 和模 $2$ 下都无根，所以在那里不可约。
3. 设 $\mathfrak{p}$ 为素理想。它是有限多个极大理想 $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ 的交，其中 $r \geq 1$。于是 $\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{p}$，所以对某个 $\mathfrak{m}_i \subseteq \mathfrak{p}$ 有 $\mathfrak{p} = \mathfrak{m}_i$。
:::

::: answer chk:nlst-effective
1. 有$\binom{8}{2} = 28$个次数不超过$6$的单项式。因此有$2 \cdot 28 = 56$个未知数。
2. $1 = y^2 \cdot x^2 + (1 + xy)(1 - xy)$。最后一项乘积是 $1 - x^2y^2$。
3. 取一个证书 $1 = h_1f_1 + h_2f_2$，把 $h_1 = qf_2 + g_1$ 除以 $\deg g_1 < \deg f_2$。令 $g_2 = h_2 + qf_1$，得到 $1 = g_1f_1 + g_2f_2$。现在 $g_2f_2 = 1 - g_1f_1$ 的次数小于 $\deg f_1 + \deg f_2$。所以由 $\deg g_2 < \deg f_1$。
:::

## 练习题

::: solution exr:nlst-real-curve
对实数 $a$ 和 $b$，有 $a^2 + b^2 + 1 \geq 1$，所以没有实零点。由 A4 中的 @prop:pring-degree，次数为 $2$ 的多项式的非零倍数次数至少为 $2$。所以 $1$ 不在该理想中。

作为唯一分解整环 $\mathbb{R}[x]$ 上关于 $y$ 的多项式，$y^2 + (x^2 + 1)$ 是首一的。若它可约，则是两个关于 $y$ 的次数为 $1$ 的首一因子的乘积。于是对某个 $p \in \mathbb{R}[x]$ 有 $-(x^2 + 1) = p^2$。但 $p(0)^2 = -1$ 不可能。所以该多项式不可约，而在唯一分解整环中它生成一个素理想。
:::

::: solution exr:nlst-real-line
环 $\mathbb{R}[x]$ 是主理想整环，但不是域，所以它的极大理想是 $(f)$，其中 $f$ 是首一不可约的。次数至少为 $1$ 的实系数多项式有一个复根 $\alpha$。若 $\alpha$ 是实数，则 $f = x - \alpha$。否则 $f$ 可被 $(x - \alpha)(x - \bar\alpha)$ 整除，而后者是实系数的，所以 $f$ 等于它。因此，其余的极大理想是 $(x^2 + bx + c)$，其中 $b^2 < 4c$。这样的理想与它的一对根 $\bigl(-b \pm i\sqrt{4c - b^2}\bigr)/2$ 对应。
:::

::: solution exr:nlst-parabola
设 $f \in I(X)$。因为 $y - x^2$ 关于 $y$ 是首一的，作带余除法得 $f = q \cdot (y - x^2) + r(x)$。对每个 $a \in k$，得 $0 = f(a, a^2) = r(a)$。非零多项式的根只有有限多个，而 $k$ 是无限的，所以 $r = 0$。因此 $I(X) = (y - x^2)$。同态 $k[x, y] \to k[x]$，由 $x \mapsto x$ 和 $y \mapsto x^2$ 给出，用同样的带余除法可知它是满射，且有相同的核。所以 $k[X] \cong k[x]$。

当 $k = \mathbb{F}_2$ 时，从对所有 $a$ 有 $r(a) = 0$ 推出 $r = 0$ 这一步不成立。多项式 $x^2 + x$ 在 $0$ 和 $1$ 处为零。它属于 $I(X)$，但不属于 $(y - x^2)$。
:::

::: solution exr:nlst-residue-fields
1. 若 $B = k[b_1, \dots, b_m]$，则 $b_i$ 的类在 $k$ 上生成 $B/\mathfrak{n}$。所以它是仿射代数，又是域，由扎里斯基引理知它是 $k$ 的有限扩张。若 $k$ 是代数闭域，则该扩张的次数为 $1$。
2. 映射 $A/\varphi^{-1}(\mathfrak{n}) \to B/\mathfrak{n}$ 是单射，且在 $k$ 上线性。所以 $D = A/\varphi^{-1}(\mathfrak{n})$ 是 $k$ 上的有限维整环。设 $c \in D$ 非零。乘以 $c$ 是线性映射 $D \to D$，由于 $D$ 是整环，它是单射。所以它是满射，且对某个 $b \in D$ 有 $cb = 1$。因此 $D$ 是域，$\varphi^{-1}(\mathfrak{n})$ 是极大理想。
3. 原像包含$x^2 + 1$，它生成了$\mathbb{R}[x]$的一个极大理想。因此，原像是$(x^2 + 1)$。两个剩余域都同构于$\mathbb{C}$。
:::

::: solution exr:nlst-varieties
1. 由 $J \subseteq \operatorname{rad}(J)$ 得 $V(\operatorname{rad}(J)) \subseteq V(J)$。设 $a \in V(J)$ 且 $f \in \operatorname{rad}(J)$，其中 $f^N \in J$。于是 $f(a)^N = 0$，所以 $f(a) = 0$。这证明了等式成立。同样的步骤表明，$f^N \in I(X)$ 推出 $f \in I(X)$，所以 $I(X)$ 是根理想。
2. 设 $X = V(J)$。$J$ 的每个元素在 $X$ 上都为零，所以 $J \subseteq I(X)$ 且 $V(I(X)) \subseteq V(J) = X$。由定义，包含关系 $X \subseteq V(I(X))$ 成立。所以 $V(I(X)) = X$。对根理想 $J$，由 @thm:nlst-strong 得 $I(V(J)) = J$。
3. 多项式在$X \cup Y$上恒为零的充要条件是它在$X$和$Y$上都恒为零。点$I(X) + I(Y)$是零点的充要条件是，它是这两个理想共同的零点。因此$V(I(X) + I(Y)) = X \cap Y$，而由@thm:nlst-strong可得$I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$。对于抛物线和直线，$I(X) + I(Y) = (y - x^2, y) = (x^2, y)$。它不包含$x$。交点集是原点，对应的理想为$(x, y)$。
4. 设$X \subseteq Y$。在$Y$上恒为零的多项式在$X$上也恒为零，因此$I(Y) \subseteq I(X)$。设$J \subseteq J'$。$J'$的零点是$J$的零点，因此$V(J') \subseteq V(J)$。现在设$X$是不可约的。它非空，因此$1 \notin I(X)$。若$fg \in I(X)$，则$X$是$X \cap V(f)$与$X \cap V(g)$的并集。其中一个是$X$，所以$f \in I(X)$或$g \in I(X)$。反之，设$I(X)$是素理想。则$X \neq \emptyset$。假设$X = W_1 \cup W_2$，其对应代数集为$W_1$和$W_2$。由第3部分，$I(W_1)\,I(W_2) \subseteq I(W_1) \cap I(W_2) = I(X)$。因此$I(W_i) \subseteq I(X)$对某个$i$成立。由于$W_i \subseteq X$，这两个理想相等，由第2部分得$W_i = X$。最后，@thm:nlst-weak表明极大理想是$\mathfrak{m}_a$，且$\mathfrak{m}_a = I(\{a\})$。
:::

::: solution exr:nlst-radical
由于$x^2 \in J$且$y \in J$，我们有$(x, y) \subseteq \operatorname{rad}(J)$。理想$(x, y)$是极大的，而$\operatorname{rad}(J)$是真理想，因此它们相等。$J$的零点$(a, b)$满足$a^2 = 0$和$b = 0$，所以它只能是原点。最后，$k[x, y]/J \cong k[x]/(x^2)$以$1, x$为基。
:::

::: solution exr:nlst-hyperbola
1. 在$A$中我们有$y = u - x$，所以$x(u - x) = 1$且$x^2 - ux + 1 = 0$。因此$A = k[u][x]$作为$k[u]$上的模，由$1$和$x$生成。我们把$A$等同于$k[x, 1/x]$，其中$x$关于$k$是超越的。如果$u$关于$k$是代数的，那么$x$将关于$k(u)$是代数的，从而关于$k$也是代数的，这就矛盾了。
2. 如果$A$关于$k[x]$是有限的，那么$y = 1/x$关于$k[x]$就是整的。由@prop:intx-ufd-normal可知，环$k[x]$是整闭的，并且$1/x \notin k[x]$。
3. 方程$x^2 - ux + 1 = 0$的判别式为$u^2 - 4$。不存在$u$上的实数点，当且仅当$-2 < u < 2$。在@prop:nlst-projection中，该域是代数闭域。在$\mathbb{C}$上，该方程对每一个$u$都有一个根。
:::

::: solution exr:nlst-rationals
假设$\mathbb{Q} = \mathbb{Z}[a_1, \dots, a_n]$，并设$c$为各$a_i$的公分母。$\mathbb{Z}[a_1, \dots, a_n]$中的每个元素都具有形式$m/c^N$。设$p$是一个不整除$c$的素数。若$1/p = m/c^N$，则$pm = c^N$，因此$p$整除$c$，矛盾。

第二种证明更简短。由@prop:nlst-z-residue可知，作为环有限生成的域是有限的，而$\mathbb{Q}$是无限的。
:::

::: solution exr:nlst-plane-line
1. 一个$k[x, y, z]$的素理想$\mathfrak{p}$，若$xy, xz \in \mathfrak{p}$，则包含$x$，或者包含$y$和$z$。因此，$A$的每个素理想都包含$(x)$类或$(y, z)$类。这两类是$A$的素理想，且互不包含。极大链在其下端不能再延伸，所以它必从这两者之一开始。
2. 以$(x)$开始的极大链就是$A/(x) \cong k[y, z]$的极大链。由@thm:nlst-dimension可知，它们的长度为$2$。以$(y, z)$开始的极大链是$k[x]$的极大链，长度为$1$。
3. 理想$(x, y - 1, z)$包含$(x)$但不包含$(y, z)$，因为它不包含$y$。所有以它为终点的链都从$(x)$开始，或可延伸至如此。它的高度是其在$k[y, z]$中的高度，即$2$。理想$(x - 1, y, z)$仅包含$(y, z)$，其高度为$1$。理想$(x, y, z)$包含两者。通向它的最长链长度为$2$，因此它的高度是$2$。
:::

::: solution exr:nlst-zariski
1. 设$K = k[a_1]$为一个域。若$a_1$关于$k$是超越的，则$k[a_1]$是多项式环，而多项式环不是域。因此$a_1$是代数的，且$K$是$k$的有限扩张。
2. 域$K$包含$k(a_1)$，而$K = k(a_1)[a_2, \dots, a_n]$关于$k(a_1)$有$n - 1$个生成元。由归纳法可知，它是$k(a_1)$的有限扩张。若$a_1$关于$k$是代数的，则由塔律，$k(a_1)$关于$k$是有限的，$K$也是。
3. 由第2部分，每个带$j \geq 2$的$a_j$都是$k[a_1]$的分式域$k(a_1)$上的代数元。由@lem:intx-denominators，存在非零的$f_j \in k[a_1]$使$f_j a_j$在$k[a_1]$上整。令$f = f_2 \cdots f_n$。元素$z \in K$是$a_2, \dots, a_n$中系数属于$k[a_1]$的多项式。设$N$为它在$a_2, \dots, a_n$中的总次数。则$f^N z$是$fa_2, \dots, fa_n$中系数属于$k[a_1]$的多项式。因此它在$k[a_1]$上整。
4. $1 + a_1f$的一个不可约因子$g$不整除$f$。由第3部分，某个$f^N/g$关于$k[a_1]$是整的。它属于$k(a_1)$，而$k[a_1]$是整闭的，所以$f^N/g \in k[a_1]$。于是$g$整除$f^N$；又因为$g$是素元，它整除$f$，矛盾。因此$a_1$关于$k$是代数的，第2部分就完成了证明。
:::

::: solution exr:nlst-strong
1. 若$(a, c)$是公共零点，便有$a \in V(J)$，所以$f(a) = 0$。于是$1 - tf$在$(a, c)$处的值为$1 - cf(a) = 1$，矛盾。
2. 由弱形式，$1 = \sum_i g_if_i + h\,(1 - tf)$，其中$g_i, h \in P[t]$。对域$k(x_1, \dots, x_n)$的每个元素$u$，存在同态$P[t] \to k(x_1, \dots, x_n)$，它固定$P$并把$t$映到$u$。我们取$u = 1/f$，其中$f \neq 0$。由此得到$1 = \sum_i g_i(x_1, \dots, x_n, 1/f)f_i$。乘以$f^N$，其中$N$至少是每个$g_i$关于$t$的次数。所得等式是$P$中的恒等式，它表明$f^N \in J$。
3. 在$J$的零点处，一个坐标由$xy = 0$可知为$0$，另一个坐标则由$x^2 + y^2 = 0$可知为$0$。因此$V(J)$是原点，而$x + y$在此为零。由于$f^2 = (x^2 + y^2) + 2xy$，证明证书为
$$ 1 = t^2 \cdot (x^2 + y^2) + 2t^2 \cdot xy + (1 + tf)(1 - tf) . $$
作代换$t = 1/f$并乘以$f^2$，得到$f^2 = (x^2 + y^2) + 2xy \in J$。指数$1$仍不够，因为$J$中的非零元素次数至少为$2$。
:::

::: solution exr:nlst-normalization
1. 对于$n = 1$，非零多项式有有限个根，而$k$是无限的。对于$n \geq 2$，将$g = \sum_i g_i x_n^i$写成$g_i \in k[x_1, \dots, x_{n-1}]$。某些$g_i$不为零，因此由归纳法得$g_i(c') \neq 0$对某个$c' \in k^{n-1}$成立。那么$g(c', x_n)$是关于一个变量的非零多项式，且在某点$c_n$处取非零值。在$\mathbb{F}_q$上，多项式$x^q - x$在每一点都为零。
2. 设 $e$ 为 $f$ 的总次数，设 $f_e$ 为其次数为 $e$ 的部分。则 $e \geq 1$，因为 $A \neq 0$。由第1部分可知存在 $c \in k$ 满足 $f_e(c, 1) \neq 0$。令 $b = a_1 - ca_2$。则 $0 = f(b + ca_2, a_2)$ 是关于 $a_2$ 在 $k[b]$ 上的次数为 $e$ 的多项式，其首项系数为常数 $f_e(c, 1)$。因此 $A = k[b][a_2]$ 在 $k[b]$ 上是有限的。若 $b$ 关于 $k$ 是超越的，则 $d = 1$ 且 $y_1 = b$。若 $b$ 关于 $k$ 是代数的，则 $k[b]$ 在 $k$ 上是有限的，$A$ 亦然。于是 $d = 0$。
3. 设$u = x - z$，$v = y - z$。该关系式变为$(u + z)(v + z)z = 1$，即
$$ z^3 + (u + v)z^2 + uvz - 1 = 0 . $$
所以$A \cong \mathbb{Q}[u, v][z]/(z^3 + (u + v)z^2 + uvz - 1)$。这多项式关于$z$是首一的，因此$A$以$1, z, z^2$为$\mathbb{Q}[u, v]$上的基。特别地，$u$和$v$代数无关，且$\mathbb{Q}[u, v]$是一个正规化。
:::

::: solution exr:nlst-z-residue
1. 在特征$p$下，域$L$包含$\mathbb{F}_p$，且$L = \mathbb{F}_p[a_1, \dots, a_n]$。由扎里斯基引理，它是$\mathbb{F}_p$的有限扩张，因此只有有限多个元素。
2. 在特征$0$下，域$L$包含$\mathbb{Q}$，且由扎里斯基引理，$L = \mathbb{Q}[a_1, \dots, a_n]$是$\mathbb{Q}$的有限扩张。由@lem:intx-denominators可知，存在非零整数$c_i$，使得$c_ia_i$关于$\mathbb{Z}$是整的。设$c = c_1 \cdots c_n$。则每个$a_i$关于$\mathbb{Z}[1/c]$都是整的；由@prop:intx-tower可知，$L$也是整的。
3. 由@prop:intx-field可知，环$\mathbb{Z}[1/c]$是一个域。但不整除$c$的素数$p$在其中没有逆元，这一点由@exr:nlst-rationals中的第一种证明可知。因此$L$具有正特征$p$，并且它是有限的。对于$\mathbb{Z}[x_1, \dots, x_n]$的极大理想$\mathfrak{n}$，这一结论适用于$L = \mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$。映射$\mathbb{Z} \to L$的核是$\mathfrak{n} \cap \mathbb{Z} = (p)$。
:::

::: solution exr:nlst-degree-three
1. 在公共零点处，$x^d = 0$给出$x = 0$。接着$f_2 = 0$给出$y^d = 0$，所以$y = 0$。但这样一来$f_3 = 1$。
2. 令$z = 1/t$。由$f_3 = 0$得到$y = t^{d-1}$。由$f_2 = 0$得到$x = y^d t^{d-1} = t^{d(d-1) + (d-1)} = t^{d^2-1}$。所以$a = d^2 - 1$且$b = d - 1$。
3. 作此代换后，证书变成
$$ 1 = g_1(t^{d^2-1}, t^{d-1}, 1/t) \cdot t^{d(d^2-1)} . $$
所以$t^{-(d^3-d)}$出现在第一个因子中。单项式$x^\alpha y^\beta z^\gamma$变成$t^{(d^2-1)\alpha + (d-1)\beta - \gamma}$。因此$g_1$的某个单项式满足$\gamma \geq d^3 - d$和$\deg g_1 \geq d^3 - d$，从而$\deg(g_1f_1) \geq d^3$。当$d \geq 3$时，这就是@eq:nlst-kollar的上界$\max(3, d)^3$，所以对$n = 3$而言，这个上界不能再改进。当$d = 2$时，例子需要次数$8$，而上界为$27$。
:::

::: solution exr:nlst-hilbert
1. 一个非零的$f \in J$不是常数，因为$J$是真理想。域$k$是无限的，因此@lem:nlst-monic的第1部分给出一个线性变量替换，使$f$具有形式$c\,x_n^e + \dots$，其中$c \neq 0$且$e \geq 1$，$f$的总次数。该替换是$P$的自同构。它通过$k^n$的可逆线性映射把理想的零点映过去，因此只需对变换后的理想证明该命题。令$g = f/c$。理想$J'$不包含$1$，所以它是真理想。按假设，它有一个零点$a'$。当$n = 1$时，有$P' = k$和$J' = (0)$，且$k^0$是一个点。
2. 前$e$行包含$x_n^{e-1}f, \dots, x_nf, f$的系数，后$s$行包含$x_n^{s-1}g, \dots, g$的系数。各列对应于幂$x_n^{s+e-1}, \dots, x_n, 1$。把每一列乘以其对应的$x_n$的幂，再将它们全部加到最后一列。这不会改变行列式，最后一列的元素变为$x_n^{e-1}f, \dots, f, x_n^{s-1}g, \dots, g$。沿这一列展开。因此，$R$是$f$与$g$的线性组合，系数属于$P$，且$R \in J$。由于各元素初始时都在$P'$中，故$R \in J \cap P' = J'$。
3. 于是$f_0(a') = 1$且$f_i(a') = 0$，对所有$i \geq 1$成立。设$I_e$是大小为$e$的单位矩阵。在$a'$处，矩阵为
$$ \begin{pmatrix} 0 & I_e \\ T & U \end{pmatrix} , $$
其中$T$的大小为$s$。矩阵$T$是上三角矩阵，对角线元素全为1，因为$g$是首一多项式。所以$R(a') = \pm 1$。但$R \in J'$，而$a'$是$J'$的零点，所以$R(a') = 0$，矛盾。
4. 替换$x_i \mapsto a'_i$（对$i < n$）是从$P$到$k[x_n]$的满同态。因此，满足$f \in J$的多项式$f(a', x_n)$构成$k[x_n]$的一个理想。每个$f \in J$都能写成某个$s \geq 1$，因此根据第3部分，该理想不包含$1$。它是一个主理想$(h)$，且$h \neq 0$，因为$g(a', x_n)$是首一多项式。所以$h$不是常数，它有一个根$b \in k$。于是对所有$f \in J$，$f(a', b) = 0$，且$(a', b)$是$J$的零点。当$J = (0)$时，每个点都是零点，归纳完成。
:::

::: solution exr:nlst-uncountable
1. 单项式$x_1^{\alpha_1} \cdots x_n^{\alpha_n}$的类张成$K$，且单项式有可数多个。
2. 由于$t \notin k$，每个$t - c$在域$K$中均非零。假设$\sum_{j=1}^r \lambda_j/(t - c_j) = 0$，其中$c_j$互不相同且$\lambda_1 \neq 0$。两边乘以$\prod_j (t - c_j)$。则多项式满足$p(t) = 0$。
$$ p(z) = \sum_{j=1}^r \lambda_j \prod_{i \neq j} (z - c_i) \in k[z] . $$
我们有 $p(c_1) = \lambda_1 \prod_{i \neq 1}(c_1 - c_i) \neq 0$，所以 $p \neq 0$。因此 $t$是 $k$上的代数元。由于 $k$是代数闭域，$t \in k$，矛盾。
3. 设$v_1, v_2, \dots$张成$K$。每个元素$1/(t - c)$都属于某个$v_1, \dots, v_N$的张成空间，其中$N$取某个值。对固定的$N$，这个空间至多包含$N$个这样的元素，因为它们线性无关。因此这类元素只有可数多个，而$k$是不可数的。故不存在这样的$t$，从而$K = k$。所以，对$P$的每个极大理想$\mathfrak{m}$，存在$a_i \in k$使得$x_i - a_i \in \mathfrak{m}$，并且$\mathfrak{m} = \mathfrak{m}_a$如正文所述。
4. $\mathbb{Q}$的代数闭包是可数的。因此第2部分中的族是可数的，第3部分不会产生矛盾。
:::

::: solution exr:nlst-compute
当$h = y^2$时，没有满足$N = 0$的解。当$N = 1$时，程序输出$u = 1$和$v = -x - 1$。事实上，
$$ (x^2 + y^2 - 1) - (x + 1)(x - 1) = y^2 . $$
当$h = y$时，它找不到满足$N \leq 4$的解。这并不能说明更大的$N$如何。为证明这一点，令$x = 1$。它把$f$映到$y^2$，把$g$映到$0$，所以$(f, g)$中每个元素都成为$y^2$的倍数。多项式$y$仍为$y$，而它并不是这样的倍数。

所以$(f, g) = (x - 1, y^2)$。唯一的公共零点是$(1, 0)$。根理想包含$x - 1$和$y$，它们生成一个极大理想，因此$\operatorname{rad}(f, g) = (x - 1, y)$。
:::

::: solution exr:nlst-lean
假设说明$f$属于$J$零点集的零点理想。库中的定理把这个理想改写为$J$的根理想，而属于根理想意味着$f$的某个幂属于$J$。

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  have h : f ∈ vanishingIdeal k (zeroLocus k J) := fun a ha => hf a ha
  rw [vanishingIdeal_zeroLocus_eq_radical (K := k) J] at h
  exact h
```
:::
