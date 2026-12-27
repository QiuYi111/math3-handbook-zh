---
title: 当仅剩单位元存活时
---

当每一个不相交的家族都属于恒等排列时，该引理变为一个计数公式。在平面上，当源点和汇点处于正确的顺序时，这种情况成立，因为必须交叉的两条路径必然相遇。本节对格路证明这一点，并将其应用于两条路径的情形，其中行列式给出二项式系数之间的严格不等式。

## 兼容的源与汇

::: theorem thm:lgv-noncrossing-count (按行列式计数) {lean="none: rests on thm:lgv-lemma"}
假设在@thm:lgv-lemma的设定中，每一个不相交路径族都有$\sigma = \mathrm{id}$。那么
$$ \det M = \sum_{\mathbf{P}} w(P_1) w(P_2) \cdots w(P_k) , $$
路径列表的总和 $P_i$ 从 $a_i$ 到 $b_i$ 且不相交。若所有权重为 1，则 $\det M$ 是此类列表的数量。
:::

::: proof
在@eq:lgv-lemma中，每一项都有$\operatorname{sgn} \mathrm{id} = 1$。
:::

当格路径的起止点按@fig:lgv-opening的顺序排列时，该条件成立。我们把点从左上到右下依次列出。若每个$p_{i+1}$都在$p_i$的右侧或正下方，即$x(p_i) \le x(p_{i+1})$且$y(p_i) \ge y(p_{i+1})$，则$\mathbb{Z}^2$中的点$p_1, \dots, p_k$按[东南序]{.idx}排列。

::: lemma lem:lgv-crossing (相交的路径相遇) {lean="none: needs planar lattice-path geometry"}
设$A_1, \dots, A_k$和$B_1, \dots, B_k$是按东南序排列的两列点。若$i < j$且$l < m$，则从$A_i$到$B_m$的每条格路径与从$A_j$到$B_l$的每条格路径都相交。因此，在这个以这些点为源和汇的格中，每个不相交族都满足$\sigma = \mathrm{id}$。
:::

::: proof
设$P$从$A_i$到$B_m$，$Q$从$A_j$到$B_l$。每一步都使$s = x + y$增加 1，因此每条路径在其两端之间的每条直线$x + y = s$上各有一点。对于两条路径取值范围中的每个$s$，令$d(s)$为$x - y$在$P$的点处的值减去它在$Q$的点处的值。这两个点都在直线$x + y = s$上，因此$x - y$在这两点处的奇偶性与$s$相同，所以$d(s)$是偶数。一步使$x - y$改变$\pm 1$，因此从$s$到$s + 1$，$d$的改变量为$-2$、$0$或$2$。而$d(s) = 0$表示两条路径共享直线$x + y = s$上的那个点。

$s$的公共范围非空。由$Q$的存在及汇点的顺序，得$x(B_m) \ge x(B_l) \ge x(A_j)$。由$P$及源点的顺序，得$y(B_m) \ge y(A_i) \ge y(A_j)$。因此，$P$终止于直线$x + y = s$上，且在$Q$的起点之后或与之相同；同样地，$Q$终止于或在$P$的起点之后。

在第一个公共$s$处，有一条路径始于该点。设其为$P$，位于$A_i$。点$q$在$Q$上，位于$A_j$的弱右上方，因此$x(q) \ge x(A_j) \ge x(A_i)$。同一条线上的两个点$x + y = s$与$x(q) \ge x(A_i)$在$q$处具有$x - y$大于或等于的值，因此$d \le 0$。若第一个公共$s$是$Q$的起点，则同样的论证对$y$成立，得到$d \le 0$。同样地，以汇点代替源点，在最后一个公共$s$处有$d \ge 0$。因此$d$以至多为2的步长，经过从$d \le 0$到$d \ge 0$的偶数值，并在途中取到0值。

对于第二个命题，设 $\sigma \ne \mathrm{id}$。则存在 $i < j$，满足 $\sigma(i) > \sigma(j)$。令 $m = \sigma(i)$ 和 $l = \sigma(j)$：路径 $P_i$ 和 $P_j$ 相交。
:::

在@fig:lgv-opening中，源与汇按东南顺序排列，因此根据@thm:lgv-noncrossing-count，这类家族的数量等于$3 \times 3$中由@eq:lgv-lattice-count构成的二项式系数矩阵的行列式。第四节说明了这些家族所表示的计数内容。

## 两条路径

对于$k = 2$，该定理是关于一个$2 \times 2$行列式的一个陈述。

::: proposition prop:lgv-two-paths (两条路径) {lean="none: rests on thm:lgv-lemma"}
设$A_1, A_2$和$B_1, B_2$按东南顺序排列。从$A_1$到$B_1$及从$A_2$到$B_2$的格点路径对，不相交的数目为
$$ m(A_1, B_1)\, m(A_2, B_2) - m(A_1, B_2)\, m(A_2, B_1) . $$
:::

::: proof
这是@thm:lgv-noncrossing-count与$k = 2$和@lem:lgv-crossing。手动验证时，统计相交的配对数量。在首次相遇点进行尾部交换，是从相遇配对$A_1 \to B_1$、$A_2 \to B_2$到所有配对$A_1 \to B_2$、$A_2 \to B_1$的一个双射，因为后者总是通过@lem:lgv-crossing相遇。因此，相遇配对的数量为$m(A_1, B_2)\, m(A_2, B_1)$，其余部分即为公式。
:::

一个正数序列$c_0, c_1, \dots, c_n$是对数凹的，当且仅当$c_k^2 \ge c_{k-1} c_{k+1}$成立于$0 < k < n$。则比值$c_k / c_{k-1}$递减，因此该序列先上升后下降。这给出了D1中@prop:bin-unimodal的另一种证明。

::: proposition prop:lgv-log-concave-binomial (二项式系数的行是对数凹的。)
对于$n \ge 1$和$0 \le k \le n$，
$$ \binom{n}{k}^2 - \binom{n}{k-1} \binom{n}{k+1} $$
从$(0, 1)$到$(k, n - k + 1)$及从$(1, 0)$到$(k + 1, n - k)$的不相交格点路径对的数量是正数。
:::

::: proof
放置$A_1 = (0, 1)$、$A_2 = (1, 0)$、$B_1 = (k, n - k + 1)$和$B_2 = (k + 1, n - k)$。两个列表均按东南顺序排列。从每一个$A$到每一个$B$的路径都有$n$步，且通过@eq:lgv-lattice-count。
$$ m(A_1, B_1) = m(A_2, B_2) = \binom{n}{k} , \quad m(A_1, B_2) = \binom{n}{k+1} , \quad m(A_2, B_1) = \binom{n}{k-1} . $$
所以@prop:lgv-two-paths给出了计数。一对不相交的路径是$N^{n-k} E^k$从$A_1$到$E^k N^{n-k}$，再到$A_2$。第一条路径有$x \le k$和$y \ge 1$。第二条路径沿$y = 0$，然后沿$x = k + 1$。因此它们没有公共点，计数至少为1。
:::

::: lean prop:lgv-log-concave-binomial
:::

@fig:lgv-two-paths展示了两种配对方式。该证明不仅给出不等式，还计算了差值。代数证明用一行写出$\binom{n}{k-1}\binom{n}{k+1} / \binom{n}{k}^2 = \frac{k (n - k)}{(k + 1)(n - k + 1)} < 1$，却未说明这个差值具体代表什么。路径法提供了一种计数证明，且同样的方法表明许多其他序列是对数凹的（@exr:lgv-log-concave）。

::: figure fig:lgv-two-paths {fig=d2-lgv-two-paths width=1.0}
$n = 6$、$k = 3$的情况。左图：来自@prop:lgv-log-concave-binomial证明中的配对，二者不相交。右图：来自$A_1$到$B_2$以及$A_2$到$B_1$的配对，必定相交；圆圈标记了交点。第一类共有$20^2 - 15 \cdot 15 = 175$对。
:::

::: check chk:lgv-noncrossing
1. 手动计算不相交路径对的数量，对应$n = 2$和$k = 1$，并与$\binom{2}{1}^2 - \binom{2}{0}\binom{2}{2}$进行比较。
2. 取 $A_1 = (0, 0)$、$A_2 = (2, 0)$、$B_1 = (1, 2)$、$B_2 = (3, 1)$。这两组列表都呈东南顺序吗？找出不符合条件的数对数量。
:::
