---
title: 交叉引理
---

一个图是平面图，如果它能在平面上画出来，且没有两条边相交。交叉引理表明，边数多的图交叉数也多，其证明方法是随机删除顶点。

图$G$的一种画法，把每个顶点放在平面上一个各自不同的点，每条边放在一条简单曲线上，这条曲线连接边的两个端点，且不经过其他顶点。如果一种画法满足以下三个性质，就称它是良好的：两条边只在有限个点相交；有公共端点的两条边只在该端点处相交；没有公共端点的两条边至多相交一次，相交处叫交叉。交叉是指没有公共端点却相交的一对边。把边画成直线段，且没有三个顶点共线时，这样的画法是良好的。@fig:altr-crossing展示了$K_6$的两种这样的画法。

::: definition def:altr-crossing-number (交叉数) {lean="none: drawings of graphs in the plane are not in Mathlib"}
图$G$的**交叉数**$\operatorname{cr}(G)$，是$G$的所有良好画法中交叉数的最小值。
:::

没有交叉的良好画法就是平面图的画法，因此$\operatorname{cr}(G) = 0$当且仅当$G$是平面图。交叉数最少的画法总能通过在被边相交的点处交换两条边的部分，变成良好画法。

::: figure fig:altr-crossing {fig=d4-altr-crossing width=1}
$K_6$的两种直线画法。（a）在正六边形上，每4个顶点确定一个交叉，因此共有$\binom{6}{4} = 15$个交叉。（b）在两个三角形上，一个在另一个里面并稍微转过一些，有3个交叉，用点标出。
:::

## 由欧拉公式得到的界

::: proposition prop:altr-crossing-euler (用欧拉公式估计交叉数) {lean="none: needs drawings in the plane and Euler's formula, not in Mathlib"}
设$G$有$n \ge 3$个顶点和$m$条边。则$\operatorname{cr}(G) \ge m - 3n + 6$。因此$\operatorname{cr}(G) \ge m - 3n$对每个图$G$都成立。
:::

::: proof
取$G$的一个良好画法，它有$\operatorname{cr}(G)$个交叉。每个交叉处删去两条边中的一条。至多删去$\operatorname{cr}(G)$条边，剩下的图$H$的该画法没有交叉。因此$H$是平面图，有$n$个顶点，至少$m - \operatorname{cr}(G)$条边。

我们证明$H$至多有$3n - 6$条边。如果$H$连通，这就是@prop:planar-edge-bound，它由欧拉公式（@thm:euler-formula）得到。否则设$H$有$c \ge 2$个连通分量，各分量的顶点数为$n_1, \dots, n_c$。顶点数$n_i \ge 3$的分量至多有$3 n_i - 6$条边，只有1个或2个顶点的分量至多有$n_i - 1$条边。在所有情况下，每个分量至多有$3 n_i - 3$条边，总和至多为$3n - 3c \le 3n - 6$。因此$m - \operatorname{cr}(G) \le 3n - 6$。

对于第二个结论：有$n \le 2$个顶点的图满足$m \le 1$。于是当$n \ge 1$时$m - 3n < 0$，当$n = 0$时$m - 3n = 0$。
:::

对于$K_6$，这个界是$15 - 18 + 6 = 3$，而@fig:altr-crossing(b)中的画法有3个交叉。因此$\operatorname{cr}(K_6) = 3$。对于$K_n$，当$n$很大时，这个界约为$n^2/2$，而六边形画法有$\binom{n}{4}$个交叉。实际的量级是$n^4$，下面的定理将证明这一点。

## 交叉引理

::: theorem thm:altr-crossing-lemma (交叉引理) {lean="none: rests on the crossing number, which needs drawings in the plane"}
设$G$有$n$个顶点和$m \ge 4n$条边。则
$$ \operatorname{cr}(G) \ge \frac{m^3}{64 n^2} . $$
:::

::: proof
固定$G$的一个良好画法，它有$\operatorname{cr}(G)$个交叉。令$0 < p \le 1$，并把每个顶点以概率$p$放入集合$S$，各顶点相互独立。令$H$为由$S$诱导的子图，按$G$的画法画出。这个$H$的画法是良好的。设$n_H$、$m_H$和$x_H$分别是$H$的这个画法中的顶点数、边数和交叉数。由@prop:altr-crossing-euler，
$$ x_H \ge \operatorname{cr}(H) \ge m_H - 3 n_H . $$
这适用于每一个结果，因此也适用于均值。

我们计算期望值。一个顶点在$S$中的概率是$p$，所以$\mathbb{E}[n_H] = pn$。一条边在$H$中，当且仅当它的两个端点都在$S$中，所以$\mathbb{E}[m_H] = p^2 m$。因为画法是良好的，一个交叉是一对没有公共端点的边。因此它涉及4个互不相同的顶点，当这4个顶点都在$S$中时，它就是$H$的画法中的一个交叉。因此$\mathbb{E}[x_H] = p^4 \operatorname{cr}(G)$。由期望的线性性，
$$ p^4 \operatorname{cr}(G) \ge p^2 m - 3 p n , \qquad \operatorname{cr}(G) \ge \frac{m}{p^2} - \frac{3n}{p^3} . $$
取$p = 4n/m$，由于$m \ge 4n$，它至多为1。于是
$$ \operatorname{cr}(G) \ge \frac{m^3}{16 n^2} - \frac{3 m^3}{64 n^2} = \frac{m^3}{64 n^2} . $$
:::

对于$K_n$，有$m = n(n - 1)/2$，并且当$n \ge 9$时$m \ge 4n$。该引理给出$\operatorname{cr}(K_n) \ge n(n - 1)^3 / 512$。A. Hill 找到了$K_n$的画法，其中有
$$ H(n) = \frac{1}{4} \left\lfloor \frac{n}{2} \right\rfloor \left\lfloor \frac{n - 1}{2} \right\rfloor \left\lfloor \frac{n - 2}{2} \right\rfloor \left\lfloor \frac{n - 3}{2} \right\rfloor $$
个交叉，约为$n^4/64$个；R. K. Guy 猜想这些画法是最优的。对于$n \le 12$，该猜想已被证明。因此该引理给出了正确的量级$n^4$，但其常数约小了8倍。OpenAI 的一份预印本，日期为2026年9月23日，声称对每个$n$都证明了该猜想[@openai2026y]。写作时它尚未经过同行评审，本章也不使用它。@fig:altr-crossing-random展示了这两个界随$H(n)$的变化。

::: figure fig:altr-crossing-random {fig=d4-altr-crossing-random width=1}
作为 Hill 计数$H(n)$的一部分，$\operatorname{cr}(K_n)$的下界与$9 \le n \le 80$的对比图。实线是交叉引理给出的界，它趋于$1/8$。虚线是@prop:altr-crossing-euler的界$m - 3n + 6$，它趋于0。
:::

对于所有$m \ge 4n$，该引理在相差一个常数因子的意义下是紧的。取$n/k$个互不相交的$K_k$副本，其中$k$约为$2m/n$。这个图约有$m$条边。把每个副本画在正多边形上，有$\binom{k}{4}$个交叉，并使各副本互不相交。总数约为$(n/k) k^4 / 24 = m^3 / (3 n^2)$。

## 用程序统计交叉点

@alg:altr-crossings计算直线画法的交叉数。两条没有公共端点的线段$ab$和$cd$相交，当且仅当$c$和$d$位于直线$ab$的两侧，且$a$和$b$位于直线$cd$的两侧。在哪一侧由$2 \times 2$行列式的符号决定。

::: algorithm alg:altr-crossings (直线画法的交叉数)
1. 设 $x = 0$
2. 对每一对没有公共端点的边$ab$和$cd$：如果直线$ab$将$c$与$d$分在两侧，并且直线$cd$将$a$与$b$分在两侧，就把$x$加1
3. 返回 $x$
:::

```go file=examples/D4/deletion/deletion.go region=crossings
count := 0
for i, e := range edges {
    for _, f := range edges[i+1:] {
        if e[0] == f[0] || e[0] == f[1] || e[1] == f[0] || e[1] == f[1] {
            continue // edges with a common end do not cross
        }
        a, b, c, d := pts[e[0]], pts[e[1]], pts[f[0]], pts[f[1]]
        if orient(a, b, c)*orient(a, b, d) < 0 && orient(c, d, a)*orient(c, d, b) < 0 {
            count++
        }
    }
}
return count
```

程序测试的结果是：正六边形上的$K_6$有15个交叉，正五边形上的$K_5$有5个交叉，用两个三角形画出的$K_6$有3个交叉。

## 点与直线

设$P$是平面上一个有限点集，$L$是一个有限直线集。关联对是满足$(q, \ell)$的一对元素，其中$q \in P$、$\ell \in L$且$q$在$\ell$上。设$I(P, L)$为关联对的个数。两点至多确定一条直线，因此简单计数得到$I(P, L) \le \lvert P \rvert \lvert L \rvert^{1/2} + \lvert L \rvert$。正确的数量级由 E. Szemerédi 和 W. T. Trotter 得到[@szemereditrotter1983]。L. A. Székely 发现，交叉引理能给出一个简短证明[@szekely1997]。

::: theorem thm:altr-szemeredi-trotter (Szemerédi 和 Trotter) {lean="none: rests on the crossing lemma"}
对于平面上一个有限点集 $P$ 和一个有限直线集 $L$，
$$ I(P, L) \le 4 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} + 4 \lvert P \rvert + \lvert L \rvert . $$
:::

::: proof
一条不含$P$中任何点的直线对$I(P, L)$没有贡献，而右边随$\lvert L \rvert$增大。因此可以假设每条直线都含有$P$中的一个点。构造图$G$，其顶点集为$P$。在每条有$k_\ell$个点的直线$\ell$上，依次沿$\ell$把每个点与下一个点相连，共得到$k_\ell - 1$条边。两点至多只在一条直线上，因此没有哪一对点被连两次。所以图$G$有$n = \lvert P \rvert$个顶点，边数为
$$ m = \sum_{\ell \in L} (k_\ell - 1) = I(P, L) - \lvert L \rvert $$
边。将每条边画成其两端点之间的线段。线段除了两个端点外，不包含$P$中的任何点，且在每条线上，线段仅在公共端点处相交。因此，该图是正确的，且每个交叉点都位于两条线的交点处。两条线至多相交一次，且在该点，每条线至多有一个线段经过。所以
$$ \operatorname{cr}(G) \le \binom{\lvert L \rvert}{2} < \frac{\lvert L \rvert^2}{2} . $$
若$m < 4n$，则$I(P, L) = m + \lvert L \rvert < 4 \lvert P \rvert + \lvert L \rvert$。若$m \ge 4n$，根据交叉引理得$m^3 / (64 n^2) < \lvert L \rvert^2 / 2$，所以
$$ m < \bigl( 32 \, \lvert P \rvert^2 \lvert L \rvert^2 \bigr)^{1/3} < 4 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} , $$
且$I(P, L) = m + \lvert L \rvert < 4 (\lvert P \rvert \lvert L \rvert)^{2/3} + \lvert L \rvert$。两种情况下界限均成立。
:::

指数$2/3$无法降低，如网格所示。

::: example ex:altr-grid-lines (一个包含许多交点的网格)
设$k \ge 1$。取点$P = \{1, \dots, k\} \times \{1, \dots, 2k^2\}$和直线$y = ax + b$，以及$a \in \{1, \dots, k\}$和$b \in \{1, \dots, k^2\}$。对于$x = 1, \dots, k$，值$ax + b$在2与$2k^2$之间，因此每条直线包含$k$个$P$的点。然后$\lvert P \rvert = 2k^3$，$\lvert L \rvert = k^3$和$I(P, L) = k^4$。由于$(\lvert P \rvert \lvert L \rvert)^{2/3} = 2^{2/3} k^4$，
$$ I(P, L) = 2^{-2/3} \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} \approx 0.63 \bigl( \lvert P \rvert \lvert L \rvert \bigr)^{2/3} . $$
所以该定理在常数因子范围内是紧的。@fig:altr-incidences展示了$k = 3$的情况。
:::

::: figure fig:altr-incidences {fig=d4-altr-incidences width=1}
@ex:altr-grid-lines 对应 $k = 3$ 的网格：54 个点和 27 条线，共 81 个 incidences。经过点 $(2, 9)$ 的三条线用强调色表示。水平尺度大于垂直尺度。
:::

::: check chk:altr-crossing
1. 计算 @prop:altr-crossing-euler 对 $K_{3,3}$ 的界限，并针对具有 10 个顶点和 15 条边的彼得森图进行计算。
2. 在交叉引理的证明中，为何要使用图是良图这一条件？
3. 为什么@thm:altr-szemeredi-trotter的证明只连接每条线上相邻的点，而不连接所有点对？
:::
