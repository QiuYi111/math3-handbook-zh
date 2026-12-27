---
title: 练习
---

::: exercise exr:smb-words-compositions {level=1}
1. 证明：各部分都至少为 3 的 $n$ 的组成具有级数 $(1 - x)/(1 - x - x^3)$；并计算 $n \le 10$ 时的个数。
2. 和为 10、恰好有 4 个部分的组成有多少个？
3. 用这些构造描述以 $\{a, b, c\}$ 为字母表、不以 $a$ 开头的词，并求它们的级数。
:::

::: exercise exr:smb-motzkin-first {level=1}
1. 画出长度为 3 的四种 Motzkin 路径。
2. 用@eq:smb-motzkin中的和计算$M_6$。
3. 画出 4 个顶点的单叉-二叉（unary-binary）树，并验证这样的树有 $M_3$ 棵。
:::

::: exercise exr:smb-parts-one-two {level=1}
设$a_{n,k}$是把 $n$ 分拆成各部分属于 $\{1, 2\}$、且恰好有 $k$ 个部分等于 2 的组成的个数。

1. 证明 $\sum_{n,k} a_{n,k} x^n u^k = 1/(1 - x - u x^2)$。
2. 证明 $a_{n,k} = \binom{n-k}{k}$，并推导出 $F_{n+1} = \sum_{k} \binom{n-k}{k}$。
:::

::: exercise exr:smb-odd-parts {level=2 lean=true}
1. 证明$(1 - x^2)/(1 - x - x^2)$的系数在 $n \ge 1$ 时是斐波那契数$F_n$，从而 $n$ 有 $F_n$ 种分拆为奇数部分的组成。
2. 列出5分拆成奇数部分的所有分拆。
3. 对 $n \ge 1$，找出一个双射，把 $n$ 分拆为奇数部分的组成与把 $n - 1$ 分拆为 1 和 2 的组成对应起来。
:::

::: exercise exr:smb-degree-023 {level=2 compute=true}
设$t_n$为具有$n$个顶点的平面树的个数，其中每个顶点有0、2或3个子节点。

1. 证明 $T(x) = x \bigl( 1 + T(x)^2 + T(x)^3 \bigr)$。
2. 比较系数，计算 $n \le 9$ 时的 $t_n$。
3. 画出有6个顶点的树。
:::

::: exercise exr:smb-narayana-bgf {level=2}
1. 证明：对于顶点记作 $x$、叶子记作 $u$ 的平面树，有 @eq:smb-narayana-bgf。
2. 通过迭代方程计算$x^4$和$x^5$中$P(x, u)$的系数，并与@eq:smb-narayana比较。
:::

::: exercise exr:smb-mean-leaves {level=2}
1. 利用@eq:smb-narayana的对称性，证明具有$n \ge 1$条边的随机平面树平均有$(n + 1)/2$个叶节点。
2. 用@thm:smb-mean-variance加以证明。对$u$中的@eq:smb-narayana-bgf在$u = 1$处求导，并利用$P = x/(1 - P)$和$P = (1 - \sqrt{1 - 4x})/2$。
:::

::: exercise exr:smb-distinct-pset {level=2 compute=true}
1. 用幂集构造描述把 $n$ 分拆为互不相同的奇数部分的划分，并写出它们的级数。
2. 计算 $n \le 15$ 时的个数。
3. 与@exr:ptid-self-conjugate中的自共轭分拆作比较。
:::

::: exercise exr:smb-necklace-prime {level=2 lean=true}
设$p$为质数，$q \ge 1$。

1. 用@eq:smb-cycle证明：长度为 $p$、珠子有 $q$ 种颜色的项链共有 $(q^p - q)/p + q$ 条。
2. 推导费马小定理 $q^p \equiv q \pmod p$。
3. 不使用级数，证明第 1 部分的计数。长度为 $p$ 的哪些词等于它的另一个循环移位？
:::

::: exercise exr:smb-cyclic-compositions {level=2 compute=true}
把 $n$ 的一个循环组成是指把它的各部分循环移位后视为相同，所以 $2 + 1 + 1$、$1 + 2 + 1$ 和 $1 + 1 + 2$ 是同一个组成。

1. 证明$n \ge 1$的循环组成的个数为$\frac{1}{n} \sum_{d \mid n} \varphi(d) \bigl( 2^{n/d} - 1 \bigr)$。
2. 列出 4 和 5 的循环组成，并计算 $n \le 10$的个数。
:::

::: exercise exr:smb-powerset-proof {level=3}
仿照@thm:smb-multiset证明@thm:smb-powerset。利用$\log(1 + y) = \sum_{k \ge 1} (-1)^{k-1} y^k/k$，它可由@lem:smb-exp-log推出。
:::

::: exercise exr:smb-parts-variance {level=3}
1. 利用@eq:smb-composition-bgf和@thm:smb-mean-variance证明随机一个$n \ge 2$的组成中，部分个数的方差为$(n - 1)/4$。
2. 用$n - 1$的@fig:smb-compositions缝隙，不用级数，解释均值与方差。
:::

::: exercise exr:smb-schroeder-paths {level=3 compute=true}
1. 证明从$(0, 0)$到$(n, n)$的格路，只走$(1, 0)$、$(0, 1)$和$(1, 1)$三种步，且始终不高于直线$y = x$，其个数为$r_n$。
2. 证明 $r_n = \sum_{k=0}^{n} \binom{n+k}{2k} C_k$，其中 $k$是大施罗德路径的向上步数。核对@fig:smb-schroeder的计数。
3. 用@sec:smb-recursive和正文第2部分的递推关系，计算$n \le 8$时的$r_n$。
:::

::: exercise exr:smb-otter-small {level=3 compute=true}
1. 用@eq:smb-otter，取$h_1, \dots, h_7$，计算$f_6$与$f_7$。
2. 画出有 6 个顶点的六个自由树。
3. 运行`examples/D2/symbolic`中的`FreeTrees`，直到$n = 20$，并与@fig:smb-alkanes中的烷烃比较：为什么烷烃比自由树少？
:::

::: exercise exr:smb-motzkin-paper {level=4 source=motzkin1948}
阅读@motzkin1948，列出其中的计数问题。数$M_n$也等于在圆周上$n$个点中取若干点，用互不相交的弦两两相连（每个点至多接一条弦）的方法数。请先用第一条弦分解来证明这一点，再给出它与长度为$n$的Motzkin路径之间的双射。
:::

::: exercise exr:smb-cayley-trees {level=4 source=cayley1857}
阅读@cayley1857。凯利按树的支的个数（即边数）计数树，请把他的乘积写成@thm:smb-rooted-trees的记号，解释下标的变化，并将他的数值与@sec:smb-trees中的数值比较。
:::

::: exercise exr:smb-otter {level=4 source=otter1948}
阅读@otter1948，写出差异特征定理：它联系一棵树的顶点种类、边种类与对称边。对 5 个顶点的三棵自由树验证该定理，再说明为什么对所有自由树把该定理求和就得到@eq:smb-otter。
:::

::: exercise exr:smb-flajolet {level=4 source=flajolet2009}
阅读@flajolet2009第一章。本章增加了两种构造：点法，即标出一个对象的一个原子；以及代换。找出这两种构造在生成函数上的运算。用点法计算有$n$个顶点且有一个标记顶点的平面树的个数，并核对$n = 3$时的结果。
:::
