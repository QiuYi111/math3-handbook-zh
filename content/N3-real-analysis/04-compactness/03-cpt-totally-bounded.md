---
title: 完全有界集
---

一个有界集位于一个球内。在$\mathbb{R}^m$中，有界集也位于有限多个半径为$\varepsilon$的球内，对每个$\varepsilon > 0$都成立，因为立方体可以分割成小立方体。在$\ell^2$的单位球中，这一点不成立。在$\mathbb{R}^m$中成立的更强性质是本节的主题。

::: definition def:cpt-epsilon-net (ε-网)
设$A$是度量空间$X$的一个子集，且设$\varepsilon > 0$。集合$S \subseteq X$是$A$的**ε-网**，当且仅当$A$中的每个点到$S$中某点的距离小于$\varepsilon$。换句话说，$A \subseteq \bigcup_{s \in S} B(s, \varepsilon)$。
:::

::: lean def:cpt-epsilon-net
:::

::: definition def:cpt-totally-bounded (完全有界集)
一个度量空间的子集$A$是**完全有界**的，当对每个$\varepsilon > 0$，它都有一个有限的$\varepsilon$-网。
:::

::: lean def:cpt-totally-bounded
:::

的一个$\varepsilon$ε-网的各点可能位于$A$之外。这清楚地表明，全有界集的子集是全有界的，因为较大集的一个$\varepsilon$-网也是较小集的一个-网。在下面的证明中，我们常常希望这些点位于$A$之内，而下一条命题表明我们只损失了2倍。

::: proposition prop:cpt-net-inside (由集合中的点构成的网)
若$A$有一个含$n$个点的有限$\varepsilon$-网，则$A$有一个$2\varepsilon$-网，至多含$n$个点，且这些点全是$A$中的点。因此，集合$A$完全有界，当且仅当对每个$\varepsilon > 0$，它都有一个由$A$中的点构成的有限$\varepsilon$-网。
:::

::: proof
设$S$是$A$的一个含$n$个点的$\varepsilon$-网。对每个使球$B(s, \varepsilon)$与$A$相交的$s \in S$，选取一个点$a_s \in A \cap B(s, \varepsilon)$。每个$x \in A$都位于某个$B(s, \varepsilon)$中，于是$d(x, a_s) \le d(x, s) + d(s, a_s) < 2\varepsilon$。因此点$a_s$构成$A$的一个$2\varepsilon$-网。
:::

::: lean prop:cpt-net-inside
:::

对于集合$A$和$\varepsilon > 0$，$A$的由$A$中的点构成的$\varepsilon$-网所需的最少点数，称为[覆盖数]{.idx}$N(A, \varepsilon)$。对每个$\varepsilon$它都是有限的，当且仅当$A$完全有界，且它随$\varepsilon$变小而增大。对于区间$[0, 1]$，以$n$个点为中心、长度为$2\varepsilon$的开区间覆盖$[0, 1]$，当且仅当$2\varepsilon n > 1$（点的选取恰当时），因此$N([0, 1], \varepsilon) = \lfloor 1/(2\varepsilon) \rfloor + 1$。@fig:cpt-epsilon-net中的网由集合本身的点构成，@prop:cpt-net-inside保证了这一点。

::: figure fig:cpt-epsilon-net {fig=n3-cpt-epsilon-net width=0.7}
平面上的月牙形$K$及其一个$\varepsilon$-网，左侧标出半径$\varepsilon$。网中的点在$K$中，以它们为圆心、半径为$\varepsilon$的开圆盘覆盖$K$。网中任意两点之间的距离至少为$\varepsilon$，因为这些点是由@alg:cpt-greedy-net中的贪心方法选出的。
:::

## 有界与完全有界

完全有界集$A$是有界集。取$A$的一个有限$1$-网$\{ s_1, \dots, s_n \}$。$A$中每个点与某个$s_i$的距离不超过$1$，所以$A$位于以$s_1$为球心、半径为$1 + \max_i d(s_1, s_i)$的球内。在$\mathbb{R}^m$中反之也成立。

::: proposition prop:cpt-rm-totally-bounded ($\mathbb{R}^m$中的有界集)
$\mathbb{R}^m$的每个有界子集，在度量$d_1$、$d_2$和$d_\infty$中的任一个下，都是完全有界的。
:::

::: proof
设$A$有界，从而$A$位于立方体$[-R, R]^m$内。设$\varepsilon > 0$，令$h = \varepsilon / m$，并设$G$为$[-R - h, R + h]$中坐标都是$h$的整数倍的点的集合。它是有限的。每个$x \in A$都有一个点$g \in G$，使得对每个$j$有$|x_j - g_j| \le h/2$：只要把每个坐标舍入到最接近的$h$的倍数即可。于是$d_\infty(x, g) \le d_2(x, g) \le d_1(x, g) \le mh/2 < \varepsilon$。所以对三种度量中的每一种，$G$都是$A$的有限$\varepsilon$-网。
:::

::: lean prop:cpt-rm-totally-bounded
:::

在无限维空间中，有界集不一定是完全有界的。

::: example ex:cpt-l2-ball-not-tb ($\ell^2$的单位球)
$\ell^2$的闭单位球包含单位向量$e^{(n)}$和$d_2(e^{(m)}, e^{(n)}) = \sqrt 2$（对于$m \ne n$（@fig:cpt-l2-unit-vectors））。一个球$B(s, \sqrt 2 / 2)$至多包含其中一个向量，因为该球内的两个点之间的距离小于$\sqrt 2$。因此，有限多个这样的球仅包含有限个向量$e^{(n)}$，且它们不能覆盖单位球。$\ell^2$的闭单位球是有界的，但不是完全有界的。离散无限空间是另一个例子：它是有界的，半径为$\tfrac12$的球退化为单点。
:::

::: figure fig:cpt-l2-unit-vectors {fig=n3-cpt-l2-unit-vectors width=0.6}
$\ell^2$的前三个单位向量$e^{(1)}$、$e^{(2)}$和$e^{(3)}$，按三维画出的图。每个向量的长度为$1$，任意两个之间的距离为$\sqrt 2$。全部无穷多个单位向量也是如此，所以有限个半径为$\sqrt 2/2$的球覆盖不了它们。
:::

## 贪心网

有限点集总有一个$\varepsilon$-网，就是它本身。为了找到较小的网，计算机可以遍历这些点一次，只有当前点与已保留的点都远离时才保留它。

::: algorithm alg:cpt-greedy-net (贪心 ε-网)
1. 给定度量空间中的点$p_1, \dots, p_n$及一个数$\varepsilon > 0$
2. 令 $S = \emptyset$
3. 对于$i = 1, 2, \dots, n$
4. | 若对每个 $s \in S$ 都有 $d(p_i, s) \ge \varepsilon$，就把 $p_i$ 加入 $S$
5. 返回 $S$
:::

::: proposition prop:cpt-greedy-net (贪心网几乎是最小的)
设$A = \{ p_1, \dots, p_n \}$，令$S$为@alg:cpt-greedy-net的输出。则$S$是$A$的一个$\varepsilon$-网，由$A$中的点构成，$S$中任意两点之间的距离至少为$\varepsilon$，且
$$ N(A, \varepsilon) \le |S| \le N(A, \varepsilon/2) . $$ {#eq:cpt-greedy-bound}
:::

::: proof
每个点$p_i$要么被添加到$S$，要么因为$d(p_i, s) < \varepsilon$对$S$中某个已存在的$s$而不被添加。在两种情况下，它都距离$S$中的某点小于$\varepsilon$。当一个点被添加时，它与$S$中每个先前的点的距离至少为$\varepsilon$。这证明了前两个结论，且@eq:cpt-greedy-bound的左不等式由$N(A, \varepsilon)$的定义得出。

对于右不等式，设$T \subseteq A$是$A$的一个含$N(A, \varepsilon/2)$个点的$(\varepsilon/2)$-网。$s \in S$中每个点都位于某个球$B(t, \varepsilon/2)$内，其中$t \in T$。$S$中两个不同的点不能位于同一个球内，否则它们的距离将小于$\varepsilon$。所以给每个$s$指定一个这样的$t$，就得到从$S$到$T$的一个单射，于是$|S| \le |T|$成立。
:::

本章的 Go 包对任意类型的点和任意的距离函数都适用。决定是否保留一个点的循环体是：

```go file=examples/N3/cover/cover.go region=greedy
far := true
for _, j := range net {
    if d(x, pts[j]) < eps {
        far = false // x is covered by the ball about pts[j]
        break
    }
}
if far {
    net = append(net, i) // x starts a new ball
}
```

测试在$[0, 1]$的 1001 个等距点上运行该方法。当$\varepsilon = \tfrac12$时，它保留$0$、$\tfrac12$和$1$这三个点，而$\tfrac14$和$\tfrac34$这两个点已经构成一个$\tfrac12$-网，所以$N([0, 1], \tfrac12) = 2$。当$\varepsilon = 0.1$时，它保留相距约$0.1$的十个点，而$N([0, 1], 0.1) = 6$。所以贪心网可能接近最小网的两倍，@eq:cpt-greedy-bound中的因子确实会出现。对$\mathbb{R}^{50}$的 50 个单位向量，当$\varepsilon = 1.4$时，该方法保留全部 50 个，正如@ex:cpt-l2-ball-not-tb所预言；当$\varepsilon = 1.5$时，它只保留一个。

同样的贪心选择也适用于没有有限$\varepsilon$-网的无限集合$A$。任选一个$x_1 \in A$。给定$x_1, \dots, x_n$，这些点不是$A$的$\varepsilon$-网，因此对每个$i \le n$，都存在某个$x_{n+1} \in A$满足$d(x_{n+1}, x_i) \ge \varepsilon$。由此得到一个位于$A$中的序列，其各项之间的距离至少为$\varepsilon$。@sec:cpt-equivalence利用这个序列。

::: check chk:cpt-totally-bounded
1. 求当$d_\infty$和$\varepsilon = \tfrac14$时的$N([0, 1]^2, \varepsilon)$。
2. 证明一个完全有界集的闭包也是完全有界。
3. $\mathbb{Z}$在度量$d(m, n) = |2^{-m} - 2^{-n}|$下是否完全有界？它是否有界？
:::
