---
title: 从数字到点
---

矩阵$D_{\lambda+1}$的元素是交点数。如果这样的数是$\pm 1$，怀特尼技巧可使点的个数等于$1$，然后两个柄即可相消。为此，柄之间的层次必须单连通。索引为$1$的柄需要不同的方法，因为环会穿过它们。

## 单连通的层次

::: lemma lem:hcob-levels (中间的柄使层次保持单连通) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
设$Y$是带紧致边界的$n$维流形，沿$\partial Y$的单连通分量$N$，将$\lambda$-柄$h$附着到$Y$上。设$2 \leq \lambda \leq n - 3$。设$N'$为新的边界分量，$B \subset N'$为带球。则$N' \setminus B$和$N'$都单连通。
:::

::: proof
设$S = \varphi(S^{\lambda-1} \times 0)$为附着球面。用@eq:hcob-new-boundary的嵌入$c$，该映射
$$ \varphi(u, \rho w) \mapsto c(\rho u, w) \qquad (0 < \rho < 1 + 2\beta , \ u \in S^{\lambda-1} , \ w \in S^{n-\lambda-1}) $$ {#eq:hcob-complements}
在$\rho \geq 1$时是恒等映射。因此它按恒等映射延拓为从$N \setminus S$到$N' \setminus B$的微分同胚。球面$S$在$N$中的余维数为$n - \lambda \geq 3$。所以由@prop:trnv-complement的第2部分，$N \setminus S$单连通，因而$N' \setminus B$也单连通。球面$B$在$N'$中的余维数为$\lambda \geq 2$。所以$N' \setminus B$在$N'$中稠密，$N'$也连通。由同一命题的第1部分，$\pi_1(N' \setminus B) \to \pi_1(N')$是满射。因此$N'$单连通。
:::

方程@eq:hcob-complements值得再看一眼。在两个球面之外，手术不改变任何东西。

## 第二个消去定理

::: theorem thm:hcob-second-cancellation (第二消去定理) {lean="none: Mathlib has no handle decompositions"}
设$W$是$n \geq 6$维紧致流形，且$\partial W = V \sqcup V'$，并设$V$单连通。取$W$相对于$V$的有序柄分解，不含索引为$0$和$1$的柄。设$2 \leq \lambda$和$\lambda + 1 \leq n - 3$，并设$h_\alpha$和$h_\beta$是索引为$\lambda$和$\lambda + 1$的柄，满足
$$ S_\beta \cdot B_\alpha = \pm 1 . $$ {#eq:hcob-number-one}
那么这一对相消：$W$相对于$V$有一个有序分解，比原来少一个$\lambda$-柄和一个$(\lambda+1)$-柄，其他各索引的柄数不变。
:::

::: proof
这两个球面位于$P = N_\lambda$中，该层次维度为$n - 1 \geq 5$。令$M = S_\beta$和$N = B_\alpha$，满足
$$ r = \dim S_\beta = \lambda \geq 2 , \qquad s = \dim B_\alpha = n - \lambda - 1 \geq 3 . $$ {#eq:hcob-second-dimensions}
可以假设它们横截。由于没有索引为$0$和$1$的柄，有$N_1 \cong V$。把索引为$2$到$\lambda$的柄依次附着，最后附着$h_\alpha$。由@lem:hcob-levels，所有层次都单连通，$P \setminus B_\alpha$也单连通。特别地，$P$可定向。所以@thm:hcob-whitney-trick的条件2成立。

由@cor:hcob-whitney-count，$P$有一个环境同痕$\Phi$，把$S_\beta$移到一个与$B_\alpha$恰好横截相交于一点的球面。把$(\lambda+1)$-柄的附着映射都与$\Phi_1$复合。它们的像仍互不相交，且由@prop:hndl-isotopy我们得到同一个流形。现在@cor:hcob-remove-pair消去这一对。
:::

$\lambda$的上界来自带球。当$\lambda = n - 3$时，带球是一个曲面，而附着球面的补集必须单连通。然后我们从另一侧看配边。

## 索引为 0 和 1 的柄

由@prop:hndl-one-zero-handle，连通且$V \neq \emptyset \neq V'$的$W$不需要索引为$0$和$n$的柄。1-柄$h$更难处理。要消去它，需要一个恰好一次经过$h$的2-柄，而这样的柄可能没有。所以我们引入一个：索引为$2$和$3$的标准对不花代价。它的2-柄挂在一个小的平凡圈上。如果这个圈能移动到一个经过$h$的圈，那么2-柄消去$h$，剩下3-柄，如@fig:hcob-trade所示。我们说$h$被*换成了*一个3-柄。

::: figure fig:hcob-trade {fig=g9-hcob-trade width=1.0}
贸易，在一个维度为$3$的图中。（a）一个1-柄$h$在$V$上，且一个圈$C$绕它一圈。（b）旁边是一个标准配对：一个2-柄$k$附着在一个小圈$C_0$上，以及一个3-柄$k'$。（c）圈$C_0$已移动到$C$。现在$h$和$k$相互抵消，留下$k'$。
:::

我们需要：两个同伦的圈也同痕。在维度$3$时这不成立，因为有结。

::: lemma lem:hcob-circles (同伦的圈同痕) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$P$是$m \geq 4$维无边流形，设$f_0, f_1 \colon S^1 \to P$是同伦的嵌入。则它们同痕。
:::

::: proof
*计划。* 我们用一族小运动推动同伦，并计算维数，如同@prop:trnv-discs的证明。三元组（点，点，时间）的维数为$3$，小于$m$。

设$P \subseteq \mathbb{R}^K$，并有收缩$\rho$，如@lem:trnv-retraction。由@thm:trnv-whitney-approximation，存在光滑同伦$f(z, t)$，它在$t \leq \varepsilon$时等于$f_0$，在$t \geq 1 - \varepsilon$时等于$f_1$。设$\chi(t)$光滑，在$(\frac\varepsilon2, 1 - \frac\varepsilon2)$上为正，在$0$处为0。对小$\mathbf{a}, \mathbf{b}, \mathbf{c} \in \mathbb{R}^K$，令
$$ F(z, t) = \rho\bigl( f(z, t) + \chi(t) A(z) \bigr) , \qquad A(z) = \mathbf{a} + \mathbf{b} \cos z + \mathbf{c} \sin z , $$ {#eq:hcob-circle-family}
以$z$为一个角度。考虑满足$\chi(t) > 0$的时刻。对于$z \neq z'$，两个向量$A(z)$和$A(z')$可以取任意两个值。因此，映射$(z, z', t, A) \mapsto (F(z, t), F(z', t))$在满足$z \neq z'$的点处是淹没（submersion）。由@prop:pou-parametric可知，对于几乎每个固定的$A$，它都与$P \times P$的对角线横截。对角线的余维数为$m > 3$，所以不存在这样的配对满足$F(z, t) = F(z', t)$。同样，$A(z)$和$A'(z)$可以取任意两个值。因此，对于几乎每个$A$，映入$TP$的映射$(z, t) \mapsto \partial F/\partial z$都与零截面横截，零截面的余维数为$m > 2$，且它永远不为$0$。选择一个对两者都适用的$A$。那么，对于每个$t$，$F(\cdot, t)$是圆的单射浸入。对于满足$\chi(t) = 0$的时刻，它是$f_0$或$f_1$。所以$F$是一个同痕（isotopy）。
:::

::: proposition prop:hcob-index-0-1 (低、高柄) {lean="none: Mathlib has no handle decompositions"}
设$W$是一个$n \geq 5$维流形，紧致且单连通，满足$\partial W = V \sqcup V'$，其中$V$和$V'$连通且非空。那么$W$相对于$V$有一个有序柄分解，其中所有指标都在$2$和$n - 2$之间。
:::

::: proof
*计划。* 首先去掉指标为$0$和$n$的柄。然后每个1-柄换成一个3-柄。把配边上下翻转，对指标为$n - 1$的柄同样处理。

*第一步：圆。* 由@prop:hndl-one-zero-handle可知，存在一个没有0-柄和$n$-柄的有序分解。设$h$是一个1-柄，其腰球$B \cong S^{n-2}$位于$N_1$中。我们要找$N_1$中一个嵌入的圆$C$，它与$B$恰好横截相交于一点，且不与2-柄的附着圆相交。

取曲线$x \mapsto c(x, w)$、$|x| \leq 1 + \beta$，其中@eq:hcob-new-boundary，且$\lambda = 1$。它们横穿$h$，与$B$相交一次，并终止于$V$。2-柄的附着圆投影到$S^{n-2}$中的测度为$0$的集合，因为$n - 2 \geq 3$（@thm:pou-sard）。所以可以选取$w$，使曲线不与这些投影相交。然后在$V$中用一条路径连接它的两个端点，这条路径避开所有1-柄的脚。脚是有限个互不相交的圆盘，去掉它们后$V$仍然连通，因为$\dim V \geq 2$。我们得到一条闭曲线，它在$h$上是光滑嵌入。正如@prop:trnv-discs证明后的注记所说，在$V$中对路径作一个小的同伦，整条曲线就成为一个不与附着圆相交的嵌入圆$C$。为此要用到$n - 1 \geq 3$以及这些圆的余维数$n - 2 > 1$。最后，把2-柄的附着映射做得足够细，使它们的像不与$C$相交。于是$C$也位于$N_2$中。

*第二步：圆在$N_2$中可缩。* 从上方看$W_{(2)}$。相对于$N_2$，它有一个分解，柄的指标为$n - 2$和$n - 1$，这些指标至少为$3$（@prop:hndl-dual）。由@lem:hndl-core可知，在同伦意义下，它是$N_2$再加上维数至少为$3$的胞腔。所以$N_2$连通，并且由@prop:svk-higher-cells得$\pi_1(N_2) \cong \pi_1(W_{(2)})$。又$W$在同伦意义下是$W_{(2)}$再加上维数至少为$3$的胞腔。所以$\pi_1(W_{(2)}) \cong \pi_1(W) = 1$。因此$N_2$单连通。

*第三步：交换。* 由@prop:hndl-standard-pair可知，我们可以在$W_{(2)}$上附加一个2-柄$k$和一个3-柄$k'$，而不改变$W_{(2)}$，并且相差一个在$V$附近恒同的微分同胚。$k$的附着圆$C_0$在$N_2$中同伦于$C$。由@lem:hcob-circles知，它同痕于$C$。所以经过同痕后，$k$的附着球就是$C$。把$k$的附着映射变得很细。那么它的像不碰2-柄，并且$k$附着在$W_{(1)}$上，与原来的2-柄同时附着。

先附加$k$。它的附着球$C$与$h$的腰球恰好横截相交于一点。由@thm:hcob-first-cancellation可知，这两个柄都被消去。其余柄用新的映射附加：先2-柄，再$k'$，再指标为$3$的原柄，等等。由@thm:hndl-rearrangement可以给它们重新排序。所以
$$ c_1 \to c_1 - 1 , \qquad c_2 \to c_2 , \qquad c_3 \to c_3 + 1 . $$ {#eq:hcob-trade-numbers}
经过$c_1$次交换后，没有1-柄。

*第四步：从上方看。* 把分解上下翻转。它相对于$V'$的指标为$1$的柄，就是原来相对于$n - 1$的指标为【n-1】的旧柄，并且没有指标为$0$和$n$的柄。第一步到第三步把这些柄换成相对于$V'$指标为$3$的柄，即相对于$V$指标为$n - 3$的柄。因为$n - 3 \geq 2$，不会出现指标为$1$或$0$的新柄。
:::

假设$\pi_1(W) = 1$仅在第2步中出现。它使$C$可收缩，而链复形无法察觉这一点。

::: pitfall pit:hcob-framing-of-trade (无需担心排版问题)
2-柄$k$带着一些纽结结构来到$C$，我们不知道是哪一个。在维度$4$中，这样的纽结结构是一个整数，它决定了流形本身。对于消去过程来说，这并不重要：@thm:hcob-first-cancellation对此没有任何限制。纽结结构出现在$k'$的连接球上，经过交换后，这个连接球可能看起来很复杂。
:::

::: check chk:hcob-second
1. 设$n = 6$。对哪些$\lambda$，@thm:hcob-second-cancellation适用？
2. @lem:hcob-levels的哪一部分对$\lambda = n - 2$不成立？用$n = 4$举个例子。
3. 在维度$n = 4$中，证明@prop:hcob-index-0-1的两步失败了。是哪两步？
4. 一次交换中，各柄的个数如何变化？$\sum (-1)^\lambda c_\lambda$会怎样？
:::
