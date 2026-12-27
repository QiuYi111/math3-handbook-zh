---
title: 答案与解法
---

## 自我检测

::: answer chk:amen-opening
1. 三。由@prop:amen-tree-boundary$16 = 2 \cdot 5 + 2c$，得$c = 3$。
2. 两条边离开它，形成$\pm 1$。对于$\pm 1$和$\pm 2$，有六条边离开它。右边是$n - 1 \to n$、$n - 1 \to n + 1$和$n - 2 \to n$，左边还有三条。
3. 假设每个点至少收到两枚硬币。那么边长为$F$的正方形含有$n^2$个点，会收到$2n^2$枚硬币，而这些硬币来自它周围边长为$(n + 2k)^2$的正方形中的点。当$n$很大时有$(n + 2k)^2 < 2n^2$，矛盾。
:::

::: answer chk:amen-isoperimetric
1. 它们相等，因为$s = 1$时没有边离开集合。只是数$|S|$变了，所以$h(G, S)/|S|$变小了。
2. $F = \{ 0, 1, \dots, 2n - 1 \} \times \mathbb{Z}/2$有$4n$个元素，四条边从它出发，每端各两条。
3. 集合$f^{-1}(F)$可以为空或很小，因为$f$未必能到达$F$的点。集合$E$至少有$|F| / b_H(C)$个元素。
:::

::: answer chk:amen-measures
1. $\frac13$，因为三个倍数集合$3$的平移能整除$\mathbb{Z}$。正数与负数合起来都是没有$0$的数，而$\{ 0 \}$的度量是$0$。所以答案是$1$。
2. 恰好一个。所有元素的测度相同，所以$\mu(A) = |A| / |G|$。
3. 证明需要$|\partial F| \leq \frac1n|F|$。$F_2$的球具有$|\partial B(n)| > 2|B(n)|$，所以平均值的极限不必不变。由@ex:amen-first可知，其他集合无帮助。
:::

::: answer chk:amen-tarski
1. 假设每个值至少出现两次。则$n$的值$0, \dots, n - 1$在$2n$个或更多点上取到，且所有这些点位于$-k$与$n - 1 + k$之间。所以$2n \leq n + 2k$，这对$n > 2k$不成立。
2. 集合$N(1)$不是有限的。结论不成立：配对$N(x)$与$x \geq 2$使用了$Y$中的所有点，因此$1$中再无剩余。条件$|N(K)| \geq 2|K|$对每个有限的$K$都成立。
3. 每个$w \in B(k)$对应一个集合$A_w$和一个集合$B_w$。因此最多有$2b(k)$个零件。
:::

::: answer chk:amen-closure
1. 它是顺从的。它是$\{ 1, \dots, n \}$的置换所构成的有限群的并，因此@thm:amen-closure的第4部分适用。它不是有限生成的，因为有限多个元素都落在这些有限群中的某一个里。
2. 是的。如果$G$是顺从的，那么它的所有子群都是顺从的（由第1部分）。
3. $\frac14$. 设 $A = 4\mathbb{Z}$。对于 $g = 0$，集合 $A \cap N$是 $N$的一半，因此 $f_A = \frac12$。对于 $g = 1$，集合 $(A - 1) \cap N$为空集，因此 $f_A = 0$。两个共轭类上的平均值为 $\frac14$。
:::

::: answer chk:amen-kesten
1. 这里$h = 0$，因为$F = G$没有边界。所以$\kappa = 0$，且$\|A\| = 1$在两种情形下都成立。@eq:amen-cheeger中的所有数都是$0$。对于$S = \{ s \}$，算子$A$交换$f$的两个值，因此它的谱是$\{ 1, -1 \}$，且$-1$属于它。对于$S = \{ 1, s \}$，它是$\{ 1, 0 \}$。
2. 一个有限集合有$c$个部分，有$2m|F| - 2(|F| - c)$条边离开它，因此有$h = 2m - 2$和$\kappa = 1 - \frac1m$。该上界是$\sqrt{1 - \kappa^2} = \frac{\sqrt{2m - 1}}{m}$。
3. 函数$1_G$不属于$\ell^2(G)$。在每个群中，它的值都满足$A1_G = 1_G$，无论该群是否顺从。
:::

::: answer chk:amen-walks
1. 值为$1$的$ss'$是那些具有$s' = s^{-1}$的。共有$|S|$个，因此$p_2(1) = 1/|S|$。
2. 每一步之后，位置在$G$上均匀分布，因为$x \mapsto xs$与均匀的$s$会使每个元素出现一次。所以$p_n(1) = 1/|G|$对于$n \geq 1$成立。根$|G|^{-1/2n}$映射到$1$，且$\|A\| = 1$对有限群成立。
3. 它们是下界：$\|A\| \geq 0.6197$。有限个根无法证明$\|A\| < 1$，因为后面的根可能更大。
:::

::: answer chk:amen-beyond
1. 否。顺从群的子群也是顺从的。
2. 情形一：该群是可解的，以幂幺矩阵为正则子群，且商群是阿贝尔群。
3. 长度为$n$的$4 \cdot 3^{n-1}$个词$w$，对应的点$w0$全都不同。若每个生成元至多把每个点移动$k$，则这些点位于$-kn$和$kn$之间。于是对所有$n$都有$4 \cdot 3^{n-1} \leq 2kn + 1$，这是错的。
:::

::: answer chk:amen-computing
1. 由$\|A\| \leq \sqrt{1 - \kappa^2}$得$\kappa \leq \sqrt{1 - 0.9604^2} = 0.2786\dots$，因此$h = 4\kappa \leq 1.115$。方框给出$h \leq 4810/10000 = 0.481$，这个界更好。
2. $w_1$在$1$处和$-1$处均为$1$，因此$c_2 = 2$。$w_2$在$-2, 0, 2$处的值为$1, 2, 1$，因此$c_4 = 1 + 4 + 1 = 6$。
3. 是的，这个数表示$\|A\| \geq 0.97$，其范数可能是$0.98$。
:::

## 练习题

::: solution exr:amen-cube
立方体六个面中的每一个都被$n^2$条边穿过，每个点对应一条边。所以$|\partial F| = 6n^2$和$|\partial F| / |F| = \frac6n$。
:::

::: solution exr:amen-product
这个群有子群$F_2 \times \{ 0 \}$，它是秩为$2$的自由群。由@cor:amen-free-subgroup可知，它不是顺从的。在@thm:amen-closure的第3部分中，商群也必须是顺从的，而这里的商群是$F_2$。
:::

::: solution exr:amen-tree-balls
有$4 \cdot 3^{k-1}$个长度为$k \geq 1$的词。所以
$$ |B(r)| = 1 + 4 \cdot \frac{3^r - 1}{2} = 2 \cdot 3^r - 1 . $$
球是连通的，因此由@prop:amen-tree-boundary得$|\partial B(r)| = 2|B(r)| + 2 = 4 \cdot 3^r$。比值是
$$ \frac{4 \cdot 3^r}{2 \cdot 3^r - 1} = 2 + \frac{2}{2 \cdot 3^r - 1} , $$
它趋于$2$。离开球的边从长度为$r$的$4 \cdot 3^{r-1}$个词连向更长的词，每个词引出三条。这再次得到$4 \cdot 3^r$，对$r \geq 1$成立。
:::

::: solution exr:amen-squares
设$k \neq 0$。若$x^2 = y^2 + k$，且$x, y \geq 0$，则$(x - y)(x + y) = k$。把$k$写成乘积只有有限多种写法，所以$Q \cap (Q + k)$是有限的。由@ex:amen-integers，有限集测度为$0$。

取$n$的像，得到$Q, Q + 1, \dots, Q + n - 1$。任意两个集合交集都是有限集。从每一个集合中去掉那些位于另一个集合中的有限多个点。剩下的集合彼此不相交，且仍具有测度$\mu(Q)$。因此对每个$n$有$n\mu(Q) \leq 1$，且$\mu(Q) = 0$。
:::

::: solution exr:amen-two-normal
乘积$MN$是子群，因为$N$正规，并且$N$在其中正规。映射$M \to MN/N$，$m \mapsto mN$，是满射，核为$M \cap N$。所以$MN/N \cong M/(M \cap N)$是可解群$M$的商群，由@thm:amen-closure的第2部分可知它可解。由于$N$可解，由第3部分可知$MN$可解。我们只用到$N$正规。
:::

::: solution exr:amen-return-integers
一个长度为$2n$的$1$和$-1$的词，其值为$0$当且仅当$n$个字母是$1$。因此$p_{2n}(1) = \binom{2n}{n} 4^{-n}$。由@thm:stirling可知，$n!$除以$\sqrt{2\pi n} \, (n/e)^n$趋近于$1$。所以这个数
$$ \binom{2n}{n} 4^{-n} = \frac{(2n)!}{(n!)^2 \, 4^n} \quad \text{divided by} \quad \frac{\sqrt{4\pi n} \, (2n/e)^{2n}}{2\pi n \, (n/e)^{2n} \, 4^n} = \frac{1}{\sqrt{\pi n}} $$
也趋近于$1$。这是论断。

由@thm:amen-return得$\|A\| = \lim p_{2n}(1)^{1/2n}$。$1/\sqrt{\pi n}$的阶为$2n$的根趋于$1$，所以$\|A\| = 1$。这与@thm:amen-kesten一致，因为$\mathbb{Z}$是顺从的。
:::

::: solution exr:amen-sl2
*第一种证明。*@ex:hypg-sanov中的矩阵属于$SL(2, \mathbb{Z})$，并生成秩为$2$的自由群。使用@cor:amen-free-subgroup。

*第二证法.* 设 $G = SL(2, \mathbb{Z})$，并假设 $\mu$是定义在 $G$ 上的不变测度。设 $v = (1, 0)$，其轨道为 $X = Gv$。对 $E \subseteq X$ 定义
$$ \nu(E) = \mu(\{ g \in G : gv \in E \}) . $$
这是$X$上的有限可加测度，且$\nu(X) = 1$。对于$u \in G$，集合$\{ g : gv \in uE \}$是$u\{ g : gv \in E \}$，因此$\nu(uE) = \nu(E)$。

设$U$为满足$|x| > |y|$的点$(x, y) \in X$的集合，设$V$为满足$|x| < |y|$的点的集合。设$a^n(x, y) = (x + 2ny, y)$和$b^n(x, y) = (x, y + 2nx)$。对于$(x, y) \in V$和$n \neq 0$，有$|x + 2ny| \geq 2|y| - |x| > |y|$，因此$a^nV \subseteq U$。特别地，$a^nV$和$V$不相交。所以满足$n \in \mathbb{Z}$的集合$a^nV$两两不相交：若$a^mV$与$a^nV$有公共点，则$V$与$a^{n-m}V$也有公共点。这些集合的测度都是$\nu(V)$。因此对每个$n$有$n\nu(V) \leq 1$，且$\nu(V) = 0$。同理，集合$b^nU$表明$\nu(U) = 0$。

$X$中其余的点具有$|x| = |y|$。向量$X$是行列式为$1$的矩阵的第一列，因此$x$与$y$没有公因数。这样的点至多有四个，即$(\pm 1, \pm 1)$。轨道$X$是无限的，因为它包含所有$(1, 2n)$。$G$把$X$中的每个点都映到另一个点，因此所有点的测度相同，且为$0$。综上$\nu(X) = 0$，矛盾。
:::

::: solution exr:amen-finite-normal
若$G$可均，则由@thm:amen-closure的第2部分，$G/N$可均。有限群$N$可均，测度为$|A| / |N|$。所以若$G/N$可均，则由第3部分，$G$可均。
:::

::: solution exr:amen-solvable-sets
设$g(u) = 2^ku + d$。则$ga(u) = 2^ku + d + 2^k$和$gt(u) = 2^{k+1}u + d$。因此右乘$a^{\pm 1}$使$d$改变$\pm 2^k$，右乘$t^{\pm 1}$使$k$改变$\pm 1$。设$F_n$为满足下列条件的数对集合
$$ (k, d) , \qquad 0 \leq k < n , \qquad d \in \mathbb{Z} , \ 0 \leq d < 2^n . $$
它有$n2^n$个元素。生成元$t$只在$k = n - 1$处离开$F_n$，$t^{-1}$只在$k = 0$处离开。这样的边有$2 \cdot 2^n$条。对固定的$k$，生成元$a$恰好在$2^k$中满足$2^n - 2^k \leq d < 2^n$的$d$个数处离开$F_n$，$a^{-1}$恰好在$2^k$中满足$0 \leq d < 2^k$的数处离开。这样的边有$2 \sum_{k=0}^{n-1} 2^k = 2(2^n - 1)$条。所以
$$ \frac{|\partial F_n|}{|F_n|} = \frac{4 \cdot 2^n - 2}{n2^n} = \frac{4 - 2^{1-n}}{n} \leq \frac4n . $$
:::

::: solution exr:amen-compact
*测度。* 设$\mu$是定义在$G$上的不变有限可加测度，并选取$x_0 \in X$。对于连续函数$f \colon X \to \mathbb{R}$，函数$g \mapsto f(gx_0)$是有界的，因为$X$是紧集。设
$$ \Lambda(f) = \int_G f(gx_0) \, d\mu(g) , $$
@lem:amen-integral的积分。则$\Lambda$是线性的，$\Lambda(1) = 1$，且若$f \geq 0$，则$\Lambda(f) \geq 0$，因为$\Lambda(-f) \leq \sup(-f) \leq 0$。由@thm:rmk-riesz可知，在$X$上存在唯一的Radon测度$\nu$，使得对所有连续函数$f$有$\Lambda(f) = \int f \, d\nu$，且$\nu(X) = \Lambda(1) = 1$。

对$u \in G$设$f_u(x) = f(ux)$。由@lem:amen-integral可知，函数$g \mapsto f_u(gx_0) = f(ugx_0)$与$g \mapsto f(gx_0)$的积分相同。所以$\Lambda(f_u) = \Lambda(f)$。设$\nu_u(E) = \nu(u^{-1}E)$。因为$u$是同胚，所以这也是Radon测度，且$\int f \, d\nu_u = \int f_u \, d\nu = \Lambda(f)$。由唯一性，对所有$u$有$\nu_u = \nu$。所以对所有$u \in G$和所有Borel集$E$有$\nu(u^{-1}E) = \nu(E)$。

*自由群。* 设$X$为$a^{\pm 1}, b^{\pm 1}$中无限约化词$x = s_1s_2s_3 \cdots$组成的集合。它是所有字母序列组成的紧空间的闭子集，而这个空间有度量。约化词通过从左乘法并约化来作用。生成元只改变有限多个开头的字母，所以作用连续，其逆也连续。设$C(s)$为以$s$开头的词组成的集合。这些集合既开又闭，其中四个把$X$分开。

假设$\nu$是$X$上的概率测度，且$F_2$保持不变。集合$aC(a^{-1})$恰好包含不以$a$开头的词。所以$\nu(C(a^{-1})) = 1 - \nu(C(a))$。同理$\nu(C(b^{-1})) = 1 - \nu(C(b))$。于是这四个数之和是$2$，但它必须是$1$。矛盾。
:::

::: solution exr:amen-four-pieces
至少四个。设$G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n$为互不相交的并。若$m = 1$，则$A_1 = g_1^{-1}G = G$，所以所有$B_j$都为空，不能覆盖$G$。因此$m \geq 2$，同样地$n \geq 2$。

*恰好四个。* 现在 $m = n = 2$。将第一个方程从左边乘以 $g_1^{-1}$，将第二个方程乘以 $h_1^{-1}$。利用 $a = g_1^{-1}g_2$ 和 $b = h_1^{-1}h_2$，我们得到
$$ G = A_1 \cup aA_2 = B_1 \cup bB_2 . $$
设 $x \notin A_1$。则 $x \in aA_2$，所以 $a^{-1}x \in A_2$。设 $x \notin A_2$。则 $ax \notin aA_2$，所以 $ax \in A_1$。因此
$$ a(G \setminus A_2) \subseteq A_1 , \qquad a^{-1}(G \setminus A_1) \subseteq A_2 . $$
设$A = A_1 \cup A_2$和$B = B_1 \cup B_2$。这两个集合互不相交且非空。我们有$B \subseteq G \setminus A_2$，所以$a(B) \subseteq A_1$。集合$A_1$也包含于$G \setminus A_2$，所以$a(A_1) \subseteq A_1$。由归纳法可知$a^n(B) \subseteq A_1$对所有$n \geq 1$成立。同样地，$a^{-n}(B) \subseteq A_2$对$n \geq 1$成立。因此$a^n(B) \subseteq A$对所有$n \neq 0$成立。结合$b$、$B_1$和$B_2$，可得$b^n(A) \subseteq B$对所有$n \neq 0$成立。由@lem:hypg-ping-pong可知，对于$G$在自身上的左作用，$a$和$b$构成一个自由群的基，该自由群的秩为$2$。
:::

::: solution exr:amen-chou
群$G$的一个截面是$G$的子群$K$的商群$K/L$。$G$的截面的截面与$G$的截面同构。设$\mathcal{C}$为所有满足下列性质的群$G$的类：群$G$的每个截面，若有限生成且每个元素都有有限阶，则它是有限的。我们证明$\mathcal{C}$按@def:amen-elementary的意义是封闭的，并且包含有限群和阿贝尔群。那么所有初等可解群都属于$\mathcal{C}$。习题中的群$G$是它自身的截面，所以它是有限的。

有限群与阿贝尔群。有限群的截面是有限的。阿贝尔群的截面是阿贝尔的。若它有有限多个有限阶的生成元，则它是有限的。

子群与商群。它们的截面都是该群的截面。

*并集。* 设$G$为$\mathcal{C}$中各群的并集，且任意两个群都包含于第三个群中。设$K/L$是有限生成的，其中每个元素都有有限阶。从$K$中选取有限多个元素，其类生成$K/L$，令$K_0$为它们生成的子群。则$K_0$位于并集中的某一个群中，且$K_0/(K_0 \cap L) \cong K_0L/L = K/L$。因此$K/L$是$\mathcal{C}$中某个群的子群，且是有限群。

扩张。设$N$是$G$的正规子群，且$N$与$G/N$属于$\mathcal{C}$。设$Q = K/L$是$G$的有限生成截面，其中每个元素都有有限阶。设$M$是$K \cap N$在$Q$中的像。它是$Q$的正规子群。

- 商$Q/M$是$K/((K \cap N)L)$。它是$K/(K \cap N) \cong KN/N$的商，而后者是$G/N$的子群。因此$Q/M$是$G/N$的一个截面。它是有限生成的，且每个元素都具有有限阶。因此它是有限的。
- 因此 $M$在有限生成群 $Q$中具有有限指数。由 @prop:qiso-first可知，有限指数的子群是有限生成的，所以 $M$也是有限生成的。
- $M \cong (K \cap N)/(L \cap N)$是$N$的截面，且每个元素都有有限阶。所以它是有限的。

因此 $Q$ 是有限的，且 $G$ 属于 $\mathcal{C}$。

格里戈丘克群。由@thm:grow-grigorchuk$\mathfrak{G}$知该群无限，且每个元素都有有限阶。它由$a, b, c, d$生成。所以它不是初等可解群。由@thm:grow-intermediate知其增长是亚指数的，因此由@prop:amen-growth可知它是可解群。
:::

::: solution exr:amen-ball-norms
程序包`examples/G17/amenable`中的函数`BallNorm`列出$B(R)$的元素，并从常值函数开始，在球上迭代$f \mapsto \frac12(f + Af)$。这个映射的矩阵是对称的，特征值在$[0, 1]$中。它的所有元素都至少为$0$，且球是连通的。所以它的最大特征值是简单的，并有正特征向量，且商$\langle Af, f \rangle / \langle f, f \rangle$趋于$\lambda_R$。该商在每一步都是$\lambda_R$的下界。

对于$F_2$，所有固定$1$并保持$A$的树自同构都保持球。正特征向量除一个因子外是唯一的，因此只依赖于$|x|$。令$f(x) = \phi_j$当$|x| = j$时。于是
$$ (Af)_0 = \phi_1 , \qquad (Af)_j = \tfrac14 \phi_{j-1} + \tfrac34 \phi_{j+1} \quad (1 \leq j < R) , \qquad (Af)_R = \tfrac14 \phi_{R-1} . $$
这是一个有$R + 1$行的矩阵。结果是

| $R$ | 海森堡 | $F_2$ |
| --- | --- | --- |
| 1 | 0.5000 | 0.5000 |
| 2 | 0.6614 | 0.6614 |
| 3 | 0.7334 | 0.7334 |
| 4 | 0.8197 | 0.7722 |
| 5 | 0.8623 | 0.7958 |
| 6 | 0.9001 | 0.8114 |
| 7 | 0.9219 | 0.8222 |
| 8 | 0.9405 | 0.8300 |
| 9 | 0.9511 | 0.8359 |
| 10 | 0.9604 | 0.8404 |

对于$R \leq 3$，两列相等，因为海森堡群的最短关系长度为$8$。数值$R^2(\|A\| - \lambda_R)$在$R = 5$和$R = 10$两种情形下，对海森堡群分别是$3.44$和$3.96$，对$F_2$分别是$1.76$和$2.56$。所以到$\|A\|$的距离在两个群中大约都按$1/R^2$衰减，海森堡群依据这些数值，$F_2$依据下面几行。只是极限不同。对于$F_2$，令$\phi_j = 3^{-j/2}\psi_j$。关于$1 \leq j < R$的方程变为$\frac{\sqrt3}{4}(\psi_{j-1} + \psi_{j+1}) = \lambda\psi_j$。最后一行是$j = R$在$\psi_{R+1} = 0$时的同一方程。于是$\lambda = \frac{\sqrt3}{2}\cos\theta$的解为$\psi_j = \sin(\theta(R + 1 - j))$，相差一个因子。最大特征值$\lambda$对应的$\theta$大小为$\pi/R$，而$\frac{\sqrt3}{2}(1 - \cos\theta)$的大小为$1/R^2$。
:::

::: solution exr:amen-lean-gap
这个不等式等价于 $\sqrt3 \leq \frac74$，且这是因为 $(\frac74)^2 = \frac{49}{16} > 3$。

```lean
theorem free_group_gap : (1 : ℝ) / 8 ≤ 1 - √3 / 2 := by
  have h : √3 ≤ 7 / 4 := Real.sqrt_le_iff.mpr ⟨by norm_num, by norm_num⟩
  linarith
```
:::
