---
title: 有界线性映射
---

保持向量空间结构的映射是线性映射。向量空间之间的映射$T \colon V \to W$是线性映射，当$T(x + y) = Tx + Ty$和$T(cx) = c \, Tx$对所有$x, y \in V$和$c \in \mathbb{R}$成立。于是$T0 = 0$。在$\mathbb{R}^n$上，线性映射就是矩阵。在函数空间上，它们包括积分、导数和在某点取值。赋范空间之间的线性映射，其连续性有简单的形式。

::: definition def:nsp-bounded-operator (有界线性映射)
设$V$和$W$为赋范空间。线性映射$T \colon V \to W$称为**有界线性映射**，如果存在常数$M$使
$$ \lVert Tx \rVert \le M \lVert x \rVert \quad \text{for all } x \in V . $$
:::

::: lean def:nsp-bounded-operator
:::

这里指的是单位球。有界线性映射把单位球映入半径为$M$的球，但它在$V$上不是有界函数，除非$T = 0$，因为$\lVert T(cx) \rVert = |c| \, \lVert Tx \rVert$。

::: definition def:nsp-operator-norm (算子范数)
设$V$和$W$为赋范空间。有界线性映射$V \to W$构成**有界线性映射空间**$L(V, W)$，且$L(V) = L(V, V)$。$T \in L(V, W)$的**算子范数**是
$$ \lVert T \rVert = \sup \{ \lVert Tx \rVert : x \in V, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:nsp-operator-norm
:::

对$x \ne 0$，向量$x/\lVert x \rVert$的范数为$1$，所以$\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$。@def:nsp-bounded-operator的每个常数$M$都至少为$\lVert T \rVert$。所以$\lVert T \rVert$就是这样的最小常数。

::: theorem thm:nsp-bounded-continuous (有界即连续)
设$V$和$W$为赋范空间。

1. 对线性映射$T \colon V \to W$，下列条件等价：$T$在$0$处连续；$T$连续；$T$是利普希茨映射；$T$有界。
2. 空间$L(V, W)$是向量空间，算子范数是其上的一个范数，且$\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$对$T \in L(U, V)$和$S \in L(V, W)$成立。
3. 如果$W$是巴拿赫空间，那么$L(V, W)$也是巴拿赫空间。
:::

::: proof
第一部分中，有界$T$满足$\lVert Tx - Ty \rVert = \lVert T(x - y) \rVert \le M \lVert x - y \rVert$，因此是利普希茨映射。利普希茨映射是连续的，而连续映射在$0$处连续。设$T$在$0$处连续。存在一个$\delta > 0$，使得对$\lVert z \rVert < \delta$有$\lVert Tz \rVert < 1$。对于$x \ne 0$，向量$z = \delta x/(2 \lVert x \rVert)$的范数为$\delta/2$，所以
$$ \lVert Tx \rVert = \frac{2 \lVert x \rVert}{\delta} \lVert Tz \rVert \le \frac{2}{\delta} \lVert x \rVert , $$
且$T$有界，$M = 2/\delta$。

第2部分：线性映射的和与数乘仍是线性的，且$\lVert (S + T)x \rVert \le \lVert Sx \rVert + \lVert Tx \rVert$和$\lVert (cT)x \rVert = |c| \, \lVert Tx \rVert$。对$\lVert x \rVert \le 1$取上确界，得$\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$和$\lVert cT \rVert = |c| \, \lVert T \rVert$。若$\lVert T \rVert = 0$，则对所有$x$有$Tx = 0$。最后$\lVert STx \rVert \le \lVert S \rVert \, \lVert Tx \rVert \le \lVert S \rVert \, \lVert T \rVert \, \lVert x \rVert$。

第3部分：设$(T_n)$是$L(V, W)$中的柯西序列。对每个$x$，有$\lVert T_n x - T_m x \rVert \le \lVert T_n - T_m \rVert \, \lVert x \rVert$，所以$(T_n x)$是$W$中的柯西序列，极限为$Tx$。映射$T$是线性的，因为$T_n(x + y) = T_n x + T_n y$和$T_n(cx) = c T_n x$，而由@prop:nsp-operations，运算连续。设$\varepsilon > 0$，取$N$，使$m, n \ge N$时$\lVert T_n - T_m \rVert < \varepsilon$。对$\lVert x \rVert \le 1$和$m, n \ge N$，这给出$\lVert T_n x - T_m x \rVert < \varepsilon$。令$m \to \infty$，则$\lVert T_n x - Tx \rVert \le \varepsilon$。所以$T_n - T$有界，$T = T_n - (T_n - T)$有界，且对$n \ge N$有$\lVert T_n - T \rVert \le \varepsilon$。
:::

::: lean thm:nsp-bounded-continuous
:::

第3部分的证明就是@prop:nsp-uniformly-cauchy的证明：$L(V, W)$中的收敛就是在$V$的单位球上的一致收敛。

::: example ex:nsp-operators (有界线性映射)
1. 矩阵$A = (a_{ij})$（$m$行$n$列）给出线性映射$\mathbb{R}^n \to \mathbb{R}^m$。两边都用范数$\lVert \cdot \rVert_\infty$，则$|(Ax)_i| \le \sum_j |a_{ij}| \, \lVert x \rVert_\infty$。所以$\lVert A \rVert$至多是最大的行和$\max_i \sum_j |a_{ij}|$。对行和最大的第$i$行，取$x_j = \pm 1$与$a_{ij}$同号的向量可得等号，所以$\lVert A \rVert$就是最大的行和。
2. 设$K$为紧致度量空间，$a \in K$。求值映射$f \mapsto f(a)$是线性映射$C(K) \to \mathbb{R}$，满足$|f(a)| \le \lVert f \rVert_\infty$，而取常数函数$1$时取等号。所以它的范数为$1$。
3. 积分$f \mapsto \int_a^b f$是线性映射$C[a, b] \to \mathbb{R}$，范数为$b - a$，依据是@prop:nsp-integral-limit和常数函数$1$。
4. 左移$(x_1, x_2, x_3, \dots) \mapsto (x_2, x_3, \dots)$是$\ell^1$、$\ell^2$和$\ell^\infty$上的线性映射，范数为$1$。右移$(x_1, x_2, \dots) \mapsto (0, x_1, x_2, \dots)$保持每个序列的范数。
:::

## 积分算子

设$k$是正方形$[a, b]^2$上的连续函数。对$f \in C[a, b]$，令
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$
正方形由@thm:cpt-heine-borel可知是紧致的，因此由@thm:mcont-heine-cantor可知$k$在整体上连续。设$\varepsilon > 0$，取$\delta$，且对$|x - x'| < \delta$取$|k(x, y) - k(x', y)| < \varepsilon$。则$|Tf(x) - Tf(x')| \le (b - a) \varepsilon \lVert f \rVert_\infty$，所以$Tf$是连续的。映射$T \colon C[a, b] \to C[a, b]$是线性的，且
$$ |Tf(x)| \le \int_a^b |k(x, y)| \, |f(y)| \, dy \le \Big( \int_a^b |k(x, y)| \, dy \Big) \lVert f \rVert_\infty . $$
所以$T$是一个有界线性映射，且满足$\lVert T \rVert \le \max_x \int_a^b |k(x, y)| \, dy$。@exr:nsp-integral-operator-norm表明它取到这个上界，因此该上界就是它的范数。当$k(x, y) = xy$定义在$[0, 1]^2$上时，上界为$\max_x x/2 = \tfrac12$；而$f = 1$给出$Tf(x) = x/2$，其范数为$\tfrac12$。

## 导数无界

导数$D f = f'$是从$C^1[0, \pi]$到$C[0, \pi]$的线性映射。它是否有界取决于$C^1[0, \pi]$上采用的范数。在上确界范数下，函数$f_n(x) = \sin(nx)$满足$\lVert f_n \rVert_\infty = 1$和$\lVert D f_n \rVert_\infty = n$，如@fig:nsp-unbounded-derivative所示。不存在常数$M$，使$\lVert f' \rVert_\infty \le M \lVert f \rVert_\infty$对所有$f$都成立，因此$D$无界；由@thm:nsp-bounded-continuous可知它不连续。事实上，$\sin(nx)/n \to 0$趋于 0，而导数$\cos(nx)$却始终不趋于$0$。

::: figure fig:nsp-unbounded-derivative {fig=n3-nsp-unbounded-derivative width=0.75}
函数$\sin 2x$和$\sin 6x$在$[0, \pi]$上的上确界范数都为$1$。它们的导数在上确界范数下分别为$2$和$6$，也就是在$0$处两条短切线的斜率。一个高度很小、变化很快的波，在一致范数下接近$0$，但它的导数却不接近。
:::

改用范数$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$时，同一映射满足$\lVert Df \rVert_\infty \le \lVert f \rVert_{C^1}$，因此是有界的，范数为$1$。定义域上范数的选法决定了这个问题。由@sec:nsp-finite-dim可知，有限维中不会出现这个问题：在有限维空间里，每个线性映射都是有界的。

## 算子序列

设$V$为巴拿赫空间。由@thm:nsp-bounded-continuous，$L(V) = L(V, V)$也是巴拿赫空间，并且它有乘法，即复合运算$ST$。由定理的第2部分，$\lVert T^k \rVert \le \lVert T \rVert^k$成立。于是由@thm:nsp-absolute-series可以得到算子级数的和。对每个$T \in L(V)$，
$$ \sum_{k = 0}^\infty \Big\lVert \frac{T^k}{k!} \Big\rVert \le \sum_{k = 0}^\infty \frac{\lVert T \rVert^k}{k!} = e^{\lVert T \rVert} , $$
所以级数 $\sum_k T^k/k!$ 在 $L(V)$ 中收敛，其和是 $e^T$ 的指数 $T$。对于一个方阵 $A$，映射 $t \mapsto e^{tA} x_0$ 解线性微分方程 $x' = Ax$ 与 $x(0) = x_0$，N4 进一步阐述了这一点。

同样，当$\lVert T \rVert < 1$时，几何级数$\sum_k T^k$在$L(V)$中收敛。第8章将证明它的和是$I - T$的逆，其中$I$是恒等映射，并用它来求解形如……的积分方程。
$$ f(x) - \lambda \int_a^b k(x, y) f(y) \, dy = g(x) . $$

::: check chk:nsp-operators
1. 求以$(1, -2)$和$(3, 1)$为两行的矩阵的范数；这里把它看作从$\mathbb{R}^2$到其自身、带有$\lVert \cdot \rVert_\infty$的线性映射。
2. 映射$f \mapsto f'(0)$在$C^1[0, 1]$上配上确界范数时是否有界？改成$\lVert \cdot \rVert_{C^1}$时呢？
3. 设$T$是核为$k(x, y) = xy$的积分算子，定义在$[0, 1]^2$上。求$T^k 1$中$k \ge 1$的值。证明$\sum_k T^k$在$L(C[0, 1])$中收敛。
:::
