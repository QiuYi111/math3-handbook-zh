---
title: 基与秩
---

普遍性质说明了$V \otimes W$有什么性质，但没有说明它有多大。由基可以回答这个问题。

::: theorem thm:tp-basis (张量积的基)
设$e_1, \dots, e_m$是$V$的一组基，$f_1, \dots, f_n$是$W$的一组基。那么$mn$个张量$e_i \otimes f_j$构成$V \otimes W$的一组基。特别地
$$ \dim (V \otimes W) = \dim V \cdot \dim W. $$ {#eq:tp-dimension}
:::

::: proof
*张成。* 设$v = \sum_i v_i e_i$，$w = \sum_j w_j f_j$。由于$\otimes$是双线性的，
$$ v \otimes w = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j \, e_i \otimes f_j. $$ {#eq:tp-pure-coordinates}
所以每个纯张量都是$e_i \otimes f_j$的组合，由@prop:tp-sum-of-pure可知每个张量也是。

*线性无关。* 设$\varepsilon_1, \dots, \varepsilon_m$是$V^{*}$的对偶基，$\varphi_1, \dots, \varphi_n$是$W^{*}$的对偶基（@thm:dual-basis）：$\varepsilon_k(v) = v_k$，$\varphi_l(w) = w_l$。对每一对$(k, l)$，映射$(v, w) \mapsto \varepsilon_k(v)\varphi_l(w)$是双线性的，所以存在线性映射$c_{kl} : V \otimes W \to F$，满足$c_{kl}(v \otimes w) = v_k w_l$。特别地，当$(i, j) = (k, l)$时，$c_{kl}(e_i \otimes f_j)$等于1，否则为0。若$\sum_{i, j} t_{ij}\, e_i \otimes f_j = 0$，用$c_{kl}$作用于两边，得$t_{kl} = 0$。这对每一对$(k, l)$都成立。
:::

::: lean thm:tp-basis
:::

同样的证明适用于带基$(e_i)_{i \in I}$和$(f_j)_{j \in J}$的无限维空间：$e_i \otimes f_j$构成$V \otimes W$的一组基。特别地，$F[x] \otimes F[y]$有基$x^a \otimes y^b$，并由$p \otimes q \mapsto p(x)q(y)$与两变量多项式空间$F[x, y]$同构。

## 张量与矩阵

由@thm:tp-basis可知，每个张量$t \in V \otimes W$恰有一种表达式$t = \sum_{i, j} t_{ij}\, e_i \otimes f_j$。我们称$m \times n$矩阵$[t_{ij}]$为$t$在这两组基下的系数矩阵。映射$t \mapsto [t_{ij}]$是从$V \otimes W$到$F^{m \times n}$的同构，且由@eq:tp-pure-coordinates可知，它把纯张量$v \otimes w$映为矩阵$[v_i w_j]$，即坐标向量的外积。

对于$V = F^m$和$W = F^n$及其标准基，这给出
$$ F^m \otimes F^n \cong F^{m \times n}, \qquad v \otimes w \mapsto v w^{\mathsf T}. $$ {#eq:tp-matrices}
所以，@sec:tp-problem中的外积确实是一个张量积，正如我们所希望的。取$v = (1, 2, -1)$和$w = (2, 0, 3)$，张量$v \otimes w$的系数矩阵如@fig:tp-opening所示：
$$ v w^{\mathsf T} = \begin{bmatrix} 2 & 0 & 3 \\ 4 & 0 & 6 \\ -2 & 0 & -3 \end{bmatrix}. $$

张量只依赖于$v$和$w$；矩阵还依赖于基。若新坐标是$P^{-1}v$和$Q^{-1}w$，其中$P$和$Q$可逆，则由线性性，每个张量的系数矩阵$C$变为$P^{-1} C Q^{-\mathsf T}$。在两侧乘以可逆矩阵不改变秩，由此可以定义不依赖基的张量秩。

::: definition def:tp-tensor-rank (张量的秩)
$t \in V \otimes W$的**张量秩**是最小的数$r$，使得$t$是$r$个纯张量之和。零张量的秩为0。
:::

::: lean def:tp-tensor-rank
:::

非零纯张量就是秩为1的张量。对由两个因子构成的张量，这个秩是一个熟悉的数。

::: proposition prop:tp-rank-matrix (张量秩是矩阵秩) {lean="none: this library has the tensor rank, but not its link with the rank of the coefficient matrix; the proof is long"}
$t \in V \otimes W$的张量秩等于它在任意两组基下的系数矩阵的秩。
:::

::: proof
若$t = \sum_{k=1}^{r} v_k \otimes w_k$，系数矩阵是$C = \sum_k a_k b_k^{\mathsf T}$，其中$a_k$是$v_k$的坐标向量，$b_k$是$w_k$的坐标向量，所以它的列向量都在$a_1, \dots, a_r$和$\operatorname{rank} C \le r$的张成空间中。反之，列空间的一组基$a_1, \dots, a_r$把$C$写成$r$个外积之和$\sum_k a_k b_k^{\mathsf T}$，这就把$t$写成$r$个纯张量之和。@exr:tp-rank-matrix补充了细节。
:::

特别地，一个非零张量是纯的，当且仅当它的系数矩阵秩为 1，即它的所有$2 \times 2$子式$t_{ij} t_{kl} - t_{il} t_{kj}$都为零。$e_1 \otimes e_1 + e_2 \otimes e_2$中的张量@pit:tp-not-pure的系数矩阵是秩为 2 的$I$，所以它不是纯的。

## 空间的张量积的法则

张量积的行为就像数的乘积：它满足交换律和结合律，对直和满足分配律，其单位元是$F$。这些性质都以一个自然同构的意义成立。

::: theorem thm:tp-isomorphisms (交换性、结合性、单位元和分配律)
设$U$、$V$、$V_1$、$V_2$和$W$是$F$上的有限维向量空间。存在唯一的线性同构
$$ V \otimes W \to W \otimes V, \qquad v \otimes w \mapsto w \otimes v, $$
$$ (U \otimes V) \otimes W \to U \otimes (V \otimes W), \qquad (u \otimes v) \otimes w \mapsto u \otimes (v \otimes w), $$
$$ F \otimes V \to V, \qquad c \otimes v \mapsto cv, $$
$$ (V_1 \oplus V_2) \otimes W \to (V_1 \otimes W) \oplus (V_2 \otimes W), \qquad (v_1 + v_2) \otimes w \mapsto (v_1 \otimes w, v_2 \otimes w). $$
:::

::: proof
每张映射都由双线性映射通过泛性质得到，该泛性质也保证映射唯一。并且由@thm:tp-basis，它把基映射到基。对于第一个，$(v, w) \mapsto w \otimes v$是双线性的，该映射把$e_i \otimes f_j$映射到$f_j \otimes e_i$。@ex:tp-f-tensor-v完成了第三个。第二个需要多一步，因为$(U \otimes V) \otimes W$是由空间$U \otimes V$构建的；@exr:tp-associative完成了这一步，@exr:tp-distributive完成了第四个。
:::

::: lean thm:tp-isomorphisms
:::

这些同构对任意维数的空间都成立，证明方法相同，只需用逆映射代替基 [@roman2008，第14章]。由于第二个同构，我们省略括号，写作$U \otimes V \otimes W$和$u \otimes v \otimes w$。

当$W = V$时，第一个同构是一个不是恒等映射的映射$V \otimes V \to V \otimes V$：在系数矩阵中，它就是转置。第12章研究它保持不变的张量，以及它使其取反的张量。

## 三个因子

$U \otimes V \otimes W$中的一个张量，若其基的大小为$m$、$n$和$p$，则是一个由$mnp$个数构成的$t_{ijk}$表，即一个数的盒子，而不是矩形。它的秩定义方式相同，即其和$t$等于该张量的纯张量$u \otimes v \otimes w$的最少个数。对于盒子，没有消去法，三阶表的秩具有矩阵的秩所没有的行为。

首先，计算很困难。判断一个有理数矩阵的秩是否至多为$r$是NP难问题 [@hastad1990]。其次，秩可能依赖于数域：@exr:tp-rank-r-vs-c给出一个实$2 \times 2 \times 2$表，它在$\mathbb{R}$上的秩为3，在$\mathbb{C}$上的秩为2。再次，秩为2的张量组成的序列，其极限的秩可能为3。取
$$ t = e_1 \otimes e_1 \otimes e_2 + e_1 \otimes e_2 \otimes e_1 + e_2 \otimes e_1 \otimes e_1 \in F^2 \otimes F^2 \otimes F^2. $$ {#eq:tp-w-tensor}
在$\mathbb{R}$上和$\mathbb{C}$上，这个张量的秩都是3 [@landsberg2012，第3章]。利用三线性展开$e_1 + \varepsilon e_2$的立方：
$$ (e_1 + \varepsilon e_2)^{\otimes 3} = e_1^{\otimes 3} + \varepsilon\, t + \varepsilon^2 (e_1 \otimes e_2 \otimes e_2 + e_2 \otimes e_1 \otimes e_2 + e_2 \otimes e_2 \otimes e_1) + \varepsilon^3 e_2^{\otimes 3}, $$
其中$x^{\otimes 3} = x \otimes x \otimes x$。所以张量$\frac{1}{\varepsilon}\bigl((e_1 + \varepsilon e_2)^{\otimes 3} - e_1^{\otimes 3}\bigr)$的秩至多为2，并且当$\varepsilon \to 0$时，它趋于$t$。对矩阵来说，这不可能发生：秩至多为$r$的矩阵是$r + 1$阶子式的零点，而多项式零点的极限仍是零点。@sec:tp-rank说明了三阶表的秩为什么对计算很重要。

::: check chk:tp-bases
1. $F^2 \otimes F^3 \otimes F^4$的维数是多少？$F^{2 \times 2} \otimes F^3$的呢？
2. 求张量$e_1 \otimes f_1 + e_1 \otimes f_2 + e_2 \otimes f_1 + e_2 \otimes f_2$在$F^2 \otimes F^2$中的秩，并用同样多个纯张量把它表示出来。
3. 在@eq:tp-matrices下，$F^2 \otimes F^2$中的哪个矩阵属于$e_1 \otimes (e_1 + e_2) - e_2 \otimes e_2$？
:::
