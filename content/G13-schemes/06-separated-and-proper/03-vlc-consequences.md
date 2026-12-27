---
title: 分离性带来了什么
---

## 仿射开集的交集

在有两个原点的平面中，两个仿射开集交于去心平面，而它不是仿射的。在分离概形中，这种情况不会发生。

::: proposition prop:vlc-affine-intersection (仿射开集的交是仿射开集) {lean="none: the proof is long and is left to a later pass"}
设$S = \operatorname{Spec} R$，且$X$在$S$上分离。若$U$和$V$是$X$的仿射开集，则$U \cap V$是仿射的。环$\mathcal{O}_X(U \cap V)$由$\mathcal{O}_X(U)$和$\mathcal{O}_X(V)$的像生成。
:::

::: proof
取$X$的一个仿射开覆盖，使其包含$U$和$V$。于是该结论就是@prop:vlc-cover的一个方向。
:::

因此，准紧分离概形$X$有由仿射开集$U_i$组成的有限覆盖，且交集都是仿射的。此时，$X$上的函数就是下列正合序列中的核
$$ 0 \to \Gamma(X, \mathcal{O}_X) \to \prod_i \mathcal{O}_X(U_i) \to \prod_{i < j} \mathcal{O}_X(U_i \cap U_j) , \qquad (a_i) \mapsto (a_i - a_j) $$ {#eq:vlc-sections}
这些模是有限多个已知环上的模。我们在@sec:vlc-proper中用到这一点。右边加入更多项，就得到层的上同调（A10）。

底面必须是仿射的。具有两个原点的平面在恒等映射下被自身分离，其两个仿射平面的交集是一个不是仿射的方案。

## 图像与相等

设$X$和$Y$是$S$上的概形。$S$-态射$u : X \to Y$的图像是态射$\Gamma_u = (\mathrm{id}_X, u) : X \to X \times_S Y$。在微积分中，连续函数的图像是闭集。对概形而言，这取决于目标（@fig:vlc-graph）。

::: figure fig:vlc-graph {fig=g13-vlc-graph width=0.95}
直线$X = \mathbb{A}^1$上的两个图像。左图：$x \mapsto x^2$在与直线的乘积中的图像是闭集。右图：$X$映入有两个原点的直线的包含映射的图像。乘积在零点对上有两个点，而图像只包含下面那个点。空心圆位于图像的闭包中。
:::

::: proposition prop:vlc-graph (图像与等化子都是闭的) {lean="none: the proof is long and is left to a later pass"}
设$X$和$Y$是$S$上的方案，且$Y$在$S$上分离，设$u, v : X \to Y$为$S$-态射。

1. 图像$\Gamma_u : X \to X \times_S Y$是闭浸入。
2. 存在$X$的闭子概形$E$，具有如下性质：态射$h : T \to X$通过$E$分解，当且仅当$u \circ h = v \circ h$。
3. 态射$u$是复合
$$ X \xrightarrow{\ \Gamma_u\ } X \times_S Y \xrightarrow{\ q\ } Y $$ {#eq:vlc-graph}
它由闭浸入与$X \to S$的基变换$q$复合而成。
:::

::: proof
由@exr:fpr-graph，图像$\Gamma_u$是$\Delta_Y$沿$u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$的基变换。$\Delta_Y$沿$(u, v) : X \to Y \times_S Y$的基变换$E$具有第2部分中的性质。闭浸入在基变换下保持。第3部分成立，因为$\Gamma_u$的第二个分量是$u$。
:::

第3部分是一种方法。设$\mathbf{P}$是态射的一个性质，闭浸入具有它，且它在复合和基变换下保持。若$X \to S$具有$\mathbf{P}$，且$Y$在$S$上分离，则每个$S$-态射$X \to Y$都具有$\mathbf{P}$。例如，从有限$S$-概形到分离$S$-概形的每个$S$-态射都是有限的。我们在@sec:vlc-proper中把这一点用于 proper 态射。

第1部分也给出了截面。若$f : X \to S$是分离的，且$s : S \to X$满足$f \circ s = \mathrm{id}_S$，则$s$是从$S$到$X$的$S$-态射的图像。因此$s$是闭浸入。

## 两个在稠密集上一致的态射

两个连续映射到豪斯多夫空间，若在稠密集上一致，则相等。这是概形的情形。

::: proposition prop:vlc-agree (在稠密集上相等) {lean="none: the proof is long and is left to a later pass"}
设$T$是$S$上的约化概形，设$Y$在$S$上分离，设$u, v : T \to Y$是$S$-态射。

1. 若$u$与$v$在$T$的一个稠密开子方案上一致，则$u = v$。
2. 设$T$是整概形，其一般点为$\eta$。若$u$和$v$与$\operatorname{Spec}\kappa(\eta) \to T$复合后相等，则$u = v$。
:::

::: proof
设$E$是$T$中由@prop:vlc-graph给出的闭子概形。在第1部分中，稠密开子概形的包含映射通过$E$分解。在第2部分中，态射$\operatorname{Spec}\kappa(\eta) \to T$通过$E$分解。两种情形下，闭集$E$都包含$T$的一个稠密子集，因此它就是整个$T$。在$T$的仿射开集$\operatorname{Spec} A$上，子概形$E$是$\operatorname{Spec} A/I$，其中理想$I$包含在$A$的所有素理想中。因此$I$中的元素都是幂零的。由于$A$是约化的，有$I = 0$。所以$E = T$，从而$u = v$。
:::

::: example ex:vlc-agree-fails (两个假设都是必要的)
1. *目标。* 设$Y$是有两个原点的直线。两部分的包含映射$\mathbb{A}^1_k \to Y$在原点之外一致，但并不相同。这里$\mathbb{A}^1_k$是约化的。
2. *源。* 设$T = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2, x\varepsilon)$，即原点处带有一个嵌入点的直线。函数$0$和$\varepsilon$给出两个不同的态射$T \to \mathbb{A}^1_k$。在$D(x)$上，有$\varepsilon = x^{-1}(x\varepsilon) = 0$，所以它们在稠密开集上一致。目标是分离的。
:::

该命题回答了一个关于有理映射的问题。从整概形$T$到$Y$的有理映射，由$T$的非空开集$U$上的态射给出。若$Y$是分离的，则两个一致于更小开集的这样的态射，在两者都有定义的地方都相等。因此，使有理映射成为态射的最大开集存在，正如G7中的簇的情形（@def:mrat-domain）。

::: check chk:vlc-consequences
1. 设$X$是分离的，$U_1, \dots, U_n$是仿射开集。$U_1 \cap \dots \cap U_n$是仿射的吗？
2. 设$u : \mathbb{A}^1_k \to \mathbb{A}^1_k$为$x \mapsto x^2$。求$\Gamma_u$在$k[x, y]$中的理想，以及当$u$和$v = \mathrm{id}$时子概形$E$的理想。
3. 两个$\mathbb{Z}$-态射$\operatorname{Spec}\mathbb{Z} \to X$在$\operatorname{Spec}\mathbb{Q}$上一致，且$X$是分离的。为什么它们相等？
4. @prop:vlc-agree的证明在哪里用到了$Y$是分离的？
:::
