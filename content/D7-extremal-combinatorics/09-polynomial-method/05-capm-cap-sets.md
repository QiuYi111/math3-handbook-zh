---
title: 卡普集是小的
---

## 一个能识别直线的多项式

设 $x, y, z \in \mathbb{F}_3^n$。在 $\mathbb{F}_3$ 中，数 $1 - t^2$ 在 $t = 0$ 时为 1，在 $t = \pm 1$ 时为 0。因此，该多项式
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 1 - (x_i + y_i + z_i)^2 \big) $$ {#eq:capm-line-polynomial}
在$3n$个变量中，当$x + y + z = 0$时取值为 1，否则取值为 0。在帽集$A$上，依据@eq:capm-all-equal，方程$x + y + z = 0$仅在$x = y = z$时成立；而该处确实成立，因为$3x = 0$。所以在$A \times A \times A$上，函数$T$恰好在对角线上非零。由@lem:capm-diagonal可知，它的切片秩为$\lvert A \rvert$。

接下来要把$T$写成少数几个切片之和。当$n = 1$时，做法一目了然。

::: example ex:capm-one-coordinate (一个坐标)
我们展开，其中$-2 = 1$在$\mathbb{F}_3$中：
$$ 1 - (x + y + z)^2 = (1 - y^2 - z^2 + yz) + (xz - x^2) + xy . $$
第一个括号不含$x$，第二个括号不含$y$，最后一项不含$z$。所以这是三个切片之和，它们都以常数函数 1 作为$u$。为什么可以这样？每个单项式在三个变量中的总次数至多为 2，所以至少缺少一个变量。
:::

对于$n$个坐标，我们用同样的次数论证。

::: lemma lem:capm-low-degree (低次数意味着切片较少)
设$F$为一个域，$n \ge 1$、$d \ge 1$和$D \ge 0$。设$P$是定义在$F$上的、关于$3n$个变量$x_i, y_i, z_i$、总次数不超过$D$的多项式，其中每个变量的指数都不超过$d$。设$N$为所有满足$x_1^{\alpha_1} \cdots x_n^{\alpha_n}$且所有$\alpha_i \le d$与$\alpha_1 + \dots + \alpha_n \le \frac D3$的单项式个数。则对所有有限集合$A, B, C \subseteq F^n$，函数$P : A \times B \times C \to F$的切片秩至多为$3N$。
:::

::: proof
我们写出$x^{\alpha} = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$和$\lvert \alpha \rvert = \alpha_1 + \dots + \alpha_n$。$P$中的每一个单项式都具有形式$x^{\alpha} y^{\beta} z^{\gamma}$，其中$\lvert \alpha \rvert + \lvert \beta \rvert + \lvert \gamma \rvert \le D$。因此，$\lvert \alpha \rvert$、$\lvert \beta \rvert$、$\lvert \gamma \rvert$这三个数中至少有一个不超过$\frac D3$。如果满足$\lvert \alpha \rvert \le \frac D3$，则将该单项式放入第一组；否则，若满足$\lvert \beta \rvert \le \frac D3$，则放入第二组；否则放入第三组，其中$\lvert \gamma \rvert \le \frac D3$。

在第一组中，我们把相同的$\alpha$所对应的单项式合并。这样得到$\sum_{\alpha} x^{\alpha} g_{\alpha}(y, z)$，其中至多有$N$个不同的$\alpha$，因此是至多$N$个切片之和。另外两组同理，也都是至多$N$个切片之和。
:::

@fig:capm-monomials展示了一个单项式及其三个指数块。对于$T$，我们有$d = 2$和$D = 2n$。确实，每个因子@eq:capm-line-polynomial的次数为2，且变量$x_i$仅出现在一个因子中。

::: figure fig:capm-monomials {fig=d7-capm-monomials width=1}
一个单项式为$T(x, y, z)$，对于$n = 6$：第$x$行第$i$列的数是$x_i$的指数，同样地，对于$y$和$z$。总次数是$5 + 3 + 4 = 12 = 2n$。阴影行的次数为$3 \le \frac{2n}{3} = 4$，因此该单项式可以归入$y$组。
:::

## 埃伦伯格与吉斯维特定理

设$M(n)$为在$n$个变量中，次数不超过2且总次数不超过$\frac{2n}{3}$的单项式的个数：
$$ M(n) = \# \Big\{ \alpha \in \{0, 1, 2\}^n : \alpha_1 + \dots + \alpha_n \le \frac{2n}{3} \Big\} . $$ {#eq:capm-mn}
数字$n$不一定能被3整除。次数是整数，因此该条件意味着它最多为$\lfloor \frac{2n}{3} \rfloor$。

::: theorem thm:capm-ellenberg-gijswijt (埃伦伯格与吉斯维特)
设$n \ge 1$，设$A \subseteq \mathbb{F}_3^n$为一个帽集。则
$$ \lvert A \rvert \le 3 M(n) \le 3 \cdot 2.7552^n . $$
:::

::: proof
*第一个不等式。* 我们在$A \times A \times A$上考虑的函数$T$关于@eq:capm-line-polynomial的切片秩为$\lvert A \rvert$，这一点我们前面已经看到。由@lem:capm-low-degree，取$d = 2$和$D = 2n$，它的切片秩至多为$3 M(n)$。

*第二个不等式。* 设 $0 < u \le 1$。若 $\lvert \alpha \rvert \le \frac{2n}{3}$，则 $u^{\lvert \alpha \rvert} \ge u^{2n/3}$。所以
$$ M(n) \, u^{2n/3} \le \sum_{\alpha \in \{0, 1, 2\}^n} u^{\lvert \alpha \rvert} = (1 + u + u^2)^n , \qquad \text{hence} \qquad M(n) \le \Big( \frac{1 + u + u^2}{u^{2/3}} \Big)^n . $$ {#eq:capm-chernoff}
我们取$u = t^3$，其中$t = \frac{21}{25} = 0.84$。于是$u^{2/3} = t^2 = 0.7056$，并且
$$ 1 + t^3 + t^6 = 1.944002031616 < 1.94406912 = 2.7552 \cdot 0.7056 . $$
这些都是精确的小数。因此$\frac{1 + u + u^2}{u^{2/3}} < 2.7552$，且对每个$n \ge 1$都有$M(n) \le 2.7552^n$。
:::

第二步是一个类似切尔诺夫型的界（@fig:capm-distribution）。全部$3^n$个单项式的平均次数是$n$。界$\frac{2n}{3}$比平均值低一个固定比例，因此只有指数级小的一部分单项式次数这么低。

::: figure fig:capm-distribution {fig=d7-capm-distribution width=1}
次数为$k$、含12个变量且每个指数不超过2的单项式个数（以千为单位）。这些是$(1 + t + t^2)^{12}$的系数。$k \le 8$的实心条之和为$M(12) = 57\,720$。这是全部$3^{12} = 531\,441$个单项式的$10.9$%。
:::

在@eq:capm-chernoff中选取$u$的最佳值，得到底数$\frac 38 (207 + 33 \sqrt{33})^{1/3} = 2.75510\ldots$（@exr:capm-optimum）。在@sec:capm-constructions中我们看到因子3可以去掉，因此对所有的$n$都有$c(n) \le 2.7552^n$。

::: example ex:capm-small-n (界限在什么情况下才有意义？)
当$n$较小时，数值如下：

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $3M(n)$ | 3 | 9 | 30 | 45 | 153 | 504 | 822 | 2781 | 9183 | 15579 |
| $3^n$ | 3 | 9 | 27 | 81 | 243 | 729 | 2187 | 6561 | 19683 | 59049 |

当$n = 2$时，次数不超过$\lfloor \frac 43 \rfloor = 1$的单项式是$1$、$x_1$和$x_2$，因此$M(2) = 3$。当$n \le 3$时，界$3M(n)$不小于$3^n$。从$n = 4$起，这个界才有意义：$45 < 81$。此时的真实值是$c(4) = 20$。
:::

@fig:capm-growth把这个界与已知值作了比较。$3M(n)$的各步并不均匀，因为$\lfloor \frac{2n}{3} \rfloor$没有从$n = 3q$增长到$n = 3q + 1$。

::: figure fig:capm-growth {fig=d7-capm-growth width=1}
对数刻度上的点数。实线：全部$3^n$个点，以及坐标为0和1的$2^n$个点。空心点：界$3M(n)$。实心点：对$n \le 6$而言的最大规模$c(n) = 2, 4, 9, 20, 45, 112$。
:::

## Croot、Lev 和 Pach 的引理

这个界的第一步，是$\mathbb{Z}_4^n$上的一篇论文中的一个关于矩阵的引理 [@crootlevpach2017]。这个引理有两个变量而不是三个，它的证明就是把@lem:capm-low-degree的证明中的三分之一换成二分之一。

::: lemma lem:capm-croot-lev-pach (Croot-Lev-Pach 引理)
设$F$是一个域，$n \ge 1$，$d \ge 1$，$D \ge 0$。设$P$是$F$上的多项式，含$n$个变量，总次数至多为$D$，且每个指数至多为$d$。设$N$为满足$\lvert \alpha \rvert \le \frac D2$的$\alpha \in \{0, 1, \dots, d\}^n$的个数。那么对每个有限集$A \subseteq F^n$，元素为$P(a + b)$（$a, b \in A$）的矩阵的秩至多为$2N$。
:::

::: proof
我们把$P(x + y)$按$2n$个变量$x_i$和$y_i$展开。每个单项式形如$x^{\beta} y^{\gamma}$，其中对所有的$i$都有$\beta_i + \gamma_i \le d$，并且$\lvert \beta \rvert + \lvert \gamma \rvert \le D$。因此$\lvert \beta \rvert \le \frac D2$或$\lvert \gamma \rvert \le \frac D2$。我们把第一类单项式按$\beta$归并，其余的按$\gamma$归并。这样得到至多$2N$个乘积$u(x) \, g(y)$的和。
:::

这就是**Croot-Lev-Pach引理**。J. Ellenberg 和 D. Gijswijt 这样使用它：[@ellenberggijswijt2017]。如果对$A$中所有的$a \ne b$都有$P(a + b) = 0$，那么这个矩阵是对角矩阵。因此对至多$2N$个点$a \in A$都有$P(2a) \ne 0$。对于无三点成等差数列的集合$A$，满足$a \ne b$的和$a + b$不在$-A$中。他们取了一个低次多项式$P$，它在$-A$外为0，而在其中的许多点上不为0。用切片秩的证明不需要这样选取。

Croot、Lev 和 Pach 证明了：对$n \ge 1$，如果集合$A \subseteq \mathbb{Z}_4^n$中不含三个不同点$x, y, z$满足$x + z = 2y$，那么它至多有$4^{\gamma n}$个点，其中常数$\gamma < 0.927$。这里$4^{0.927} < 3.62$。我们不加证明地陈述这一点。不存在加法群为$\mathbb{Z}_4$的域，所以证明先转到$\mathbb{F}_2^n$。

::: pitfall pit:capm-size-of-field (哪些地方依赖于素数 3)
方程$x + y + z = 0$只在$p = 3$时描述直线。对于素数$p \ge 5$，三个成等差数列的点满足$x - 2y + z = 0$，相应的多项式是$\prod_i \big( 1 - (x_i - 2y_i + z_i)^{p-1} \big)$，每个指数至多为$p - 1$，总次数为$(p-1)n$。这一方法同样适用，只是单项式的计数不同（@exr:capm-field-five）。在$\mathbb{F}_2^n$中，方程$x + y = 2z = 0$已经给出$x = y$，问题就没有内容了。
:::

::: check chk:capm-cap-sets
1. 用$(1 + t + t^2)^4 = 1 + 4t + 10t^2 + \dots$中的系数计算$M(4)$，并验证$3M(4) = 45$。
2. 在@thm:capm-ellenberg-gijswijt的证明中，哪里用到了$A$是无三点成等差数列的集合，而不只是用到了$A$是一个集合？
3. 定理的第二个不等式对$n = 10$给出什么？它与$3M(10)$相差多远？
:::
