---
title: 每个流形都可以成为欧几里得空间中的闭集。
---

G4 把每个紧致的$n$维流形嵌入$\mathbb{R}^{2n+1}$（@thm:pou-whitney）。但非紧的流形可能再次靠近自身。

::: example ex:msrd-closed-curves (三条曲线)
1. 映射$t \mapsto (t, \sin t)$是$\mathbb{R}$在平面上的嵌入，其像为闭集。
2. 螺旋线$t \mapsto (e^t\cos t, e^t\sin t)$是单射浸入。当$t \to -\infty$时，它趋于原点，所以像集不是闭集。该映射不是恰当映射：闭单位圆盘的原像是$(-\infty, 0]$。
3. 再加上一个坐标，螺旋线就变成$t \mapsto (e^t\cos t, e^t\sin t, t)$。这个映射是恰当的，它的像在$\mathbb{R}^3$中是闭集。
:::

恰当的单射浸入是像为闭集的嵌入（@thm:sie-proper-embedding）。如果目标空间是欧几里得空间，我们称它为**闭 Whitney 嵌入**。第三条曲线展示了怎样让映射变得恰当：我们添加一个穷竭函数作为坐标，然后再通过投影降低维数。

## 投影

对单位向量$a \in S^{N-1}$，设$\pi_a(x) = x - (x \cdot a)a$为$\mathbb{R}^N$到超平面$a^\perp \cong \mathbb{R}^{N-1}$上的投影。“几乎每个方向”是指所有不在$S^{N-1}$中某个零测集内的$a$。

::: lemma lem:msrd-projection (沿几乎每个方向的投影) {lean="none: Mathlib has the embedding of a compact manifold in some Euclidean space, and no projection to a lower dimension"}
设$M$为一个光滑$n$维流形，$F \colon M \to \mathbb{R}^N$为一个浸入。

1. 如果$N \geq 2n + 1$，那么对几乎每个方向$a$，映射$\pi_a \circ F$都是浸入。
2. 如果$N \geq 2n + 2$，且$F$是单射，那么对几乎每个方向$a$，映射$\pi_a \circ F$都是单射浸入。
3. 设$F$是恰当映射，并假设$F(M)$的所有点到直线$\mathbb{R}e$的距离都不超过$R$，其中$|e| = 1$。如果$a \neq \pm e$，那么$\pi_a \circ F$是恰当的，并且它像中的点到由$\pi_a(e)$张成的直线的距离都不超过$R$。
:::

::: proof
1. 当$n = 0$时，每个映射都是浸入。设$n \geq 1$。切丛$TM$上的光滑函数$|dF(v)|^2$有正则值$1$，因为它在过$v$的射线上的导数为$2$。所以满足$|dF(v)| = 1$的向量构成一个$2n - 1$维流形$T^1$（@thm:tgt-tangent-bundle，@thm:sie-regular-level-set）。$\pi_a$的核是$\mathbb{R}a$。因此，只要$a$不在映射$T^1 \to S^{N-1}$的像中，$\pi_a \circ F$就是浸入，其中$v \mapsto dF(v)$。因为$2n - 1 < N - 1$，这个像的测度为零（@prop:pou-mini-sard）。
2. 如果$a$不在下面这个映射的像中，则映射$\pi_a \circ F$是单射：
$$ \{ (p, q) \in M \times M : p \neq q \} \to S^{N-1} , \qquad (p, q) \mapsto \frac{F(p) - F(q)}{|F(p) - F(q)|} . $$ {#eq:msrd-secants}
定义域的维数为$2n < N - 1$。所以该像的测度为零。
3. 将$F(p) = s(p)e + w(p)$写成$w(p) \perp e$，其中$|w(p)| \leq R$。那么$\pi_a(F(p)) = s(p)\pi_a(e) + \pi_a(w(p))$，而投影不会增加长度。这就得到了关于距离的结论。它还给出$|\pi_a(F(p))| \geq |s(p)| \, |\pi_a(e)| - R$，其中$|\pi_a(e)| > 0$，因为$a \neq \pm e$。所以，在$\pi_a \circ F$下紧集的原像是闭集，并且$s$在这个原像上有界。于是$F$在这个原像上也有界。由于$F$是恰当映射，该原像是紧致的。
:::

@fig:msrd-projection展示了$\mathbb{R}^3$中结的方向。这里$n = 1$和$N = 3$，因此适用第1部分，而不适用第2部分。割线填充了球面的一个区域。

::: figure fig:msrd-projection {fig=g9-msrd-projection width=0.95}
(a) 空间中的纽结。(b) 方向球面的前半部分。曲线是切线的方向，点是割线的方向。沿前者投影不是浸入，沿后者投影会出现二重点。
:::

## 定理

::: theorem thm:msrd-whitney (Whitney 嵌入定理）{lean=“无：Mathlib 只有紧致流形嵌入某个欧氏空间的结果（exists_embedding_euclidean_of_compact)"}
设$M$为一个光滑的$n$维流形，无论是否紧致。则存在一个光滑嵌入$M$到$\mathbb{R}^{2n+1}$中，其像为闭集，以及一个光滑浸入$M$到$\mathbb{R}^{2n}$中。
:::

::: proof
我们把$M$切成紧致层，并嵌入每一层。偶数层和奇数层分别获得各自的坐标，再把一个耗尽函数作为一个额外的坐标。最后我们进行投影。

设 $M \neq \varnothing$，并设 $\rho \colon M \to [1, \infty)$ 为一个光滑的耗尽函数（@prop:pou-exhaustion）。对 $j = 1, 2, \dots$，层 $L_j = \rho^{-1}([j, j+1])$ 是紧致的，且这些层覆盖 $M$。设 $W_j$ 为满足 $j - \frac13 < \rho < j + \frac43$ 的点构成的开集。

*一层。* 取有限多个坐标图 $(U_i, \varphi_i)$ 和开集 $O_i$，满足 $\bar{O}_i \subseteq U_i$，使得集合 $O_i$ 覆盖 $L_j$。令 $\beta_i$ 是一个截断函数，它在 $\bar{O}_i$ 上等于 $1$，且支撑在 $U_i$ 内。如同 @eq:pou-compact-embedding，令 $F_j \colon M \to \mathbb{R}^{N_j}$ 为对所有 $i$ 具有分量 $\beta_i\varphi_i$ 和 $\beta_i$ 的映射。令 $V_j \supseteq L_j$ 为集合 $O_i$ 的并。则 $F_j$ 是 $V_j$ 上的单射浸入。证明：取 $p, q \in V_j$，满足 $F_j(p) = F_j(q)$ 和 $p \in O_i$。则 $\beta_i(q) = \beta_i(p) = 1$，所以 $q \in U_i$ 且 $\varphi_i(q) = \varphi_i(p)$。故 $q = p$。在 $p$ 附近，分量 $\beta_i\varphi_i$ 是 $\varphi_i$，所以 $dF_j$ 在 $p$ 处是单射。

若$N_j \geq 2n + 2$，我们对流形$V_j$应用@lem:msrd-projection的第2部分。重复此过程直到目标为$\mathbb{R}^{2n+1}$。若$N_j < 2n + 1$，则添加坐标$0$。在两种情况下，我们都得到一个光滑映射$G_j \colon M \to \mathbb{R}^{2n+1}$，该映射在$V_j$上是单射浸入。

*所有层。* 设 $\chi_j$ 是一个截断函数，它在 $\rho^{-1}([j - \frac16, j + \frac76])$ 上等于 $1$，且支撑在 $W_j$（@prop:pou-cutoff）。该支撑是紧致的。因此可将 $G_j$ 乘以一个正常数，使得 $|\chi_j G_j| \leq 1$。两个集合 $W_i$ 和 $W_j$ 在 $|i - j| \geq 2$ 时不相交。因此这些和
$$ F = \Bigl( \sum_{j \text{ even}} \chi_j G_j , \ \sum_{j \text{ odd}} \chi_j G_j , \ \rho \Bigr) \colon M \to \mathbb{R}^{2n+1} \times \mathbb{R}^{2n+1} \times \mathbb{R} $$ {#eq:msrd-layers}
在每一点处至多有一个项不是$0$。在每个点附近$\rho$有界，因此只有有限项在此处有效，且$F$是光滑的。

$F$是单射浸入。设$F(p) = F(q)$。则$\rho(p) = \rho(q)$位于某个$[j, j+1]$中，因此$p, q \in L_j$。在$L_j$上，有$\chi_j = 1$。具有相同奇偶性的其他项在$W_j \supseteq L_j$上为$0$。因此两个和式中的一个在$L_j$上为$G_j$。故得$G_j(p) = G_j(q)$和$p = q$。函数$\chi_j$在$L_j$附近也是$1$。因此同一和式在$p$附近为$G_j$，且$dF_p$是单射的。

*$F$ 是恰当的。* 目标空间中的一个紧集包含在最后一个坐标不超过某个 $R$ 的集合中。它的原像是紧集 $\rho \leq R$ 的闭子集。

降到$2n + 1$。$F$的前两部分范数至多为$1$。因此$F(M)$始终距离最后一个坐标轴不超过$2$。目标维度为$N \geq 2n + 2$，几乎每一个方向$a$都满足@lem:msrd-projection的三个部分，因为两点$\pm e$在$S^{N-1}$中测度为零。新映射仍是适当的单射浸入，其像接近一条直线。我们在$\mathbb{R}^{2n+1}$处停止。由@thm:sie-proper-embedding可知，最后的映射是嵌入，且像为闭集。再进行一次投影，由第1部分可知，得到一个位于$\mathbb{R}^{2n}$中的浸入。
:::

证明包含$n = 0$以及具有无穷多个分支的流形。若没有条件$a \neq \pm e$，第三个性质可能会丧失：$\mathbb{R}^3$中的最后一个轴是恰当映射$t \mapsto (0, 0, t)$的像，其沿自身方向的投影为一个点。@ex:msrd-closed-curves中的第三条曲线并不靠近该轴，但它也失去了同样的性质：其沿最后一个轴的投影是螺旋线，而该螺旋线不是恰当的。

第二章利用该定理将连续映射替换为光滑映射。数值$2n + 1$并非最优。怀特尼证明了每一个光滑$n$维流形在$n \geq 1$中可嵌入$\mathbb{R}^{2n}$[@whitney1944]。为此，他消除了浸入中的重合点，第9.4节证明了这一步骤的关键技巧。

::: check chk:msrd-whitney
1. 兰兰证明：光滑嵌入 $F \colon M \to \mathbb{R}^N$ 的像为闭集当且仅当 $F$ 是恰当的。
2. 从$\mathbb{R}^2$中的包含关系以及一个耗尽函数出发，你能得到$\mathbb{R}^3$中开单位圆盘的哪一个闭嵌入？
3. 为什么两组层就足够了？若只有一组层会怎样？
4. 在证明 @thm:msrd-whitney 时，哪里用到了 $M$ 是第二可数的这一条件？
:::
