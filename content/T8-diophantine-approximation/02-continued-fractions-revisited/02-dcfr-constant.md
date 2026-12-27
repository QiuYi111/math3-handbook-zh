---
title: 逼近常数
---

由Hurwitz定理，每个无理数$\xi$都有无穷多个分数满足$\lvert\xi - p/q\rvert < \frac{1}{\sqrt5\,q^2}$（@prop:cfr-hurwitz）。对许多数来说，可以用更大的常数。最好的常数是一个极限，它可由部分商给出。

回想$\lVert x\rVert$是$x$到最近整数的距离。对$q \geq 1$，最佳分子给出$\lvert\xi - p/q\rvert = \lVert q\xi\rVert/q$，所以$q\lVert q\xi\rVert$是以$1/q^2$为单位的误差。

::: definition def:dcfr-constant (逼近常数)
实数$\xi$的逼近常数是$k(\xi) = \liminf_{q \to \infty} q\lVert q\xi\rVert$。
:::

若$\xi$是有理数，则$k(\xi) = 0$。因为分母的每个倍数$q$都有$\lVert q\xi\rVert = 0$。若$\xi$是无理数，对每个$c > k(\xi)$，都有无穷多个$q$满足$\lVert q\xi\rVert < c/q$。对$c < k(\xi)$，只有有限个。所以$1/k(\xi)$是代替$\sqrt5$的最佳常数。@fig:dcfr-constant给出两个例子。

::: figure fig:dcfr-constant {fig=t8-dcfr-constant width=0.95}
数$q\lVert q\xi\rVert$用于$\xi = \frac{1+\sqrt5}{2}$（左）和$\xi = \sqrt2$（右）。深色点对应渐近分数的分母。它们趋近于虚线$1/\sqrt5 = 0.447\ldots$和$1/\sqrt8 = 0.353\ldots$。
:::

图中最小值取自渐近分数。我们先证明这一点。

::: proposition prop:dcfr-constant (由部分商得到的常数) {lean="none: Mathlib has no approximation constant"}
设$\xi$为无理数，渐近分数为$p_n/q_n$，完全商为$x_n$。则
$$ \frac{1}{k(\xi)} = \limsup_{n\to\infty}\Bigl(x_{n+1} + \frac{q_{n-1}}{q_n}\Bigr) = \limsup_{n\to\infty}\bigl([a_{n+1}; a_{n+2}, \dots] + [0; a_n, a_{n-1}, \dots, a_1]\bigr), $$
其中$1/0$表示$\infty$。
:::

::: proof
下极限取遍所有$q$。我们先证明只需考虑分母$q_n$。设$n \geq 1$且$q_n \leq q < q_{n+1}$，并取$p$为最接近$q\xi$的整数。

若$p/q \neq p_n/q_n$，则由@thm:cfr-best-approximation得$\lvert q\xi - p\rvert > \lvert q_n\xi - p_n\rvert$。若$p/q = p_n/q_n$，则$q = jq_n$和$p = jp_n$，且$j \geq 1$，所以$\lvert q\xi - p\rvert \geq \lvert q_n\xi - p_n\rvert$。两种情形都有$q\lVert q\xi\rVert \geq q_n\lvert q_n\xi - p_n\rvert \geq q_n\lVert q_n\xi\rVert$。所以取遍所有$q$的下极限等于取遍$q_n$的下极限。由@thm:cfr-error，对$n \geq 1$有$\lvert q_n\xi - p_n\rvert < 1/q_{n+1} \leq 1/2$。所以$p_n$是最接近$q_n\xi$的整数，而同一定理的精确误差公式给出
$$ q_n\lVert q_n\xi\rVert = \frac{q_n}{x_{n+1}q_n + q_{n-1}} = \frac{1}{x_{n+1} + q_{n-1}/q_n} . $$ {#eq:dcfr-local}
这些数的下极限是$1$，除以分母的上极限。最后，$q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1]$（@exr:cfr-reverse）。
:::

从位置$n + 1$开始，第一项按正向读部分商列表，第二项按反向读。

::: corollary cor:dcfr-bounded (有界部分商) {lean="none: Mathlib has no approximation constant"}
设$\xi$为无理数，$A = \limsup a_n$。则$A \leq 1/k(\xi) \leq A + 2$。所以$k(\xi) > 0$当且仅当$\xi$的部分商有界。
:::

::: proof
有$a_{n+1} < x_{n+1} < a_{n+1} + 1$和$0 \leq q_{n-1}/q_n \leq 1$。在@prop:dcfr-constant中取上极限。
:::

::: corollary cor:dcfr-same-constant (等价数) {lean="none: Mathlib has no approximation constant"}
等价的无理数有相同的逼近常数。
:::

::: proof
由@thm:dcfr-serret，$\xi$的部分商$a_i$与$\eta$的部分商$b_i$满足：对固定的$m, k \geq 1$，对所有$i \geq 0$都有$a_{m+i} = b_{k+i}$。比较@prop:dcfr-constant在$m + i$和$k + i$处的和。第一项相等。第二项是两个数$[0; c_1, c_2, \dots]$，它们的前$i$项相同。设$p_j/q_j$为公共部分$[0; c_1, \dots, c_i]$的渐近分数。这两个数都可写成$\frac{p_it + p_{i-1}}{q_it + q_{i-1}}$，对某个$t \in [1, \infty]$（@thm:cfr-recurrence）。所以它们都介于$\frac{p_i + p_{i-1}}{q_i + q_{i-1}}$和$\frac{p_i}{q_i}$之间。由@prop:cfr-determinant，它们相差不超过$\frac1{q_i(q_i + q_{i-1})}$。当$i \to \infty$时，这个差趋于$0$，因为$q_i$至少是Fibonacci数$F_{i+1}$。所以上极限相等。
:::

## 二次无理数

二次无理数的展开是周期的（@thm:cfr-lagrange-periodic）。于是上极限只取有限多个值，周期的每个位置对应一个。

::: proposition prop:dcfr-period (周期展开的常数) {lean="none: Mathlib has no periodic continued fractions"}
设$\xi$的部分商从某处起周期为$c_1, \dots, c_l$。对$1 \leq i \leq l$，令$M_i$为矩阵乘积，各行向量依次为$(c, 1)$和$(1, 0)$，其中$c = c_i, c_{i+1}, \dots, c_l, c_1, \dots, c_{i-1}$。所有$M_i$的迹都是$t$。令$s_i$为$M_i$的左下角元素，并令$D = t^2 - 4(-1)^l$。则$1/k(\xi) = \sqrt D/\min(s_1, \dots, s_l)$。
:::

::: proof
由@cor:dcfr-same-constant，可假设$\xi$的展开是纯周期的。令$z_i = [\overline{c_i; c_{i+1}, \dots, c_{i-1}}]$，$z_i'$为其共轭。在@prop:dcfr-constant中，令$n + 1$取遍所有满足$c_i$的位置。则$x_{n+1} = z_i$，且$[0; a_n, \dots, a_1]$趋于一个数，它的展开是$0$后接周期的逆序。由Galois定理（@prop:cfr-galois），这个数是$-z_i'$。所以$1/k(\xi)$是数$z_i - z_i'$中最大的。

设$M_i$的两个行向量为$(p, p')$和$(s, s')$。由@eq:dcfr-matrix得$z_i = \frac{pz_i + p'}{sz_i + s'}$，所以$z_i$和$z_i'$是$sX^2 + (s' - p)X - p' = 0$的根。判别式为$(s'-p)^2 + 4p's = (p + s')^2 - 4(ps' - p's) = D$，所以$z_i - z_i' = \sqrt D/s$。矩阵$M_i$彼此共轭相似，因为$M_{i+1} = C^{-1}M_iC$，其中矩阵$C$是$c_i$对应的矩阵。所以它们的迹相同，而最大的差对应于最小的$s$。
:::

::: example ex:dcfr-constants (四个常数)
在周期$1$中，矩阵有$t = 1$和$s = 1$，因此有$D = 5$和$1/k = \sqrt5$。这就是黄金比$\varphi$。在周期$2$中，我们得到$t = 2$、$s = 1$和$1/k = \sqrt8$。所以$k(\sqrt2) = 1/\sqrt8$，而$\frac{3+\sqrt2}{7}$有相同的常数。

在$2, 1$期间，两种产品有行$(3, 2), (1, 1)$和$(3, 1), (2, 1)$。所以$t = 4$，$D = 12$，最小的$s$是$1$，且$1/k = \sqrt{12}$。在$2, 2, 1, 1$期间，我们有$t = 15$和$D = 221$，左下角的元素是$5, 5, 7, 7$。所以$1/k = \sqrt{221}/5 = 2.9732\ldots$。
:::

::: check chk:dcfr-constant
1. 计算 $k(\xi)$ 对于 $\xi = [0; 5, 1, 1, 1, \dots]$。
2. $\xi$的部分商为$1$，只有$a_{10} = 100$除外。$k(\xi)$是多少？
3. 为什么数$e = [2; 1, 2, 1, 1, 4, 1, 1, 6, \dots]$有$k(\xi) = 0$？
:::
