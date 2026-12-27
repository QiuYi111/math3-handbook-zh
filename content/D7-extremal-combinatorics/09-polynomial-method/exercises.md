---
title: 练习
---

::: exercise exr:capm-third-card {level=1}
这些卡片是$\mathbb{F}_3^4$的81个点。

1. 哪张卡片与$(0, 1, 2, 1)$和$(2, 1, 0, 0)$组成一条直线？
2. 有多少条直线经过一个给定的卡片？
3. 游戏结束时，已有78张卡片作为26条直线被取走。证明最后三张卡片构成一条直线。（全部81个点的和是多少？）
:::

::: exercise exr:capm-bowl {level=1}
证明由$(a, b, a^2 + b^2)$（其中$a, b \in \mathbb{F}_3$）给出的九个点在$\mathbb{F}_3^3$中构成cap集。（对和为0的三个元素，它们的平方和是多少？）
:::

::: exercise exr:capm-m-three {level=1}
列出$x_1, x_2, x_3$中所有指数不超过2且总次数不超过2的单项式，并推出$M(3) = 10$。在指数不超过2的27个单项式中，有多少个次数恰好为3？
:::

::: exercise exr:capm-product-rank {level=1}
设$u, v, w$是分别定义在有限集$A$、$B$和$C$上、取值于域$F$的函数，并设$T(x, y, z) = u(x) \, v(y) \, w(z)$。函数$T$的切片秩是多少？举出一个切片秩为1但不属于这种形式的函数的例子。
:::

::: exercise exr:capm-all-functions {level=2}
设$p$为质数，$n \ge 1$。

1. 对于$a \in \mathbb{F}_p^n$，找出一个最高次幂不超过$p - 1$的多项式，使其在$a$处取值为1，其余所有点处取值为0。
2. 证明每个函数$\mathbb{F}_p^n \to \mathbb{F}_p$都恰好由一个指数不超过$p - 1$的多项式给出。
3. 设$g : \mathbb{F}_p^n \to \mathbb{F}_p$除一个点外处处为0。它的多项式的总次数是多少？
:::

::: exercise exr:capm-cauchy-davenport {level=2}
设$p$为质数，并设$A, B \subseteq \mathbb{F}_p$非空。设$A + B$是所有和$a + b$构成的集合，其中$a \in A$且$b \in B$。证明
$$ \lvert A + B \rvert \ge \min(p, \; \lvert A \rvert + \lvert B \rvert - 1) . $$

1. 首先令 $\lvert A \rvert + \lvert B \rvert > p$。证明 $A + B = \mathbb{F}_p$。
2. 现在设$\lvert A \rvert + \lvert B \rvert \le p$。假设$A + B$包含在一个有$\lvert A \rvert + \lvert B \rvert - 2$个元素的集合$C$中，并考察$\prod_{c \in C} (x + y - c)$。
:::

::: exercise exr:capm-double-cover {level=2}
设$n \ge 1$。在$\mathbb{R}^n$中取$m$个超平面，同一个超平面可以出现多次，它们把$\{0, 1\}^n$中除0外的每个顶点至少覆盖两次，且都不含0。证明$m \ge n + 1$，并且$m = n + 1$是可能的。
:::

::: exercise exr:capm-permutation {level=2}
设 $p$ 为质数且 $1 \le k < p$。设 $a_1, \dots, a_k \in \mathbb{F}_p$ 为任意元素，且 $b_1, \dots, b_k \in \mathbb{F}_p$ 互不相同。证明存在 $\{1, \dots, k\}$ 的一个排列 $\sigma$，使得和 $a_1 + b_{\sigma(1)}, \dots, a_k + b_{\sigma(k)}$ 均不同 [@alon2000]。

1. 将该命题表述为对网格$\{b_1, \dots, b_k\}^k$上的$f = \prod_{i < j} (x_i - x_j)(a_i + x_i - a_j - x_j)$的条件。
2. 使用$\prod_{i < j} (x_j - x_i) = \sum_{\pi} \operatorname{sgn}(\pi) \, x_1^{\pi(1)} \cdots x_k^{\pi(k)}$，其中$\pi$遍历从$\{1, \dots, k\}$到$\{0, \dots, k-1\}$的双射，求$f$中$x_1^{k-1} \cdots x_k^{k-1}$的系数。
:::

::: exercise exr:capm-line-counts {level=2}
设$A \subseteq \mathbb{F}_3^n$是一个有$s$个点的帽。

1. $\mathbb{F}_3^n$中有多少条直线在$A$中恰好有两点、恰好一点和没有点？
2. 比较乘积cap$\{0, 1\}^2 \times \{0, 1\}^2$与四维中含20个点的cap的数值。
3. 如果一个cap不能再添加任何点，就称它是*完备的*。证明两个完备cap的乘积是完备的。由此推出，对每个$n \ge 1$，$\{0, 1\}^n$是一个完备cap，尽管当$n \ge 3$时它不是最大的cap。
:::

::: exercise exr:capm-matrix-rank {level=2}
设$M : A \times B \to F$是一个矩阵，其中$A$和$B$是有限集。

1. 证明$M$的秩是使$M(x, y)$能写成$r$个$u(x) \, g(y)$型的乘积之和的最小$r$。所以秩就是两个变量的切片秩。
2. 设$C$是有限非空集，并设$T(x, y, z) = M(x, y)$是$A \times B \times C$上的函数。函数$T$的切片秩是多少？
:::

::: exercise exr:capm-diagonal-k {level=2}
设$k \ge 2$。关于$A^k$上的$k$个变量的函数，一个切片是一个单变量函数与其余$k - 1$个变量的函数的乘积。设$T : A^k \to F$恰好在点$(x, x, \dots, x)$处非零。对$k$用归纳法证明$T$的切片秩为$\lvert A \rvert$。
:::

::: exercise exr:capm-field-five {level=2}
设$A \subseteq \mathbb{F}_5^n$中不含三个不同的点$x, y, z$满足$x + z = 2y$。设$M_5(n)$为满足$\alpha_1 + \dots + \alpha_n \le \frac{4n}{3}$的$\alpha \in \{0, 1, 2, 3, 4\}^n$的个数。

1. 证明$\lvert A \rvert \le 3 M_5(n)$。
2. 手算$M_5(4)$，并将结果与$5^4$比较。
:::

::: exercise exr:capm-optimum {level=3}
设$\varphi(u) = u^{-2/3} (1 + u + u^2)$，其中$0 < u \le 1$。

1. 证明$\varphi$在$4u^2 + u - 2 = 0$的正根$u_0$处取得最小值。
2. 证明$\varphi(u_0) = \frac 38 \big( 207 + 33 \sqrt{33} \big)^{1/3}$。（利用$u_0$满足的方程把$\varphi(u_0)^3$写成不含$u_0$高次幂的形式。）
:::

::: exercise exr:capm-other-equations {level=3}
设$p$为质数，$n \ge 1$。

1. 设$p \ge 5$。在$\mathbb{F}_p^n$中找出一个含$p^{n-1}$个点的集合，其中不存在点$x, y, z$（相同或不同均可）满足$x + y + z = 0$。在证明@thm:capm-ellenberg-gijswijt时，哪一步对这个方程不成立？
2. 设$a, b, c \in \mathbb{F}_p$非零且满足$a + b + c = 0$。设$A \subseteq \mathbb{F}_p^n$中不存在三个不同的点满足$ax + by + cz = 0$。证明存在一个仅依赖于$p$的数$\theta_p < p$，使得$\lvert A \rvert \le 3 \, \theta_p^n$成立。
:::

::: exercise exr:capm-more-values {level=3}
设 $D \ge 3$。我们称$\{0, 1, \dots, D-1\}^n$中的三个不同的向量为“太阳花”，如果在每一坐标上，它们的值要么全部相等，要么全部不同。设$\mathcal{F} \subseteq \{0, 1, \dots, D-1\}^n$中不含太阳花。

1. 设$D = 3$。证明$\lvert \mathcal{F} \rvert \le 3 M(n)$。
2. 对所有 $D \ge 3$ 都有 $\lvert \mathcal{F} \rvert \le \big( \frac D3 \cdot 2.7552 \big)^n$。（在每个坐标中随机选取三个 $D$ 的值。）
3. 这给出了$D = 4$的值，为何对每一个$D$而言都优于平凡界限？
:::

::: exercise exr:capm-olson {level=3}
设$q_1, \dots, q_r$是同一个质数$p$的幂，满足$q_i \ge 2$，设$G = \mathbb{Z}_{q_1} \times \dots \times \mathbb{Z}_{q_r}$，并设$m > \sum_{i=1}^{r} (q_i - 1)$。本练习证明J. Olson的一个定理[@olson1969]：在$G$的任意$m$个元素$g_1, \dots, g_m$（可重复）中，有一个或多个元素之和为0。

1. 设$q$是$p$的幂。对整数$s \ge 1$证明：数$\binom{s-1}{q-1}$若满足$q$整除$s$，则模$p$等于1；否则模$p$等于0。（利用$(1 + t)^q \equiv 1 + t^q$模$p$。）
2. 设$a_1, \dots, a_m \ge 1$是自然数。求多项式$P \in \mathbb{F}_p[x_1, \dots, x_m]$，其总次数不超过$q - 1$，在满足$\sum_j a_j x_j \equiv 0$的点$x \in \{0, 1\}^m$$q$处取值为1，在$\{0, 1\}^m$的其余各点处取值为0。（考察$\prod_j \big( 1 + x_j ((1 + t)^{a_j} - 1) \big)$中$t^k$的系数。）
3. 用@thm:capm-nullstellensatz证明该定理。
4. 设$q$是一个质数的幂。证明：一个无自环的有限图，若平均度大于$2q - 2$且最大度不超过$2q - 1$，则包含一个$q$-正则子图。
:::

::: exercise exr:capm-dimension-four {level=4 source=davismaclagan2003}
证明$\mathbb{F}_3^4$中的cap至多有20个点。假设$A$是含21个点的cap。该空间有40类互相平行的三个超平面。对每一类，设$P$为$A$中落在该类同一个超平面内的两点对的数量，设$T$为三点组的数量。

1. 证明所有类上$P$的和为$13 \binom{21}{2} = 2730$，且$T$的和为$4 \binom{21}{3} = 5320$。
2. 三个超平面类可以有多少个交点？在所有情况下计算 $3T - 16P$。
3. 推得每一类的数目是$9, 9, 3$或$7, 7, 7$，并找出矛盾。
:::

::: exercise exr:capm-compute-m {level=2 compute=true}
编写一个使用$M(n)$且仅包含整数的程序。

1. 找出$M(100)$的所有数位，并在@sec:capm-computing的平方根表中验证其根。
2. 对于哪些 $n$ 与 $2 \le n \le 100$，$M(n)^{1/n}$ 小于 $M(n-1)^{1/(n-1)}$？解释这个规律。
3. 最大的$n$是多少，使得$3M(n)$大于$3^n$的百分之 one？
:::

::: exercise exr:capm-lean {level=2 lean=true}
在域`ZMod 3`上的平面中，任意一组5个点都包含三个不同的点，其向量和为0。该平面仅有$2^9 = 512$个子集，其中126个子集包含5个点，因此可通过核进行完整验证。
:::

## 谈谈它

- 兰兰证明帽集时从未考察帽的形状。它只使用一个事实：方程$x + y + z = 0$在非平凡情况下无解。这种方法是优势还是劣势？
- *教学环节* 给一组学生27张内容相同的卡片。让他们找出一个没有形成直线的最大的卡片组合。然后展示根据公式@prop:capm-small-caps计算平面中配对数量的结果，并让他们判断加入第10张卡片会出现在何处导致失败。
- 项目：在五维空间中寻找大帽（large caps），并利用对称群来实现。选择一组线性变换构成的群，仅从整个轨道构建帽。你能接近 45 吗？搜索速度提升了多少？
