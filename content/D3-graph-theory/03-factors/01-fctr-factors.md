---
title: 因子与因子分解
---

完美匹配是每个顶点的度均为1的生成子图。本节介绍具有固定度数的生成子图，以及将图分割为这些子图的方法。

## 因子

::: definition def:fctr-factor (因子)
图$G$的一个**因子**是$G$的生成子图，即满足$V(H) = V(G)$的子图$H$。
:::

::: lean def:fctr-factor
:::

一个因子由其边集给出，我们通常将二者等同。

::: definition def:fctr-k-factor ($k$-因子)
设$k \ge 0$。图$G$的一个 **k-因子** 是$G$的一个因子，其中每个顶点的度都是$k$。
:::

::: lean def:fctr-k-factor
:::

1-因子的边构成一个完美匹配，而每个完美匹配都是某个1-因子的边集。2-因子是若干不相交的环，它们合起来经过所有顶点。哈密顿环是只有一个环的2-因子。一个有$n$个顶点的图的$k$-因子有$kn/2$条边，所以$kn$是偶数。特别地，顶点数为奇数的图没有1-因子。

::: definition def:fctr-factorization (因式分解)
$G$的一个*因子分解*是$G$的一组因子，它们的边集划分了$E(G)$。**1-因子分解**是分解为若干个1-因子，**2-因子分解**是分解为若干个2-因子。若图有一个*1-因子分解*或*2-因子分解*，就称它是*1-可因子分解的*或*2-可因子分解的*。
:::

::: lean def:fctr-factorization
:::

具有$k$-因子分解的图是正则图，其度数是$k$的倍数。一个$r$-正则图的1-因子分解等同于用$r$种颜色进行边着色：每种颜色类是一个完美匹配。因此，一个$r$-正则图$G$是1-可因子化的，当且仅当$\chi'(G) = r$。第六章从这一角度研究边着色。

## 完全图和二部图

@fig:fctr-opening的锦标赛是$K_6$的一个1-因子分解。同样的构造适用于所有偶数阶完全图。

::: theorem thm:fctr-complete-one-factorization (偶数阶的完全图) {lean="none: Mathlib has no 1-factorizations; the explicit construction is long"}
对每个$n \ge 1$，完全图$K_{2n}$都有一个1-因子分解。
:::

::: proof
@prop:col-round-robin给出$K_{2n}$的一个用$2n - 1$种颜色的边着色。每种颜色类是一个匹配，所以至多有$n$条边。全部$n(2n - 1)$条边分在$2n - 1$个颜色类中，所以每个颜色类恰有$n$条边，是一个完美匹配。

下面给出这个着色的明确形式。取顶点$\infty$和$0, 1, \dots, 2n - 2$，算术按模$2n - 1$进行。对应$i = 0, \dots, 2n - 2$的因子$F_i$包含边$\infty i$以及边$\{i - j, i + j\}$，其中$j = 1, \dots, n - 1$。边$ab$（满足$a, b \ne \infty$）当$a + b \equiv 2i$时属于$F_i$。由于$2n - 1$是奇数，2 在模$2n - 1$下有逆元，所以这样的$i$恰有一个。边$\infty a$只属于$F_a$。
:::

下一个定理的证明每次移除一个完美匹配。

::: theorem thm:fctr-regular-bipartite (科恩) {lean="none: Mathlib has Hall's theorem, but the induction on k that removes one perfect matching at a time is long"}
设 $k \ge 1$。每一个 $k$-正则二部图都有一个1-因子分解。
:::

::: proof
对$k$归纳。由@cor:match-regular，图$G$有完美匹配$M$。于是$G - M$是$(k - 1)$-正则二部图。当$k = 1$时，它没有边，$\{M\}$就是因子分解。当$k \ge 2$时，由归纳假设它有1-因子分解，再加上$M$就完成了分解。
:::

@cor:match-regular的证明只计算了边数，没有用到图是简单图这一条件。所以该定理对二部多重图也成立。

不是二部图的正则图未必可以1-因子分解，即使它有1-因子。在@fig:fctr-every-edge中，Petersen 图是三次图，且有完美匹配，但没有1-因子分解。第六章用边着色证明这一点。在@sec:fctr-petersen中，桥给出一个更简单的障碍。

::: check chk:fctr-factors
1. 在@fig:fctr-opening中找出包含边$5\,2$的那一轮。
2. 设$G$是$k$-正则二部图，两侧为$X$和$Y$，且$k \ge 1$。证明$\lvert X \rvert = \lvert Y \rvert$。
3. 对于哪些$n$和$r$，一个$r$-正则图且有$n$个顶点可以有1-因子？
:::
