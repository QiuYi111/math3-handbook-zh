---
title: 管子
---

本节中$M$是无边界流形，$S \subseteq M$是无边界、余维数为$k$的闭子集子流形。两者都不必是紧的。由@thm:msrd-whitney，可取$M$是某个$\mathbb{R}^K$的闭子集。于是$\nu_S$是法丛@eq:trnv-normal，其纤维上$\mathbb{R}^K$的长度为$|v|$，并把$z \in S$与$(z, \mathbf{0})$等同。

$S$在$M$中的一个*管子*，是从整个丛$\nu_S$到$M$的一个开子集上的微分同胚$e$，满足对所有$z \in S$都有$e(z, \mathbf{0}) = z$。它的像是$S$的管状邻域。对$c > 0$，半径为$c$的*闭管子*是$\overline{D}_c\nu_S = \{ (z, v) \in \nu_S : |v| \leq c \}$的像。@fig:tubn-tube画出了曲面中一条曲线的管子。

::: figure fig:tubn-tube {fig=g9-tubn-tube width=0.95}
曲面中一条曲线的管子。(a) 曲线$S$上的丛$\nu_S$，连同它的纤维。(b) 曲面$M$及其纤维的像，即$1$维法圆盘。它们互不相交，每个都与$S$交于一点。
:::

## 定理

@lem:trnv-compact-tube对紧的$S$给出这样的邻域，它是长度小于某个常数$c$的向量的像。下一个定理不要求紧性，它用到整个丛。一般来说半径不能取常数：@fig:trnv-retraction中的曲线有两部分在无穷远处靠拢。

::: theorem thm:tubn-tubular (管状邻域) {lean="none: Mathlib has no tubular neighbourhoods"}
设$S$是$M$的闭子集子流形，两者都无边界，设$W \subseteq M$是开集且$S \subseteq W$。存在$S$的一个管子$e \colon \nu_S \to M$，满足$e(\nu_S) \subseteq W$且具有以下性质。

1. 对$(z, v) \in \nu_S$，映射$t \mapsto e(z, tv)$在$t = 0$处的导数是$v$。
2. 对每个$c > 0$，闭管子$e(\overline{D}_c\nu_S)$都是$M$的闭子集。
:::

::: proof
*第1步：零截面附近的映射。* 设$\rho \colon U \to M$是@lem:trnv-retraction到$M \subseteq \mathbb{R}^K$的收缩。集合$P = \{ (z, v) \in \nu_S : z + v \in U \}$是开集，且包含零截面。在$P$上令$E(z, v) = \rho(z + v)$。如同@lem:trnv-compact-tube的证明中一样，$dE$在$(z, \mathbf{0})$处对$T_zS$切入向量和法向量都是恒等映射，所以它是同构。

*第2步：每点一个半径。* 对$z \in S$和$c > 0$，令$V_c(z)$为满足$|z' - z| < c$和$|v'| < c$的$(z', v') \in \nu_S$构成的集合。当$c$很小时，这个集合包含在$P$中，且$E$把它微分同胚地映到一个开集上。令$R(z)$为所有这样的$c \leq 1$的上确界。如同@lem:trnv-retraction的证明中一样，$E$在$V_{R(z)}(z)$上也是微分同胚，且$|R(z) - R(z')| \leq |z - z'|$。所以$R$连续。

*第3步：零截面附近是单射。* 令$D$为满足$|v| < R(z)$、$E(z, v) \in W$和$|E(z, v) - z| < R(z)/2$的$(z, v) \in \nu_S$构成的集合。集合$D$是开集，且包含零截面。设$E(z, v) = E(z', v')$，两对都在$D$中，且$R(z') \leq R(z)$。则$|z - z'| \leq |z - E(z, v)| + |E(z', v') - z'| < R(z)$，且$|v'| < R(z') \leq R(z)$。所以两对都在$V_{R(z)}(z)$中，而$E$在其中是单射，因此两对相等。于是$E$把$D$微分同胚地映到$W$的一个开子集上。

*第4步：整个丛。* 每个$z_0 \in S$在$S$中有一个邻域和一个数$c > 0$，使得对该邻域中的$z$和$|v| \leq c$，有$(z, v) \in D$。所以@lem:trnv-small-function给出一个光滑映射$\varepsilon \colon S \to (0, \infty)$，满足当$|v| < \varepsilon(z)$时有$(z, v) \in D$。映射
$$ \lambda(z, v) = \Bigl( z, \ \frac{v}{\sqrt{1 + |v|^2 / \varepsilon(z)^2}} \Bigr) $$ {#eq:tubn-shrink}
把$\nu_S$微分同胚地映到满足$|v| < \varepsilon(z)$的向量组成的集合上。它的逆是$(z, w) \mapsto (z, w / \sqrt{1 - |w|^2/\varepsilon(z)^2})$。$t \mapsto \lambda(z, tv)$在$0$处的导数是$v$。所以$e = E \circ \lambda$是一个管子，且具有性质1，因为$dE$在$(z, \mathbf{0})$处的法向量上是恒等映射。

*性质2.* 设 $e(z_j, v_j) \to p \in M$ 满足 $|v_j| \leq c$。由 $D$ 的定义可知有 $|e(z_j, v_j) - z_j| < 1$，因此点 $z_j$ 始终位于 $S$ 的有界部分内。由于 $S$ 在 $\mathbb{R}^K$ 中是闭集，故 $(z_j, v_j)$ 的某个子列收敛于某点 $(z, v) \in \overline{D}_c\nu_S$，且 $p = e(z, v)$。
:::

第1步到第4步都没有用到$S$是闭的。所以每个嵌入子流形都有管子。性质2需要这个假设。

若$k = 0$，则$S$是$M$的若干连通分支之并，且$\nu_S = S$。若$\dim S = 0$，则$S$是由孤立点组成的闭集，管子是围绕这些点的不相交的$\mathbb{R}^n$之并。

## 等值集

何时$S$是水平集？法向丛决定了这一点。

::: proposition prop:tubn-framed (水平集具有平凡的法向丛) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$M$为无边界流形，$S \subseteq M$为无边界紧子流形，余维为$k \geq 1$。下列陈述等价。

1. 法丛$\nu_S$是平凡的。
2. 存在开集$W \supseteq S$和定义在$W$上的$k$个光滑函数$g_1, \dots, g_k$，它们的公共零点集就是$S$，且在$S$的每一点处，它们的微分线性无关。
3. 存在一个光滑映射 $f \colon M \to S^k$，其具有一个正则值 $c$，使得 $S = f^{-1}(c)$。
:::

::: proof
*3 推出 2。*在$c$附近取$S^k$的一个坐标图，它把$c$映到$\mathbf{0}$，再与$f$复合。

*2 推出 1。*设$g = (g_1, \dots, g_k)$。对$z \in S$，映射$dg_z \colon T_zM \to \mathbb{R}^k$是满射，由@thm:sie-regular-level-set知其核为$T_zS$。因此$dg_z$把法空间同构地映到$\mathbb{R}^k$上。由@lem:vbd-fibrewise-iso可知，$(z, v) \mapsto (z, dg_z(v))$是从$\nu_S$到$S \times \mathbb{R}^k$的同构。

*1 推出 3。*设$e$为$S$的一个管状邻域，并设$\tau \colon \nu_S \to S \times \mathbb{R}^k$是丛的同构。设$W = e(\nu_S)$，并令$g \colon W \to \mathbb{R}^k$先取$e^{-1}$，再取$\tau$，然后投影到$\mathbb{R}^k$。这是一个淹没，满足$g^{-1}(\mathbf{0}) = S$。集合$C = \{ p \in W : |g(p)| \leq 1 \}$是$S \times \{ |\mathbf{x}| \leq 1 \}$在连续映射下的像，所以是紧的，并且在$M$中是闭的。

现在把$\mathbb{R}^k$绕球面“裹”起来，使得所有满足$|\mathbf{x}| \geq 1$的点都映到北极点$N$。设$\sigma \colon S^k \setminus \{N\} \to \mathbb{R}^k$为球极投影坐标图，设$h$为@lem:pou-step中的过渡步：当$t \leq 0$时取$0$，当$t \geq 1$时取$1$。令
$$ q(\mathbf{x}) = \sigma^{-1}\Bigl( \frac{\mathbf{x}}{h(2 - 2|\mathbf{x}|^2)} \Bigr) \text{ for } |\mathbf{x}| < 1 , \qquad q(\mathbf{x}) = N \text{ for } |\mathbf{x}| \geq 1 . $$ {#eq:tubn-collapse}
在$N$附近的坐标图$\mathbf{y} \mapsto \mathbf{y}/|\mathbf{y}|^2$中，对一切$\mathbf{x} \neq \mathbf{0}$，这个映射是$\mathbf{x} \mapsto h(2 - 2|\mathbf{x}|^2) \, \mathbf{x} / |\mathbf{x}|^2$。所以$q$是光滑的，包括在$|\mathbf{x}| = 1$上的点也是如此。对$|\mathbf{x}|^2 \leq \tfrac12$，它等于$\sigma^{-1}$，并且$\mathbf{0}$是唯一映到$c = \sigma^{-1}(\mathbf{0})$的点。在$W$上令$f = q \circ g$，在$M \setminus C$上令$f = N$。这两个规则在$W \setminus C$上一致，两个集合都是开集，并且覆盖$M$。所以$f$是光滑的。在$S$附近，它是淹没$\sigma^{-1} \circ g$，所以$c$是正则值，且$f^{-1}(c) = S$。
:::

空集也满足这三个性质：常值映射$f$有正则值，但它没有原像。

陈述 2 中的函数只存在于$S$附近，而这是必要的。点$p \in S^2$是恒等映射$S^2 \to S^2$的水平集。它不是某个光滑映射$f \colon S^2 \to \mathbb{R}^2$的正则水平集。$f^{-1}(c)$的点数模$2$对所有正则值$c$都相同（@thm:pou-mod2-degree）。对于紧集$f(S^2)$之外的值，这个数是$0$；对于单点水平集，这个数是$1$。

::: example ex:tubn-cp2-line (复射影平面上的一条直线)
设$L \cong S^2$为$\mathbb{C}P^2$中的一条复直线。由@ex:oint-projective-plane知，$L \cdot L = 1$。丛$\nu_L$的一个小局部复本就是$L$的一个邻域，因此$\nu_L$的欧拉数为$1$，符号取决于定向。平凡丛有处处非零的截面，其欧拉数为$0$。所以$\nu_L$不是平凡的。由@prop:tubn-framed知，这条直线不是任何映射$\mathbb{C}P^2 \to S^2$的正则水平集；也不存在$L$附近的两个光滑函数，它们有独立的微分，并且公共零点集为$L$。

在$S^2 \times S^2$中，球面$S^2 \times \{b\}$是第二投影下$b$的原像。所以它的法丛是平凡的。球面$L$和$S^2 \times \{b\}$微分同胚，但它们的邻域并不相同：$L$的两个副本若在$L$附近，就会相交，而$S^2 \times \{b\}$的两个副本不一定相交。
:::

::: check chk:tubn-tubes
1. @thm:tubn-tubular的证明在哪里用到了条件$|E(z, v) - z| < R(z)/2$？为什么只对$|v|$的一个界还不够？
2. 设$S = \{ (x, 0) : 0 < x < 1 \} \subset \mathbb{R}^2$。它不是闭集。找出$S$的一个管状邻域，使其闭管状邻域在$\mathbb{R}^2$中不是闭集。
3. 哪个映射$f \colon S^1 \times S^1 \to S^1$以圆$S^1 \times \{1\}$为正则水平集？
4. 莫比乌斯带中间的那个圆，是否是带上某个光滑函数的零点集，且该函数沿此圆的导数处处不为零？
:::
