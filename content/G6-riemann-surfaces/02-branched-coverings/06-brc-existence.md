---
title: 黎曼存在定理
---

第2.3节从$\mathbb{P}^1$的分支覆叠读出了一列排列。本节反其道而行之。任何满足@prop:brc-monodromy-product条件的列表都来自一个紧黎曼面，且该曲面唯一。所以$\mathbb{P}^1$的分支覆叠可以用群论来构造和计数。

## 由排列生成的曲面

设$B = \{ b_1, \dots, b_m \}$是$\mathbb{P}^1$的有限子集，按第2.3节固定$y_0 \notin B$和标准回路$\gamma_1, \dots, \gamma_m$。由于$\pi_1(\mathbb{P}^1 \setminus B, y_0)$在$\gamma_1, \dots, \gamma_{m-1}$上自由，从它到$S_n$的同态$\rho$等同于一族置换$\sigma_1, \dots, \sigma_m$，满足$\sigma_1 \cdots \sigma_m = 1$，其中$\sigma_i = \rho[\gamma_i]$。

::: theorem thm:brc-existence (黎曼存在定理) {lean="none: Mathlib has no Riemann existence theorem, which builds a compact surface from permutations"}
设$\rho \colon \pi_1(\mathbb{P}^1 \setminus B, y_0) \to S_n$是像在$\{ 1, \dots, n \}$上传递的同态。存在紧黎曼面$X$，带有$f \colon X \to \mathbb{P}^1$的$n$次分歧覆盖，分歧轨迹包含于$B$，并且$f^{-1}(y_0)$有编号，使得$f$的单值化为$\rho$。若$f' \colon X' \to \mathbb{P}^1$是另一个这样的覆盖，则存在双全纯映射$\varphi \colon X \to X'$，满足$f' \circ \varphi = f$。
:::

::: proof
*覆叠。* 空间$Y_0 = \mathbb{P}^1 \setminus B$是连通的开曲面，因此是道路连通、局部道路连通且半局部单连通的。令$\pi = \pi_1(Y_0, y_0)$通过$\rho$从右侧作用于$\{ 1, \dots, n \}$，并令$H$为$1$的稳定子群。作用是传递的，所以$H$的指数为$n$。由@thm:covr-classification的第1部分，存在道路连通的覆叠$p \colon (X_0, x_0) \to (Y_0, y_0)$，满足$p_* \pi_1(X_0, x_0) = H$，它有$n$页。由@prop:covr-sheets，映射$H [\gamma] \mapsto x_0 \cdot [\gamma]$是$H$的右陪集到$p^{-1}(y_0)$的双射，并把右乘对应到纤维上的作用。映射$H [\gamma] \mapsto 1^{\rho [\gamma]}$是右陪集到$\{ 1, \dots, n \}$的双射，且具有同样的性质。用复合映射给$p^{-1}(y_0)$编号，使得$p$的单值化为$\rho$。

*坐标图。* 设$V \subset Y_0$是$\mathbb{P}^1$的坐标图$w$中被均匀覆叠的圆盘。在每个位于$V$上方的页上，以$w \circ p$为坐标图。任意两张这样的坐标图之间的转换映射属于$\mathbb{P}^1$，所以它们构成$X_0$上的全纯图册，且$p$是全纯的。空间$X_0$是豪斯多夫的：不同纤维中的点位于不相交圆盘的不相交原像中，同一纤维中的点位于不相交的页中。它有可数基，因为对可数多个圆盘中的每一个，它都由$n$页覆盖。

*填补洞。* 设 $b \in B$，带有坐标图 $w$，$w(b) = 0$，以及一个不含 $B$ 中任何点的穿孔圆盘 $D^\ast = \{ 0 < |w| < \delta \}$。$D^\ast$ 的原像是 $n$ 页的覆叠。由第 2.5 节关于穿孔圆盘覆叠的事实，每个连通分支都有全纯坐标 $t$，满足 $w = t^k$，其中 $k$ 为某个整数。在每个分支上于 $t = 0$ 处添加一点，并配以坐标图 $t$；对每个 $b \in B$ 都这样做。如同@thm:brc-algebraic-function的证明，所得$X$是紧连通黎曼面，且$p$延拓为全纯映射$f \colon X \to \mathbb{P}^1$，它在新点处为$t \mapsto t^k$。它在$Y_0$上的纤维有$n$个点，计重数$1$，所以$\deg f = n$，且在$B$之外没有分歧点。

*唯一性。* 设$f'$是另一张这样的映射，令$X'_0 = X' \setminus f'^{-1}(B)$。$X_0$和$X'_0$在$y_0$上的纤维作用都为$\rho$，所以编号为$1$的点的稳定子群都为$H$。由@thm:covr-classification的第2部分，存在同胚$\varphi \colon X_0 \to X'_0$，满足$p' \circ \varphi = p$。局部地，$\varphi$是$p'$的一页的逆与$p$的复合，因此是全纯的。在$X$的新点处，取坐标图$t$：映射$\varphi$把穿孔圆盘$0 < |t| < r$映到$X'_0$中$D^\ast$的原像的一个分支上，该分支有坐标图$t'$。$t^k$和$t'^{k'}$都等于$w$，因此$k = k'$，因为两者都计算这个分支的页数。所以$t' \circ \varphi / t$在连通集上是连续的$k$次单位根，因而是常数，且$\varphi$通过$t \mapsto \zeta t$延拓。延拓后的映射的逆可由$\varphi^{-1}$同样构造。
:::

用置换来表述，该定理说：对$S_n$中每个满足$\sigma_1 \cdots \sigma_m = 1$且生成传递群的列表$\sigma_1, \dots, \sigma_m$，都存在$\mathbb{P}^1$的一个分歧覆盖，其局部单值化这些置换。由@prop:brc-monodromy-product的第1部分，它在$b_i$上的重数就是$\sigma_i$的循环长度，所以在构造曲面之前，其亏格就可由@eq:brc-riemann-hurwitz确定。给纤维重新编号，会使所有$\sigma_i$同时被同一个置换$\tau$共轭。因此，次数为$n$、分歧轨迹包含于$B$的分歧覆盖，在$\mathbb{P}^1$上同构的意义下，对应于乘积为$1$的传递列表，在同时共轭的意义下。这就是赫尔维茨形式的定理[@hurwitz1891a]。

::: example ex:brc-existence-torus (三页环面)
取$n = 3$，四个点$b_1, \dots, b_4$，以及$\sigma_1 = \sigma_2 = (1 \, 2)$、$\sigma_3 = (1 \, 2 \, 3)$、$\sigma_4 = (1 \, 3 \, 2)$。乘积为$1$，且$(1 \, 2)$与$(1 \, 2 \, 3)$生成$S_3$，它在传递地作用。循环类型给出$e = 2, 1$，在$b_1$和$b_2$处；以及$e = 3$，在$b_3$和$b_4$处。所以$2g - 2 = 3(-2) + 1 + 1 + 2 + 2 = 0$，定理给出一个环面及到$\mathbb{P}^1$的$3$次映射，分歧于这四个点。
:::

## 群作为单值化群

设$G$是有限群，元素$g_1, \dots, g_m$生成它，且满足$g_1 \cdots g_m = 1$。令$\pi$通过$x \cdot [\gamma_i] = x g_i$从右侧作用于$G$。这是传递的，因为$g_i$生成$G$。定理给出$f \colon X \to \mathbb{P}^1$的$|G|$次分歧覆盖，它在$y_0$上的纤维为$G$。右乘$g_i$的每个循环长度都是$g_i$的阶$m_i$，所以$b_i$上方的$|G| / m_i$个点中，每个的分歧指数都是$e = m_i$，且
$$ 2g - 2 = |G| \Big( -2 + \sum_{i=1}^{m} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-regular-genus}

$G$中每个点在$\pi$中的稳定子群相同，它就是作用的核。因此，对$h \in G$，@thm:covr-classification的第2部分取基点$1$和$h$，给出$X_0$在$\mathbb{P}^1 \setminus B$上的覆叠变换，它把$1$映到$h$。由@eq:covr-deck-commutes，它在纤维上是左乘$h$。如同证明的唯一性部分，这延拓为$X$的自同构，满足$f \circ h = f$。所以$G$通过自同构作用于$X$，并传递地置换$f$的每个纤维。

对阶为$168$、生成元阶分别为$2$、$3$、$7$且乘积为$1$的群，@eq:brc-regular-genus给出$2g - 2 = 168 (-2 + \frac{1}{2} + \frac{2}{3} + \frac{6}{7}) = 4$，所以$g = 3$。这样的群存在，第2.7节给出了它的曲面，即克莱因四次曲线。Go 包的测试用模$7$的$2 \times 2$矩阵构造$168$点置换，并用@alg:brc-genus检验这一计数。

该定理用拓扑方法构造$X$。每个紧黎曼面都是某个代数函数的曲面，这一点如同第2.5节所述，是该定理的代数形式，已在第8章证明。

::: check chk:brc-existence
1. 是否存在$\mathbb{P}^1$的分歧覆盖，其局部单值化为$(1 \, 2)$、$(1 \, 2)$、$(3 \, 4)$、$(3 \, 4)$？为什么存在或不存在？
2. 求局部单值化$(1 \, 2 \, 3 \, 4)$、$(1 \, 2 \, 3 \, 4)$、$(1 \, 2 \, 3 \, 4)$、$(1 \, 2 \, 3 \, 4)$对应的覆叠的亏格。
3. 将@eq:brc-regular-genus应用于阶为$n$、生成元为$c$的循环群，其中$g_1 = c$、$g_2 = c^{-1}$。得到什么曲面和映射？
:::
