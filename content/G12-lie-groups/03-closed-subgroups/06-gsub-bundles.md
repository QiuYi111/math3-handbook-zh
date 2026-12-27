---
title: 丛与正合列
---

@eq:gsub-tube中的映射$\Psi$说明的不仅是$G/H$是流形。在一小组陪集上，群$G$是这组陪集与$H$的乘积。

::: definition def:gsub-principal-bundle (主丛) {lean="none: Mathlib has fiber bundles, but not principal bundles"}
设$H$是一个李群。群为$H$的**主丛**是一个光滑映射$p \colon P \to M$，$H$在$P$上光滑右作用，使得$M$可以被开集$N$覆盖，并且存在微分同胚
$$ \Psi \colon N \times H \to p^{-1}(N) , \qquad p(\Psi(m, h)) = m , \quad \Psi(m, h)h' = \Psi(m, hh') . $$ {#eq:gsub-local-trivial}
:::

所以每条纤维$p^{-1}(m)$都是$H$的一个轨道，且只有$e \in H$在$P$上有不动点。定义中的映射$\Psi$是局部平凡化。

::: theorem thm:gsub-bundle (群作为商空间上的纤维丛) {lean="none: the statement uses principal bundles, which Mathlib does not have"}
设$H$是李群$G$的一个闭子群。则$\pi \colon G \to G/H$是带有群$H$的主丛，该群在$G$上作用为$(g, h) \mapsto gh$。
:::

::: proof
对于$g \in G$，设$N_g$和$\sigma_g$如@thm:gsub-quotient的证明中所述，并利用坐标卡$\varphi_g$把$N_g$等同为$V$。映射$(Y, h) \mapsto g\Psi(Y, h) = g(\exp Y)h$是$V \times H$到$\pi^{-1}(N_g)$的微分同胚。它的值位于陪集$\varphi_g(Y)$中，右乘$h'$把$h$变成$hh'$。
:::

::: example ex:gsub-frames (球面的标架)
设$\pi \colon SO(3) \to S^2$：$\pi(A) = Ae_3$。点$p$上的纤维是由所有$(v, w, p)$组成的集合，其中$v, w$是点$p$处切平面的定向正交基。这个纤维是一个圆周。在一条纬线上，标架构成一个环面（@fig:gsub-bundle）。但$SO(3)$不是乘积$S^2 \times SO(2)$（@exr:gsub-frames）。
:::

::: figure fig:gsub-bundle {fig=g12-gsub-bundle width=1.0}
纬线上方的丛$SO(3) \to S^2$。（a）在圆周上的每一点$p$，有一个切平面标架$(v, w)$，其中$v$沿圆周方向。（b）纬线上方的所有标架构成一个环面。它的坐标是$p$的位置和标架的转角。水平曲线是（a）中所做的选择，竖直的圆周是一条纤维。
:::

## 提升

设$I = [0, 1]$，并设$\Pi_n = (I^n \times \{0\}) \cup (\partial I^n \times I)$，即立方体$I^{n+1}$的底面和侧面。当$n = 0$时，它就是$I$中的点$0$。

::: lemma lem:gsub-homotopy-lifting (同伦的提升) {lean="none: Mathlib has the lifting of homotopies only for covering maps"}
设$p \colon P \to M$是主丛。设$F \colon I^n \times I \to M$连续，$f \colon \Pi_n \to P$连续，且$\Pi_n$上满足$p \circ f = F$。则存在连续的$\tilde F \colon I^n \times I \to P$，使$\Pi_n$上满足$p \circ \tilde F = F$和$\tilde F = f$。
:::

::: proof
先设$P = N \times H$。再设$f = (F, f_2)$，其中$f_2 \colon \Pi_n \to H$。从立方体顶面中心正上方一点作投影，得到一个收缩$r \colon I^n \times I \to \Pi_n$。映射$\tilde F = (F, f_2 \circ r)$是一个提升。

一般地，由@thm:cpt-lebesgue-number，存在一个$m$，使得$F$把$I^n \times I$中边长为$1/m$的网格小立方体，各自映入一个带有局部平凡化的开集$N$。我们从底面开始，在层$I^n \times [i/m, (i+1)/m]$上逐层构造$\tilde F$。在一层内，我们按维数从低到高，依次处理$I^n$的网格中的各面$D$。若$D$位于$\partial I^n$中，则$f$在$D \times [i/m, (i+1)/m]$上给出$\tilde F$。若不成立，则$\tilde F$在这个小盒的底面和侧面上已知，而这些面位于更低维的面之上。第一种情形把它延拓到整个小盒。各部分在相接处一致，因此它们构成一个连续映射。
:::

当$n = 0$时，该引理提升路径。若$\dim H > 0$，则提升不唯一。

## 正合序列

固定基点$e \in G$和$e \in H$，并取$o = eH \in G/H$。设$i \colon H \to G$为包含映射。对李群$G$，用$\pi_0(G)$表示它的连通分支集合，它是群$G/G_0$。集合$\pi_0(G/H)$一般没有乘积，只有基点，即$o$所在的连通分支。若射入映射的像等于下一映射的核，就称下面的序列在该处是*正合的*。核是指映到单位元或基点的元素的集合。在群之间，这就是正合序列的通常含义。

设$\gamma$是$G/H$中以$o$为基点的环路。由@lem:gsub-homotopy-lifting（取$n = 0$）可知，在$G$中存在路径$g$，满足$g(0) = e$和$\pi \circ g = \gamma$。于是$g(1) \in H$，并定义
$$ \partial \colon \pi_1(G/H, o) \to \pi_0(H) , \qquad \partial[\gamma] = \text{the component of } g(1)^{-1} . $$ {#eq:gsub-boundary}

::: theorem thm:gsub-exact-sequence (商的整正合序列) {lean="none: Mathlib has homotopy groups, but not the long exact sequence of a fibration"}
设$H$是李群$G$的一个闭子群。我们不要求$G$或$H$连通。序列
$$ \pi_1(H) \xrightarrow{i_*} \pi_1(G) \xrightarrow{\pi_*} \pi_1(G/H) \xrightarrow{\partial} \pi_0(H) \xrightarrow{i_*} \pi_0(G) \xrightarrow{\pi_*} \pi_0(G/H) $$ {#eq:gsub-sequence}
是精确的，且最后一个映射是满射。前四个映射是群同态。如果每个连续映射 $S^2 \to G/H$ 同伦于一个常值映射，则 $i_* \colon \pi_1(H) \to \pi_1(G)$ 是单射。
:::

::: proof
*映射 $\partial$。* 设 $F$ 是 $o$ 处从 $\gamma$ 到 $\gamma'$ 的环路同伦，并设 $g, g'$ 是从 $e$ 出发的提升。记 $F(s, t)$，其中沿环路的参数为 $t$。由引理，取 $n = 1$，提升 $F$，其中各边的角色是：底边 $t = 0$ 取常值提升 $e$，侧边 $s = 0$ 和 $s = 1$ 分别取 $g$ 和 $g'$。在顶边 $t = 1$ 上，提升是 $H$ 中从 $g(1)$ 到 $g'(1)$ 的路径。因此 $\partial$ 是良定义的。设 $g_1, g_2$ 是 $\gamma_1, \gamma_2$ 的提升，并设 $h_1 = g_1(1)$。路径 $t \mapsto g_2(t)h_1$ 提升 $\gamma_2$，起点为 $h_1$。所以先沿 $g_1$，再沿这条路径，就得到 $\gamma_1 \cdot \gamma_2$ 的提升。终点是 $g_2(1)g_1(1)$，其逆为 $g_1(1)^{-1}g_2(1)^{-1}$。因此 $\partial$ 是同态。

*在 $\pi_1(G)$ 处。* $H$ 中的环路映到常值环路。设 $g$ 是 $G$ 中 $e$ 处的环路，使得 $\pi \circ g$ 可通过环路同伦 $F(t, s)$ 同伦于常值环路。提升 $F$，底边 $s = 0$ 上取 $g$，侧边上取 $e$。在顶边 $s = 1$ 上，提升是 $H$ 中的环路。因此 $[g] \in i_*\pi_1(H)$。

*在$\pi_1(G/H)$处。* 若$g$是$G$中的环路，则它提升为$\pi \circ g$，且$\partial[\pi \circ g]$是$e$的连通分支。反之，设$g$是$\gamma$的提升，且满足$g(1) \in H_0$。设$c$是$H_0$中从$g(1)$到$e$的路径。则$g \cdot c$是$G$中的环路，且$\pi \circ (g \cdot c)$是$\gamma$接着一条常值路径。因此$[\gamma] = \pi_*[g \cdot c]$。

*在$\pi_0(H)$处。* 在$G$中，$\gamma$的提升$g$把$e$连接到$g(1)$，因此$g(1)^{-1} \in G_0$。反之，设$h \in H \cap G_0$，并设$g$是$G$中从$e$到$h^{-1}$的路径。则$\pi \circ g$是以$o$为基点的环路，并且$\partial$把它的类映到$h$的连通分支。

*在$\pi_0(G)$处。* 若$g \in G$位于某个包含$h \in H$的连通分支中，则$gH$位于$hH = o$的连通分支中。反之，设$\gamma$是$G/H$中从$gH$到$o$的路径。从$g$出发的提升终止于$H$。所以$g$的连通分支包含$H$的元素。最后的映射是满射，因为$\pi$是满射。

*单射性。* 设$c$是$H$中的环路，它在$G$中同伦于常值环路。这个同伦是一个映射$F \colon I^2 \to G$，底边上为$c$，其余三边上为$e$。所以$\pi \circ F$在$\partial I^2$上是常值的，它等于$\hat f \circ q$，其中$q \colon I^2 \to I^2/\partial I^2 = S^2$是商映射，$\hat f \colon S^2 \to G/H$连续。若$\hat f$同伦于常值映射，则它可延拓为球体$D^3$上的连续映射$\hat F$：在半径为$r$的球面上，取时间为$1 - r$时的同伦值。设$b = q(\partial I^2)$。映射
$$ I^2 \times I \to G/H , \qquad (x, s) \mapsto \hat F((1 - s)q(x) + sb) $$
当$s = 0$时是$\pi \circ F$。当$s = 1$时以及在$x \in \partial I^2$处，它是$o$。取$n = 2$，用该引理提升它：当$s = 0$时提升为$F(x)$，在各边上对所有$s$提升为$F(x)$。当$s = 1$时，提升是映射$I^2 \to H$，它在$\partial I^2$上与$F$取值相同。因此$c$在$H$中同伦于常值环路。
:::

::: example ex:gsub-sequence-so3 (为什么$S^2$很重要)
对于$SO(3) \to S^2$与$H = SO(2)$，序列以$\mathbb{Z} \to \pi_1(SO(3)) \to 1$开始。所以绕$e_3$的整圈旋转生成$\pi_1(SO(3))$，这是一个有两个元素的群，且$i_*$不是单射。$S^2$上的恒等映射不同伦于常值映射（@cor:pou-sphere-identity，其中也用到了“接近连续映射的光滑映射”这一结论）。
:::

::: check chk:gsub-bundles
1. 在$G = SU(2)$中令$H = \{\pm I\}$。写出正合序列，并由此求出$\pi_1(SO(3))$。
2. 设$G/H$单连通，$G$连通。证明$H$连通。
3. 主丛$\pi \colon G \to G/H$有一个光滑截面$s$，即满足$\pi \circ s = \mathrm{id}$的映射。证明$G$微分同胚于$G/H \times H$。
:::
