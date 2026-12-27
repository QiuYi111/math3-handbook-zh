---
title: 练习
---

::: exercise exr:lgv-small-matrices {level=1}
1. 求格点中源点$A_1 = (0, 1)$、$A_2 = (1, 0)$及汇点$B_1 = (2, 3)$、$B_2 = (3, 2)$的路径矩阵及其行列式。
2. 给高度$y$处的每个E步赋权$q^y$，每个N步赋权1。列出从$(0, 0)$到$(2, 2)$的六条路径及其权重，并求$m\bigl((0, 0), (2, 2)\bigr)$。
:::

::: exercise exr:lgv-bareiss-run {level=1}
对@fig:lgv-path-matrix的路径矩阵$M$手算@alg:lgv-bareiss。写出每一步后的矩阵，并验证结果为6。
:::

::: exercise exr:lgv-pascal-matrix {level=1}
计算$\det \bigl(\binom{i+j}{i}\bigr)_{i,j=0}^{2}$。然后对$i, j = 0, 1, 2$，取源点$(-i, 0)$和汇点$(0, j)$，验证路径矩阵就是这个矩阵，并画出一个不相交族。
:::

::: exercise exr:lgv-hexagon-count {level=1}
1. 画出$H(1, 1, 1)$的两种菱形镶嵌，以及它们所表示的立方体堆和平面分拆。
2. 按$\pi_{11} + \pi_{12} + \pi_{21} + \pi_{22}$的值统计$2 \times 2 \times 2$盒中的平面分拆，并验证共有20个。
:::

::: exercise exr:lgv-tableau-small {level=1}
列出形状为$(2, 2)$且元素不超过3的半标准表。将其个数与@eq:lgv-tableau-det比较。
:::

::: exercise exr:lgv-one-row {level=2}
用两种方法证明$\operatorname{PP}(1, b, c) = \binom{b + c}{b}$：沿@prop:lgv-plane-partition-tiling中的路径，以及通过$H(1, b, c)$的菱形镶嵌。
:::

::: exercise exr:lgv-swap-involution {level=2}
1. 证明在@thm:lgv-lemma的证明中，路径族与它经尾部交换后的像是同一批顶点：两者都包含且只包含位于两条或更多路径上的顶点。
2. 改变规则：令$i$如证明中所述，令$j$为满足$P_j$与$P_i$相交的最小指标，并在$P_i$与$P_j$的最后一个公共顶点处交换。用三条格路说明这个操作不是对合。
:::

::: exercise exr:lgv-log-concave {level=2}
1. 证明$\binom{m}{k}^2 \ge \binom{m-1}{k} \binom{m+1}{k}$对$m > k \ge 0$成立，因此帕斯卡三角形的每一列都是对数凹的。这里用到的源点是$(0, 1)$、$(0, 0)$，汇点是$(k, m - k + 1)$、$(k, m - k)$。
2. 证明 $\binom{n}{k} \binom{n}{l} \ge \binom{n}{k-1} \binom{n}{l+1}$ 对于 $1 \le k \le l < n$。
:::

::: exercise exr:lgv-hankel-shifted {level=2 compute=true}
用源点$A_i = (-2i, 0)$和汇点$B_j = (2j + 2, 0)$证明$\det(C_{i+j+1})_{i,j=0}^{n-1} = 1$。再用计算机检验$\det(C_{i+j+2})_{i,j=0}^{n-1} = n + 1$对$n \le 4$是否成立。
:::

::: exercise exr:lgv-other-involution {level=3}
用另一个反自同构来证明@thm:lgv-lemma。固定一个拓扑序。在一个路径相交的家族中，令$v$是该拓扑序下首次出现在两条或以上路径上的顶点。令$i < j$为经过$v$的两条路径的最小索引，交换$P_i$和$P_j$在$v$处的尾部。证明这个映射是一个反自同构，保持权重并反转符号。
:::

::: exercise exr:lgv-macmahon-two {level=3 compute=true}
证明当$a = 2$时，@eq:lgv-macmahon的两边相等。
$$ \binom{b + c}{b} \frac{(b + c + 1)!}{(b + 1)!\,(c + 1)!} . $$
将结果与`PlanePartitions`对比验证$b, c \le 6$。
:::

::: exercise exr:lgv-motzkin-hankel {level=3 compute=true}
1. 计算 $\det(M_{i+j+1})_{i,j=0}^{n-1}$ 对 $n \le 12$的结果，并找出规律。
2. 当$n = 2$时，在Motzkin图中找出从源点$(0, 0)$、$(-1, 0)$到汇点$(1, 0)$、$(2, 0)$的所有不相交路径族，并写出它们各自的符号。
:::

::: exercise exr:lgv-shape-two-one {level=3}
证明形状为$(2, 1)$、每项都不超过$n$的半标准表共有$n(n^2 - 1)/3$个：用@thm:lgv-tableau-count证明，也直接计数说明。
:::

::: exercise exr:lgv-binomial-determinants {level=4 source=gessel1985}
设$0 \le a_1 < \dots < a_k$和$0 \le b_1 < \dots < b_k$为整数。证明$\det\bigl(\binom{a_i}{b_j}\bigr)_{i,j=1}^{k} \ge 0$，且当且仅当$b_i \le a_i$对所有$i$成立。
:::

::: exercise exr:lgv-calissons {level=4 source=david1989}
证明$H(a, b, c)$的任意一种菱形铺砌中，三种菱形分别有$ab$、$bc$和$ca$个。再证明任意两种铺砌都能通过一系列操作互相转化，每次操作把边长为1的小正六边形里的三个菱形一起旋转$180°$。
:::

::: exercise exr:lgv-karlin-mcgregor {level=4 source=karlin1959}
设$k$个行走者从偶数$x_1 < \dots < x_k$出发。每一步中，每个行走者以概率$\frac{1}{2}$向$+1$或$-1$移动，彼此独立。设$p_t(x, y)$为一个行走者在$t$步内从$x$走到$y$的概率。证明：这些行走者在时刻$t$到达$y_1 < \dots < y_k$，并且在任何时刻都没有两个行走者处在同一位置的概率为$\det\bigl(p_t(x_i, y_j)\bigr)$。
:::
