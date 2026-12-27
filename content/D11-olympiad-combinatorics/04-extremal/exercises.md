---
title: 练习
---

::: exercise exr:xtr-choose {level=1}
对每个命题，指出一个能证明它的极值对象，并给出证明。（a）每个至少有两个顶点的树都有一个度为1的顶点。（b）平面上有有限个点，不全在一条直线上，则其中存在三个点，使得由这三个点构成的三角形内部及其边上都没有集合中的其他点。（c）不存在非空的正整数集合，使得其中每个元素都是另外两个更小元素之和。
:::

::: exercise exr:xtr-integer-board {level=1}
在@ex:xtr-board中，令方格内填整数而不是自然数。（a）证明：如果每个数都至少为$-10$，结论仍然成立。（b）给出一种不同于正文中的整数标号，使得每一行和每一列都不是常数，并指出证明中哪一步失效。
:::

::: exercise exr:xtr-path-length {level=1}
设$G$是一个图，且$\delta(G) = d \ge 1$。证明$G$中有一条至少有$d$条边的路径。给出一个满足$\delta(G) = d$的图，其中每条路径的边数都不超过$d$。
:::

::: exercise exr:xtr-imo1988-chain {level=1}
验证$(240, 27)$对整数$k$满足$a^2 + b^2 = k(ab + 1)$，并求出$k$。从它出发运行第4节的下降过程，检验过程终止于$(0, \sqrt k)$或$(\sqrt k, 0)$。
:::

::: exercise exr:xtr-rearrange-small {level=1}
对于$a = (1, 2, 3, 4)$，求$a_1 c_1 + a_2 c_2 + a_3 c_3 + a_4 c_4$在数$1, 2, 3, 4$的所有排列$c$中的最小值和最大值。有多少种排列能得到最小值？
:::

::: exercise exr:xtr-pie-even {level=1}
证明：在@ex:xtr-pie的派战中，如果人数为偶数，可能出现每个人都挨打的情况。
:::

::: exercise exr:xtr-descent-three {level=2}
证明方程$x^2 + y^2 = 3z^2$在整数范围内的解仅有$x = y = z = 0$。（考虑模3的平方数，取具有最小正$\lvert z \rvert$的解。）
:::

::: exercise exr:xtr-sqrt-three {level=2}
用类似于第4节的方法，证明$\sqrt3$是无理数：从$\sqrt3 = a/b$出发，构造一个分母为正且比$\sqrt3$更小的分数。
:::

::: exercise exr:xtr-pie-five {level=2}
在@ex:xtr-pie的派战中，证明没有人会被超过五个派击中。（如果$A$和$B$都朝$P$投掷，观察角度$APB$。）
:::

::: exercise exr:xtr-polygon {level=2}
平面上有有限个点，至少三个，且任意三点不共线。证明存在一个多边形，它的顶点恰好是这些点，且各边互不相交。（从最低的点开始。）
:::

::: exercise exr:xtr-max-principle {level=2}
$m \times n$棋盘的每个方格都填有一个实数。不在棋盘边界的数等于它四个相邻格中数的平均值。证明：棋盘上最大的数一定在边界上。
:::

::: exercise exr:xtr-rearrange-max {level=2}
在@ex:xtr-rearrange中，证明和$a_1 c_1 + \dots + a_n c_n$在$c_1 \le c_2 \le \dots \le c_n$时最大。推得当两个列表均上升时，$a_1 b_1 + a_2 b_2 + \dots + a_n b_n \ge a_1 b_n + a_2 b_{n-1} + \dots + a_n b_1$成立。
:::

::: exercise exr:xtr-matching-code {level=2 compute=true}
使用程序 examples/D11/uncross。对随机选取的$n$个红点和$n$个蓝点，其中$n$取3到7，统计从随机匹配开始的去交叉过程停止在最短匹配上的频率。同时找出所遇到的最大交换次数。
:::

::: exercise exr:xtr-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，用 `Finset.exists_max_image`证明：一个非空有限实数集必有至少一个元素不小于该集中其他所有元素。然后用 `WellFounded.min`说明：每一个非空自然数集都有最小元素，并将这两个命题与 @def:xtr-extremal-principle的第 2 步进行比较。
:::

::: exercise exr:xtr-area-four {level=3}
平面上有有限个点，不全共线，且以这些点为顶点的每个三角形面积都不超过1。证明所有点都位于某个面积不超过4的三角形内。（取面积最大的三角形。）
:::

::: exercise exr:xtr-de-bruijn-erdos {level=3}
设$S$是平面上的$n \ge 3$个点的集合，这些点不共线。证明$S$至少有$n$条直线。（使用@thm:xtr-sylvester-gallai并对$n$进行归纳：移去一条普通直线上的一个点。）
:::

::: exercise exr:xtr-empty-circle {level=3}
平面上有有限个点，至少三个，且不全共线。证明存在一个圆经过其中三个点，且其余点都不在该圆内部。（取距离最近的一对点$A$，$B$，然后取一点$C$，使得角$ACB$最大。）
:::

::: exercise exr:xtr-even-cycle {level=3}
设$G$是一个图，且$\delta(G) \ge 3$。证明$G$中有一个偶数长度的环。（取一条最长路径，并考察其第一个顶点的三个邻点。）
:::

::: exercise exr:xtr-imo2007 {level=3}
设$a$和$b$为正整数，且$4ab - 1$整除$(4a^2 - 1)^2$。证明$a = b$。这是2007年国际数学奥林匹克竞赛第5题[@imo2007]。
:::

::: exercise exr:xtr-hesse {level=4 source=kelly1986}
复射影平面中的一个点是由三个不全为零的复数组成的三元组$(x, y, z)$，彼此成倍数关系的三元组表示同一个点。三个点共线，当且仅当它们的三元组构成的$3 \times 3$行列式为0。令$\omega = e^{2\pi i/3}$，并对$\{1, \omega, \omega^2\}$中的$\zeta$取九个点$(0, 1, -\zeta)$、$(-\zeta, 0, 1)$和$(1, -\zeta, 0)$。证明：经过这九个点中任意两点的直线上都有第三个点，因此西尔维斯特-加劳定理在复数域上不成立。求出这些直线的条数。
:::

## 讨论

- 极值原理的三个步骤是：选择一个量，验证存在极值对象，然后利用它。从本章中选取三个证明，与朋友讨论每个证明中哪一步最难，以及你最初会尝试哪些错误的量。
- 第五节以两种方式讲述了同一个证明：一种是最优匹配，另一种是缩短长度的过程。找出本章或第三章中另一个可以同样用这两种方式讲述的证明，并讨论每种方式各自提供的独特优势。
- 把凯利的西尔维斯特-加劳定理证明讲给朋友听。在你展示如何选取一个点和一条直线之前，先让他们尝试取最近的一对点，并让他们自己发现这种做法为什么行不通。
- 一个小项目：编写一个程序，输入一组随机点，找出所有直线，并统计普通直线的数量。对包含$n$个点的多个点集，将统计结果与$n/2$进行比较，寻找普通直线较少的点集，例如位于两条直线上的点。
