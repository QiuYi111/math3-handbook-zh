---
title: 带角点函数的导数
---

设 $f(x) = \frac12 |x|$ 在 $\mathbb{R}$ 上。对于 $x \ne 0$，$f'(x) = \frac12 \operatorname{sign} x$ 和 $f''(x) = 0$。因此点态二阶导数会忽略角点。

设$\varphi$为一个$C^2$函数，在有界区间外满足$0$。对于一个$C^2$函数$g$，两次分部积分得到$\int g'' \varphi \, dx = \int g \, \varphi'' \, dx$。右边在$g = f$下有意义。在$(0, \infty)$上，
$$ \int_0^\infty \frac{x}{2} \, \varphi''(x) \, dx = \Big[ \frac{x}{2} \, \varphi'(x) \Big]_0^\infty - \int_0^\infty \frac12 \, \varphi'(x) \, dx = \frac12 \, \varphi(0) , $$
以及对$(-\infty, 0)$的积分也得到$\frac12 \varphi(0)$。所以
$$ \int_{\mathbb{R}} f(x) \, \varphi''(x) \, dx = \varphi(0) . $$ {#eq:lcvx-corner}
所以$f''$作用在$\varphi$上相当于在$0$处求值，正如@fig:lcvx-opening中的隆起函数所做的那样。第12.5节表明，不存在局部可积函数$g$能使$\int g \varphi \, dx = \varphi(0)$对所有这样的$\varphi$成立。所以$f''$是一个新对象：紧支撑光滑函数上的线性映射。

这样的映射$u$应当是连续的。它的导数将是$\varphi \mapsto - u(\varphi')$，因此测函数的收敛性必须控制其所有导数。没有单一范数能做到这一点，如下两个空间所示。

## 两个没有良好范数的空间

第一个空间是 $C(\mathbb{R})$，具有 G1 的收敛性，且在紧集上一致收敛（@def:fsp-compact-convergence）。对于 $k = 1, 2, \ldots$，设
$$ p_k(g) = \sup_{|x| \le k} |g(x)| . $$
则$g_j \to g$在紧集上一致成立，当且仅当$p_k(g_j - g) \to 0$对每个$k$成立。没有$p_k$是范数，因为一个连续函数可以在$[-k, k]$上恒为零，而在别处不为零。

第二个空间是 $C^\infty[0, 1]$，即在 $[0, 1]$ 上的光滑函数，其所有导数均收敛：当 $g_j^{(i)} \to g^{(i)}$ 在 $[0, 1]$ 上一致收敛于 $i$ 时，记为 $g_j \to g$。对于 $k = 0, 1, 2, \ldots$，令
$$ q_k(g) = \max_{0 \le i \le k} \sup_{0 \le x \le 1} |g^{(i)}(x)| . $$
每一个$q_k$都是一个范数，但$q_0$不能保证收敛性。函数$g_j(x) = \sin(j x)/j$具有$q_0(g_j) \le 1/j \to 0$，而$g_j'(x) = \cos(j x)$没有，因此对所有$j$都有$q_1(g_j) = 1$。

在这两个空间中，函数$p_k$或$q_k$构成的序列（每个都像范数）给出收敛性。第12.2节由此类族构造拓扑，第12.3节为其找到度量。@exr:lcvx-smooth-no-norm表明，没有范数能给出$C^\infty[0, 1]$的拓扑。

## 计划

第12.2节定义了局部凸空间及其Hahn-Banach定理。第12.3节讨论弗雷歇空间，在其中第5章的定理成立。第12.4至12.6节构建测试函数与分布，并对它们进行求导。第12.7节寻找基本解，第12.8节回到N5。

::: check chk:lcvx-examples
1. 设 $g(x) = |x - 1|$。用 $\int g \, \varphi'' \, dx$表示 $\varphi$，其中 $\varphi$如 @eq:lcvx-corner所示。
2. $g \mapsto \sup_{|x| \le 1} |g'(x)|$是$C^1(\mathbb{R})$上的范数吗？
3. 求$g(x) = x^2$在$[0, 1]$上的$q_0(g)$、$q_1(g)$和$q_2(g)$。
:::
