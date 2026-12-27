---
title: 微分
---

## 函数域的微分

我们想找出给定曲线上的典范类。在$\mathbb{P}^1$上，形式@ex:cdiv-line-form表现为在$\infty$处展开的一个系数。这就是微分的留数。

$k(C)$的一个*导子*是$k$-线性映射$\delta : k(C) \to k(C)$，且满足$\delta(fg) = f\delta(g) + g\delta(f)$。在直线上，一个例子是$d/dt$。这些导子构成$k(C)$上的向量空间。

::: lemma lem:cdiv-derivations (函数域的导子) {lean="none: Mathlib has derivations, but not that the derivations of a function field of transcendence degree 1 form a space of dimension 1, which needs a separating transcendental element"}
$k(C)$的导子空间在$k(C)$上的维数为$1$。
:::

::: proof
由@lem:vdim-separating可知，存在$x$，使$k(C)$在$k(x)$上有限可分。于是对某个$y$，有$k(C) = k(x)(y)$成立（A5，@thm:sepn-primitive-element）。设$G(x, Y)$是$y$在$k(x)$上的最小多项式。则$G_Y(x, y) \ne 0$。对导子$\delta$，有$0 = \delta(G(x, y)) = G_x(x, y)\delta(x) + G_Y(x, y)\delta(y)$。所以$\delta(x)$确定了$\delta(y)$，从而也确定了$\delta$。维数至多为$1$。

反过来，对$a \in k(x)[Y]$，定义$\delta(a(x, y)) = a_x(x, y) - a_Y(x, y) \, G_x(x, y)/G_Y(x, y)$。若$a(x, y) = 0$，则$a = bG$。这时$a_x(x, y) = b(x, y)G_x(x, y)$，且$a_Y(x, y) = b(x, y)G_Y(x, y)$，右边为$0$。所以$\delta$有定义。它是一个导子，且$\delta(x) = 1$。
:::

::: definition def:cdiv-differential (有理微分)
$C$上的**有理微分**是从$k(C)$的导子空间到$k(C)$的$k(C)$-线性映射。对$f \in k(C)$，微分$df$就是映射$\delta \mapsto \delta(f)$。
:::

::: lean def:cdiv-differential
:::

由引理，有理微分构成$k(C)$上的向量空间，维数为$1$。我们有$d(fg) = f \, dg + g \, df$，且对$c \in k$有$dc = 0$。若$dx \ne 0$，则每个有理微分都形如$f \, dx$，其中$f \in k(C)$唯一确定。在特征$0$时，对每个非常数的$x$都有$dx \ne 0$，因为$k(C)$在$k(x)$上可分。在特征$p > 0$时，$d(x^p) = px^{p - 1}dx = 0$。

::: lemma lem:cdiv-uniformizer-differential (某点处的微分) {lean="none: Mathlib has no Taylor series in a uniformizer at a point of a curve, so the differential of f in terms of dt has no statement there"}
设$t$是$p \in C$处的局部参数。

1. $dt \ne 0$.
2. 设$f$在$p$处正则，泰勒级数为$\sum_n c_nt^n$。则$df = h \, dt$，其中$h$在$p$处正则，泰勒级数为$\sum_n nc_nt^{n - 1}$。
:::

::: proof
设$\delta$是非零导子。环$\mathcal{O}_{C,p}$是环$k[y_1, \dots, y_m]$的一个局部化。存在$N \ge 0$，使有限个函数$\delta(y_i)$在$p$处的阶都至少为$-N$。由乘积和商的求导法则，对所有$f \in \mathcal{O}_{C,p}$有$\operatorname{ord}_p\delta(f) \ge -N$。由@prop:tspc-power-series，有$f = \sum_{n < M}c_nt^n + t^Mh_M$，其中对每个$M \ge 1$，$h_M \in \mathcal{O}_{C,p}$。所以
$$ \delta(f) = \Bigl( \sum_{n < M}nc_nt^{n - 1} + Mt^{M - 1}h_M \Bigr) \delta(t) + t^M\delta(h_M) . $$ {#eq:cdiv-derivation-series}
若$\delta(t) = 0$，则$\operatorname{ord}_p\delta(f) \ge M - N$对所有$M$成立。因此$\delta(f) = 0$对所有$f \in \mathcal{O}_{C,p}$成立，且$\delta = 0$，这为假。这证明了第一部分。现在将$\delta$替换为$\delta/\delta(t)$，于是得到$\delta(t) = 1$和$df = \delta(f)dt$。由@eq:cdiv-derivation-series可知，$\delta(f) - \sum_{n < M}nc_nt^{n - 1}$对每个$M$的阶至少为$M - 1 - N$。当$M$足够大时，这表明$\delta(f)$是正则的，并具有所声称的级数。
:::

设$\omega \ne 0$是有理微分，且$\omega = h \, dt$，其中$t$是$p$处的局部参数。我们定义$\operatorname{ord}_p\omega = \operatorname{ord}_ph$。若$s$是另一个局部参数，则$s = c_1t + \dots$，且$c_1 \ne 0$。由第2部分，有$ds = h'dt$，且$h'(p) = c_1 \ne 0$。所以阶数与$t$无关。若$\operatorname{ord}_p\omega \ge 0$，就称$\omega$在$p$处是*正则*的。

这些阶中只有有限多个不是$0$。因为，取$\omega = f \, dx$，并令$\delta$为满足$\delta(x) = 1$的导子。令$k[y_1, \dots, y_m]$为$C$的仿射开子集$U$的环，$x$在其上正则。除$U$的有限子集外，所有$\delta(y_i)$都正则。对这样的点$p$，$\delta$将$\mathcal{O}_{C,p}$映到自身。令$s$为$p$处的素元，且令$dx = a \, ds$。则由引理，$a$在$p$处正则。函数$1/a = \delta(s)$在$p$处也正则，所以$\operatorname{ord}_p dx = 0$。因此我们得到除子
$$ \operatorname{div}\omega = \sum_{p \in C}(\operatorname{ord}_p\omega) \, p , \qquad \operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div}\omega . $$ {#eq:cdiv-differential-divisor}
非零微分的除子构成同一个除子类。

::: example ex:cdiv-cubic-differential (一个没有零点和极点的微分)
在$y^2 = x^3 - x$上且$\operatorname{char} k \ne 2$时，有$2y \, dy = (3x^2 - 1)dx$。设$\omega = dx/y$。若点$(a, b)$处$b \ne 0$，则函数$x - a$是局部参数，而$y$不是$0$。所以$\omega$的阶是$0$。若某点处$y = 0$，则函数$y$是局部参数。那里$\omega = 2 \, dy/(3x^2 - 1)$的阶是$0$，因为$x$是$x^3 - x$的单根。在$O$处，有$x = w^{-2}(1 + wv)$，且$wv$的阶是$4$。所以$dx = (-2w^{-3} + \dots)dw$的阶是$-3$，与$y$相同。$\omega$的阶又是$0$。故$\operatorname{div}(dx/y) = 0$。
:::

## 留数

设 $\omega = h \, dt$ 在 $p$ 处。若 $h$ 在 $p$ 处有阶为 $N$ 的极点，则 $t^Nh$ 有泰勒级数。因此 $h$ 有洛朗级数 $\sum_{n \ge -N}a_nt^n$，其系数属于 $k$。对所有 $n \ne -1$，项 $t^ndt$ 是 $d(t^{n + 1})$ 的倍数，若 $\operatorname{char} k = 0$ 成立。系数 $a_{-1}$ 仍保留。

::: definition def:cdiv-residue (留数)
设$\operatorname{char} k = 0$。有理微分$\omega = h \, dt$在$p$处的**留数**是$\operatorname{Res}_p\omega = a_{-1}$，即$h$在局部参数$t$下（$p$处）的洛朗级数中$t^{-1}$的系数。
:::

::: lean def:cdiv-residue
:::

::: lemma lem:cdiv-residue (留数与$t$的选取无关) {lean="none: Mathlib has Laurent series, but not the invariance of the residue under a change of the variable s = c_1 t + c_2 t^2 + ..."}
令$\operatorname{char} k = 0$。令$s = c_1t + c_2t^2 + \dots \in k[[t]]$，其中满足$c_1 \ne 0$，并令$s'$为其导数。若 Laurent 级数$h = \sum a_nt^n$和$\sum b_ns^n$满足$h = s' \sum b_ns^n$，则$a_{-1} = b_{-1}$。
:::

::: proof
洛朗级数关于$t$的导数没有$t^{-1}$项。对$n \ne -1$，有$s^ns' = (s^{n + 1}/(n + 1))'$，所以该级数没有$t^{-1}$项。对$n = -1$，写$s = tv$，其中$v$是满足$v(0) = c_1$的幂级数。则$s'/s = 1/t + v'/v$，且$v'/v$是幂级数。所以系数是$1$。满足$n \ge 0$的各项合起来是一个幂级数。故$a_{-1} = b_{-1}$。
:::

设$s$是$\mathcal{O}_{C,p}$中的另一个局部参数。由@lem:cdiv-uniformizer-differential得$ds = s'dt$，所以引理表明$\operatorname{Res}_p\omega$是良定义的。若$\omega$在$p$处正则，则它为$0$。该引理还允许级数$s$不是$C$上的函数。下一证明需要这一点。

::: proposition prop:cdiv-residues (留数定理) {lean="none: Mathlib has no residues of rational differentials at the points of a curve, so the residue theorem has no statement there"}
设 $\operatorname{char} k = 0$。对于光滑射影曲线 $C$ 上的每一个有理微分 $\omega$，都有 $\sum_{p \in C}\operatorname{Res}_p\omega = 0$。
:::

::: proof
*直线情形。* 函数$f \in k(t)$是函数$t^j$（$j \ge 0$）与函数$(t - a)^{-j}$（$j \ge 1$）的线性组合。除了第二族中的$j = 1$，都有$f \, dt = dF$，其中$F$是某个函数，且所有留数都是$0$。微分$dt/(t - a)$在$a$处的留数是$1$。在$\infty$处设$u = 1/t$。则$dt = -u^{-2}du$，且$dt/(t - a) = -u^{-1}(1 - au)^{-1}du$的留数是$-1$。它在别处正则。

*化归到直线。* 设$x \in k(C)$不是常数，并把它看作态射$x : C \to \mathbb{P}^1$。设$\omega = f \, dx$，并令$\operatorname{Tr}$为$k(C)$在$k(x)$上的迹。我们对每个$q \in \mathbb{P}^1$证明
$$ \sum_{p \in x^{-1}(q)}\operatorname{Res}_p(f \, dx) = \operatorname{Res}_q(\operatorname{Tr}(f) \, dx) . $$ {#eq:cdiv-trace-residue}
于是，对所有$q$求和，由第一部分得$0$。设$s \in k(x)$是$q$处的局部参数。微分$dx$是$ds$与$k(x)$中一个函数的乘积，且$\operatorname{Tr}$在$k(x)$上是线性的。所以可在@eq:cdiv-trace-residue中把$f \, dx$换成$h \, ds$。

*迹的局部形式。* 设$p \in x^{-1}(q)$和$e = e_p$。设$t$是$p$处的局部参数，则$s = t^ev$，其中$v$是$t$的幂级数，且$v(0) \ne 0$。在特征$0$下，这样的级数有$e$次方根：$k$是代数闭的，我们逐次求出该根的系数，每次除以$e$。所以存在$t$的幂级数$\tau = \tau_p$，其阶为$1$，且$\tau^e = s$。设$h = \sum_jb_j\tau^j$是$h$在$\tau$下（$p$处）的洛朗级数。我们断言
$$ \operatorname{Tr}(h) = \sum_{p \in x^{-1}(q)} \ \sum_i e_p \, b_{ie_p}^{(p)}s^i $$ {#eq:cdiv-trace-series}
是$s$的洛朗级数。两边都与乘以$s$的幂相容，所以可设$h$在$q$上的所有点处正则。我们在证明@thm:cdiv-degree时使用环$B_q$。它是$\mathcal{O}_{\mathbb{P}^1,q}$上的自由模，且$h \in B_q$。所以$\operatorname{Tr}(h)$模$s^M$是乘以$h$在$k[s]/(s^M)$上的自由模$B_q/s^MB_q$上的迹。由中国剩余定理，此模是环$\mathcal{O}_{C,p}/(t^{Me_p}) = k[\tau]/(\tau^{Me_p})$的乘积。这些幂$1, \tau, \dots, \tau^{e_p - 1}$是$k[s]/(s^M)$上的一组基。若$e_p$不整除$j$，则乘以$\tau^j$把这些基元素变为其他基元素的倍数，其迹为$0$。若$j = ie_p$，则它是乘以$s^i$，其迹为$e_ps^i$。这证明了：对每个$M$，@eq:cdiv-trace-series模$s^M$成立。

*结束。* @eq:cdiv-trace-residue的右边是$s^{-1}$在@eq:cdiv-trace-series中的系数，即数$e_pb_{-e_p}^{(p)}$之和。左边，$ds = e\tau^{e - 1}\tau'dt$。所以$h \, ds$属于$\tau$中的级数$\sum_jeb_j\tau^{j + e - 1}$，由@lem:cdiv-residue可知，其留数是满足$j = -e$的系数。这就是$eb_{-e}$。
:::

::: proposition prop:cdiv-canonical (微分给出典范类) {lean="none: Mathlib has no residues of rational differentials at the points of a curve and no duality of repartitions, so this statement is not there"}
设 $\operatorname{char} k = 0$，设 $\omega \ne 0$ 是定义在 $C$ 上的有理微分。该映射
$$ r \mapsto \sum_{p \in C}\operatorname{Res}_p(r_p \, \omega) $$ {#eq:cdiv-residue-pairing}
它是$\Omega$中的非零元素，在@lem:cdiv-form-divisor意义下的除子是$\operatorname{div}\omega$。所以$\operatorname{div}\omega$是典范除子，且每个典范除子都具有这种形式。
:::

::: proof
对几乎所有的$p$，$r_p$和$\omega$都在$p$处正则，所以和是有限的。它关于$r$是$k$-线性的。对$r = f \in k(C)$，由$f\omega$的留数定理，它为$0$。若$r \in \mathcal{R}(\operatorname{div}\omega)$，则每个$r_p\omega$都在$p$处正则，且和为$0$。所以该映射属于$\Omega(\operatorname{div}\omega)$。

设$D$是一个除子，且不满足$\le \operatorname{div}\omega$。则某点$p$处有$n_p(D) \ge m + 1$，其中$m = \operatorname{ord}_p\omega$。设$t$是$p$处的局部参数，且$\omega = (ct^m + \dots)dt$，其中$c \ne 0$。分位$r$在$r_p = t^{-m - 1}$处取此值，在别处为$0$，它属于$\mathcal{R}(D)$，且映射在$r$处取值为$c \ne 0$。所以它不属于$\Omega(D)$。故$\operatorname{div}\omega$是该映射的最大除子，且它是典范除子。典范除子构成一个类，除子$\operatorname{div}(f\omega)$属于这个类。
:::

所以在特征$0$下，由$f \mapsto f\omega$，空间$L(\operatorname{div}\omega)$对应于无极点微分的空间。其维数是亏格。在三次曲线上，这个空间是$k \cdot dx/y$。$r_O \, dx/y$和$r_p \, dx/y$的留数给出@ex:cdiv-cubic-condition的条件$a + b = 0$。

若$\operatorname{char} k = p > 0$会怎样？在@lem:cdiv-residue中我们除以了$n + 1$，而它在$k$中可能是$0$。若$p$整除$e$，级数$s = t^ev$不一定有$e$次方根。两个命题仍成立。在@exr:cdiv-tate中，用另一种方法证明$a_{-1}$与$t$无关，并且在任何特征下留数之和都是$0$。于是@prop:cdiv-canonical的证明无需改动。

## 平面曲线

下一个定理在任意特征下成立，且其证明不使用微分。

::: theorem thm:cdiv-plane-genus (光滑平面曲线的亏格) {lean="none: Mathlib has no Riemann-Roch theorem and no differentials on plane curves with their divisors, so the genus formula has no statement there"}
设$F$是三个变量中次数为$d \ge 1$的光滑齐次多项式（形式），设$C = V(F) \subseteq \mathbb{P}^2$，并设$H$是$C$的直线截影。$C$的亏格是
$$ g = \frac{(d - 1)(d - 2)}{2} , $$ {#eq:cdiv-plane-genus}
且$(d - 3)H$是一个典范除子。
:::

::: proof
由@cor:bzt-smooth-irreducible，$C$不可约，且$I(C) = (F)$（@prop:tspc-smooth-form）。设$L$是一个线性形式，它不在$C$上恒为$0$。可取$H = \operatorname{div} L$。则$\deg H = d$。

*第 1 步。空间$L(mH)$（$m \ge 0$）。* 形式$G \in S_m$给出函数$G/L^m \in L(mH)$。当且仅当$F$整除$G$时，该函数为$0$。我们证明每个非零的$f \in L(mH)$都具有这种形式。写$f = A/B$，其中形式$A$和$B$的次数同为$b$，且$B$不在$C$上恒为$0$（@prop:mrat-function-field）。若$b = 0$，则把两者都乘以$L$，于是$b \ge 1$。由假设$\operatorname{div}(AL^m) - \operatorname{div} B = \operatorname{div} f + mH \ge 0$。这意味着在每个$p \in C$处$i_p(F, AL^m) \ge i_p(F, B)$。形式$F$不可约且不整除$B$，所以$F$与$B$无公因子。$C$的所有点都是$F$上的光滑点。由@cor:bzt-noether-smooth
$$ AL^m = PF + QB $$ {#eq:cdiv-noether}
可得形式$P$和$Q$，且$\deg Q = m$。在$C$上，这给出$f = A/B = Q/L^m$。

*第二步：亏格。* 由第一步可知，$l(mH) = \dim S_m - \dim S_{m - d}$，其中$S_j = 0$适用于$j < 0$。对于$m \ge d - 2$，公式$\dim S_{m - d} = (m - d + 1)(m - d + 2)/2$成立，也适用于$m = d - 1$和$m = d - 2$，其中两边均为$0$。所以
$$ l(mH) = \frac{(m + 1)(m + 2) - (m - d + 1)(m - d + 2)}{2} = dm + 1 - \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-plane-count}
由于$\deg mH = dm$，黎曼定理的第二部分（对很大的$m$）给出亏格。

*第 3 步。典范类。* $(d - 3)H$的次数是$d(d - 3) = (d - 1)(d - 2) - 2 = 2g - 2$。若$d \ge 3$，则由第 1 步得$l((d - 3)H) = \dim S_{d - 3} = (d - 2)(d - 1)/2 = g$。若$d \le 2$，则$g = 0$。两种情形下都有$l((d - 3)H) \ge g$，且@lem:cdiv-canonical-test适用。
:::

$g$是@fig:cdiv-genus-table中单项式的个数。由下文@prop:cdiv-plane-differentials可知，这些单项式与一个微分的乘积构成无极点微分的一个基。

::: figure fig:cdiv-genus-table {fig=g7-cdiv-genus-table width=0.95}
次数为$d$的光滑平面曲线，其亏格等于满足$i + j \le d - 3$的单项式$x^iy^j$的个数。对$d = 1, \dots, 7$，其亏格依次为$0, 0, 1, 3, 6, 10, 15$。而数$2, 4, 5, 7, 8, 9$不会出现。
:::

曲线$y^2 = x^5 - 1$在$\operatorname{char} k \ne 2, 5$时的亏格为$2$。因此它不同构于任何光滑平面曲线。

::: proposition prop:cdiv-plane-differentials (平面曲线上的微分) {lean="none: Mathlib has no differentials on plane curves with their divisors, so the differential dx/f_y has no statement there"}
设$C = V(F)$如@thm:cdiv-plane-genus中所述，并假设$z$不整除$F$。设$f(x, y) = F(x, y, 1)$，$H_\infty = \operatorname{div} z$。则$f_x \, dx = -f_y \, dy$在$C$上成立，且微分
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$ {#eq:cdiv-plane-differential}
的除子为$(d - 3)H_\infty$。无极点微分是$h\omega$，其中$h$是$x$和$y$的多项式，次数至多为$d - 3$。
:::

::: proof
第一个方程是$df = 0$。函数$f_x$和$f_y$在$C$上不同时为$0$，因此@eq:cdiv-plane-differential中两个表达式至少有一个有意义；若两者都有意义，则它们一致。设$p = (a, b)$为仿射曲线上的点。若$f_y(p) \ne 0$，则$p$处的切线不是$x = a$，且$x - a$是局部参数（@thm:pcrv-dvr）。所以$\operatorname{ord}_p\omega = 0$。若$f_y(p) = 0$，则$f_x(p) \ne 0$，且$y - b$是局部参数。同样有$\operatorname{ord}_p\omega = 0$。

设$p \in C$是满足$z = 0$和$x \ne 0$的点。在该点取$u = z/x$和$v = y/x$，于是在仿射坐标中$x = 1/u$和$y = v/u$。曲线在该点的方程为$\tilde f(u, v) = F(1, v, u) = u^df(1/u, v/u)$。因此$\tilde f_v = u^{d - 1}f_y$，且
$$ \omega = \frac{dx}{f_y} = \frac{-u^{-2} \, du}{u^{1 - d}\tilde f_v} = -u^{d - 3} \, \frac{du}{\tilde f_v} . $$ {#eq:cdiv-differential-infinity}
由证明的前半部分，$du/\tilde f_v$在$p$处的阶为$0$。所以$\operatorname{ord}_p\omega = (d - 3)\operatorname{ord}_pu$，且$\operatorname{ord}_pu$是$p$在$H_\infty$中的系数。若$\tilde f_v = 0$在$C$上成立，则用$-dv/\tilde f_u$代替$du/\tilde f_v$；用$dy$和$f_x$的计算类似。若$x = 0$在$p$处成立，则$y \ne 0$，并交换$x$与$y$。

微分$h\omega$无极点当且仅当$h \in L((d - 3)H_\infty)$。若$d \ge 3$，则由上一个证明的第一步（取$L = z$），这些正是形如$G$、次数为$d - 3$的$G/z^{d - 3}$，即次数至多为$d - 3$的多项式$h(x, y)$。若$d \le 2$，两个集合都等于$\{ 0 \}$。
:::

::: example ex:cdiv-fermat-quartic (费马四次曲线)
设$F = x^4 + y^4 + z^4$，$\operatorname{char} k \ne 2, 3$。偏导数$4x^3, 4y^3, 4z^3$没有公共零点，因此$F$是光滑的。亏格为$3$，且$K = H$：典范除子$\ge 0$都是直线截出的除子。所以$\varphi_K$是包含映射$C \subseteq \mathbb{P}^2$，至多相差一个坐标变换（@fig:cdiv-canonical）。这对每条光滑平面四次曲线都成立。

$C$上满足$xyz = 0$的点是特殊的。满足$x = 0$的点有$4$个，共$12$个。设$p = [0 : b : c]$满足$b^4 = -c^4$。在$p$处的切线是$b^3y + c^3z = 0$，即$cy = bz$。在这条直线上$y^4 + z^4 = 0$，因此$F$的限制是$x^4$。该切线与$C$只交于$p$，且$4p$是典范除子。$F$的二阶偏导数构成的行列式为$12^3x^2y^2z^2$，它在$C$上的除子为
$$ \operatorname{div}(x^2y^2z^2) = 2 \sum_{xyz(p) = 0}p , \qquad \deg = 6 \cdot 4 = 24 = 2 \cdot 12 . $$ {#eq:cdiv-fermat-flexes}
所以每个拐点（共$12$个）在$24$中计两次。
:::

::: figure fig:cdiv-canonical {fig=g7-cdiv-canonical width=0.62}
光滑平面四次曲线与一条直线的实点。直线上的四个点构成典范除子，映射$\varphi_K$是曲线到平面的包含映射。对于其他四次曲线或直线，这四个点中有些不是实点。
:::

::: check chk:cdiv-differentials
1. 求$dy$在$y^2 = x^3 - x$上的除子，设$\operatorname{char} k \ne 2, 3$。
2. 求$\omega = \frac{dt}{t^2 - 1}$在$\mathbb{P}^1$上、特征为$0$时的所有留数。
3. 设$p$是费马四次曲线的$12$个特殊点之一。求$l(4p)$和$l(3p)$。
:::
