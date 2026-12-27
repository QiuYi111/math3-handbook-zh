---
title: 可解群
---

阿贝尔群和幂零群都是可解群（@prop:solv-nilpotent-solvable），并且具有多项式增长。路灯群也是可解群，但它具有指数增长。本节说明：有限生成的可解群只有这两种可能，没有第三种。我们需要这一结果来完成Gromov定理的最后一步。

::: lemma lem:grow-milnor (Milnor引理)
设$G$是有限生成、次指数增长的群，并设$\pi \colon G \to \mathbb{Z}$是到$\mathbb{Z}$的同态。那么$\pi$的核$K$是有限生成的。
:::

::: proof
选取满足$\pi(t) = 1$的$t \in G$。如果$s_1, \dots, s_k$生成$G$，那么元素$x_j = s_j t^{-\pi(s_j)}$属于$K$，且$t, x_1, \dots, x_k$生成$G$。把这些元素及其逆元作为集合$S$。由它们构成的词是若干因子$t^i x_j^{\pm 1} t^{-i}$的乘积，每个因子后面有一个$t$的幂。对于$K$中的元素，这个幂是$1$。因此，$K$由元素$t^i x_j t^{-i}$生成，其中$i \in \mathbb{Z}$且$1 \leq j \leq k$。

固定$j$，记$x = x_j$和$y_i = t^i x t^{-i}$。对$n \geq 0$和$\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$，有
$$ x^{\epsilon_0} t \, x^{\epsilon_1} t \cdots x^{\epsilon_n} t = y_0^{\epsilon_0} y_1^{\epsilon_1} \cdots y_n^{\epsilon_n} \, t^{n+1} . $$ {#eq:grow-choices}
长度至多为$2n + 2$。如果每个$n$对应的$2^{n+1}$个乘积两两不同，那么$b(2n + 2) \geq 2^{n+1}$，且速率至少为$\sqrt2$。因此，对某个$n$，两个不同的选择$\epsilon$和$\delta$给出同一个乘积。设$m$是满足$\epsilon_m \neq \delta_m$的最大下标。消去右边的相同因子，得到$y_m \in \langle y_0, \dots, y_{m-1} \rangle$。用$t$作共轭，得到
$$ y_{m+1} \in \langle y_1, \dots, y_m \rangle \subseteq \langle y_0, \dots, y_{m-1} \rangle , $$
由归纳法，对所有满足$i \geq 0$的$y_i$，都有它们属于$\langle y_0, \dots, y_{m-1} \rangle$。把$t^{-1}$换成$t$作同样的论证，得到一个数$m'$，使得所有满足$i \leq 0$的$y_i$都属于$\langle y_0, y_{-1}, \dots, y_{-m'+1} \rangle$。所以$y_i$中只有有限个能生成全部。对每个$j$都成立，所以$K$是有限生成的。
:::

关于增长的假设是必要的。对于灯语群和$\pi(A, p) = p$，其核是所有有限盏灯的集合构成的群。有限个集合只能生成一个有限群，因此核不是有限生成的。由引理$L_2$可知该群具有指数增长，这个证明不需要长度公式。

## 多循环群

::: definition def:grow-polycyclic (多循环群)
一个**多循环群**是群$G$，具有一个子群链$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_l = 1$，使得每个$G_{i+1}$在$G_i$中正规，且每个商群$G_i/G_{i+1}$都是循环群。我们称$l$为该链的长度。
:::

::: lemma lem:grow-polycyclic (多循环群的规则)
1. 多循环群的子群和商群都是多循环群。如果$N$是$G$的正规子群，且$N$和$G/N$都是多循环群，则$G$也是多循环群。
2. 多循环群的每个子群都是有限生成的。
3. 有限生成的幂零群是多循环群。
:::

::: proof
*1.* 设$G$有链$(G_i)$。对$H \leq G$，群$(H \cap G_i)/(H \cap G_{i+1})$嵌入$G_i/G_{i+1}$，所以它是循环群。对商群$q \colon G \to Q$，群$q(G_i)/q(G_{i+1})$是$G_i/G_{i+1}$的商群。对最后一条结论，把$G/N$的一条链的原像放在$N$的一条链前面。

*2.* 由第1部分可知，只需考察群$G$本身。对每个$i$，选取$g_i \in G_i$，使其像生成$G_i/G_{i+1}$。则$g_0, \dots, g_{l-1}$生成$G$。

*3.* 由@thm:grow-nilpotent的证明中的第1步，每个$\gamma_i/\gamma_{i+1}$都是有限生成的阿贝尔群。所以它是有限个循环群的直积。这些直积的原像给出这条链。
:::

可解群不一定是多循环群：灯语群是有限生成且可解的，但它有一个不是有限生成的子群。

## 矩阵

多循环群由循环群组成。其中一个循环群通过共轭作用在其余循环群上；对一个群$\mathbb{Z}^r$而言，这个作用是一个整数矩阵。它的特征值决定增长。

::: lemma lem:grow-kronecker (克罗内克定理)
设$M \in \mathrm{GL}(r, \mathbb{Z})$在$\mathbb{C}$中的特征值的模都是$1$。则$M$的每个特征值都是单位根。
:::

::: proof
对$k \geq 1$，$M^k$的特征多项式有整数系数。它的根是$M$的特征值$\lambda$的$\lambda^k$，所以它们的模都是$1$。$X^{r-j}$的系数（差一个符号）是$j$个根的乘积之和，所以它的模至多为$\binom{r}{j}$。这样的多项式只有有限个，它们合起来也只有有限个根。因此，对每个特征值$\lambda$，数$\lambda, \lambda^2, \lambda^3, \dots$都在一个有限集里。于是对某个$k < l$，$\lambda^k = \lambda^l$，从而$\lambda^{l-k} = 1$。
:::

::: theorem thm:grow-milnor-wolf (可解群的增长)
有限生成的可解群要么具有指数增长，要么是几乎幂零群，具有多项式增长。
:::

这是**米尔诺–沃尔夫定理**。米尔诺证明了有限生成的无指数增长可解群是多循环群@milnor1968b，沃尔夫研究了多循环群@wolf1968。我们的证明也分为两部分。第一部分用@lem:grow-milnor，第二部分用特征值。

::: proof
由第3.3节，几乎幂零群具有多项式增长。所以设$G$是有限生成的可解群，它的增长是亚指数的。我们证明$G$是几乎幂零的。由@prop:grow-invariant的第2部分，$G$的每个有限生成子群也具有亚指数增长。

*第1步：$G$是多循环群。* 首先设$N$是$G$的正规子群，使得$G/N$是阿贝尔群。则$G/N \cong \mathbb{Z}^r \times F$，其中$F$是有限群（@thm:fab-structure）。我们断言$N$是有限生成的，对$r$作归纳。如果$r = 0$，那么$N$在$G$中指数有限。如果$r \geq 1$，把$G$投影到一个因子$\mathbb{Z}$上。由@lem:grow-milnor，核$K$是有限生成的。它具有亚指数增长，且$K/N \cong \mathbb{Z}^{r-1} \times F$。所以归纳法适用于$K$和$N$。

现在对导出列的长度作归纳（@def:solv-derived-series）。如果$G$是阿贝尔群，它就是多循环群。否则，由上述断言，$N = [G, G]$是有限生成的；它的导出列更短，且具有亚指数增长。因此$N$是多循环群，由@lem:grow-polycyclic，$G$也是多循环群。

*第2步：约化到一个幂零群和一个额外元素。* 对多循环群$G$的链长$l$作归纳。当$l = 0$时，该群是平凡群。设$l \geq 1$。群$G_1$有一条长度为$l - 1$的链，所以它有一个指数为$m$的幂零子群$N_0$。如果$G/G_1$是有限群，那么$N_0$在$G$中指数有限，就证完了。所以设$G/G_1 \cong \mathbb{Z}$，并取$t \in G$，使其像生成它。

用$t$作共轭不一定保持$N_0$不变。设$N$是$G_1$中所有指数为$m$的子群的交集。由@lem:wmet-finitely-many，这样的子群只有有限个，所以$N$在$G_1$中指数有限。$G_1$的每个自同构都置换这些子群，所以它保持$N$不变。又$N \subseteq N_0$是幂零的。所以$tNt^{-1} = N$，且$N \langle t \rangle$是一个子群。它在$G = G_1 \langle t \rangle$中指数有限：如果$G_1$是陪集$g_i N$的并，那么$G$是$g_i N \langle t \rangle$的并。只需处理$N \langle t \rangle$，所以从现在起设$G = N \langle t \rangle$。

*第3步：矩阵。* 设$N = \gamma_1 \supseteq \gamma_2 \supseteq \dots \supseteq \gamma_{c+1} = 1$是$N$的下中心列。映射$\tau(g) = tgt^{-1}$保持每个$\gamma_i$，并作用在$A_i = \gamma_i/\gamma_{i+1}$上。这个群是阿贝尔群，且有限生成。设$F_i$是它由有限阶元素组成的有限子群。则$\tau$通过矩阵$M_i \in \mathrm{GL}(r_i, \mathbb{Z})$作用在$A_i/F_i \cong \mathbb{Z}^{r_i}$上。

*第4步：所有特征值的模都是 $1$。* 假设 $M = M_i$有一个特征值的模不是 $1$。所有特征值的乘积是 $\det M = \pm 1$，因此存在一个特征值 $\lambda$，其模为 $|\lambda| > 1$。选取 $k$，使其满足 $|\lambda|^k \geq 2$，并令 $\mu = \lambda^k$。矩阵 $M^k$的转置有一个特征值 $\mu$。因此存在一个线性映射 $\phi \colon \mathbb{C}^{r_i} \to \mathbb{C}$，满足 $\phi \neq 0$，且对所有 $v$都有 $\phi(M^k v) = \mu \, \phi(v)$。选取 $v \in \mathbb{Z}^{r_i}$，使其满足 $\phi(v) \neq 0$，并选取 $x \in \gamma_i$，其像在 $A_i/F_i$中为 $v$。由 $u = t^k$可知，如 @eq:grow-choices所示。
$$ u x^{\epsilon_1} u x^{\epsilon_2} \cdots u x^{\epsilon_n} = \Big( \prod_{j=1}^{n} u^j x^{\epsilon_j} u^{-j} \Big) u^n , \qquad \epsilon_j \in \{ 0, 1 \} . $$ {#eq:grow-strings}
括号内的乘积属于$\gamma_i$，而$\phi$将它在$A_i/F_i$中的像映射到$\phi(v) \sum_j \epsilon_j \mu^j$。假设两个选择$\epsilon$和$\delta$得到相同的元素，设$m$为满足$\epsilon_m \neq \delta_m$的最大下标。则
$$ |\mu|^m \leq \sum_{j=1}^{m-1} |\mu|^j = \frac{|\mu|^m - |\mu|}{|\mu| - 1} \leq |\mu|^m - |\mu| , $$
矛盾。所以@eq:grow-strings中的$2^n$个元素互不相同。它们的长度至多为$n(k|t| + |x|)$，因此$G$具有指数增长。这与我们的假设矛盾。

*第5步：一个幂零子群。* 由@lem:grow-kronecker，所有$M_i$的特征值都是单位根。选取$k \geq 1$，使对它们中的每一个都有$\lambda^k = 1$，并且使$\sigma = \tau^k$在每个有限群$F_i$上是恒等映射。则$M_i^k$只有特征值$1$。由凯莱–哈密顿定理，$(M_i^k - 1)^{r_i} = 0$。所以$(\sigma - 1)^{r_i} A_i \subseteq F_i$，且$(\sigma - 1)^{r_i + 1} A_i = 0$。

设$H = N \langle t^k \rangle$。它在$G$中指数有限。设$\gamma_{i,j}$是$(\sigma - 1)^j A_i$在$\gamma_i$中的原像。我们得到链
$$ H \supseteq N = \gamma_{1,0} \supseteq \gamma_{1,1} \supseteq \dots \supseteq \gamma_{1,r_1+1} = \gamma_2 = \gamma_{2,0} \supseteq \gamma_{2,1} \supseteq \dots \supseteq 1 , $$
我们证明它是中心列（@def:solv-central-series）。$H/N$是阿贝尔群。设$y \in \gamma_{i,j}$。对$g \in N$，有$[g, y] \in \gamma_{i+1} \subseteq \gamma_{i,j+1}$。$[t^k, y] = \sigma(y) y^{-1}$在$A_i$中的类是$(\sigma - 1)$作用在$y$的类上得到的，所以$[t^k, y] \in \gamma_{i,j+1}$。因为$\sigma(A_i) = A_i$，映射$\sigma$把$\gamma_{i,j+1}$在$A_i$中的像满射到自身。这些事实说明$N$和$t^k$都使$\gamma_{i,j+1}$正规化，且$y$模$\gamma_{i,j+1}$是中心的。所以$[H, \gamma_{i,j}] \subseteq \gamma_{i,j+1}$，且$H$是幂零的。
:::

::: example ex:grow-cat (三个矩阵)
设$M \in \mathrm{GL}(2, \mathbb{Z})$，并设$G_M = \mathbb{Z}^2 \rtimes \mathbb{Z}$是群，其中$t$通过$tvt^{-1} = Mv$作用。

- 对于$M = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$，特征值为$\frac{3 \pm \sqrt5}{2}$，其中较大的是$2.618$。因此在第4步中，取$k = 1$就足够。取$v = (1, 0)$时，字符串$tv^{\epsilon_1} \cdots tv^{\epsilon_n}$得到$2^n$个不同的元素，长度不超过$2n$，增长率至少为$\sqrt2$（@fig:grow-solvable）。
- 对于$M = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$，唯一的特征值是$1$。该群是$H(\mathbb{Z})$：取$x = t$，对于$v$，元素为$z^a y^b$。它具有度数$4$。
- 对于$M = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，特征值是$\pm i$和$M^4 = 1$。子群$\mathbb{Z}^2 \langle t^4 \rangle \cong \mathbb{Z}^3$的指数是$4$，因此次数为$3$。
:::

::: figure fig:grow-solvable {fig=g17-grow-solvable width=1.0}
字符串$tv^{\epsilon_1} tv^{\epsilon_2} \cdots tv^{\epsilon_n}$位于$\mathbb{Z}^2 \rtimes \mathbb{Z}$中，针对@ex:grow-cat的第一个矩阵和$v = (1, 0)$。（a）当$n = 3$时，各种选择构成一棵二叉树。每条路径在第$j$步加上$0$或$M^jv$。（b）当$n = 6$时，这$2^6 = 64$个和$\sum \epsilon_j M^j v$互不相同。它们都靠近较大特征值对应的直线。
:::

::: check chk:grow-solvable
1. 在@lem:grow-milnor的证明中，对于$G = H(\mathbb{Z})$、$\pi(p, q, r) = p$、$t = x$以及$K$的生成元$y$，你可以取$y_m$吗？
2. 为什么$\lambda = \frac{3 + 4i}{5}$不是矩阵$\mathrm{GL}(r, \mathbb{Z})$的特征值，该矩阵的所有特征值的模均为$1$？
3. 用@lem:grow-milnor证明$BS(1, 2)$具有指数增长。
:::
