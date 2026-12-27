---
title: Z变换
---

第5.1节中的两个级数在平面上的不同区域收敛。每个信号都有其对应的区域。

## 定义

::: definition def:ztrf-z-transform (Z变换，收敛区域)
设$x$为一个信号。它的**z变换**是
$$ X(z) = \sum_{n \in \mathbb{Z}} x[n]\, z^{-n} , $$ {#eq:ztrf-transform}
在每个使得级数绝对收敛的$z \in \mathbb{C} \setminus \{0\}$处有定义。$x$的**收敛区域**是其在$\mathbb{C} \setminus \{0\}$中绝对收敛的最大的开子集。
:::

::: lean def:ztrf-z-transform
:::

信号$x = (3, 0, 1)$在时刻$-1, 0, 1$处有$X(z) = 3z + \frac1z$。每一个有限信号的区域是$\mathbb{C} \setminus \{0\}$。

在单位圆上，$X(e^{i\omega}) = \sum_n x[n] e^{-in\omega} = \hat x(\omega)$。所以$\hat x$是@def:ltis-frequency-response的z变换在单位圆上的限制。而$X(\rho e^{i\omega})$是信号$x[n] \rho^{-n}$的变换$\hat x$。

$z$处的绝对收敛仅取决于$|z|$，因此该区域是围绕$0$的若干圆的并集。它由两个数$r, R \in [0, \infty]$描述：
$$ r = \limsup_{n \to \infty} |x[n]|^{1/n} , \qquad \frac1R = \limsup_{n \to \infty} |x[-n]|^{1/n} . $$ {#eq:ztrf-radii}

::: proposition prop:ztrf-region (该区域是圆环) {lean="none: the annulus of convergence needs the root test for two sided Laurent series with the radii of eq:ztrf-radii, which Mathlib does not have"}
设$x$为一个信号，设$r$和$R$为@eq:ztrf-radii的个数。

(a) 级数@eq:ztrf-transform在$r < |z| < R$时绝对收敛。它在$0 < |z| < r$时不绝对收敛，在$|z| > R$时也不绝对收敛。

(b) 若 $r < R$，收敛区域是环域 $r < |z| < R$。在此区域内 $X$是全纯的，且 @eq:ztrf-transform是其围绕 $0$的洛朗级数。若 $r \ge R$，则该区域为空集。

若两个信号在包含于两者区域的公共环域$r' < |z| < R'$内具有相同的z变换，则它们相等。
:::

::: proof
(a) 从$n \ge 0$的和是关于$\frac1z$的幂级数，其系数为$x[n]$。根据柯西-哈达玛公式（@thm:cps-cauchy-hadamard），它在$|\frac1z| < \frac1r$处绝对收敛，且当$|\frac1z| > \frac1r$时，其各项不趋于$0$。从$n < 0$的和是关于$z$的幂级数，其系数为$x[-n]$。它在$|z| < R$处绝对收敛，且当$|z| > R$时，其各项不趋于$0$。

(b) 对于$r < R$，该区域包含由（a）得到的开环域，且其中的其他点都位于两个圆之一上。包含此种点的开集含有圆两侧的点，而其中一侧被（a）排除。这两个幂级数全纯，所以$X$也全纯。对于$r \ge R$，其和最多在$|z| = r = R$处绝对收敛，而圆周的子集没有开的部分。

（c）一个函数在环域上的洛朗级数是唯一的（@prop:laur-uniqueness）。
:::

该命题并未涉及边界上的两个圆，一般情况下没有任何结论成立。信号$x[n] = 1$和$x[n] = \frac{1}{(n+1)^2}$对应于$n \ge 0$，其中$x[n] = 0$对应于$n < 0$，两者都具有区域$|z| > 1$。在圆$|z| = 1$上，第一个级数永不收敛，而第二个级数总是收敛。

该区域可以为空。常数信号 $x[n] = 1$ 对所有 $n$ 都取此值，它满足 $r = R = 1$，且其级数对任何 $z$ 都不收敛。信号 $\frac{1}{1 + n^2}$ 也满足 $r = R = 1$。其级数在单位圆上绝对收敛，在其他任何地方都不收敛，因此它有变换 $\hat x$，但没有环域。

## 一个公式，两个信号

::: example ex:ztrf-two-sequences (两个序列由一个公式给出)
设 $a \ne 0$。信号 $u[n] = a^n$ 在 $n \ge 0$ 时取此值，在 $n < 0$ 时 $u[n] = 0$，其变换为 $U(z) = \sum_{n \ge 0} \big( \frac az \big)^n = \frac{1}{1 - a/z}$，收敛于 $|z| > |a|$。信号 $v[n] = -a^n$ 在 $n < 0$ 时取此值，在 $n \ge 0$ 时 $v[n] = 0$，其变换为
$$ V(z) = -\sum_{m \ge 1} \Big( \frac za \Big)^m = -\frac{z/a}{1 - z/a} = \frac{1}{1 - a/z} \qquad (|z| < |a|) . $$
公式相同，区域分别是过 $a$ 的圆的圆外和圆内。当 $a = 0.7$ 时，只有 $u$ 属于 $\ell^1$；当 $a = 1.5$ 时，只有 $v$。
:::

所以，z变换是一个公式加上一个环域。环域内没有极点，因为 $X$ 在其中全纯。有理函数的各极点所在圆周把平面分成若干环域，每个信号对应其中一个。见 @fig:ztrf-regions。

::: figure fig:ztrf-regions {fig=c6-ztrf-regions width=1}
三个信号（上方）及其收敛域（下方，灰色），单位圆以虚线表示，极点以十字标记。（a）$0.7^n$对应$n \ge 0$的收敛域在通过$0.7$的圆之外。（b）$-1.5^n$对应$n < 0$的收敛域在通过$1.5$的圆之内。（c）两个信号之和的收敛域位于两个圆之间的环形区域。
:::

如果该区域包含单位圆，则$x \in \ell^1$。对$\frac{1}{1+n^2}$而言，其逆命题不成立。对于第5.3节的递推关系，该命题成立。

## 规则

::: proposition prop:ztrf-rules (z变换的规则）{lean="none: 本库仅包含（a）和（b）部分的变换), not the regions and the other rules"}
设 $x$ 和 $y$ 的变换分别为 $X$ 和 $Y$，收敛区域 $A_x$ 和 $A_y$ 非空，且设 $c \in \mathbb{C} \setminus \{0\}$。

（a）对于$k \in \mathbb{Z}$，移位后的信号$S^k x$的变换为$z^{-k} X(z)$，其区域为$A_x$。

(b) 信号 $c^n x[n]$ 的变换为 $X(z/c)$，区域为 $|c| A_x$。

(c) 信号 $n\, x[n]$ 的变换为 $-z X'(z)$，区域为 $A_x$。

（d）如果$A_x \cap A_y$非空，则对于$\alpha, \beta \in \mathbb{C}$，信号$\alpha x + \beta y$的变换为$\alpha X + \beta Y$，其区域包含$A_x \cap A_y$。

（e）如果$A_x \cap A_y$非空，则对每个$n$，和$\sum_k x[k]\, y[n-k]$绝对收敛。$x * y$的变换是$X(z)\, Y(z)$，其区域包含$A_x \cap A_y$。
:::

::: proof
(a) 部分是@exr:ztrf-shift。对于 (b)，$\sum_n c^n x[n] z^{-n} = \sum_n x[n] (z/c)^{-n}$。部分 (d) 增加了两个绝对收敛的级数。

（c）洛朗级数可以在其环域内逐项求导，所以 $-zX'(z) = \sum_n n\, x[n] z^{-n}$。由于 $n^{1/n} \to 1$，因子 $n$不会改变数值 $r$ 和 $R$ 中的 @eq:ztrf-radii。

(e) 设 $z \in A_x \cap A_y$。所有项非负，因此可以任意顺序相加：
$$ \sum_n \sum_k |x[k]\, y[n-k]|\, |z|^{-n} = \Big( \sum_k |x[k]| |z|^{-k} \Big) \Big( \sum_m |y[m]| |z|^{-m} \Big) < \infty . $$
所以对每个$n$，内层求和是有限的，同样的换序操作去掉括号得到$X(z) Y(z)$。
:::

第(e)部分把卷积变成乘积，和@eq:ltis-product-rule在圆上的做法一样，但它对增长的信号也适用。

(d) 和 (e) 中的区域可以大于交集。设 $x[n] = 2^n$ 对应 $n \ge 0$，区域为 $|z| > 2$，并设 $y = \delta - 2S\delta$。则 $X(z) Y(z) = \frac{1}{1 - 2/z} \cdot \big( 1 - \frac2z \big) = 1$，因此 $x * y = \delta$，其区域是全部的 $\mathbb{C} \setminus \{0\}$。$Y$ 的零点消除了 $X$ 的极点。

## 回到信号

::: theorem thm:ztrf-inversion (z变换的逆变换) {lean="none: the inversion formula needs the circle integral of a Laurent series on an annulus term by term, which Mathlib does not give in this form"}
设$x$有一个非空收敛区域$A$。设$\rho$为半径$\{ |z| = \rho \} \subset A$，圆周$|z| = \rho$沿逆时针方向绕行一圈。则对每一个$n \in \mathbb{Z}$
$$ x[n] = \frac{1}{2\pi i} \oint_{|z| = \rho} X(z)\, z^{n-1}\, dz . $$ {#eq:ztrf-inversion}
若$X$可延拓为包含圆盘$|z| \le \rho$的开集上的函数，且在其中有穷多个奇点，则
$$ x[n] = \sum_{|p| < \rho} \operatorname{Res}\big( X(z)\, z^{n-1},\, p \big) , $$ {#eq:ztrf-residues}
其中求和遍历$X(z) z^{n-1}$在圆盘$|z| < \rho$中的奇点$p$，若$p = 0$是其中之一，也包括在内。
:::

::: proof
由@prop:ztrf-region，$X(z) = \sum_m x[-m]\, z^m$是$X$在$A$上的洛朗级数。由@thm:laur-laurent，其$z^m$项的系数为$\frac{1}{2\pi i} \oint X(z)\, z^{-m-1}\, dz$，且该圆可在区域内取任意半径。代入$m = -n$。这是@eq:ztrf-inversion。第二个公式是函数$X(z)\, z^{n-1}$的留数定理（@thm:res-residue-theorem）。圆上无奇点，因为它位于$A$内。
:::

对于$\frac{1}{1 - a/z}$，在$a$之外的圆给出 @ex:ztrf-two-sequences 的信号$u$，在$a$之内的圆给出$v$。对于$\rho = 1$和$z = e^{i\omega}$，这给出逆变换公式@eq:ltis-inversion。

::: example ex:ztrf-inversion (一个双极点)
设 $X(z) = \frac{1}{(1 - 0.5/z)^2}$ 在区域 $|z| > 0.5$ 上。对于 $n \ge 0$，函数 $X(z) z^{n-1} = \frac{z^{n+1}}{(z - 0.5)^2}$ 有一个奇点，即在 $0.5$ 处的 $2$ 阶极点。由 @prop:res-higher-pole，其留数是 $z^{n+1}$ 在 $0.5$ 处的导数，所以 $x[n] = (n+1)\, 0.5^n$。对于 $n < 0$，令 $\rho \to \infty$，代入 @eq:ztrf-inversion。积分至多为 $C \rho^n$，它趋于 $0$，所以 $x[n] = 0$。前几项样本为 $1, 1, 0.75, 0.5, 0.3125$。
:::

::: check chk:ztrf-transform
1. 求 $x[n] = 0.5^{|n|}$ 的变换和收敛区域。它有两个极点吗？
2. $\frac{1}{1 - 0.5/z} + \frac{1}{1 - 3/z}$ 这个公式属于三个信号。说出它们的区域。其中哪个属于 $\ell^1$？
3. 用@prop:ztrf-rules[(c)]求$n\, a^n$的变换，其中$n \ge 0$。
:::
