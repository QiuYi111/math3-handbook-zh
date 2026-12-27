---
title: 答案与解法
---

## 自我检测

::: answer chk:lgv-weighted-paths
1. 从$a_2$到$b_1$有一条路径，即路径$a_2 \to v_1 \to b_1$。其权重为$2 \cdot 1 = 2$，所以$m(a_2, b_1) = 2$。
2. 由@eq:lgv-lattice-count、$m\bigl((0, 0), (2, 2)\bigr) = \binom{4}{2} = 6$、$m\bigl((0, 0), (3, 2)\bigr) = \binom{5}{3} = 10$、$m\bigl((1, 0), (2, 2)\bigr) = \binom{3}{1} = 3$和$m\bigl((1, 0), (3, 2)\bigr) = \binom{4}{2} = 6$可知。所以$M = \begin{pmatrix} 6 & 10 \\ 3 & 6 \end{pmatrix}$和$\det M = 36 - 30 = 6$。
:::

::: answer chk:lgv-lemma
1. 六种排列中，只有单位排列、对换$(1\;2)$和对换$(2\;3)$给出非零项，因为$m(a_1, b_3) = m(a_3, b_1) = 0$。这三项分别是$2 \cdot 3 \cdot 2 = 12$、$-1 \cdot 2 \cdot 2 = -4$和$-2 \cdot 1 \cdot 1 = -2$，其和为 6。
2. 在$(3, 3)$处的交换得到从$A_1$到$B_2$的路径$NEENEE$，以及从$A_2$到$B_1$的路径$ENNENN$。这两条路径仍首次在$(2, 2)$处相交，因此证明中的交换在$(2, 2)$处成立。它给出从$A_1$到$B_1$的路径$NEEENN$，以及从$A_2$到$B_2$的路径$ENNNEE$。这对路径不是原来的那对，因此在后续相遇点的交换不会被证明中的交换所抵消。
:::

::: answer chk:lgv-noncrossing
1. 源点是$(0, 1)$和$(1, 0)$，汇点是$(1, 2)$和$(2, 1)$。从$(0, 1)$出发，路径$NE$和$EN$都到$(1, 2)$；从$(1, 0)$出发，路径$NE$和$EN$都到$(2, 1)$。在四对中，只有从$(0, 1)$出发的$EN$与从$(1, 0)$出发的$NE$在$(1, 1)$处相交。所以有 3 对不相交，且$\binom{2}{1}^2 - \binom{2}{0}\binom{2}{2} = 4 - 1 = 3$。
2. 是的：源点满足$x = 0 \le 2$，且$y$相等；汇点满足$1 \le 3$和$2 \ge 1$。路径矩阵是$\begin{pmatrix} 3 & 4 \\ 0 & 2 \end{pmatrix}$，因为从$(2, 0)$到$(1, 2)$没有路径。所以共有$3 \cdot 2 - 4 \cdot 0 = 6$对，而且确实没有两条这样的路径会相交。
:::

::: answer chk:lgv-plane-partitions
1. 行是 0-1 序列 $00$, $10$ 或 $11$，且上行在每一列中必须不小于下行。配对 (上行, 下行) 为 $(00, 00)$, $(10, 00)$, $(10, 10)$, $(11, 00)$, $(11, 10)$ 和 $(11, 11)$，共六组。行列式是 $9 - 3 = 6$。
2. 第$(2, 2, 1)$行给出高度$0, 1, 1$，以及从$(1, -1)$到$(4, 1)$的$L_1 = NENEE$。第$(2, 1, 0)$行给出高度$-2, -1, 0$，以及从$(2, -2)$到$(5, 0)$的$L_2 = ENENE$。它们没有公共点。
:::

::: answer chk:lgv-hankel
1. $\det \begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix} = 1$和$\det \begin{pmatrix} 2 & 5 \\ 5 & 14 \end{pmatrix} = 3$，对$n = 2$，这是$n + 1$。
2. $\det \begin{pmatrix} 1 & 1 & 2 \\ 1 & 2 & 4 \\ 2 & 4 & 9 \end{pmatrix} = 1 \cdot 2 - 1 \cdot 1 + 2 \cdot 0 = 1$.
:::

::: answer chk:lgv-tableaux
1. 一个表的第一行满足$a \le b$，$c > a$位于$a$下方。当$a = 1$时，$b$有 3 种选法，$c$有 2 种；当$a = 2$时，$b$有 2 种选法，$c$有 1 种。所以共有 8 个表，且$3 \cdot 8 / 3 = 8$。
2. 路径是$L_1 = ENEENN$从$(0, 1)$到$(3, 4)$，$L_2 = NNEEN$从$(-1, 1)$到$(1, 4)$，以及$L_3 = NNNE$从$(-2, 1)$到$(-1, 4)$。在每一高度，$L_3$的点位于$L_2$的点左侧，而$L_2$的点位于$L_1$的点左侧。
:::

## 练习题

::: solution exr:lgv-small-matrices
1. $m(A_1, B_1) = \binom{4}{2} = 6$、$m(A_1, B_2) = \binom{4}{3} = 4$、$m(A_2, B_1) = \binom{4}{1} = 4$和$m(A_2, B_2) = \binom{4}{2} = 6$。行列式是$36 - 16 = 20$。
2. 路径$EENN$、$ENEN$、$ENNE$、$NEEN$、$NENE$和$NNEE$的权重分别为$1$、$q$、$q^2$、$q^2$、$q^3$和$q^4$。因此$m = 1 + q + 2q^2 + q^3 + q^4$。在$q = 1$处，这是$\binom{4}{2} = 6$。
:::

::: solution exr:lgv-bareiss-run
第$k = 1$步的主元是2和$p = 1$。它得出$a_{22} = 3 \cdot 2 - 2 \cdot 1 = 4$、$a_{23} = 1 \cdot 2 - 2 \cdot 0 = 2$、$a_{32} = 1 \cdot 2 - 0 \cdot 1 = 2$和$a_{33} = 2 \cdot 2 - 0 \cdot 0 = 4$，然后进行$p = 2$。第$k = 2$步得到$a_{33} = (4 \cdot 4 - 2 \cdot 2) / 2 = 6$。没有交换行，因此结果是6。
:::

::: solution exr:lgv-pascal-matrix
矩阵是$\begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 1 & 3 & 6 \end{pmatrix}$，其行列式为$1 \cdot 3 - 1 \cdot 3 + 1 \cdot 1 = 1$。从$(-i, 0)$到$(0, j)$的路径有$i$步 E 和$j$步 N，所以共有$\binom{i+j}{i}$条。一个不相交路径族由从$(-i, 0)$到$(0, i)$的钩形路径$N^i E^i$组成。按相反次序，两个列表都是东南顺序，因此由@thm:lgv-noncrossing-count，该行列式计数这些路径族，而钩形路径是唯一的路径族。
:::

::: solution exr:lgv-hexagon-count
1. 一种铺法显示一个立方体：顶面和两个前面是三个菱形。另一种铺法显示空盒：底面和两个后壁。对应的平面分拆是$(1)$和$(0)$。
2. 将$0, 1, \dots, 8$中的数相加，得到$1, 1, 3, 3, 4, 3, 3, 1, 1$，总和为 20。
:::

::: solution exr:lgv-tableau-small
一个表的两行满足$a\,b$和$c\,d$，且$a < c$和$b < d$，所以$c, d \ge 2$。六个表是$11/22$、$11/23$、$11/33$、$12/23$、$12/33$和$22/33$。行列式为$\det \begin{pmatrix} \binom{4}{2} & \binom{3}{2} \\ \binom{5}{2} & \binom{4}{2} \end{pmatrix} = 36 - 30 = 6$。
:::

::: solution exr:lgv-one-row
$1 \times b \times c$盒中的平面分拆是一个由$\{0, \dots, c\}$中的$b$个数组成的弱递减序列。它的路径从$(1, -1)$到$(1 + b, c - 1)$，有$b$步 E 和$c$步 N，每个这样的路径对应一个序列。所以共有$\binom{b + c}{b}$个。在$H(1, b, c)$的铺法中有一条由菱形组成的链。它是一条有$b$步一种方向和$c$步另一种方向的路径，铺法的其余部分被唯一确定。这也给出相同的数目。
:::

::: solution exr:lgv-swap-involution
1. 交换使用相同的边和顶点，只是将它们分组成了其他路径。因此，每个顶点在交换前后的路径数量相同。
2. 让 $P_1$ 从 $(0, 1)$ 经过 $(1, 1)$ 到 $(1, 3)$，让 $P_3$ 从 $(1, 0)$ 经过 $(1, 1)$ 和 $(2, 1)$ 到 $(3, 1)$，再让 $P_2$ 从 $(3, 0)$ 到 $(3, 2)$。这里 $P_1$ 只与 $P_3$ 相交，交点是 $(1, 1)$。所以 $i = 1$，$j = 3$，在 $(1, 1)$ 处交换。交换后，$P'_1$ 的终点是 $(3, 1)$，它与 $P_2$ 相交。所以下一次要选 $j = 2$，在 $(3, 1)$ 处交换。这样就回不到原来的路径族了。
:::

::: solution exr:lgv-log-concave
1. 从$(0, y)$到$(k, y')$的路径有$k$步E和$y' - y$步N。所以路径矩阵是$\begin{pmatrix} \binom{m}{k} & \binom{m-1}{k} \\ \binom{m+1}{k} & \binom{m}{k} \end{pmatrix}$。两个列表都按东南顺序排列，所以由@prop:lgv-two-paths可得，它的行列式是对路径的计数，且不小于0。
2. 取$A_1 = (0, 1)$、$A_2 = (1, 0)$、$B_1 = (k, n - k + 1)$和$B_2 = (l + 1, n - l)$。因为$k \le l + 1$和$n - k + 1 \ge n - l$，汇点按东南顺序排列。路径矩阵的行是$\binom{n}{k}, \binom{n}{l+1}$和$\binom{n}{k-1}, \binom{n}{l}$，它的行列式是对路径的计数。
:::

::: solution exr:lgv-hankel-shifted
从$A_i$到$B_j$的路径是半长为$i + j + 1$的Dyck路径，所以路径矩阵是$(C_{i+j+1})$。每条路径$P_i$在直线$x = 1$上有一个点，其高度为奇数$y_i \le \min(2i + 1, 2\sigma(i) + 1)$。这$n$个高度是$\{1, 3, \dots, 2n - 1\}$中互不相同的奇数，所以每个高度恰好出现一次。如同@thm:lgv-catalan-hankel的证明一样，从$2n - 1$向下移动可得$\sigma = \mathrm{id}$和$y_i = 2i + 1$。于是$P_i$是帐篷$U^{2i+1} D^{2i+1}$，这是唯一的不相交路径族，行列式为1。计算机给出移位2时的值为$2, 3, 4, 5$，移位1时的值为$n = 1, \dots, 4$。
:::

::: hint exr:lgv-other-involution
由@exr:lgv-swap-involution的第1部分可知，交换前后顶点的多重集不变。所以位于两条或更多路径上的顶点集合不变，$v$也不变。经过$v$的路径保持编号不变，所以$i$和$j$不变。符号按@lem:sign-exchange改变。
:::

::: hint exr:lgv-macmahon-two
对于乘积，带$i = 1$的因子按$a = 1$的证明得到$\binom{b + c}{b}$，带$i = 2$的因子在$k$上望远镜相消，得到$\prod_{j=1}^{b} \frac{j + c + 1}{j + 1}$。对于行列式，用$\binom{N}{b+1} = \binom{N}{b} \frac{c}{b+1}$和$\binom{N}{b-1} = \binom{N}{b} \frac{b}{c+1}$，取$N = b + c$。
:::

::: hint exr:lgv-motzkin-hankel
使用`examples/D2/lgv`中的`Hankel(Motzkin(30), n, 1)`和`Det`。数值以周期6重复：$1, 0, -1, -1, 0, 1$。对于$n = 2$，有两个路径族：$H$从$(0, 0)$到$(-1, 0)$，用$UHD$，符号为$+1$；以及$UD$从$(0, 0)$到$(2, 0)$，用$UD$从$(-1, 0)$到$(1, 0)$，符号为$-1$。
:::

::: hint exr:lgv-shape-two-one
矩阵为$\begin{pmatrix} \binom{n+1}{2} & 1 \\ \binom{n+2}{3} & n \end{pmatrix}$。直接计数时，第$a < c$列和元素$b \ge a$给出$\sum_{a=1}^{n} (n - a)(n - a + 1)$。
:::

::: hint exr:lgv-binomial-determinants
取源点$(0, -a_i)$和汇点$(b_j, -b_j)$。连接它们的路径有$b_j$步E和$a_i - b_j$步N。两个列表都按东南顺序排列。若对所有$i$都有$b_i \le a_i$，则先向东再向北的路径族互不相交。
:::

::: hint exr:lgv-calissons
@prop:lgv-plane-partition-tiling的每条链穿过第一类菱形$b$个、第二类菱形$c$个，共有$a$条链。$H(a, b, c)$的面积是$ab + bc + ca$个菱形。对于移动操作，增加或移去堆叠中的一个立方体。
:::

::: hint exr:lgv-karlin-mcgregor
用点$(t, x)$和权重为$\frac{1}{2}$的边$(t, x) \to (t + 1, x \pm 1)$构成图。两个行走者若有相同的奇偶性，则在同一时刻同一地点改变顺序时，他们必定在同一位置。
:::
