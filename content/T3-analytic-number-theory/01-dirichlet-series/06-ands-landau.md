---
title: 兰道引理
---

幂级数在其收敛圆周上有一个奇点。对狄利克雷级数来说，这是错的。交错级数@eq:ands-alternating仅在$\sigma > 0$时收敛。但由@eq:gz-eta和@thm:gz-functional-equation可知，它的函数$(1 - 2^{1 - s}) \zeta(s)$在整个平面上全纯：第一个因子在 1 处的零点抵消了极点。所以没有任何点能阻止这个函数延拓，可级数在$\sigma < 0$时仍然发散。

@fig:ands-landau与$\zeta(\sigma)$相比，后者在其半平面末端有一个极点。

::: figure fig:ands-landau {fig=t3-ands-landau width=1}
(a) 函数$\zeta(\sigma)$，其中$\sigma > 1$为实数。在它的级数横坐标$\sigma = 1$附近（虚线），该函数无界。(b) 交错级数的函数。该级数在$\sigma < 0$处发散（曲线的点线部分），但函数在$0$和$1$处光滑。
:::

兰道于1905年证明了符号的差异起决定作用。设$F$在$\sigma > \sigma_c$上全纯。如果在点$\sigma_c$附近有一个圆盘上的全纯函数，它在该圆盘内$\sigma > \sigma_c$的部分与$F$相等，就称函数在点$\sigma_c$处正则。否则称$F$在点$\sigma_c$处有奇点。

::: theorem thm:ands-landau (兰道引理)
设$F(s) = \sum a_n n^{-s}$的收敛横坐标$\sigma_c$有限，并假设$a_n$为实数，且对所有充分大的$n$有$a_n \ge 0$。那么$F$在实点$s = \sigma_c$处有奇点。
:::

计划：如果$F$在$\sigma_c$处正则，那么以右侧一点为中心的泰勒级数会收敛到$\sigma_c$左边一点。它的各项都是$\ge 0$，所以可以重新整理成狄利克雷级数。

::: proof
有限项$a_n n^{-s}$是$\mathbb{C}$上的全纯函数。去掉这些项后，级数的$\sigma_c$不变。所以可以假设$a_n \ge 0$对所有$n$成立。

假设$F$在$\sigma_c$处解析。则$F$可延拓为定义在开集$U$上的全纯函数，该开集由半平面$\sigma > \sigma_c$和以$\sigma_c$为中心的圆盘组成。令$b = \sigma_c + 1$。闭圆盘$\lvert s - b \rvert \le 1$仅在$\sigma_c$处与直线$\sigma = \sigma_c$相切，因此它位于$U$内。它是紧集，故存在一个$\delta > 0$，使得圆盘$\lvert s - b \rvert < 1 + 2\delta$也包含于$U$中。由@thm:cif-analytic知，泰勒级数在$b$处的展开在该圆盘上收敛至$F$。在@thm:ands-convergence处，其在实点$c = b - 1 - \delta = \sigma_c - \delta$的取值为
$$ F(c) = \sum_{k = 0}^\infty \frac{F^{(k)}(b)}{k!} (c - b)^k = \sum_{k = 0}^\infty \frac{(b - c)^k}{k!} \sum_{n = 1}^\infty \frac{(\log n)^k a_n}{n^b} . $$ {#eq:ands-landau-taylor}
$(-1)^k$的因子相消，因此双重求和的每一项都是$\ge 0$。对所有$N$和$K$，我们有
$$ \sum_{n \le N} \frac{a_n}{n^b} \sum_{k \le K} \frac{(b - c)^k (\log n)^k}{k!} = \sum_{k \le K} \frac{(b - c)^k}{k!} \sum_{n \le N} \frac{(\log n)^k a_n}{n^b} \le F(c) , $$
由于我们仅忽略项 $\ge 0$。固定 $N$，令 $K \to \infty$。左边的内和趋于 $e^{(b - c) \log n} = n^{b - c}$，因此对每一个 $N$都有 $\sum_{n \le N} a_n n^{-c} \le F(c)$。包含项 $\ge 0$的部分和有界，所以级数在 $c < \sigma_c$处收敛。这与 $\sigma_c$的定义相矛盾。
:::

这就是**兰道引理**。

::: remark rem:ands-landau-use
实际应用中，你以如下形式使用这个引理。设$a_n \ge 0$对所有足够大的$n$成立，级数在某处收敛，且$F$可延拓为在实轴半线$\sigma > \beta$上每一点都解析的函数。则$\sigma_c \le \beta$，因此$F$在$\sigma > \beta$上解析，也包括复平面上的点。
:::

## 积分的形式

积分公式@eq:ands-integral-formula中，系数换成了和$A(x)$。这类积分的引理更有用，因为$A(x)$可以只取一种符号，而$a_n$不一定。对实数$s$，设$\int_1^\infty A(x) x^{-s - 1}\, dx$是广义黎曼积分。如果$A(x)$在$x \ge x_0$上只取一种符号，那么在$s$处收敛就推出在所有更大的实数处收敛。这些$s$的下确界就是该积分的收敛横坐标。

::: corollary cor:ands-landau-integral (积分形式的兰道引理)
设$A \colon [1, \infty) \to \mathbb{R}$在每个有界区间上黎曼可积，并假设存在$x_0 \ge 1$，使对所有$x \ge x_0$有$A(x) \ge 0$，或对所有$x \ge x_0$有$A(x) \le 0$。设积分$I(s) = \int_1^\infty A(x) x^{-s - 1}\, dx$有有限的收敛横坐标$\beta$。那么$I$在$\sigma > \beta$上全纯，并且在$s = \beta$处有奇点。
:::

::: proof
取 $A(x) \ge 0$ 用于 $x \ge x_0$；否则取 $-A$。在有界区间 $[u, v]$ 上，函数 $A$ 有界，且 $x^{-s} = \sum_k \frac{(-s \log x)^k}{k!}$ 在 $x$ 上一致收敛。所以
$$ \int_u^v \frac{A(x)}{x^{s + 1}}\, dx = \sum_{k = 0}^\infty \frac{(-s)^k}{k!} \int_u^v \frac{A(x) (\log x)^k}{x}\, dx $$
它是关于$s$的幂级数，对所有$s$收敛，而且是整函数。这对$[1, x_0]$也成立，其中$A$可正可负。所以可以去掉这一部分，把从$x_0$开始的积分记为$I$。

设$\sigma_1 > \beta$。当$\sigma \ge \sigma_1$和$v > u \ge x_0$时，从$u$到$v$的积分绝对值不超过$\int_u^\infty A(x) x^{-\sigma_1 - 1}\, dx$，且当$u \to \infty$时它趋于 0。所以整函数$\int_{x_0}^v A(x) x^{-s - 1}\, dx$在$\sigma \ge \sigma_1$上一致收敛。由@thm:cif-weierstrass知，$I$在$\sigma > \beta$上全纯，且$I^{(k)}(s) = \int_{x_0}^\infty A(x) (-\log x)^k x^{-s - 1}\, dx$。

现在假设$I$在$\beta$处是正则的。如同@thm:ands-landau的证明一样，由$b = \beta + 1$可知，存在一个$\delta > 0$，使得$I$在$b$处的泰勒级数在$c = \beta - \delta$处收敛。对每一个$v > x_0$
$$ \int_{x_0}^v \frac{A(x)}{x^{c + 1}}\, dx = \sum_{k = 0}^\infty \frac{(b - c)^k}{k!} \int_{x_0}^v \frac{A(x) (\log x)^k}{x^{b + 1}}\, dx \le \sum_{k = 0}^\infty \frac{(b - c)^k}{k!}\, (-1)^k I^{(k)}(b) = I(c) , $$
其中第一个方程是$x^{b - c}$在有界区间上的指数级数展开，且不等式成立是因为$A(x) (\log x)^k \ge 0$。因此，$[x_0, v]$上的积分在$v \to \infty$时有界，并随$v$增大而增加。它在$c < \beta$处收敛，这导致矛盾。
:::

第七章要用到$A(x) = \psi(x) - x \pm c \sqrt x$的推论。如果$A(x)$在$x$很大时只取一种符号，那么$\zeta(s)$就不可能有满足$\sigma > \frac12$的零点。

::: check chk:ands-landau
1. 由$\lambda(n)$定义的函数$\frac{\zeta(2s)}{\zeta(s)}$在$s = 1$处全纯。兰道引理能否告诉你关于这个级数的信息？
2. 设 $a_n \ge 0$，且设 $F$为整函数。$\sigma_c$是什么？
3. @thm:ands-landau的证明中，哪一步用到了“$\sigma_c$是有限的”这个条件？
:::
