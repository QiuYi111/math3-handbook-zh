---
title: 四个运算符
---

N3 用界 $\lVert T x \rVert \le C \lVert x \rVert$（@def:nsp-bounded-operator）定义了赋范空间之间的有界线性映射 $T \colon X \to Y$。我们也称它为有界算子，并用 $B(X, Y)$ 表示这类映射的空间，用 $B(X)$ 表示 $B(X, X)$。N3 把这个空间记作 $L(X, Y)$。本节定义本书中的四个算子，并在若干函数和序列上计算它们。

## 积分算子

分析中的许多算子是把函数与一个二元函数作积分而得到的。

::: definition def:bop-integral-operator (积分算子)
设$I$和$J$为区间，设$k$为定义在$J \times I$上的可测函数。假设对每个$f \in L^2(I)$，积分
$$ (T_k f)(x) = \int_I k(x, y) \, f(y) \, dy $$
对几乎每一个$x \in J$都绝对收敛，且$T_k$是将$L^2(I)$映射到$L^2(J)$的有界算子。则$T_k$是核为$k$的**积分算子**。
:::

::: lean def:bop-integral-operator
:::

本节中，“核”有两层含义。积分算子的核是函数$k$，线性映射$T$的核是子空间$\ker T = \{ x : T x = 0 \}$。第3.2节说明，每一个$k \in L^2([0, 1]^2)$在$L^2[0, 1]$上定义了一个积分算子（@prop:bop-kernel-bound）。

::: definition def:bop-volterra (Volterra 算子)
**Volterra 算子**是 $L^2[0, 1]$ 上的算子 $V$，其中
$$ (V f)(x) = \int_0^x f(y) \, dy . $$
它是积分算子，核 $k(x, y) = 1$ 在 $y < x$ 时取此值，而核 $k(x, y) = 0$ 在 $y \ge x$ 时取此值。
:::

::: lean def:bop-volterra
:::

由柯西-施瓦茨不等式，$|V f(x)| \le \sqrt{x} \, \lVert f \rVert$，所以 $V f$ 是连续函数，且 $V f(0) = 0$。每作用一次 $V$，幂的次数就升高一次：
$$ V 1 = x , \qquad V^2 1 = \frac{x^2}{2} , \qquad V^n 1 = \frac{x^n}{n!} . $$
函数 $V^n 1$ 趋于 $0$ 的速度比 $\lambda^n$ 快，对每个 $\lambda > 0$ 都如此。第3.3节表明，这种衰减对每个 $f$ 的 $V^n f$ 都成立，并用它来求 $I - V$ 的逆。

弦的算子是 $L^2[0, 1]$ 上的积分算子 $K$，其核为
$$ k(x, y) = \min(x, y) - x y = \begin{cases} y (1 - x), & y \le x, \\ x (1 - y), & y > x . \end{cases} $$
该核在正方形边界上为 $0$，它是对称的，在点 $(\frac12, \frac12)$ 处最大，值为 $\frac14$。@fig:bop-kernel 画出了它的等值线。每条等值线由两段双曲线弧组成，$y (1 - x) = c$ 在对角线下方，$x (1 - y) = c$ 在其上方。

::: figure fig:bop-kernel {fig=n7-bop-kernel width=0.6}
$K$ 在单位正方形上的等值线 $\min(x, y) - x y = c$，其中 $c = 0.02, 0.06, \dots, 0.22$。该核在 $(\frac12, \frac12)$ 处最大，在边界上为 $0$，并沿对角线有一条脊。
:::

对连续的$f$f，函数$u = K f$是
$$ u(x) = (1 - x) \int_0^x y \, f(y) \, dy + x \int_x^1 (1 - y) \, f(y) \, dy . $$
然后 $u(0) = u(1) = 0$。求两次导数。在$u'$中，来自变动上下限的项相互抵消，$u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$。所以$u = K f$满足$-u'' = f$，且$u(0) = u(1) = 0$，即弦的振动问题。对于$f = 1$，$K 1 = x (1 - x)/2$。

## 平移与乘法

简单序列算子只是移动各项。

::: definition def:bop-shift (移位算子)
设$1 \le p \le \infty$。在$\ell^p$上的**右移** $S$和**左移** $S^*$是
$$ S (x_1, x_2, x_3, \ldots) = (0, x_1, x_2, \ldots) , \qquad S^* (x_1, x_2, x_3, \ldots) = (x_2, x_3, x_4, \ldots) . $$
它们每个都是**移位算子**。
:::

::: lean def:bop-shift
:::

右移保持范数，$\lVert S x \rVert_p = \lVert x \rVert_p$，而左移只能使它变小。这两个映射互不为逆。$S^* S = I$，但$S S^* x = (0, x_2, x_3, \ldots)$把第一项换成$0$。在$\ell^2$中，和式$\langle S x, y \rangle = \sum_k x_k y_{k+1} = \langle x, S^* y \rangle$表明$S^*$是$S$的伴随算子，就像A2中的矩阵一样（@def:cip-adjoint）。这解释了名称的由来。

::: example ex:bop-shift-geometric (一个序列及其移位)
设$x = (1, \frac12, \frac14, \ldots)$，其中$x_k = 2^{1-k}$。则$S x = (0, 1, \frac12, \ldots)$，且$S^* x = (\frac12, \frac14, \ldots) = \frac12 x$。所以$x$是$S^*$的特征向量，特征值为$\frac12$。在$\ell^2$中，$\lVert x \rVert_2^2 = \sum_{k \ge 0} 4^{-k} = \frac43$。@fig:bop-shift用条形显示$x$、$S x$和$S^* x$。
:::

::: figure fig:bop-shift {fig=n7-bop-shift width=0.8}
序列$x_k = 2^{1-k}$在$k = 1, \dots, 8$处画成条形，并画出它的右移$S x$和左移$S^* x$。右移在前面放上$0$。左移去掉第一项，在这里把序列减半。
:::

::: definition def:bop-multiplication (乘法算子)
设 $g \in L^\infty[0, 1]$。在 $L^2[0, 1]$ 上的**乘法算子** $M_g$ 为 $(M_g f)(x) = g(x) f(x)$。我们用 $M$ 表示 $M_g$ 与 $g(x) = x$ 的乘积。
:::

::: lean def:bop-multiplication
:::

由于$|g f| \le \lVert g \rVert_\infty |f|$几乎处处成立（@def:lsp-ess-sup），$\lVert M_g f \rVert \le \lVert g \rVert_\infty \lVert f \rVert$，所以$M_g$有界。乘法算子相当于对角矩阵，只是用值$g(x)$代替对角元素。

## 本章的问题

四个算子引出五个问题，每一节回答其中一个。

1. 每个算子的范数是多少？第3.2节求出了$S$、$M$、$V$和$K$的范数，并给出了积分算子的Schur判别法。
2. 方程$T f = g$何时有唯一解，且$f$的大小由$g$控制？第3.3节讨论$I - \lambda V$的求逆。
3. 有界线性泛函是什么样子的？第3.4节和第3.5节对$\ell^p$、$c_0$和$C[0, 1]$作出了回答。
4. 算子的值域是闭的吗？第3.6节说明，$V$和$M$的值域不是闭的。
5. 两个赋范空间何时相同？第3.7节表明$\ell^2$和$L^2[0, 1]$是相同的。

::: check chk:bop-examples
1. 求$V x^2$、$M x^2$和$K x^2$。
2. 求 $S^* S x$ 和 $S S^* x$ 对 $x = (1, 2, 3, 0, 0, \ldots)$ 的值。
3. 证明对每个$f \in L^2[0, 1]$，$V f$连续，且$|V f(x) - V f(y)| \le \sqrt{|x - y|} \, \lVert f \rVert$。
:::
