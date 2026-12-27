---
title: 法丛与管状邻域
---

在$\mathbb{R}^3$中取一条闭曲线，在它的每一点处取一个与曲线垂直的小圆盘。这些圆盘填满曲线周围的一条细管，且不同圆盘互不相交。一点处的圆盘位于该点的法向量所在的平面内。这些平面构成曲线上的一个丛，而这条细管就是长度小于半径的向量的副本。

## 法丛

::: definition def:vbd-normal-bundle (法丛)
设$M \subseteq \mathbb{R}^n$是维数为$m$的嵌入子流形。点$p \in M$处的法空间是$N_pM = (T_pM)^\perp$，即$T_pM$在$\mathbb{R}^n$中的正交补。**法丛**是$M$的法丛，定义为
$$ NM = \{ (p, v) \in M \times \mathbb{R}^n : v \perp T_pM \} , \qquad (p, v) \mapsto p . $$ {#eq:vbd-normal-bundle}
:::

::: lean def:vbd-normal-bundle
:::

::: proposition prop:vbd-normal-subbundle (法丛是一个丛) {lean="none: this library has not stated it yet"}
法丛$NM$是$M \times \mathbb{R}^n$的秩为$n - m$的子丛，且$TM \oplus NM \cong M \times \mathbb{R}^n$。
:::

::: proof
设$p_0 \in M$。由@thm:sie-slice-chart，在$p_0$处存在$\mathbb{R}^n$的切片坐标图$(W, (x, y))$，满足$M \cap W = \{ y = 0 \}$。映射$F = y \colon W \to \mathbb{R}^{n - m}$是淹没，且$M \cap W = F^{-1}(0)$。由@thm:sie-regular-level-set，对$p \in M \cap W$有$T_pM = \ker dF_p$。雅可比矩阵$DF(p)$的核是其各行的正交补，即梯度$\nabla F^1(p), \dots, \nabla F^{n - m}(p)$。因此这些梯度张成$N_pM$，且线性无关，因为$DF(p)$的秩为$n - m$。它们是$M \times \mathbb{R}^n$在$M \cap W$上的光滑截面，并且是每个$N_pM$的基，所以$NM$是秩为$n - m$的子丛。每个纤维$\mathbb{R}^n$是正交和$T_pM \oplus N_pM$，且由@lem:vbd-fibrewise-iso，$(p, w, u) \mapsto (p, w + u)$是$TM \oplus NM$到$M \times \mathbb{R}^n$的同构。
:::

证明中的梯度给出一个有用的法则。若$M = F^{-1}(c)$，其中$c$是$F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$的正则值，则梯度$\nabla F^1, \dots, \nabla F^{n - m}$是$NM$的全局标架，且$NM$是平凡的（@exr:vbd-normal-level-set）。对于球面$S^2 = F^{-1}(1)$，当$F = x^2 + y^2 + z^2$时，该标架为$\nabla F = 2p$，且$NS^2 = \{ (p, tp) \}$是平凡的，如@ex:vbd-sum-tangent-normal中所示。

同样的定义在流形内部也适用。若$S \subseteq M \subseteq \mathbb{R}^n$是嵌入子流形，则$S$在$M$中于$p$处的法空间是$T_pM \cap (T_pS)^\perp$。由同样的证明，它是$TM|_S$的子丛，使用的是$M$的切片坐标图。下一个例子是一个非平凡的法丛。

::: example ex:vbd-mobius-core (莫比乌斯带的核心圆)
设$M$为$\mathbb{R}^3$中的莫比乌斯曲面，它由
$$ \mathbf{x}(t, s) = \big( (2 + s\cos\tfrac{t}{2}) \cos t, \ (2 + s\cos\tfrac{t}{2}) \sin t, \ s\sin\tfrac{t}{2} \big) , \qquad \lvert s \rvert < 1 , $$ {#eq:vbd-mobius-surface}
并设$C = \{ \mathbf{x}(t, 0) \}$为其核心圆，半径为$2$。沿$C$的向量
$$ \mathbf{x}_t(t, 0) = (-2\sin t, \, 2\cos t, \, 0) , \qquad \mathbf{n}(t) = \mathbf{x}_s(t, 0) = \big( \cos\tfrac{t}{2}\cos t, \, \cos\tfrac{t}{2}\sin t, \, \sin\tfrac{t}{2} \big) $$
彼此正交并张成$T_pM$。因此$\mathbf{n}(t)$张成$C$在$M$中的法线。当$t$绕行一周时，它转半周：$\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$。映射$[t, v] \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$从@ex:vbd-mobius-band的莫比乌斯丛$E_1$出发，是良定义的，因为$[t + 2\pi, -v]$映到$-v\,\mathbf{n}(t + 2\pi) = v\,\mathbf{n}(t)$。它是光滑的，因为在坐标图@eq:vbd-mobius-chart中它表示为$(t, v) \mapsto (\mathbf{x}(t, 0), v\,\mathbf{n}(t))$。它在每个纤维上是线性双射，所以由@lem:vbd-fibrewise-iso，$C$在$M$中的法丛同构于$E_1$，且不是平凡的。
:::

@fig:vbd-normal展示了两种情况：沿$\mathbb{R}^3$中纽结曲线的法平面，以及沿莫比乌斯曲面核心的法线。

::: figure fig:vbd-normal {fig=g4-vbd-normal width=1.0}
(a) $\mathbb{R}^3$中的一个三叶结，在十六个点处带有法标架，以及围绕它的半径为$0.3$的管。标架绕行一周后回到自身。(b) 莫比乌斯曲面@eq:vbd-mobius-surface的核心圆，以及@ex:vbd-mobius-core的法向量$\mathbf{n}(t)$。绕行一周后，$\mathbf{n}$变为$-\mathbf{n}$。
:::

## 管状邻域定理

对于$\varepsilon > 0$，设$NM_\varepsilon = \{ (p, v) \in NM : \lvert v \rvert < \varepsilon \}$，并设$U_\varepsilon$为$\mathbb{R}^n$中到$M$的距离小于$\varepsilon$的点集。端点映射是
$$ E \colon NM \to \mathbb{R}^n , \qquad E(p, v) = p + v . $$ {#eq:vbd-endpoint}

::: theorem thm:vbd-tubular (管状邻域定理) {lean="none: Mathlib has no tubular neighbourhood theorem"}
设$M \subseteq \mathbb{R}^n$是紧嵌入子流形。存在$\varepsilon > 0$，使得$E$将$NM_\varepsilon$微分同胚地映到$U_\varepsilon$上。
:::

集合$U_\varepsilon$称为$M$的**管状邻域**。在证明之前，先看球面。这里$E(p, tp) = (1 + t)p$。当$\lvert t \rvert < 1$时，这是$NS^2_1$到壳层$0 < \lvert x \rvert < 2$的微分同胚，其逆映射为$x \mapsto (x / \lvert x \rvert, \, x - x / \lvert x \rvert)$。所以$\varepsilon = 1$可行。任何更大的$\varepsilon$都不行。取$0 < \delta < \min(1, \varepsilon - 1)$。则$E(p, -(1 + \delta)p) = -\delta p = E(-p, (1 - \delta)p)$，且两个法向量长度都小于$\varepsilon$。当$\delta = 0.2$时，这变为$E(p, -1.2p) = -0.2p = E(-p, 0.8p)$。来自相对两点的法向量在中心相交。对于曲线，相邻点的法向量在曲率半径处相交，所以$\varepsilon$至多等于最小曲率半径。@fig:vbd-tubular用椭圆展示了这一点。

::: figure fig:vbd-tubular {fig=g4-vbd-tubular width=1.0}
椭圆$x^2/4 + y^2 = 1$及其两侧长度为$\varepsilon$的法线段。其最小曲率半径为$b^2/a = 0.5$，位于长轴两端。(a) 当$\varepsilon = 0.4$时，线段互不相交，并填满管状区域。(b) 当$\varepsilon = 0.9$时，内侧线段在两端附近相交，且$E$不是单射。
:::

::: proof
全空间$NM$是维数为$m + (n - m) = n$的流形，且$E$是光滑的。我们分四步来做。

1. 微分在零截面上是同构。在$(p, 0)$处，$NM$的切空间包含零截面的切向量，且$dE$把它们映到$T_pM$，因为$E(q, 0) = q$。它也包含纤维的切向量，且$dE$把它们映到$N_pM$，因为$E(p, v) = p + v$。所以$dE_{(p, 0)}$的像是$T_pM + N_pM = \mathbb{R}^n$。由维数计算，$dE_{(p, 0)}$是同构。
2. 微分在零截面附近是同构。使$dE$可逆的点集是开集，因为在局部坐标下，它就是某个行列式不为零的区域。它包含零截面，而零截面是紧致的，同胚于$M$。因此它包含某个$NM_\delta$，其中$\delta > 0$。否则，存在点$(p_k, v_k)$满足$\lvert v_k \rvert \to 0$，使得$dE$不可逆。$p_k$的一个子列收敛到点$p$，于是点$(p_k, v_k)$的一个子列收敛到$(p, 0)$。使$dE$不可逆的点集是闭集，因此包含零截面上的点$(p, 0)$。这就导致矛盾。由@thm:tgt-inverse-function知，$E$在$NM_\delta$上是局部微分同胚。
3. 映射$E$对足够小的$\varepsilon \le \delta$在$NM_\varepsilon$上是单射。否则，存在数对$(p_k, v_k) \ne (q_k, w_k)$满足$\lvert v_k \rvert, \lvert w_k \rvert < 1/k$和$p_k + v_k = q_k + w_k$。取子列，使$p_k \to p$且$q_k \to q$。于是$p = \lim (p_k + v_k) = \lim (q_k + w_k) = q$。两组数对都收敛到$(p, 0)$，而由@thm:tgt-inverse-function，$E$在$(p, 0)$的某个邻域内是单射。当$k$足够大时，两组数对都落在这个邻域内，矛盾。
4. 图像是$U_\varepsilon$。从$E(p, v)$到$M$的距离不超过$\lvert v \rvert < \varepsilon$。反之，设$x \in U_\varepsilon$。函数$q \mapsto \lvert x - q \rvert^2$在紧集$M$上在某点$p$处取得最小值，且$\lvert x - p \rvert < \varepsilon$。对$M$中每条满足$c(0) = p$的曲线$c$，函数$\lvert x - c(t) \rvert^2$在$t = 0$处的导数为$-2 \langle x - p, c'(0) \rangle = 0$。因此$x - p \perp T_pM$，且$x = E(p, x - p)$。

所以$E$是把$NM_\varepsilon$映成$U_\varepsilon$的双射局部微分同胚。它的逆是光滑的，因为在每一点附近，它是反函数定理给出的局部逆。
:::

## 闭合曲线的管状区域

设$C \subseteq \mathbb{R}^3$是一条闭合曲线，它是一个嵌入$S^1 \to \mathbb{R}^3$的像。它的法向丛秩为$2$，并且是平凡丛：@exr:vbd-tube-curve构造出$NC$的一个整体标架$V, Z$。当标架正交时，平凡化$NC \cong C \times \mathbb{R}^2$把$NC_\varepsilon$映到$C \times \{ \text{disc of radius } \varepsilon \}$。所以由@thm:vbd-tubular，对每个纽结，管状邻域$U_\varepsilon$都微分同胚于$S^1 \times D^2$，即实心环面，如图@fig:vbd-normal。莫比乌斯面可作为对比。在曲面内部，绕其中心圆的细带是集合$\{ \lvert s \rvert < \varepsilon \}$，是丛$E_1$的$(NC)_\varepsilon$的一个副本，它是莫比乌斯带，而不是圆环带。

::: check chk:vbd-normal
1. $\mathbb{R}^3$中曲线的法向丛的秩是多少？$\mathbb{R}^4$中曲面的法向丛的秩又是多少？
2. 对于$\mathbb{R}^2$中的圆$x^2 + y^2 = 1$，给出$NS^1$的一个整体标架，以及使@thm:vbd-tubular成立的最大$\varepsilon$。
3. 验证向量$\mathbf{n}$是@ex:vbd-mobius-core的截面是否满足$\mathbf{n}(t + 2\pi) = -\mathbf{n}(t)$。
:::
