---
title: 赋范空间
---

第一章的大多数度量形式相同。在 $\mathbb{R}^n$、$\ell^1$、$\ell^2$ 和 $\ell^\infty$ 以及 $B(X)$ 中，从 $x$ 到 $y$ 的距离是差值 $x - y$ 的长度。要谈论差值，我们需要点的加法和减法；要谈论长度，我们需要一个关于长度的规则。

实[向量空间]{.idx}是一个集合$V$，带有加法$x + y$和实数$c$的倍乘$cx$，它们满足$\mathbb{R}^n$中向量的运算法则。加法满足结合律和交换律；存在零向量$0$，使得$x + 0 = x$；每个$x$都有负元$-x$，使得$x + (-x) = 0$。倍乘满足$c(x + y) = cx + cy$、$(c + c')x = cx + c'x$、$c(c'x) = (cc')x$和$1x = x$。集合$X$上的实函数构成向量空间，加法是$(f + g)(x) = f(x) + g(x)$，倍乘是$(cf)(x) = c f(x)$。实数列也构成向量空间，它们就是$\{ 1, 2, 3, \dots \}$上的函数。向量空间中包含$0$、且对加法和数乘封闭的子集，用同样的运算构成向量空间，称为[子空间]{.idx}。

::: definition def:nsp-normed-space (赋范空间)
一个实向量空间上的范数 $V$ 是一个从 $V$ 到 $\mathbb{R}$ 的函数 $x \mapsto \lVert x \rVert$，满足以下三个性质，对所有 $x, y \in V$ 和 $c \in \mathbb{R}$ 成立：

1. $\lVert x \rVert \ge 0$，以及仅用于 $x = 0$ 的 $\lVert x \rVert = 0$；
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.

带有范数的向量空间称为**赋范空间**。
:::

::: lean def:nsp-normed-space
:::

第三个性质是三角不等式。第二个性质给出$\lVert 0 \rVert = 0$和$\lVert -x \rVert = \lVert x \rVert$。

::: proposition prop:nsp-norm-metric (范数的度量)
设$V$为赋范空间。则$d(x, y) = \lVert x - y \rVert$是$V$上的度量。对所有$x, y, z \in V$和$c \in \mathbb{R}$，
$$ d(x + z, y + z) = d(x, y) , \qquad d(cx, cy) = |c| \, d(x, y) , \qquad \big| \lVert x \rVert - \lVert y \rVert \big| \le \lVert x - y \rVert . $$
:::

::: proof
范数的第一个性质给出 $d(x, y) \ge 0$，等号成立当且仅当 $x = y$。由于 $y - x = (-1)(x - y)$，第二个性质给出对称性。由于 $x - z = (x - y) + (y - z)$，第三个性质给出三角不等式。$d$的两个规则由 $(x + z) - (y + z) = x - y$和 $cx - cy = c(x - y)$推出。最后 $\lVert x \rVert \le \lVert x - y \rVert + \lVert y \rVert$，且 $x$与 $y$互换。
:::

::: lean prop:nsp-norm-metric
:::

每个赋范空间都是一个度量空间，因此第2至第6章的所有概念都适用于它：开集、极限、柯西序列、紧集。一个序列 $x_n$ 收敛于 $x$ 当且仅当 $\lVert x_n - x \rVert \to 0$。该命题的最后一项不等式说明范数是一个 Lipschitz 函数，其常数为 $1$。

::: example ex:nsp-normed-spaces (序列与函数的赋范空间)
1. $\mathbb{R}^n$空间，带有$\lVert x \rVert_1 = \sum |x_k|$，或带有$\lVert x \rVert_2 = (\sum x_k^2)^{1/2}$，或带有$\lVert x \rVert_\infty = \max |x_k|$。
2. $\ell^1$、$\ell^2$和$\ell^\infty$空间，配备范数@def:ms-sequence-spaces和$\ell^p$，$1 \le p \le \infty$空间配备范数@exr:ms-lp-spaces。范数的三角不等式表明，两个$\ell^p$序列的和仍属于$\ell^p$，因此$\ell^p$是所有序列空间的一个子空间。
3. 在集合 $X$ 上的有界函数的空间 $B(X)$，其中 $\lVert f \rVert_\infty = \sup_X |f|$ (@thm:ms-uniform-distance)。
4. 设$K$为一个紧致度量空间。根据@thm:mcont-extreme-value，每个连续函数$f \colon K \to \mathbb{R}$都是有界的，且连续函数的和与倍数仍是连续函数。因此，连续函数构成$B(K)$中的一个子空间$C(K)$，配备范数$\lVert f \rVert_\infty = \max_K |f|$。对于$K = [a, b]$，这就是空间$C[a, b]$。
5. 带有范数$\lVert f \rVert_1 = \int_a^b |f|$的空间$C[a, b]$，其度量是@prop:ms-l1-distance的$L^1$距离。
6. 趋于$0$的序列构成$c_0$中的一个子空间$\ell^\infty$。仅有有限项不等于$0$的序列构成一个更小的子空间$c_{00}$。两者都带有范数$\lVert \cdot \rVert_\infty$。
7. 具有连续导数的 $[a, b]$ 上的函数构成一个向量空间 $C^1[a, b]$。它带有上确界范数，也带有范数 $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$。
:::

并非每一个向量空间上的度量都来自一个范数。范数所定义的度量在$x \mapsto cx$下随因子$|c|$增长，由@prop:nsp-norm-metric决定。离散度量在$\mathbb{R}$上具有$d(2, 0) = 1 = d(1, 0)$，因此不来自任何范数。同样，有界度量$|x - y|/(1 + |x - y|)$在@exr:ms-truncated-metric上也无来源，其值始终低于$1$。

赋范空间中的运算都是连续映射。这使得我们可以对和与倍数进行极限运算。

::: proposition prop:nsp-operations (这些运算都是连续的。)
设$V$为赋范空间。若$x_n \to x$和$y_n \to y$在$V$中，且$c_n \to c$在$\mathbb{R}$中，则$x_n + y_n \to x + y$和$c_n x_n \to c x$。$V$的子空间的闭包是子空间。
:::

::: proof
三角不等式给出 $\lVert (x_n + y_n) - (x + y) \rVert \le \lVert x_n - x \rVert + \lVert y_n - y \rVert \to 0$。对于倍数，
$$ \lVert c_n x_n - c x \rVert \le |c_n| \, \lVert x_n - x \rVert + |c_n - c| \, \lVert x \rVert . $$
数 $|c_n|$ 有界，因此右侧趋于 $0$。设 $W$ 为一个子空间，并设 $x, y$ 位于其闭包中。由 @thm:mtop-closure-limits 可知，存在 $x_n \to x$ 和 $y_n \to y$ 使得 $x_n, y_n \in W$。于是 $x_n + y_n \in W$ 和 $c x_n \in W$ 分别趋于 $x + y$ 和 $c x$，它们因此属于该闭包。
:::

::: lean prop:nsp-operations
:::

## 球与等价范数

在赋范空间中，每个球都是单位球的副本。映射$y \mapsto x + r y$将$B(0, 1)$映射到$B(x, r)$，依据@prop:nsp-norm-metric的两条规则。单位球还包含其内部任意两点之间的线段：若$\lVert x \rVert, \lVert y \rVert < 1$和$0 \le t \le 1$，则
$$ \lVert t x + (1 - t) y \rVert \le t \lVert x \rVert + (1 - t) \lVert y \rVert < 1 . $$
单位球的形状包含了范数的所有信息。@fig:nsp-unit-balls-sequences展示了$\ell^1$、$\ell^2$和$\ell^\infty$的闭单位球的点，仅包含除$0$外的两项。

::: figure fig:nsp-unit-balls-sequences {fig=n3-nsp-unit-balls-sequences width=0.45}
$(x_1, x_2, 0, 0, \dots)$ 在 $\ell^1$（菱形）、$\ell^2$（圆盘）和 $\ell^\infty$（正方形）的闭单位球内。这些球是嵌套的，因为 $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$。
:::

两个范数在同一个空间中即使其球不同，也可能产生相同的收敛序列，例如三个范数$\mathbb{R}^n$的情况。

::: definition def:nsp-equivalent-norms (等价范数)
两个向量空间$V$上的范数$\lVert \cdot \rVert$和$\lVert \cdot \rVert'$称为等价范数，当存在常数$a, b > 0$使得
$$ a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert \quad \text{for all } x \in V . $$
:::

::: lean def:nsp-equivalent-norms
:::

对于等价的范数，映射$V$在两个方向上都是利普希茨映射。因此，两种范数产生相同的开集，由@prop:mtop-equivalent-same-open可知，也产生相同的收敛序列和柯西序列。特别地，$V$在一个范数下是完备的，当且仅当在另一个范数下是完备的。在$\mathbb{R}^n$上，不等式$\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$表明三个范数是等价的，而@sec:nsp-finite-dim证明了$\mathbb{R}^n$上的所有范数都是等价的。

在函数空间上这不成立。在$C[0, 1]$上我们有$\lVert f \rVert_1 \le \lVert f \rVert_\infty$，但对于$f_n(x) = x^n$，
$$ \lVert f_n \rVert_1 = \frac{1}{n + 1} \to 0 , \qquad \lVert f_n \rVert_\infty = 1 . $$
所以没有常数$b$使得$\lVert f \rVert_\infty \le b \lVert f \rVert_1$成立，两个范数不等价。序列$f_n$对一个范数收敛于$0$，而对另一个范数不收敛。第三章发现完备性也存在同样的差异：$C[0, 1]$以$\lVert \cdot \rVert_\infty$（@cor:cmpl-continuous-functions）为范数是完备的，而以$\lVert \cdot \rVert_1$（@prop:cmpl-l1-incomplete）为范数则不完备。

::: check chk:nsp-normed
1. 计算 $\lVert f \rVert_\infty$ 和 $\lVert f \rVert_1$ 在 $f(x) = x - x^2$ 上关于 $[0, 1]$ 的值。
2. $\lVert x \rVert = |x_1|$是$\mathbb{R}^2$上的范数吗？$\lVert x \rVert = |x_1| + 2|x_2|$是吗？
3. 证明$c_{00}$不是$\ell^\infty$的闭集。使用序列$(1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$。
:::
