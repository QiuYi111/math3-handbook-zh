---
title: 定理
---

::: theorem thm:unfm-uniformization (单值化定理) {lean="none: Mathlib has no uniformization theorem and does not make the Riemann sphere a complex manifold"}
每一个单连通的黎曼面$X$都双全纯同构于$\mathbb{P}^1$、$\mathbb{C}$或$\mathbb{D}$中的恰好一个。它双全纯同构于$\mathbb{P}^1$当且仅当它是紧致的，双全纯同构于$\mathbb{D}$当且仅当它具有格林函数。
:::

我们称@thm:unfm-uniformization为**单值化定理**。其证明构成本节的其余部分。由@thm:unfm-green可知有两种情形：$X$具有格林函数，或$X$具有很小的截断值。

## 具有格林函数的曲面

设$X$单连通，且对所有$p \in X$都有格林函数$G_p$。此情形的证明见步骤1至步骤3。

*步骤1：由势函数造映射。* 我们寻找一个全纯函数$f_p \colon X \to \mathbb{D}$，满足
$$ |f_p| = e^{- G_p} \ \text{ on } X \setminus \{ p \} , \qquad f_p(p) = 0 . $$ {#eq:unfm-green-map}
自然的公式是$e^{- (G_p + i G_p^*)}$，其中$G_p^*$是共轭调和函数。但$X \setminus \{ p \}$不是单连通的，且$G_p^*$只在相差$2 \pi$的整数倍的意义下存在。因此我们先在小圆盘上求解，再把解拼接起来。

设$U \subset X$为一个坐标圆盘。若$p \notin U$，则$G_p$在$U$（@thm:harm-conjugate-exists）上有共轭函数$G_p^*$，且$F = e^{- (G_p + i G_p^*)}$在$U$上全纯，具有$|F| = e^{- G_p}$。若$p$是$U$在坐标图$z$中的中心，则$k = G_p + \log |z|$在$U$上调和，有共轭函数$k^*$，且$F = z \, e^{- (k + i k^*)}$的模为$|z| e^{-k} = e^{- G_p}$，并在$p$处有单零点。连通开集上两个解$F_1$和$F_2$的商的模为$1$，由开映射定理知它为常数。因此$U$上的所有解都是函数$c F$，其中$|c| = 1$。

设$E$为所有对$(x, [F])$组成的集合，其中$x \in X$，而$[F]$是解$F$在$x$附近于$x$处的芽。对开集$V$上的解$F$，将满足$x \in V$的对$(x, [F])$组成的集合作为$E$的开集。在上述坐标圆盘$U$上，$E$是由满足$|c| = 1$的函数$c F$给出的各叶的不交并。因此$E \to X$是覆叠映射（@def:covr-covering）。由于$X$单连通，恒等映射$X \to X$有一个提升$X \to E$（@cor:covr-simply-connected-lift）。提升在每点$x$选取一个芽，而在每点附近这些芽属于同一个解。设$f_p(x)$为这个芽在$x$处的值。则$f_p$全纯且满足@eq:unfm-green-map。由于$G_p > 0$，其值在$\mathbb{D}$中。它唯一的零点是$p$，且该零点是单零点。

@fig:unfm-green-map给出了平面区域情形的示意图。

::: figure fig:unfm-green-map {fig=g6-unfm-green-map width=0.95}
映射$f_p = e^{- (G_p + i G_p^*)}$的示意图。(a) 一个单连通区域，其极点为$p = 0$。实线闭曲线是$G_p$的等值线，虚线曲线是$G_p^*$的等值线。(b) 它们在$\mathbb{D}$中的像是以$0$为圆心的圆周和射线。
:::

*步骤2：该映射是单射。* 设$q \neq p$且$a = f_p(q)$。则$a \neq 0$。令
$$ \varphi(w) = \frac{w - a}{1 - \bar{a} w} , \qquad F = \varphi \circ f_p \colon X \to \mathbb{D} , \qquad h = - \log |F| . $$
设$Z$为$F$的零点集。它包含$q$，其点是孤立的，且$h$在$X \setminus Z$上为正且调和。我们必须证明$Z = \{ q \}$。这一点目前还不知道，$q$处的零点是单重的这一点也不知道。

先证明$G_q \leq h$。设$v \in \mathcal{F}_q$，记号同@thm:unfm-green，并设$\varepsilon > 0$。若$F$在$q$处有$m \geq 1$阶零点，且$z$是坐标图，满足$z(q) = 0$，则$h = - m \log |z| + O(1)$，且在$q$附近有$v \leq - \log |z| + O(1)$。因此在$q$处有$v - (1 + \varepsilon) h \to - \infty$。在$Z$的其他点处，函数$v$连续且$h \to \infty$。在某个紧集外$v = 0$且$h > 0$。因此，对穷竭的充分大集合$\Omega$，在$\Omega \setminus Z$上由比较原理得$v \leq (1 + \varepsilon) h$。令$\varepsilon \to 0$，并对$v$取上确界。由此在$X \setminus Z$上得$G_q \leq h$。

在$p$处有$F(p) = \varphi(0) = - a$。所以$p \notin Z$，并且
$$ G_q(p) \leq h(p) = - \log |a| = - \log |f_p(q)| = G_p(q) . $$ {#eq:unfm-green-symmetry}
这里$p$和$q$是任意两点。交换它们：$G_p(q) \leq G_q(p)$。因此@eq:unfm-green-symmetry中存在相等关系。函数$h - G_q \geq 0$在连通集$X \setminus Z$上是调和的，并且在$p$处取值为$0$。由@prop:unfm-maximum可知它是$0$，所以$h = G_q$在$X \setminus Z$上成立。但$h$在$Z$的每一点都趋于$\infty$，而$G_q$在$X \setminus \{ q \}$上是有限且连续的。因此$Z = \{ q \}$。

也就是说，$f_p(x) = f_p(q)$只对$x = q$成立。这对每个$q \neq p$都成立，而$f_p(x) = 0$只对$x = p$成立。所以$f_p$是单射。

*步骤3：像。* 映射$f_p$是开映射（@thm:rsurf-open-mapping），且是单射。由@thm:rsurf-local-normal-form知其逆全纯，所以$X$与区域$f_p(X) \subseteq \mathbb{D}$双全纯等价。该区域单连通且不等于$\mathbb{C}$。由@thm:rmt-riemann-mapping知它与$\mathbb{D}$双全纯等价。

## 没有格林函数的曲面

现在电偶极子取代了点电荷。

::: proposition prop:unfm-dipole (偶极函数) {lean="none: the proof uses the method of Perron and differentials with given singularities, which Mathlib does not have"}
设$X$为单连通的黎曼面，$p \in X$，且$z$为坐标图，满足$z(p) = 0$。
1. $X$上存在亚纯函数$f_p$，其唯一极点是$p$，使得$f_p - \frac{1}{z}$在$p$附近全纯，且$df_p$在$p$的每个邻域外范数有限。
2. 若$X$的截断值很小，则$f_p$在$p$的每个邻域外有界。
:::

::: proof
1. 由@thm:hodg-singularities（$n = 1$），存在$X \setminus \{ p \}$上的全纯微分$\sigma$，使得$\sigma - d(\frac{1}{z})$在$p$附近全纯。它有形式$\sigma = \frac{1}{2} (\tau + i \star \tau)$，其中$\tau$在$p$的每个邻域外范数有限，且$\star$保持范数。因此$\sigma$在那里范数也有限。设$\chi$为坐标图中紧支撑的光滑函数，且在$p$附近$\chi = 1$。则$\sigma - d(\frac{\chi}{z})$可延拓为$X$上的光滑闭形式。由于$X$单连通，此形式为$dS$，其中$S$是光滑函数（@thm:sdf-period-map）。令$f_p = S + \frac{\chi}{z}$。则$df_p = \sigma$，所以$f_p$在$p$之外全纯。在$p$附近，函数$f_p - \frac{1}{z} = S$有全纯微分$dS$，所以它是全纯的。
2. 设$D = \{ |z| \leq r \}$为一个闭合坐标盘，设$u$为$\pm \operatorname{Re} f_p$或$\pm \operatorname{Im} f_p$之一。设$M$为$u$在$\partial D$和$\delta > 0$上的最大值。我们证明$u \leq M + \delta$在$X \setminus D$上成立。取一个有界光滑函数$\gamma \colon \mathbb{R} \to \mathbb{R}$，使得$\gamma(t) = 0$在$t \leq M + \delta$上成立，且$\gamma'(t) > 0$在$t > M + \delta$上成立。设$K$为紧集，设$\varepsilon > 0$，并设$\chi$为一个小的截断函数：它具有紧支集且取值于$[0, 1]$，在$1$上为$K \cup D$，且满足$\| d\chi \| < \varepsilon$。在$\partial D$附近有$\gamma(u) = 0$。因此，形式$\chi \, \gamma(u) \star du$在$X \setminus D$上定义，并通过$0$延拓后，在$X$上是光滑且具有紧支集的。由斯托克斯定理及$d \star du = 0$，
$$ \int_{X \setminus D} \chi \, \gamma'(u) \, du \wedge \star du = - \int_{X \setminus D} \gamma(u) \, d\chi \wedge \star du \leq \varepsilon \, \sup \gamma \cdot \| du \|_{X \setminus D} . $$ {#eq:unfm-dipole-bound}
由第1部分可知，最后一个范数是有限的。设$\varepsilon \to 0$。函数$\gamma'(u) \, du \wedge \star du$在$K \setminus D$上的积分等于$0$，对每个紧集$K$成立。因此$du = 0$在开集$\{ u > M + \delta \} \setminus D$上成立。若该集合非空，则$f_p$将在其某一点附近为常数，且由@prop:rsurf-identity知其为常数。但$f_p$存在极点。所以$u \leq M + \delta$在$X \setminus D$上成立，对每个$\delta > 0$而言。四种$u$的选择得证。
:::

有限的能量与较小的截断值替代了$f_p$可能很大的边界情况。现在设$X$为单连通且具有小截断值。第4步和第5步处理这种情况，第6步完成定理的证明。

第4步：偶极函数是单射的。设$p \neq q$为$X$中的点，取如@prop:unfm-dipole所示的函数$f_p$和$f_q$。定义$a = f_p(q)$和$b = f_q(p)$，并
$$ P = (f_p - a)(f_q - b) . $$ {#eq:unfm-dipole-product}
在$p$处，第一个因子有一个单极点，第二个因子有一个零点。在$q$处，情况正好相反。因此，$P$在$X$上是全纯的。在$\{ p, q \}$邻域外，两个因子都有界，在$\{ p, q \}$的一个紧邻域内，连续函数$P$是有界的。所以$P$是一个有界的全纯函数，由@lem:unfm-liouville知它是一个常数$C$。两个因子都不是恒为$0$，所以$C \neq 0$。对于$x \neq p, q$，数$f_q(x) - b$是有限的，因此$f_p(x) - a$不是$0$。此外，$f_p(p) = \infty$。所以$f_p$仅在$q$处取值$f_p(q)$。这对每一个$q \neq p$都成立，因此$f_p \colon X \to \mathbb{P}^1$是单射的。

*第5步：像。* 同第3步，$X$与开连通集$U = f_p(X) \subseteq \mathbb{P}^1$双全纯，而该开连通集是单连通的。假设$\mathbb{P}^1 \setminus U$至少有两个点。取$\mathbb{P}^1$的一个自同构，将其中的一个点移到$\infty$，于是$U$是$\mathbb{C}$中的单连通区域，且不是$\mathbb{C}$。由@thm:rmt-riemann-mapping，存在双全纯映射$U \to \mathbb{D}$。这给出$X$上一个非常数的有界全纯函数，与@lem:unfm-liouville矛盾。所以$\mathbb{P}^1 \setminus U$至多有一个点。若它为空，则$X \cong \mathbb{P}^1$。若它有一个点，把它移到$\infty$，则$X \cong \mathbb{C}$。

*第6步：恰好一个模型。* 由@prop:unfm-models知，没有两个模型是双全纯等价的，且只有$\mathbb{P}^1$是紧致的。圆盘由@prop:unfm-green-disc有格林函数，而$\mathbb{P}^1$和$\mathbb{C}$由@prop:unfm-compact-no-green没有格林函数。这证明了@thm:unfm-uniformization。

::: example ex:unfm-dipole-plane (平面的偶极子)
在$\mathbb{C}$上定义$f_p(x) = \frac{1}{x - p}$。则$a = \frac{1}{q - p}$和$b = \frac{1}{p - q}$，且
$$ f_p(x) - a = \frac{q - x}{(x - p)(q - p)} , \qquad f_q(x) - b = \frac{p - x}{(x - q)(p - q)} , \qquad P = - \frac{1}{(p - q)^2} . $$
所以@eq:unfm-dipole-product是常数，正如第4步所述。
:::

证明在第一步利用$X$是单连通的，在@prop:unfm-dipole中用来连接局部解。环面具有小截断，但不存在只有一个单极点的函数。那里$\sigma$具有不是$0$的周期。对于紧致的$X$，该定理说明与球面同胚的曲面是双全纯等价于$\mathbb{P}^1$。黎曼-罗赫定理给出了这一情形的另一种证明（@thm:rroc-genus-zero）。

::: check chk:unfm-theorem
1. 为何步骤2的证明不假设$F$在$q$处有单零点？
2. 设$X \subset \mathbb{C}$单连通，设$f \colon X \to \mathbb{D}$为黎曼映射，满足$f(p) = 0$。$G_p$是什么？
3. 在环面$\mathbb{C}/\Lambda$上，关于具有小截断的曲面的证明中，哪一步最先失效？
:::
