---
title: 答案与解法
---

## 自我检测

::: answer chk:hypg-opening
1. 这里 $\sin\theta = \frac45$，所以 $\sinh s = \frac{1 - 3/5}{4/5} = \frac12$ 和 $s = \operatorname{arsinh} \frac12 = 0.4812$。
2. 一条边到另外两条边的距离至多为$0.05$。长边的中点具有这个距离。在每个空间中，小三角形的点彼此接近，因为直径很小。关于三角形的条件，只有在一个界对所有大小都成立时才有意义。
:::

::: answer chk:hypg-slim
1. 对于$(n, 0)$和$(0, n)$，距离是$2n$，乘积是$\frac12(n + n - 2n) = 0$。对于$(n, n)$和$(n, 0)$，距离是$n$，乘积是$\frac12(2n + n - n) = n$。
2. 两组对边分别给出$n + n = 2n$，对角线给出$2n + 2n = 4n$。最大和减去第二大的和是$2n$，所以$\eta \geq n$。
3. 周长为$1$的圆是闭合的，因此是双曲的。连接后的圆不是。周长为$n$的圆，在相对两点之间有两条测地线，长度均为$\frac n2$，其中一条的中点到另一半的距离为$\frac n4$。这是一个一边长度为$0$的三角形。
:::

::: answer chk:hypg-morse
1. 它说的是$D \leq \frac12$。事实上$D = 0$：树中从$p$到$q$的一条路径经过$[p, q]$的每一个点。数字$\frac12$来自@lem:hypg-exponential中归纳法的起始。
2. 当$\delta = 0$时，每个$k > 0$都被允许，第3部分给出$d(c(s), c(t)) = |s - t|$。因此，树中在每一点附近都是测地线的路径是测地线。
3. 对于这个圆，不存在比$\frac14$更小的$\delta$，因此该定理需要$k > 2$。这条路径仅在$k \leq \frac12$时才是$k$-局部测地线。由于它是闭合的，结论对它不成立。
:::

::: answer chk:hypg-dehn
1. 不对。在$\mathbb{Z}^2$中，单词$w = a^2b^2a^{-2}b^{-2}$等于$1$。$R^{\pm}$中的单词有$4$个字母，因此$u$至少要有$3$个字母。$w$中任意一段$3$个字母都含$aa$、$bb$、$a^{-1}a^{-1}$或$b^{-1}b^{-1}$，而$R^{\pm}$中没有单词含这些。
2. 只有去掉$ss^{-1}$和$s^{-1}s$后变空的约化词才符合条件。由@lem:hypg-surface-dehn可知，一个$1$且非空的约化词至少有$6$个字母。
3. 该条件谈的是所有在$G$中等于$1$的约化词。证明把其中每个都写成$R^{\pm}$中词的共轭词的乘积。因此，$F(S) \to G$的核是$R$的正规闭包。
:::

::: answer chk:hypg-subgroups
1. 设$v$为中间的约化词。它非空，且首字母不是末字母的逆元。因此$u = xvx^{-1}$和$u^{-1} = xv^{-1}x^{-1}$有恰好相同的开头$x$。于是$(u \mid u^{-1})_1 = |x|$，所以$|u| = 2|x| + |v| > 2|x|$。
2. $E(a^2) = \langle a \rangle$。群$E(a^2)$包含$a$，且它是自由群，因为它是自由群的子群。由于$\langle a^2 \rangle$在它里面的指数有限，它的秩为$1$。所以它是$\langle c \rangle$，且$a = c^k$。在$\mathbb{Z}^2$中，$F(a, b)$对其换位子群的商里，$a$不是另一个元素的倍数。因此$k = \pm 1$。
3. 当且仅当$(2^k - 1)e = (2^l - 1)d$时，这些映射可交换。若$\mathbb{Z}^2$中的子群满足所有$k$都等于$0$，它就落在$\mathbb{Z}[\frac12]$里。这是不可能的，因为其中任意两个元素都有一个非$0$的公倍数，除非其中一个是$0$。若某个映射满足$k \neq 0$，则它恰有一个不动点$u_0$。任何与它可交换的映射也固定$u_0$，因此由数值$l$唯一确定。所以该子群同构于$\mathbb{Z}$的一个子群。
:::

::: answer chk:hypg-ping-pong
1. 不是。有$ab^{-1}a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。它的平方是$-1$，四次方是$1$。自由群没有这样的元素。
2. 在$\mathbb{Z}/2 * \mathbb{Z}/2 = \langle s, u \rangle$中，元素$su$生成一个指数为$2$的子群$\mathbb{Z}$。$\pi_1(M_2)$对其换位子群的商是$\mathbb{Z}^4$。含有限指数循环子群的群没有商群$\mathbb{Z}^2$。因此第三种情况成立，且$\pi_1(M_2)$包含秩为$2$的自由群。
:::

::: answer chk:hypg-boundary
1. 有界空间没有射线，因此它的边界为空。$\mathbb{Z} \times \mathbb{Z}/2$与直线拟等距，所以它的边界有两个点。
2. 从$0$出发的两条不同射线会分开，因此该集合是方向圆。没有测地射线能保持在有界距离内与螺线相伴，因为螺线的方向始终不收敛。该推论需要双曲空间，而平面不是双曲空间。
3. 共同开头是$ab$。当$t \leq 2$时距离为$0$，当$t \geq 2$时距离为$2(t - 2)$。
:::

::: answer chk:hypg-common
1. $P_1(\mathbb{Z})$是一条线，其中$n$与$n + 1$之间有一条边。$P_r(\mathbb{Z})$的最大单纯形是$\{ n, n + 1, \dots, n + r \}$，因此维数为$r$。
2. 该模型选取$3^5 = 243$个关系元。长度为$10$的约化词有$4 \cdot 3^9 = 78{,}732$个。
:::

::: answer chk:hypg-computing
1. $\binom{65}{4} = 677{,}040$.
2. 四个都对。三个和分别是$2$、$2$、$4$，差的一半是$1$。
3. 它返回同一个词和数字$0$。没有任何一段含$5$个字母，所以该词被完全约化。因此$aca^{-1}c^{-1} \neq 1$，所以$a$与$c$不可交换。
:::

## 练习题

::: solution exr:hypg-cycle
圆上两点的距离至多为$3$。设$p$位于三角形的边$[x, y]$上。则$d(p, x) + d(p, y) = d(x, y) \leq 3$，因此$p$到$x$或$y$的距离不超过$\frac32$。这两点位于另外两条边上。所以$\delta = \frac32$足够。

现在设$x = 0$和$y = z = 3$。取圆的一半为$[x, y]$，另一半为$[z, x]$，点$3$为$[y, z]$。线段$[x, y]$的中点到该线段两端的距离为$\frac32$，而另一半上的其他点都更远。因此不可能有比$\delta$更小的值。
:::

::: solution exr:hypg-three-words
$abba^{-1}$和$aba$的共同开头是$ab$，所以$(g \mid h)_1 = 2$。词$k$以$b$开头，所以$(h \mid k)_1 = (g \mid k)_1 = 0$。两个角$1$和$g$处的乘积之和为$|g| = 4$，因此$(1 \mid h)_g = 2$。

按定义，$g^{-1}h = ab^{-2}a^{-1}aba = ab^{-1}a$的长度为$3$。所以$(g \mid h)_1 = \frac12(4 + 3 - 3) = 2$且$(1 \mid h)_g = \frac12(4 + 3 - 3) = 2$。
:::

::: solution exr:hypg-two-words
第一个词从第$2$到第$9$个字母是$b^{-1}cdc^{-1}d^{-1}aba^{-1}$。它是$aba^{-1}b^{-1}cdc^{-1}d^{-1}$的循环共轭：从它的第四个字母开始读。我们删去这一部分，得到$dd^{-1}$，是空词。所以第一个词是$1$。

在第二个词中，第$1$到第$7$个字母是$aba^{-1}b^{-1}cdc^{-1}$。关系元剩余部分是$d^{-1}$，因此它们与$d$相等。我们得到$d\,d\,c^{-1}d^{-1}$。这个词是约化词，只有$4$个字母，所以它不包含关系元中由$6$个字母组成的部分。由@lem:hypg-surface-dehn可知，第二个词不等于$1$。
:::

::: solution exr:hypg-four-groups
$\mathbb{Z}$是自由群，因此是双曲群。$\mathbb{Z} \times \mathbb{Z}/2$有指数为$2$的子群$\mathbb{Z}$。包含映射是拟等距（@prop:qiso-first），因此由@cor:hypg-invariant，该群是双曲群。由@ex:hypg-lattice，$\mathbb{Z}^2$不是双曲群。若$x$是$F_2$的一组基中的元素，且$z$生成$\mathbb{Z}$，则$\langle x, z \rangle \cong \mathbb{Z}^2$是$F_2 \times \mathbb{Z}$的子群。由@cor:hypg-no-plane，该群不是双曲群。
:::

::: solution exr:hypg-tree-morse
如果$p$在$\gamma$的像中，则无需证明。否则$T \setminus \{ p \}$不连通，且$\gamma(a)$与$\gamma(b)$位于不同连通分支，因为它们之间唯一的测地线经过$p$。设$U$为$\gamma(a)$所在的分支，并设$s$为所有满足$\gamma(t) \in U$的$t$的上确界。令$\epsilon > 0$。则存在$t \leq s \leq t'$满足$t' - t \leq \frac{\epsilon}{L}$、$\gamma(t) \in U$和$\gamma(t') \notin U$。若$\gamma(s) \in U$，取$t = s$和$t'$稍大一些。若不然，取$t' = s$和$t$稍小一些。从$\gamma(t)$到$\gamma(t')$的测地线经过$p$，所以
$$ d(\gamma(t), p) + d(p, \gamma(t')) = d(\gamma(t), \gamma(t')) \leq L(t' - t) + C \leq C + \epsilon . $$
左边两个数中有一个至多为$\frac12(C + \epsilon)$。

*例。* 设$C > 0$和$T = \mathbb{R}$。设$\gamma \colon [0, C] \to T$在$[0, \frac C2)$上取值为$0$，在$[\frac C2, C]$上取值为$C$。$[0, C]$中以及像中的距离都在$0$与$C$之间，所以$\gamma$是拟测地线，常数为$(1, C)$。点$p = \frac C2$到像的距离为$\frac C2$。
:::

::: solution exr:hypg-finite-index
设$H$是有限指数子群。由@prop:qiso-first，$H$有限生成，且包含映射$H \to G$是拟等距。Cayley图与其群在词度量下拟等距，因此$H$与$G$的Cayley图是拟等距的测地空间。由@cor:hypg-invariant，两者一个是双曲的当且仅当另一个也是。投影$G \to G/N$由@prop:qiso-first也是拟等距，同样的证明适用。
:::

::: solution exr:hypg-bs
这两个映射满足该关系，因为$\frac nm \bigl( \frac mn u + m \bigr) = u + n$。于是$BS(m, n)$作用在$\mathbb{R}$上，而$a^k$的作用是按$u \mapsto u + k$平移。所以$a$的阶是无限的。假设$BS(m, n)$是双曲群的子群。

若$m \neq n$，则$ta^mt^{-1} = a^n$与@thm:hypg-centralizer的第3部分矛盾。

若$m = n$，则$a^m$与$t$可交换。此外，$a \mapsto (1, 0)$与$t \mapsto (0, 1)$保持该关系，因此定义同态$BS(m, m) \to \mathbb{Z}^2$。它把$a^{mi}t^j$映到$(mi, j)$。所以$a^{mi}t^j = 1$仅当$i = j = 0$时成立，于是$\langle a^m, t \rangle \cong \mathbb{Z}^2$。这与@cor:hypg-no-plane矛盾。
:::

::: solution exr:hypg-index
这里$a^n(x, y) = (x + 3ny, y)$且$b^n(x, y) = (x, y + 3nx)$。设$A$为满足$|x| > 1.4|y|$的集合，$B$为满足$|y| > 1.4|x|$的集合。两者不相交。设$(x, y) \neq (0, 0)$不在$A$中，并设$n \neq 0$。则$y \neq 0$且$|x + 3ny| \geq 3|y| - 1.4|y| > 1.4|y|$，所以$a^n(x, y) \in A$。同理，满足$n \neq 0$的$b^n$把$B$之外的每个向量$\neq 0$映到$B$。特别地，可由乒乓引理得出，$a$与$b$是自由群$F$的一组基。

指数是无限的。设$C$为$A \cup B$之外满足$\neq 0$的向量的集合。设$w \neq 1$是由$a$和$b$组成的约化词。它最末的幂把$C$映到$A$或$B$，而前面每个幂都把此前到达的集合映到另一个集合中。所以$w(C) \subseteq A \cup B$，且$w(C)$与$C$不相交。对$n \geq 3$，向量$v_n = (n, n + 1)$在$C$中，因为$\frac{n+1}{n} \leq \frac43 < 1.4$。所以对所有$w \in F \setminus \{ 1 \}$和所有$m, n \geq 3$，都有$w(v_n) \neq v_m$。

矩阵$g_n = \begin{pmatrix} n & -1 \\ n + 1 & -1 \end{pmatrix}$的行列式为$1$，把$(1, 0)$映到$v_n$。如果索引是有限集，那么其中两个矩阵就在同一个陪集里，于是$g_m = wg_n$，其中$w \in F$、且$m \neq n$。从而$w(v_n) = v_m \neq v_n$，所以$w \neq 1$，矛盾。
:::

::: solution exr:hypg-fixed-points
由@thm:hypg-centralizer，映射$s \mapsto g^{\lfloor s \rfloor}$在$\mathbb{R}$上是拟测地线。设$R$是它的@thm:hypg-morse的个数。由@cor:hypg-rays，存在从$1$出发的射线$c_+$和$c_-$，使得$c_{\pm}$中每一点与某个$g^{\pm n}$的距离不超过$R + 1$（其中$n \geq 0$），反之亦然。设$\xi_+$和$\xi_-$是它们的类。

*它们不同.* 假设$c_+$和$c_-$等价。则由@lem:hypg-rays，它们的距离不超过$4\delta$。所以对每个$g^n$（其中$n \geq 0$），它与某个$g^{-k}$（其中$k \geq 0$）的距离不超过$2R + 2 + 4\delta$，且$|g^{n + k}|$对一切$n$都有界。这与@thm:hypg-centralizer的第1部分矛盾。

*它们是不动的。* $c_+$的每个点都在某个$g^n$的$R + 1$以内。所以$gc_+$的同一点在$g^{n+1}$的$R + 1$以内，而该点与$g^n$的距离为$|g|$。所以对所有$t$有$d(gc_+(t), c_+(t)) \leq 2R + 2 + |g|$。对$c_-$同样成立。

*不存在第三个.* 设$\xi$是一不动点，满足$\xi \neq \xi_{\pm}$，设$r$是从$1$出发、属于类$\xi$的射线。我们断言，对$s \geq 0$和$N \in \mathbb{Z}$，数$(r(s) \mid g^N)_1$有界。否则，它们对某一符号的所有$N$无界，比如对$N > 0$。对每个$t \geq 0$，选取$s$和$N$使乘积至少为$t$。由@lem:hypg-product，$r(t)$与$[1, g^N]$中某点的距离不超过$4\delta$。这个点与幂$g^n$（其中$n \geq 0$）的距离不超过$R$，而该幂与$c_+$中某点的距离不超过$R + 1$。此界不依赖于$t$。由@lem:hypg-rays，$r$和$c_+$等价，所以$\xi = \xi_+$，矛盾。

设$m$是这些乘积的一个上界，设$\eta = 3\delta$，并固定$N$满足$|g^N| > 2m + 2\eta$。设$s > 2m + 2\eta$。对点$r(s)$、$1$、$g^N$、$g^Nr(s)$应用@lem:hypg-broken。在$1$处的乘积是$(r(s) \mid g^N)_1 \leq m$。在$g^N$处的乘积是$(1 \mid g^Nr(s))_{g^N} = (g^{-N} \mid r(s))_1 \leq m$。因此
$$ d(r(s), g^Nr(s)) \geq 2s + |g^N| - 4(m + \eta) . $$
当$s \to \infty$时，它趋于$\infty$。但$g^N\xi = \xi$，所以射线$r$和$g^Nr$等价，而该距离有界。这导致矛盾。
:::

::: solution exr:hypg-free-product
设$G = A * B$，其生成集为$S$，包含所有元素$\neq 1$属于$A$和$B$。我们使用简单的Cayley图（第1.3节），两点之间仅有一条边。各元素间的距离相同，因此它与Cayley图是准等距的，并且具有相同的边界。每个$g \in G$以唯一方式表示为元素$s_1s_2 \cdots s_n$的乘积，这些元素依次属于$S$，并在$A$和$B$之间交替出现，最后以$|g| = n$结束。

*$G$是双曲的.* 对$g, h \in G$，设$p$是最长公共开头的因子个数。在$g^{-1}h$中这些因子相消。接下来两个因子要么属于不同的群，要么有一个不存在，要么同属一个群并给出$g^{-1}h$中的一个因子。所以$|g^{-1}h|$是$|g| + |h| - 2p$或$|g| + |h| - 2p - 1$，而$(g \mid h)_1$是$p$或$p + \frac12$。如果$g, h$有$p$个因子的公共开头，$h, k$有$q$个因子的公共开头，那么$g, k$有$\min(p, q)$个因子的公共开头。所以@eq:hypg-four-points对$G$的所有元素在$1$处成立（取$\eta = \frac12$），再由左乘在每个元素处成立。Cayley 图中每一点与某个元素的距离不超过$\frac12$。如果各点移动不超过$\frac12$，每个距离变化不超过$1$，每个乘积变化不超过$\frac32$。所以@eq:hypg-four-points在 Cayley 图中对$\eta = \frac12 + 3$成立。由@prop:hypg-four-points，它是双曲的。

*射线。* 一条射线 $c$ 从 $1$ 出发，经过元素 $c(n)$，其中包含 $|c(n)| = n$。因此，$c$ 等于在 $S$ 中的无限序列 $s_1, s_2, \dots$，其元素交替出现 $A$ 和 $B$。如果两个序列在开头恰好有 $p$ 项相同，则 $c(n)$ 与 $c'(n)$ 的距离至少为 $2n - 2p - 1$，所以这两条射线不等价。因此，$\pi \colon \mathcal{R}_1 \to \partial G$ 是从紧致空间到豪斯多夫空间的连续双射，且是同胚（@thm:tcpt-homeomorphism）。在 $\mathcal{R}_1$ 中，一个序列收敛当且仅当从某个时刻起每一项都保持不变。

*康托集。* 设$q = (|A| - 1)(|B| - 1)$。由假设$q \geq 2$。在以$A$中元素开头的序列里，我们把各项成对来看。共有$q$种可能的对，并且每种对序列都会出现。用$0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$给这些对编码。如同@ex:hypg-boundaries中那样，这给出到$\{ 0, 1 \}^{\mathbb{N}}$的同胚。以$B$中元素开头的序列也是如此。对这两种情形，分别在开头处多写一个$0$或$1$。于是$\partial G \cong \{ 0, 1 \}^{\mathbb{N}}$，它是康托集（@thm:tych-cantor-cube）。
:::

::: solution exr:hypg-conjugacy
设$x$是具有$u = x^{-1}vx$的最短元素，设$n = |x|$，且设$M = \max(|u|, |v|)$。设$t \mapsto x(t)$是从$1$到$x$的测地线。则$t \mapsto vx(t)$是从$v$到$vx = xu$的测地线。

两条测地线保持在一起。我们证明$d(x(t), vx(t)) \leq c$对于$0 \leq t \leq n$成立。在四边形$1, x, xu, v$中，点$x(t)$距离另一条边上的点$w$不超过$2\delta$。

- 设$w = vx(t')$。因为$|x(t)| = t$，且$|vx(t')|$与$t'$之差不超过$|v|$，我们有$|t - t'| \leq |v| + 2\delta$。所以$d(x(t), vx(t)) \leq 2\delta + |v| + 2\delta \leq c$。
- 设 $w \in [1, v]$。则 $t \leq |v| + 2\delta$，且 $d(x(t), vx(t)) \leq t + |v| + t \leq 3|v| + 4\delta \leq c$。
- 设 $w \in [x, xu]$。则 $n - t \leq |u| + 2\delta$，同样地，距离至多为 $2(n - t) + |u| \leq c$。

*计数。* 对于$t = 0, 1, \dots, n$，元素$x(t)^{-1}vx(t)$都在$B(c)$中。假设其中两个相等，即对满足$t < t'$的$y = x(t)$和$z = x(t')$，有两者对应的元素相等。那么$x' = yz^{-1}x$满足
$$ x'^{-1}vx' = x^{-1}z(y^{-1}vy)z^{-1}x = x^{-1}z(z^{-1}vz)z^{-1}x = u , $$
且$|x'| \leq t + (n - t') < n$，矛盾。所以$n + 1$至多等于$B(c)$中元素的个数。

*算法。* 群、$\delta$和一个Dehn表示都是固定的。给定两个词，设$M$是字母较多的那个词的长度。球$B(4\delta + 3M)$至多有$N = \sum_{i \leq 4\delta + 3M} (2|S|)^i$个元素。对每个长度不超过$N$的词$x$，用@alg:hypg-dehn-algorithm检验是否有$x^{-1}vxu^{-1} = 1$。若没有一个$x$通过检验，则这两个元素不共轭。若$u$和$v$不是它们各自所在元素的最短词，上界仍然正确，因为这时$M$变大了。
:::

::: solution exr:hypg-cone-types
1. 设$T(g)$是所有满足$|gh| < |g|$的$h \in B(k)$组成的集合，并设$T(g) = T(g')$。我们对$|h|$归纳证明：若$h$在$g$的锥型中，则它在$g'$的锥型中。由对称性，两个锥型相等。对$h = 1$，这是成立的。设$h = h_1s$，其中$|h_1| = |h| - 1$且$s \in S^{\pm1}$。由$|gh| = |g| + |h|$得$|gh_1| = |g| + |h_1|$。于是由归纳假设得$|g'h_1| = |g'| + |h_1|$。假设$h$不在$g'$的锥型中。那么$|g'h| \leq |g'| + |h| - 1$，且$|g'h| \geq |g'h_1| - 1 \geq |g'| - 1$。

设$p$是从$1$到$g'h$的测地线$\sigma$上满足$|p| = |g'| - 1$的元素。（对$g' = 1$，所有$h$都在锥型中。）则$d(p, g'h) \leq |h|$。元素$g'$位于从$1$到$g'h_1$的测地线上。这是一个三角形的边，另两边为$\sigma$和从$g'h_1$到$g'h$的边。所以$g'$与某点$q \in \sigma$的距离不超过$\delta + 1$。于是$|q|$和$|g'|$之差不超过$\delta + 1$，所以$d(q, p) \leq \delta + 2$且$d(g', p) \leq 2\delta + 3 \leq k$。所以$f = g'^{-1}p$属于$T(g') = T(g)$。因此$|gf| < |g|$，并且
$$ |gh| \leq |gf| + |f^{-1}h| < |g| + d(p, g'h) \leq |g| + |h| . $$
这与$|gh| = |g| + |h|$矛盾。球$B(k)$是有限的，所以只有有限多个集合$T(g)$，锥型也只有有限多个。

2. *最短词。* 在字母$S^{\pm1}$中加上一个字母$e$，其取值为$1$。把字母排序，使$e$排在第一位；等长的词按字典序排列。用$w'$表示含所有字母的词，用$w$表示不含$e$的词。称$w$是最短的，如果不存在与它等长且取值相同的$w' < w$。若$w$不是测地词，则可以在某个较短的词前面写上一些字母$e$而得到它，于是$w$就不是最短的。所以最短词就是那些测地词，它们在所有取值相同的测地词中排在第一位。每个元素$g$恰有一个最短词，其长度是$|g|$。最短词的每个开头也是最短的，因为否则可以替换这个开头。因此，$s_n$是长度为$n$的最短词的个数。

*状态。* 用$w(i)$表示$w$的前$i$个字母的取值。设$K \geq 4\delta + 6$是一个整数。对长度为$n$的词$w$，令$E(w)$为所有$h \in B(K)$组成的集合，使得存在一个长度为$n$的词$w' < w$，其取值为$w(n)h$，并对所有$i \leq n$都有$d(w(i), w'(i)) \leq K$。对空词，这个集合为空。有$w's' < ws$当且仅当$w' < w$，或者$w' = w$且$s' < s$。所以
$$ E(ws) = B(K) \cap \bigl( \{ s^{-1}hs' : h \in E(w), \; s' \text{ a letter} \} \cup \{ s^{-1}s' : s' < s \} \bigr) . $$
所以$E(ws)$仅依赖于$E(w)$和$s$。

命题：设$w$是长度为$n$的最短词，$s \neq e$是一个字母。则$ws$是最短词，当且仅当$1 \notin E(ws)$。若$1 \in E(ws)$，则按定义，$ws$不是最短词。设$ws$不是最短词，并设$v$是具有值$ws$的最短词。则$n - 1 \leq \ell(v) \leq n + 1$。在$v$前面写上$j = n + 1 - \ell(v)$个字母$e$，得到长度为$n + 1$的词$w'$。我们有$w' < ws$：当$j > 0$时，因为$ws$的第一个字母不是$e$；当$j = 0$时，因为这时$ws$是测地词，且$v$是第一个测地词。还须证明两条路径始终在$K$内。词$w$和$v$都是测地词，它们终点的距离为$1$。所以$(w(n) \mid v(\ell(v)))_1 \geq \frac12(n + n - 1 - 1) = n - 1$。由@lem:hypg-product，对$i \leq n - 1$有$d(w(i), v(i)) \leq 4\delta$。当$i = n$和$n + 1$时，每条路径最多再多走两步，字母$e$使时间至多改变$2$。所以对所有的$i$都有$d((ws)(i), w'(i)) \leq 4\delta + 4 + 2 \leq K$，且$1 \in E(ws)$。

*级数.* 机器从状态$\emptyset$开始。在状态$E$，它读入字母$s \neq e$，并按公式计算下一个集合$E'$。若$1 \in E'$，它就停止。由断言，它恰好把极短词读到末尾。这些状态是$B(K)$的子集，所以只有有限个。设$M$是矩阵，其状态$E$和$E'$对应的元素是从$E$到$E'$的字母个数。则$s_n$是$M^n$在$\emptyset$那一行中元素之和。所以$\sum_n s_nt^n$是该行中$(1 - tM)^{-1}$的元素之和。由 Cramer 法则，每个元素都是有理函数，分母为$\det(1 - tM)$，它在$t = 0$时为$1$。

对于$F_2$和一个基，对$n \geq 1$有$s_n = 4 \cdot 3^{n-1}$，该级数为$\frac{1 + t}{1 - 3t}$。
:::

::: solution exr:hypg-octagon-constant
该程序对$B(1)$给出$0$，对应$9$个点，对$B(2)$给出$65$个点。因此每四个点都满足这一条件。这些球具有树的距离特性：一个最多包含$4$个字母的简化词是测地线，因为不存在少于$8$个字母的简化词是$1$，除了空词。

对于$B(3)$，程序给出$\eta = 2$。它只用几分钟就检查了$\binom{457}{4} \approx 1.8 \cdot 10^9$组四点。取平铺中围绕一个顶点的八个八边形，它们的中心在凯莱图中构成一个长度为$8$的圈。用$-3, -2, \dots, 4$给它们编号，使编号$0$对应元素$1$。点$-3, -1, 1, 3$位于$B(3)$中。其中相邻的点距离为$2$，两对对顶点距离为$4$。三个和分别为$4$、$4$和$8$，所以$\eta \geq 2$。

对整个群$\Gamma$，这些数值只给出下界$\eta \geq 2$。没有任何有限球能给出上界。存在某个$\eta$对整个$\Gamma$都成立，这可由@thm:qiso-octagon和@cor:hypg-invariant推出。
:::

::: solution exr:hypg-lean-sinh
由定义 $\sinh x = \frac12(e^x - e^{-x})$。对于 $x = \log(1 + \sqrt2)$，这即是 $\frac12 \bigl( 1 + \sqrt2 - \frac{1}{1 + \sqrt2} \bigr)$，且 $\frac{1}{1 + \sqrt2} = \sqrt2 - 1$。

```lean
import Mathlib

example : Real.sinh (Real.log (1 + √2)) = 1 := by
  have h : (0 : ℝ) < 1 + √2 := by positivity
  have h2 : √2 * √2 = (2 : ℝ) := Real.mul_self_sqrt (by norm_num)
  rw [Real.sinh_eq, Real.exp_neg, Real.exp_log h]
  field_simp
  linarith
```
:::
