---
title: 微积分基本定理
---

对于连续的 $f$，微积分基本定理说明了两件事：$F(x) = \int_a^x f$ 有 $F' = f$，且当 $F'$ 连续时有 $\int_a^b F' = F(b) - F(a)$。对于勒贝格积分，第一条成立几乎处处。第二条需要对 $F$ 施加比连续性更强的条件。

::: definition def:ldiff-absolutely-continuous (绝对连续函数)
设 $F : [a, b] \to \mathbb{R}$ 是定义在闭有界区间上的一个函数。它是一个**绝对连续函数**，当且仅当对于每一个 $\varepsilon > 0$，都存在 $\delta > 0$，使得
$$ \sum_{i=1}^{k} |F(b_i) - F(a_i)| < \varepsilon $$
对每一族总长度满足 $\sum_i (b_i - a_i) < \delta$ 的有限个互不相交区间 $(a_i, b_i) \subseteq [a, b]$，都有
:::

当$k = 1$时，绝对连续函数是一致连续的。满足$|F(x) - F(y)| \le L |x - y|$的利普希茨函数是绝对连续的，取$\delta = \varepsilon / L$。若$f \in L^1[a, b]$，则函数$F(x) = \int_a^x f$是绝对连续的：由@thm:lint-absolute-continuity取$\delta$以适用于$|f|$，再取这些区间的并集。绝对连续函数的和与数乘仍是绝对连续的。

::: proposition prop:ldiff-cantor (康托函数)
康托函数$c$在$[0, 1]$上连续且单调递增，并且$c' = 0$几乎处处成立。它不是绝对连续的，且
$$ \int_0^1 c'(x) \, dx = 0 < 1 = c(1) - c(0) . $$
:::

::: proof
每个$x \in [0, 1] \setminus C$都位于从$[0, 1]$中某一阶段被移除的开区间内，$c$在该区间上为常数（@prop:bv-cantor-function），所以$c'(x) = 0$。康托集$C$是零测集（@ex:leb-cantor-null）。第$C_j$阶段由$2^j$个互不相交的闭区间$[s_i, t_i]$组成，这些区间的总长度为$(2/3)^j$。由于$c$在这些区间之间的空隙上为常数，所以$\sum_i (c(t_i) - c(s_i)) = c(1) - c(0) = 1$。总长度趋于$0$，而总和保持为$1$，因此不存在适用于$\varepsilon = 1$的$\delta$（@fig:ldiff-cantor）。
:::

::: figure fig:ldiff-cantor {fig=n6-ldiff-cantor width=0.95}
左图：康托函数$c$（墨线），x 轴上标出$C_3$中的区间（强调色）。函数只在这些区间上上升。右图：对$j = 0, \dots, 8$，$C_j$中的区间（强调色）的总长度$(2/3)^j$，以及$c$在这些区间上的总上升量$1$（墨线）。
:::

::: theorem thm:ldiff-ftc (勒贝格积分的微积分基本定理)
设 $a < b$。

1. 若$f \in L^1[a, b]$且$F(x) = \int_a^x f$，则对$f$的每个勒贝格点$x \in (a, b)$，都有$F'(x) = f(x)$，从而几乎处处成立。
2. 一个函数$F : [a, b] \to \mathbb{R}$是绝对连续的，当且仅当它几乎处处可导，$F' \in L^1[a, b]$，且
$$ F(x) = F(a) + \int_a^x F'(t) \, dt \qquad \text{for every } x \in [a, b] . $$ {#eq:ldiff-ftc}
:::

::: proof
对第 1 部分，在$[a, b]$之外令$f = 0$。当$h > 0$时，
$$ \Big| \frac{F(x + h) - F(x)}{h} - f(x) \Big| = \Big| \frac1h \int_x^{x + h} (f(y) - f(x)) \, dy \Big| \le \frac{1}{h} \int_{x - h}^{x + h} |f(y) - f(x)| \, dy , $$
它等于$B(x, h)$上平均值的两倍，并趋于$0$。$h < 0$的情形相同。

在第 2 部分中，如前所见，函数@eq:ldiff-ftc是绝对连续的。现在设$F$是绝对连续的。它是有界变差的（@exr:ldiff-ac-bv），所以其变差函数$v(x) = V_a^x(F)$有定义。取互不相交的$(a_i, b_i)$，其总长度小于$\delta$，并在每个$[a_i, b_i]$上取一个划分$P_i$。所有$P_i$中的各段合在一起，仍是互不相交的区间，总长度小于$\delta$，所以$\sum_i V(F, P_i) < \varepsilon$。取上确界，得$\sum_i (v(b_i) - v(a_i)) \le \varepsilon$。因此$v$是绝对连续的；@thm:bv-jordan中的两个增函数$F_+$和$F_-$也是绝对连续的，且满足$F = F(a) + F_+ - F_-$。

设$G$在$[a, b]$上单调递增且绝对连续。在$a$左侧令$G = G(a)$，在$b$右侧令$G = G(b)$，并令$\mu_G$为其勒贝格-斯蒂尔杰斯测度（@thm:omeas-stieltjes）。由于$G$连续，所以$\mu_G((s, t)) = G(t) - G(s)$。令$m(A) = 0$，取$\delta$适用于$\varepsilon$。存在开区间$I_1, I_2, \dots$覆盖$A$，其总长度小于$\delta$（@def:omeas-lebesgue-outer）。对每个$k$，$I_1 \cup \dots \cup I_k$是若干个互不相交的开区间$(c_j, d_j)$的并，总长度小于$\delta$。把这些区间截到$[a, b]$上，不改变上升量$G(d_j) - G(c_j)$，因此$\mu_G(I_1 \cup \dots \cup I_k) < \varepsilon$。当$k \to \infty$时，有$\mu_G(A) \le \varepsilon$。因此$\mu_G \ll m$，而由@thm:radn-radon-nikodym得$g \ge 0$，其中$\mu_G = g \cdot m$。于是$G(x) - G(a) = \mu_G((a, x]) = \int_a^x g$，其中$\int_a^b g = G(b) - G(a)$。

将上述结论用于$F_+$和$F_-$，其密度分别为$g_+$和$g_-$。则$F(x) = F(a) + \int_a^x f$，且$f = g_+ - g_- \in L^1[a, b]$。由第 1 部分，$F' = f$几乎处处成立，由此推出@eq:ldiff-ftc。
:::

因此，绝对连续函数是其导数的积分；康托函数则表明，仅有连续性和几乎处处成立的$F' = 0$还不够。第 1 章要求的是有界导数的积分。

::: corollary cor:ldiff-bounded-derivative (有界导数)
设$F$在$[a, b]$的每一点可导，在$a$和$b$处有单侧导数，并设$|F'| \le L$。则$F'$可积，且$\int_a^b F' = F(b) - F(a)$。
:::

::: proof
由中值定理$|F(x) - F(y)| \le L |x - y|$，所以$F$是利普希茨函数，从而绝对连续。@thm:ldiff-ftc的第 2 部分给出结论。导数可测：在$[a, b)$上，它是连续函数$k (F(x + \frac1k) - F(x))$的极限，其中$F = F(b)$且位于$b$右侧；单个点不影响可测性。
:::

这里引用沃尔泰拉函数@rem:riem-volterra$W$。它在$[0, 1]$上有有界导数，因此对勒贝格积分有$\int_0^1 W' = W(1) - W(0)$，而黎曼积分$W'$不存在。

::: check chk:ldiff-ftc
1. 设$f = \mathbf{1}_{[0, 1/2]}$在$[0, 1]$和$F(x) = \int_0^x f$上。在哪些点处有$F' = f$？
2. 为什么有跳跃的函数不是绝对连续的？
3. 康托函数是利普希茨函数吗？
:::
