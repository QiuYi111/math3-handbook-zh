---
title: 万有丛
---

$\mathbb{R}P^n$中的一点是$\mathbb{R}^{n+1}$中过原点的一条直线。因此，$\mathbb{R}P^n$上的每个点都带着一条直线，即把这个点本身看作一个子空间。这些直线构成$\mathbb{R}P^n$上的一个线丛，莫比乌斯带是它最简单的例子。

::: definition def:vbd-tautological (万有丛)
$\mathbb{R}P^n$上的**万有丛**是
$$ \gamma^1_n = \{ ([\mathbf{x}], \mathbf{v}) \in \mathbb{R}P^n \times \mathbb{R}^{n+1} : \mathbf{v} \in \mathbb{R}\mathbf{x} \} , \qquad ([\mathbf{x}], \mathbf{v}) \mapsto [\mathbf{x}] . $$ {#eq:vbd-tautological}
$[\mathbf{x}]$上的纤维是直线$\mathbb{R}\mathbf{x}$本身。更一般地，@def:smf-grassmannian的格拉斯曼流形$\mathrm{Gr}(k, \mathbb{R}^n)$上的万有丛$\gamma^k(\mathbb{R}^n)$，在点$S$处的纤维是$S$。
:::

::: lean def:vbd-tautological
:::

丛$\gamma^1_n$是乘积$\mathbb{R}P^n \times \mathbb{R}^{n+1}$的线子丛。在@eq:smf-affine-chart的仿射坐标图$U_i = \{ x^i \ne 0 \}$上，截面
$$ s_i[\mathbf{x}] = \Big( [\mathbf{x}], \ \frac{\mathbf{x}}{x^i} \Big) $$
不依赖于线上$\mathbf{x}$的选择，它张成纤维。在坐标图中，$\mathbf{x}/x^i$是@thm:smf-projective的向量$\mathbf{v}$，它在位置$i$处的分量为$1$，其余坐标图分量为零，所以$s_i$是光滑的。由@thm:vbd-frame-trivial，它在$U_i$上给出局部平凡化$\Phi_i([\mathbf{x}], \mathbf{v}) = ([\mathbf{x}], v^i)$，因为$\mathbf{v} = v^i \, \mathbf{x}/x^i$。过渡函数如下：若$\mathbf{v} = c\,\mathbf{x}/x^j$，则$v^i = c\,x^i/x^j$。所以
$$ g_{ij}[\mathbf{x}] = \frac{x^i}{x^j} , \qquad [\mathbf{x}] \in U_i \cap U_j . $$ {#eq:vbd-tautological-transition}
这个商不依赖于$\mathbf{x}$的选择，且在$U_i \cap U_j$上从不等于$0$。上循环条件是$(x^i/x^j)(x^j/x^l) = x^i/x^l$。

## n 等于 1 的情形

空间$\mathbb{R}P^1$是一个圆。映射$h(\cos t, \sin t) = [\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$是微分同胚$S^1 \to \mathbb{R}P^1$：由$2\pi$改变$t$，会把向量$(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$变成它的负向量，但对应同一条直线。当点绕$S^1$转一圈时，直线转过半圈。纤维$\gamma^1_1$随之转动，因此回到起点时被翻转，正如莫比乌斯带那样。

::: proposition prop:vbd-tautological-mobius (射影线上的万有丛) {lean="none: the statement uses the smooth structure of the projective line, which this library has not defined yet"}
映射
$$ [t, v] \mapsto \Big( \big[ \cos\tfrac{t}{2} : \sin\tfrac{t}{2} \big], \ v \big( \cos\tfrac{t}{2}, \sin\tfrac{t}{2} \big) \Big) $$ {#eq:vbd-tautological-mobius}
这个映射是从莫比乌斯带$E_1$到$\gamma^1_1$的丛同构，覆盖微分同胚$h$。所以$\gamma^1_1$是莫比乌斯带。
:::

::: proof
这个映射是良定义的：点的另一个表示$[t + 2\pi, -v]$映到直线$-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$，即同一条直线，并且映到向量$-v \cdot (-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2}))$，即同一个向量。记这个映射为$F$。它在每条纤维上是线性的；在过$(\cos t, \sin t)$的纤维上，它是$v \mapsto v\,\mathbf{x}$，其中$\mathbf{x} = (\cos\tfrac{t}{2}, \sin\tfrac{t}{2}) \ne \mathbf{0}$，是把$\mathbb{R}$映到直线$\mathbb{R}\mathbf{x}$上的线性同构。因为$h$是双射，所以$F$也是双射。在满足$\cos\tfrac{t}{2} \ne 0$的点附近，使用$E_1$的平凡化@eq:vbd-mobius-chart和$\gamma^1_1$的平凡化$\Phi_1$。在这些坐标中，$F$写成$(t, v) \mapsto (h(t), \, v\cos\tfrac{t}{2})$，其中$h$在坐标图中表示。它是光滑的，并且其雅可比矩阵是对角线上为$h'(t) \ne 0$和$\cos\tfrac{t}{2} \ne 0$的三角矩阵。在满足$\sin\tfrac{t}{2} \ne 0$的点附近，同样使用$\Phi_2$。因此由@thm:tgt-inverse-function知，$F$是双射局部微分同胚，且它的逆是光滑的。
:::

@exr:vbd-tautological-rp1用过渡函数@eq:vbd-tautological-transition再次验证同一事实。@fig:vbd-tautological画出$\gamma^1_1$的线条及其形成的带状区域。

::: figure fig:vbd-tautological {fig=g4-vbd-tautological width=1.0}
(a) $\mathbb{R}^2$中过原点的直线，对$t = 0, \tfrac{\pi}{6}, \dots, \tfrac{11\pi}{6}$取方向角$\tfrac{t}{2}$，它们是$\gamma^1_1$的纤维。(b) 同样的直线，长度为$2$，放在圆周上的点$(2\cos t, 2\sin t)$上方，直线方向角为$\tfrac{t}{2}$，位于半径与竖直方向张成的平面内。它们一起构成莫比乌斯带。
:::

## 没有无零点的截面

::: proposition prop:vbd-tautological-nontrivial (万有丛不是平凡的) {lean="none: this library has not stated it yet"}
当$n \ge 1$时，$\gamma^1_n$的每个连续截面都有零点。因此$\gamma^1_n$不是平凡的。
:::

::: proof
设 $s$ 是连续截面，并记 $s[\mathbf{x}] = ([\mathbf{x}], \lambda(\mathbf{x})\,\mathbf{x})$ 为 $\mathbf{x} \in S^n$。于是 $\lambda(\mathbf{x}) = \langle s[\mathbf{x}], \mathbf{x} \rangle$，而 $s$ 的第二个分量，所以 $\lambda$ 是 $S^n$ 上的连续函数。点 $\mathbf{x}$ 与 $-\mathbf{x}$ 确定同一条直线，所以 $\lambda(-\mathbf{x})(-\mathbf{x}) = \lambda(\mathbf{x})\,\mathbf{x}$，以及 $\lambda(-\mathbf{x}) = -\lambda(\mathbf{x})$。在 $S^n$ 中用一条道路将 $\mathbf{x}$ 与 $-\mathbf{x}$ 连接起来，该道路对 $n \ge 1$ 是连通的。沿这条道路，$\lambda$ 从 $\lambda(\mathbf{x})$ 变到 $-\lambda(\mathbf{x})$，所以它在某处是 $0$，由介值定理，在该点 $s$ 为零。由 @thm:vbd-frame-trivial，平凡线丛有一个无零点的截面。
:::

## 格拉斯曼流形

$\mathrm{Gr}(k, \mathbb{R}^n)$上的丛$\gamma^k(\mathbb{R}^n)$是$\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$的$k$秩子丛。在分裂$\mathbb{R}^n = P \oplus Q$的坐标图$U_Q$上，由@eq:smf-grassmann-graph，子空间$S$是某个线性映射$A \colon P \to Q$的图像。对$P$的一个基$\mathbf{e}_1, \dots, \mathbf{e}_k$，向量$s_i(S) = \mathbf{e}_i + A\mathbf{e}_i$是$S$的一个基，并且它们作为$S$的函数是光滑的，因为$A$的元素就是坐标图坐标。因此$s_1, \dots, s_k$是$\gamma^k(\mathbb{R}^n)$在$U_Q$上的局部标架。正交补$S^\perp$构成第二个子丛，秩为$n - k$，并且$\gamma^k(\mathbb{R}^n) \oplus (\gamma^k(\mathbb{R}^n))^\perp$是平凡丛$\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$，正如@prop:vbd-normal-subbundle中的$TM$与$NM$一样。

万有丛在以下意义下是普遍的。设$M \subseteq \mathbb{R}^n$是维数为$k$的嵌入子流形。高斯映射$G \colon M \to \mathrm{Gr}(k, \mathbb{R}^n)$，即$G(p) = T_pM$，是光滑的，且$G^*\gamma^k(\mathbb{R}^n) \cong TM$，因为两者在$p$处的纤维都是$T_pM$。同理，$G^*(\gamma^k(\mathbb{R}^n))^\perp \cong NM$。紧致流形上的每个向量丛，都是某个$\gamma^k(\mathbb{R}^n)$在$n$足够大时的拉回，且当$n$足够大时，拉回映射在同伦意义下唯一。这是特征类理论的起点，见[@milnorstasheff1974]。

::: check chk:vbd-tautological
1. 在点$[1 : -2 : 3]$处，给出$\gamma^1_2$的过渡函数$g_{12}$，如@eq:vbd-tautological-transition所示。
2. 映射$[\mathbf{x}] \mapsto ([\mathbf{x}], \, x^1 \mathbf{x} / \lvert \mathbf{x} \rvert^2)$是$\gamma^1_n$的截面吗？它是否良定义？它在何处为零？
3. $\gamma^2(\mathbb{R}^4)$的秩是多少？其底空间的维数是多少？
:::
