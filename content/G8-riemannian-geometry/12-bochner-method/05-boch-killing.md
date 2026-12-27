---
title: Killing 场
---

对调和形式，曲率以$+$号出现。对 Killing 场，曲率以$-$号出现，并且该方法适用于$\operatorname{Ric} \le 0$。

## 公式

::: lemma lem:boch-killing (Killing 场的粗拉普拉斯算子)
Killing 场$X$满足$\operatorname{div} X = 0$以及
$$ \nabla^*\nabla X = \operatorname{Ric}(X) , \qquad \tfrac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X) . $$ {#eq:boch-killing}
:::

::: proof
由@prop:lcc-killing可知，映射$v \mapsto \nabla_v X$在每一点都是反对称的，因此其迹为$0$。取一个在$p$处平行的标架。沿方向$e_i$对$\langle \nabla_{e_i} X, e_j \rangle = -\langle \nabla_{e_j} X, e_i \rangle$求导，并使用@eq:boch-commute：
$$ \langle \nabla^2_{ii} X, e_j \rangle = -\langle \nabla^2_{ij} X, e_i \rangle = -\langle \nabla^2_{ji} X, e_i \rangle - \langle R(e_i, e_j) X, e_i \rangle . $$
对$i$求和。左边得到$-\langle \nabla^*\nabla X, e_j \rangle$。右边的第一个和是$-e_j(\operatorname{div} X) = 0$，第二个和是$-\operatorname{Ric}(e_j, X)$。最后的公式是@eq:boch-rough。
:::

在$S^2$上，旋转场$X = \partial_\theta$满足$|X|^2 = \sin^2\varphi = 1 - z^2$。在极点处$X = 0$和$|\nabla X|^2 = 2$，因为$\nabla X$在该处是绕角$90°$的旋转。并且$\frac12 \Delta(1 - z^2) = -|\nabla z|^2 - z \Delta z = 3z^2 - 1$，它在极点处为$2$。所以符号是正确的。

::: proposition prop:boch-killing-number (Killing 场的数量)
设$M$连通。Killing 场$X$由一点$p$处的$X_p$和$(\nabla X)_p$唯一确定。所以$M$的 Killing 场构成一个维数至多为$n + \frac12 n(n-1) = \frac12 n(n+1)$的空间。
:::

::: proof
设$X_p = 0$且$(\nabla X)_p = 0$。沿从$p$出发的测地线$\gamma$，场$X$是 Jacobi 场，满足$J(0) = 0$和$J'(0) = \nabla_{\gamma'(0)} X = 0$（@prop:jac-killing）。所以沿$\gamma$有$X = 0$，并且在$p$附近有$X = 0$。因此，使$X$和$\nabla X$为$0$的点集是开的。它也是闭的，而$M$连通。所以$X = 0$。有序对$(X_p, (\nabla X)_p)$属于$T_pM$乘以$T_pM$的反对称映射空间。
:::

$S^n$的旋转给出$\frac12 n(n+1)$个线性无关的 Killing 场。所以该上界可以达到。

## 非正 Ricci 曲率

::: theorem thm:boch-killing (关于 Killing 场的 Bochner 定理)
设$M$为一个紧致连通的黎曼流形，具有$\operatorname{Ric} \le 0$。

1. 每个 Killing 场都是平行的。所以 Killing 场构成一个维数至多为$n$的空间。
2. 若在某一点对所有$v \ne 0$都有$\operatorname{Ric}(v, v) < 0$，则$0$是唯一的 Killing 场。
3. 在情形 2 中，等距群$\operatorname{Iso}(M)$是有限的。
:::

::: proof
1. @eq:boch-killing的积分是
$$ \int_M |\nabla X|^2 \, dV_g = \int_M \operatorname{Ric}(X, X) \, dV_g \le 0 . $$ {#eq:boch-killing-integral}
所以$\nabla X = 0$。平行场由它在一点的取值确定。

2. 由 1 可知，长度$|X|$是常数，且@eq:boch-killing-integral两边都为$0$。所以处处有$\operatorname{Ric}(X, X) = 0$，并且在给定点处$X_p = 0$。

3. 我们利用第 6.8 节未加证明的结论：$\operatorname{Iso}(M)$是一个在$M$上光滑作用的李群。它的单参数子群是$M$上一个场$X$的流。这个流由等距变换组成，所以$X$是 Killing 场，再由 2 可知$X = 0$。因此$\operatorname{Iso}(M)$除了平凡子群外没有单参数子群，其维数为$0$。由@prop:hori-isometry-compact可知它是紧致的。紧致的离散空间是有限的。
:::

见 @fig:boch-killing。

::: figure fig:boch-killing {fig=g8-boch-killing width=1.0}
Killing场的流线。 (a) 球面的空间维数为$3$。这里是一个旋转。它有两个零点，且长度发生变化。 (b) 旋转环面的维数为$1$。长度仍然变化。 (c) 平坦环面的维数为$2$。所有Killing场彼此平行且长度恒定。
:::

::: example ex:boch-killing (四个曲面)
- 在$S^2$上，Killing 场是旋转场（@thm:tlie-killing-sphere）。每个旋转场都有零点，所以除$0$外没有平行场。这里$\operatorname{Ric} > 0$。
- 旋转环面的 Killing 场是$c \, \partial_u$（@ex:tlie-killing-tori）。它们不是平行的。这并不矛盾，因为$K$在外半部分为正。
- 在平直环面上它们是平行的，正如定理所述。
- 带有$K < 0$的紧致连通曲面$\Sigma$除$0$外没有 Killing 场，且$\operatorname{Iso}(\Sigma)$有限。这对每个带有双曲度量（@cor:scc-genus）的亏格$\ge 2$都成立，也对每个满足$K < 0$的其他度量成立。
:::

有限群可能很大，并且依赖于度量。满足$\operatorname{Ric} < 0$的流形仍可能有很多局部等距变换：$\mathbb{H}^n$的 Killing 场数量等于$S^n$。它们不能下降到紧致商空间上。

::: check chk:boch-killing
1. 证明：若紧致连通$M$满足$\operatorname{Ric} \le 0$且存在 Killing 场$X \ne 0$，则$\chi(M) = 0$。你可以使用“无零点的场给出$\chi(M) = 0$”这一事实。
2. 哪一部分的证明对$M = \mathbb{H}^n$不成立？
3. 圆能否通过某度量的等距变换作用于$\Sigma_2$，使得并非所有元素都作为恒等变换作用？
:::
