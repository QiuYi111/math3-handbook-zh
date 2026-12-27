---
title: 练习
---

::: exercise exr:lbl-small-egf {level=1}
1. 求大小至少为2的瓮的指数生成函数，以及偶长度循环排列的指数生成函数。
2. 证明从$[n]$到$[m]$的函数构成类$\operatorname{SEQ}_m(\mathcal{U})$，并推得其级数为$\exp(mx)$。
3. 哪个带标签的类，其级数为$x \exp x$？数一数它的大小为$n$的对象。
:::

::: exercise exr:lbl-involutions-small {level=1 lean=true}
1. 列出$[4]$的10个对合，按它们的2-圈的个数分组。
2. 用@eq:lbl-involutions中的和式计算$n \le 6$的$t_n$，并验证@prop:lbl-involutions的递推式。
:::

::: lean exr:lbl-involutions-small
:::

::: exercise exr:lbl-connected-small {level=1 compute=true}
1. 画出$[3]$上的4个连通图。
2. 对@fig:lbl-opening的六种形状，逐一求出它的对称数$s$，并验证$24/s$是否为其有标号图的个数。
3. 对`examples/D2/labelled`运行`ConnectedGraphs`，计算到$n = 12$，并计算$n = 10$和$n = 12$时连通图在所有图中的占比。
:::

::: exercise exr:lbl-cycles-three {level=2}
设$a_n$为$[n]$的排列中循环长度都不超过 3 的排列个数。

1. 证明 $A' = (1 + x + x^2) A$，并推导出 $a_{n+1} = a_n + n \, a_{n-1} + n (n - 1) \, a_{n-2}$。
2. 计算$a_n$，其中$n \le 7$。
3. 通过数$[5]$的排列中带有长度 4 或 5 的循环的个数，检查$a_5$。
:::

::: exercise exr:lbl-blocks-two-three {level=2 compute=true}
1. 写出$[n]$划分为大小为 2 和 3 的块的分拆对应的级数。
2. 由该级数计算$n \le 9$时的个数。
3. 分别数出每种划分类型的个数（$2 + 2 + 2$和$3 + 3$），来验证$n = 6$的值。
:::

::: exercise exr:lbl-no-fixed-maps {level=2 lean=true}
1. 直接数出$[n]$上没有不动点的映射个数。
2. 删去@thm:lbl-mappings中长度为 1 的循环，证明其级数为$\exp(-T(x))/(1 - T(x))$。
3. 检查这个级数中$n \le 3$的系数。
:::

::: lean exr:lbl-no-fixed-maps
:::

::: exercise exr:lbl-zigzag-eight {level=2 compute=true}
1. 手写出回形数表到第 8 行，并读出$n \le 9$时的$E_n$。
2. 用@eq:lbl-zigzag-recurrence检查$E_8 = 1385$。
3. 对`examples/D2/labelled`运行`Boustrophedon`，算到$n = 20$。比较$E_n/n!$与$2 (2/\pi)^{n+1}$，并描述你看到的现象。
:::

::: exercise exr:lbl-fubini {level=2}
设$a_n$为$[n]$的有序集合划分的个数，其对应的级数为@eq:lbl-fubini。

1. 由级数和首个块的选择，证明$n \ge 1$时的$a_n = \sum_{k=1}^{n} \binom{n}{k} a_{n-k}$。
2. 计算 $a_n$ 对于 $n \le 6$。
3. 证明 $a_n = \sum_k k! \, S(n, k)$。
:::

::: exercise exr:lbl-rooted-forests {level=2 lean=true}
1. 列出$[2]$和$[3]$上的有根森林，并验证其个数为$(n + 1)^{n-1}$。
2. 描述从$[n]$上的有根森林到$[n + 1]$上以$n + 1$为根的有根树的单射，并解释为什么$[n + 1]$上任意根的有根树棵树是$n + 1$倍。
:::

::: exercise exr:lbl-even-cycles {level=2}
设$b_n$为长度均为偶数的$[n]$的排列个数。

1. 证明它们的级数$B$满足$(1 - x^2) B' = x B$和$B^2 = 1/(1 - x^2)$。
2. 推导$b_{2m} = \bigl( 1 \cdot 3 \cdots (2m - 1) \bigr)^2$，并推导奇数$n$时$b_n = 0$。
3. 与@eq:lbl-odd-cycles比较：$n$为偶数时，只含偶循环的排列与只含奇循环的排列个数相同。列出所有排列，验证$n = 4$时的这一结论。
:::

::: exercise exr:lbl-exp-formula-proof {level=3}
证明@thm:lbl-exponential-formula的第 1 部分和第 3 部分，不用@thm:lbl-set-cycle，分两步进行。

1. 用标号为$n$的那部分，证明@eq:lbl-exp-recurrence。
2. 证明级数$\exp C(x)$的常数项为1，且满足相同的递推关系，并由此推导出$G = \exp C$。
3. 用递推关系计算所有$n$时连通对象的级数，其中$g_n = 1$，并说出这些对象是什么。
:::

::: exercise exr:lbl-dobinski-polynomial {level=3}
设 $B_n(u) = \sum_k S(n, k) \, u^k$，因此 $B_n(1) = B_n$。

1. 仿照@thm:lbl-dobinski的证明，证明对每个实数$u > 0$都有$B_n(u) = e^{-u} \sum_{m \ge 0} m^n u^m/m!$。
2. 检查$B_2(u) = u + u^2$时公式$n = 2$是否成立。
3. 利用$\exp(u (\exp x - 1))$在$x$中的导数，证明$B_{n+1}(u) = u \sum_{k} \binom{n}{k} B_k(u)$。
:::

::: exercise exr:lbl-connected-mappings {level=3 compute=true}
设$c_n$为$[n]$的连通映射的个数。

1. 利用$g_n = n^n$使用@eq:lbl-exp-recurrence，计算$n \le 5$时的$c_n$。
2. 用数值计算检查$n \le 8$时$c_n = \sum_{k=1}^{n} \frac{n!}{(n - k)!} \, n^{n-k-1}$是否成立。用循环点的个数$k$解释含$k$的项。
3. 计算$n = 10, 20, 40$时的比值$c_n/n^n$，并与$\sqrt{\pi/(2n)}$比较。
:::

::: exercise exr:lbl-mean-cycles {level=3}
1. 利用@thm:lbl-stirling-bgf和@thm:smb-mean-variance证明一个$[n]$的排列平均有$H_n = 1 + \frac12 + \dots + \frac1n$个循环。
2. 用同样的方法证明，循环个数的方差为$H_n - \sum_{k=1}^{n} 1/k^2$。
3. 由期望的线性性说明：对每个$k \le n$，长度为$k$的循环的平均个数是$1/k$；并由此再次推出第 1 部分。
:::

::: exercise exr:lbl-andre {level=4 source=andre1879}
阅读@andre1879，其中 D. André（D. 安德烈）给出了交错排列的级数。

1. 找出注记中关于该级数的方程，并与@thm:lbl-andre的证明比较。
2. $[n]$上的递减二叉树是指：从根出发，沿每条从根到叶的路径，标签都递减的二叉树。按最大标签拆分，给出从$[n]$的排列到这些树的单射。
3. 设$n$为奇数。证明$[n]$的上-下排列对应于每个顶点有 0 个或 2 个子节点的树。在$[5]$上画出这样的树，且根节点有 3 个顶点的左子树，共 8 棵。
:::

::: exercise exr:lbl-riddell {level=4 source=riddell1953}
阅读@riddell1953中关于图的部分。R. J. Riddell 和 G. E. Uhlenbeck 需要连通图来展开气体的压力。

1. 求所有图的级数与连通图的级数之间的关系，并与@thm:lbl-connected-graphs比较。
2. 给每个图赋权$y^e$，其中$e$是它的边数。证明此时连通图的级数为$\log \sum_n (1 + y)^{\binom{n}{2}} x^n/n!$。
3. 按$[4]$分组，找出连通图，并验证其中恰有 3 条边的图就是凯莱公式中的$4^2$棵树。
:::

::: exercise exr:lbl-gilbert {level=4 source=gilbert1956}
阅读@gilbert1956，其中 E. N. Gilbert 按边数对带标签的连通图进行计数。

1. 将他的递推关系与@eq:lbl-exp-recurrence进行比较，并与@exr:lbl-riddell的第2部分进行比较。
2. Gilbert 还计算了带自环（“吊索”）或在两顶点之间有多条线的图。写出其中一种所有图的级数，并用指数公式计算$[3]$上连通图的个数。
:::

::: exercise exr:lbl-joyal {level=4 source=joyal1981}
阅读@joyal1981的第一节，其中 A. Joyal 定义了结构物种。

1. 陈述定义，并解释@sec:lbl-classes的重标记是如何沿双射传递结构的。
2. 一个物种的导数把它的结构放在一个多了一个点的集合上。证明其级数是原级数的导数。
3. 证明循环的导数是序列，其级数为$\bigl( \log \frac{1}{1 - x} \bigr)' = \frac{1}{1 - x}$，并解释：在额外点处切开一个循环，即可得到这一对应。
:::
