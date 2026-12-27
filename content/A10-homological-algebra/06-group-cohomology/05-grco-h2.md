---
title: 第二群与扩张
---

## 因子集

设$A$是一个$G$-模。以阿贝尔群为核、商群为$G$的**扩张**（记作$A$）是一个群$E$，它带有正合列
$$ 1 \to A \to E \xrightarrow{\ \pi\ } G \to 1 $$ {#eq:grco-extension}
使得对一切$x \in E$和$a \in A$都有$xax^{-1} = \pi(x)a$。所以$G$在$A$上的作用已经给定，而$E$必须诱导这个作用。如同@def:sdp-split中的做法，我们称$E$是$A$被$G$扩张所得。这是群论中通常的语序。在@sec:exto-extensions和第七章中，语序相反：那里“被”后的对象是核。两个扩张$E$和$E'$称为*等价*，如果存在同构$E \to E'$，它在$A$上和$G$上都是恒等映射。

选取一个*截面*：对每个$g \in G$，选一个满足$\pi(u(g)) = g$的元素$u(g) \in E$。于是$u(g)u(h)$和$u(gh)$在$G$中有相同的像。所以
$$ u(g)u(h) = f(g, h) \, u(gh) $$ {#eq:grco-factor-set}
其中$f(g, h) \in A$。函数$f\colon G \times G \to A$是这一截面的**因子集**。它衡量$u$离同态有多远。

::: theorem thm:grco-extensions (扩张与第二上同调群) {lean="none: Mathlib has the second cohomology group and group extensions separately, but not their bijection for a general module"}
设$A$是一个$G$-模。每个因子集都是一个余循环，它在$H^2(G, A)$中的类只依赖于扩张。这就给出了从$A$被$G$扩张（作用已给定）的等价类到$H^2(G, A)$的双射。扩张分裂当且仅当这个类是$0$。
:::

::: proof
*因子集是余循环。*我们用两种方法计算$u(g)u(h)u(k)$：
$$ (u(g)u(h))u(k) = f(g, h) \, f(gh, k) \, u(ghk) , \qquad u(g)(u(h)u(k)) = gf(h, k) \cdot f(g, hk) \, u(ghk) , $$
其中$u(g)f(h, k) = gf(h, k) \cdot u(g)$。所以$gf(h, k) - f(gh, k) + f(g, hk) - f(g, h) = 0$，也就是$df = 0$在@eq:grco-low中。这两种方法正是@fig:grco-cocycle的两边。

*另一个截面。*它的形式为$u'(g) = b(g)u(g)$，其中$b\colon G \to A$。于是$u'(g)u'(h) = b(g) \cdot gb(h) \cdot f(g, h) \, u(gh)$。所以它的因子集是
$$ f'(g, h) = f(g, h) + gb(h) - b(gh) + b(g) , $$
也就是$f' = f + db$。因为$b$是任意的，$E$的各个因子集在$H^2(G, A)$中构成一个完整的类。

*相同的类。*等价映射$E \to E'$把截面变成具有相同因子集的截面。反过来，设$E$和$E'$有相同的类。由上一步，我们可以取截面$u$和$u'$，使它们有相同的因子集$f$。对每一对$(a, g)$，$E$中的元素都可写成$au(g)$，并且
$$ au(g) \cdot bu(h) = (a + gb + f(g, h)) \, u(gh) . $$ {#eq:grco-product}
所以$au(g) \mapsto au'(g)$是一个等价。

*每一类都会出现。*设$f$是一个余循环，并令$c = f(1, 1)$。常数上链$b = -c$满足$(db)(g, h) = -gc$。所以$f + db$在$(1, 1)$处的值为$0$，因此不妨设$f(1, 1) = 0$。于是$df(1, 1, k) = 0$给出$f(1, k) = f(1, 1) = 0$，而$df(g, 1, 1) = 0$给出$f(g, 1) = gf(1, 1) = 0$。所以$f$是正规化的。设$E_f$是集合$A \times G$，其乘法为
$$ (a, g)(b, h) = (a + gb + f(g, h), \, gh) . $$
$((a, g)(b, h))(c, k)$的第一个坐标是$a + gb + f(g, h) + ghc + f(gh, k)$；按另一种顺序计算时是$a + gb + ghc + gf(h, k) + f(g, hk)$。因为$df = 0$，两者相等。单位元是$(0, 1)$，因为$f$是正规化的。元素$(-g^{-1}a - g^{-1}f(g, g^{-1}), \, g^{-1})$是$(a, g)$的右逆。所以$E_f$是一个群。映射$a \mapsto (a, 1)$是同态，因为$f(1, 1) = 0$。对$u(g) = (0, g)$，我们有$u(g)(a, 1) = (ga, g) = (ga, 1)u(g)$和$u(g)u(h) = (f(g, h), 1)u(gh)$。所以$E_f$是作用已给定的扩张，其因子集为$f$。

*类$0$。*这意味着存在一个截面，其因子集为$0$。这个截面是同态，它的像是$A$的补。反过来，一个补会给出这样的截面。
:::

::: figure fig:grco-cocycle {fig=a10-grco-cocycle width=0.95}
四面体上的余循环条件：边为$g$、$h$、$k$。每个三角形都有值$f$，用来比较它的两条短边和长边。左图：先乘$gh$，再乘$(gh)k$。右图：先乘$hk$，再乘$g(hk)$。两组三角形的边界相同，所以两个和相等。
:::

一个类数的是带映射的扩张，而不是群本身。对于$H^2(C_3, \mathbb{Z}/3) = \mathbb{Z}/3$中作用平凡的三个类：它们对应于$C_3 \times C_3$，另外两个对应于$C_9$。这两个扩张$C_9$的不同在于$\mathbb{Z}/3$的嵌入相差一个符号。

## 循环商

对于$G = C_n$，只需考虑$A$的一个元素，就像开篇那一节那样。

::: proposition prop:grco-cyclic-extensions (循环商的扩张) {lean="none: the proof is long and is left to a later pass"}
设$G = C_n = \langle s \rangle$，设$A$是一个$G$-模。对$a \in A^G$，令
$$ c_a(s^i, s^j) = \begin{cases} a & \text{if } i + j \geq n , \\ 0 & \text{if } i + j < n , \end{cases} \qquad 0 \leq i, j < n . $$ {#eq:grco-carry}
那么$c_a$是余循环，且$a \mapsto c_a$诱导出同构$A^G/NA \cong H^2(G, A)$。扩张$c_a$指的是这样一个扩张：某个$u$在$s$之上满足$u^n = a$。
:::

::: proof
对整数$i$，令$\bar\imath$是它模$n$的余数。那么对平凡模$\mathbb{Z}$，有$nc_1(s^i, s^j) = \bar\imath + \bar\jmath - \overline{i+j}$。在@eq:grco-low=$df(s^i, s^j, s^k)$+$f = nc_1$的和式中，每一项都相互抵消。所以$dc_1 = 0$。由于$s$固定$a$，它也就固定$dc_a = 0$。

设$E$是一个扩张，选定了$u$在$s$上的一个截面。那么$u^n \in A$，而且它与$u$可交换，所以$u^n \in A^G$。对$0 \leq i < n$，截面$u(s^i) = u^i$的因子集是$c_a$，其中$a = u^n$。另一种选择是$bu$，其中$b \in A$，而$(bu)^n = b \cdot sb \cdots s^{n-1}b \cdot u^n = Nb + a$。所以$a$和$a'$给出等价扩张，当且仅当$a - a' \in NA$。而$H^2(G, A)$中的每个类都来自某个扩张，所以它是某个$c_a$的类。最后，$c_{a + a'} = c_a + c_{a'}$。
:::

当$n = 10$、平凡模为$A = \mathbb{Z}$时，$c_1$就是两个数字相加时的进位。它的扩张是$0 \to \mathbb{Z} \xrightarrow{10} \mathbb{Z} \to \mathbb{Z}/10 \to 0$，取数字作为截面。

::: example ex:grco-s3 (三次对称群)
设$C_2$通过$-1$作用于$A = \mathbb{Z}/3$。那么$A^{C_2} = 0$，所以$H^2(C_2, A) = 0$，并且$H^1(C_2, A) = A/2A = 0$。因此，在等价意义下只有一个扩张。它就是$S_3$，它分裂，并且阶为$2$的三个子群彼此共轭。
:::

::: example ex:grco-q8 (四元数群的因子集)
$Q_8$的中心是$\{1, -1\}$，记作$\mathbb{F}_2$，商群是$V = C_2 \times C_2$。对$x, y \in \{0, 1\}$的截面$u(x, y) = i^xj^y$满足
$$ i^xj^y \cdot i^{x'}j^{y'} = (-1)^{yx'} \, i^{x + x'} j^{y + y'} . $$
若$x = x' = 1$，则$i^{x + x'} = -1$；对$j$也一样。所以因子集为
$$ f\big((x, y), (x', y')\big) = xx' + yy' + yx' \pmod 2 . $$ {#eq:grco-q8}
一个提升的$v = (x, y)$的平方是$f(v, v) = x^2 + xy + y^2$。它对每个$v \neq 0$都是$1$。因此，中心以外的所有六个元素的阶是$4$。
:::

::: algorithm alg:grco-extension (因子集对应的群)
输入：有限群$G$上一个正规化的余循环$f$，取值于有限$G$-模$A$。输出：$E_f$的乘法表以及它的阶数分布。

1. 给数对$(a, g)$编号，从$(0, 1)$开始。
2. 用$(a, g)(b, h) = (a + gb + f(g, h), gh)$填表。
3. 数出每个阶的元素个数。
:::

这张表只需几行代码。$(a, g)$的编号是$a + \lvert A \rvert g$，而`k`中存放的是$A$的加法及其作用。

```go file=examples/A10/grco/grco.go region=product
for x := range e {
    for y := range e {
        a, s, b, t := x%n, x/n, y%n, y/n
        c := k.Add[k.Add[a][k.Act[s][b]]][f(s, t)]
        e[x][y] = c + n*g[s][t]
    }
}
```

阶数分布决定了阶至多为$15$（@prop:cls-profiles-differ）的群的同构类。因此，对这些阶，算法能说出群的名字。但对阶$16$，却做不到，即使知道中心的大小：$C_4 \rtimes C_4$与$Q_8 \times C_2$在这两方面都相同。

## 当所有扩张都分裂时

::: lemma lem:grco-average (群上的平均值) {lean="none: the proof is long and is left to a later pass"}
设$G$有限，$n \geq 1$，并设$f$是一个$n$次余循环。令$b(g_1, \dots, g_{n-1}) = \sum_{k \in G} f(g_1, \dots, g_{n-1}, k)$。那么$db = (-1)^n \lvert G \rvert f$。
:::

::: proof
对$k \in G$求$(df)(g_1, \dots, g_n, k) = 0$的和。@eq:grco-cochain的前$n$项给出$(db)(g_1, \dots, g_n)$的前$n$项。下一项是$(-1)^n \sum_k f(g_1, \dots, g_{n-1}, g_nk) = (-1)^n b(g_1, \dots, g_{n-1})$，也就是$db$的最后一项。最后一项给出$(-1)^{n+1} \lvert G \rvert f(g_1, \dots, g_n)$。所以$db + (-1)^{n+1} \lvert G \rvert f = 0$。
:::

::: corollary cor:grco-annihilate (群的阶消去上同调) {lean="none: the proof needs the restriction and corestriction maps in all degrees, which Mathlib does not have"}
设$G$有限，$n \geq 1$。那么$\lvert G \rvert \cdot H^n(G, A) = 0$。如果乘以$\lvert G \rvert$在$A$上是双射，那么$H^n(G, A) = 0$。
:::

::: proof
第一个结论就是引理。在第二个假设下，乘以$\lvert G \rvert$是模$A$的同构。所以它在$H^n(G, A)$上也是同构，而在那里它就是$0$。
:::

::: theorem thm:grco-schur-zassenhaus (带有阿贝尔核的 Schur–Zassenhaus 定理)
设$E$是一个有限群，它的阿贝尔正规子群$A$的阶与指数互素。那么，$A$在$E$中有补，而且$A$的所有补都共轭。
:::

::: proof
设$G = E/A$。它通过共轭作用于$A$，并且$\lvert G \rvert$与$\lvert A \rvert$互素。所以乘$\lvert G \rvert$在$A$上是双射，从而$H^2(G, A) = 0$且$H^1(G, A) = 0$。由@thm:grco-extensions，扩张分裂，即$E \cong A \rtimes G$。由@thm:grco-complements，所有补都共轭。
:::

::: lean thm:grco-schur-zassenhaus
:::

A3 证明了：核不是阿贝尔群时也有补（@thm:sdp-schur-zassenhaus）。新的一点是这些补彼此共轭，而且两部分都来自同一个平均值。@exr:grco-coprime把补的存在性从阿贝尔情形推广到任意核，把共轭性推广到可解核。

::: check chk:grco-h2
1. 求$H^2(C_2, \mathbb{Z}/2)$及其扩张。
2. $H^2(C_n, \mathbb{Z})$中哪个类的扩张是无限循环群？
3. 设 $A = \mathbb{Z}/2$ 和 $G = C_3$。为何仅存在一个群 $E$？
:::
