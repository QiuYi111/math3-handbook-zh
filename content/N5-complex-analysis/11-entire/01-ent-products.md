---
title: 无穷积
---

无穷多个数的乘积定义为有限乘积的极限，这与级数类似。有一处不同：极限$0$可能来自所有因子都与$0$不同的情形，例如$\prod 1/2$。这样的乘积没有说明任何因子为零，因此我们不算它收敛。

## 收敛

::: definition def:ent-infinite-product (无穷积)
设$p_1, p_2, \dots$为复数。若只有有限个$p_n$等于$0$，并且存在某个$n_0$，使得在最后一个零因子之后的部分积$\prod_{n = n_0}^{N} p_n$当$N \to \infty$时趋于极限$Q \ne 0$，则称**无穷积**$\prod_{n=1}^{\infty} p_n$*收敛*。此时该乘积的值为
$$ \prod_{n=1}^{\infty} p_n = \lim_{N \to \infty} P_N , \qquad P_N = \prod_{n=1}^{N} p_n , $$
这就是$p_1 \cdots p_{n_0 - 1} Q$。否则乘积发散。
:::

::: lean def:ent-infinite-product
:::

收敛乘积的值为$0$，当且仅当其中某个因子为$0$。这个定义不依赖于$n_0$的选取。若乘积收敛，则当$n$充分大时有$p_n = P_n/P_{n-1} \to Q/Q = 1$。于是可将因子写成$p_n = 1 + a_n$，其中$a_n \to 0$。

两个最简单的情形都可以裂项相消。乘积$\prod_{n \ge 1} (1 + \frac{1}{n})$的部分积为$P_N = \frac{2}{1} \cdot \frac{3}{2} \cdots \frac{N + 1}{N} = N + 1$，因此发散。乘积$\prod_{n \ge 2} (1 - \frac{1}{n^2})$的因子为$\frac{(n - 1)(n + 1)}{n \cdot n}$，并且
$$ \prod_{n=2}^{N} \Big( 1 - \frac{1}{n^2} \Big) = \frac{1 \cdot 3}{2 \cdot 2} \cdot \frac{2 \cdot 4}{3 \cdot 3} \cdots \frac{(N - 1)(N + 1)}{N \cdot N} = \frac{N + 1}{2N} \to \frac{1}{2} . $$
差别在于$a_n$的大小：级数$\sum 1/n$发散，而$\sum 1/n^2$收敛。

下一个估计把乘积与它的$|a_n|$之和作比较。对于有限个数$a_1, \dots, a_N$，
$$ \Big| \prod_{n=1}^{N} (1 + a_n) - 1 \Big| \le \prod_{n=1}^{N} (1 + |a_n|) - 1 \le e^{\sum_{n=1}^{N} |a_n|} - 1 . $$ {#eq:ent-product-bound}
第一个不等式对$N = 1$成立。若它对$N$成立，则写出$P_{N+1} - 1 = (P_N - 1)(1 + a_{N+1}) + a_{N+1}$并应用三角不等式。第二个不等式由$1 + x \le e^{x}$（对$x \ge 0$）推出。

::: theorem thm:ent-product-convergence (绝对收敛的乘积)
设$\sum_n |a_n| < \infty$。则乘积$\prod_n (1 + a_n)$收敛。其值为$0$，当且仅当对某个$n$有$a_n = -1$。
:::

::: proof
取$n_0$使得$\sum_{n \ge n_0} |a_n| \le \frac{1}{2}$。于是当$n \ge n_0$时有$|a_n| < 1$，从而在$n_0$之后的因子都不等于$0$。令$Q_N = \prod_{n = n_0}^{N} (1 + a_n)$。由@eq:ent-product-bound得$|Q_N - 1| \le e^{1/2} - 1 < 0.65$，所以$|Q_N| \le 2$且$|Q_N| \ge 1 - 0.65 = 0.35$。对于$M > N \ge n_0$，
$$ |Q_M - Q_N| = |Q_N| \, \Big| \prod_{n = N + 1}^{M} (1 + a_n) - 1 \Big| \le 2 \big( e^{\sum_{n > N} |a_n|} - 1 \big) . $$
当$N \to \infty$时，右边趋于$0$，因此$Q_N$构成柯西序列，其极限为$Q$。由于$|Q_N| \ge 0.35$，也有$|Q| \ge 0.35$，且$Q \ne 0$。
:::

::: lean thm:ent-product-convergence
:::

对于$a_n \ge 0$，其逆命题也成立。展开乘积：$\prod_{n \le N} (1 + a_n) \ge 1 + \sum_{n \le N} a_n$。因此，乘积$1 + a_n$收敛当且仅当$\sum a_n$收敛。对于复数$a_n$，级数$\sum a_n$可能收敛而乘积发散（@exr:ent-products-converge）。

用对数可以得到另一种看法。若$|a_n| < 1$，由主对数（@def:cps-principal-log）得$1 + a_n = e^{\operatorname{Log}(1 + a_n)}$，且$P_N = \exp \sum_{n \le N} \operatorname{Log}(1 + a_n)$。由@prop:cps-log-series，当$|a| \le \frac{1}{2}$时有$|\operatorname{Log}(1 + a) - a| \le |a|^2$。因此，若$\sum a_n$绝对收敛，则对数级数也绝对收敛。

## 解析函数的乘积

::: theorem thm:ent-product-holomorphic (解析函数的乘积)
设$U$为开集，$f_n = 1 + g_n$在$U$上全纯。假设$\sum_n \sup_K |g_n| < \infty$对每个紧集$K \subseteq U$成立。则：

1. 部分积$F_N = f_1 \cdots f_N$在$U$上局部一致收敛到一个全纯函数$F$。
2. 一个点$a \in U$是$F$的零点，当且仅当它是某个$f_n$的零点。它作为$F$的零点的阶数，等于它作为各个$f_n$的零点的阶数之和，且仅有有限多个为正。
3. 在$F \ne 0$成立的集合上，
$$ \frac{F'}{F} = \sum_{n=1}^{\infty} \frac{f_n'}{f_n} , $$ {#eq:ent-log-derivative}
且该级数在该集合上局部一致收敛。
:::

::: proof
1. 设$K$为紧集，$S = \sum_n \sup_K |g_n|$。由@eq:ent-product-bound，在$K$上有$|F_N| \le e^{S}$，且当$M > N$时
$$ |F_M - F_N| \le |F_N| \, \Big| \prod_{n = N + 1}^{M} f_n - 1 \Big| \le e^{S} \big( e^{\sum_{n > N} \sup_K |g_n|} - 1 \big) \quad \text{on } K . $$
所以$(F_N)$在$K$上是一致柯西的。极限$F$由@thm:cif-weierstrass可知是全纯的。

2. 设$a \in U$，并取关于$a$的闭圆盘$K \subseteq U$。选取$n_0$使$\sum_{n \ge n_0} \sup_K |g_n| \le \frac{1}{2}$成立。@thm:ent-product-convergence的证明表明：$Q_N = \prod_{n = n_0}^{N} f_n$在$K$上一致收敛于函数$Q$，且满足$|Q| \ge 0.35$。在$K$的内部有$F = f_1 \cdots f_{n_0 - 1} \, Q$，并且$Q$没有零点。因此$F$在$a$附近的零点就是前$n_0 - 1$个因子的零点，其阶数相加（@prop:cif-factor）。

3. 在$K$的内部，除去$f_1, \dots, f_{n_0 - 1}$的零点后，
$$ \frac{F'}{F} = \sum_{n < n_0} \frac{f_n'}{f_n} + \frac{Q'}{Q} , \qquad \frac{Q_N'}{Q_N} = \sum_{n = n_0}^{N} \frac{f_n'}{f_n} . $$
由@thm:cif-weierstrass，$Q_N' \to Q'$局部一致成立。由于$|Q_N| \ge 0.35$，商$Q_N'/Q_N$局部一致收敛于$Q'/Q$。
:::

::: lean thm:ent-product-holomorphic
:::

公式@eq:ent-log-derivative解释了为什么乘积与求和相近：对数导数（@def:argp-log-derivative）把乘积变成求和。@sec:ent-sine把这一点用于正弦函数。

::: check chk:ent-products
1. $\prod_{n \ge 1} (1 + \frac{1}{n^3})$是否收敛？$\prod_{n \ge 1} (1 - \frac{1}{n + 1})$是否收敛？
2. 证明$\prod_{n \ge 1} (1 + \frac{z}{n^2})$是整函数，并求其零点。
3. 设 $F = \prod_{n \ge 1} (1 - z^2/n^2)$。将 $F'/F$表示为级数。
:::
