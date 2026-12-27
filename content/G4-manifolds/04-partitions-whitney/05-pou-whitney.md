---
title: 惠特尼嵌入定理
---

第一章通过坐标图定义了流形，不依赖于周围空间，并问是否每个流形终究都是某个$\mathbb{R}^N$的子集。G1为拓扑流形及连续映射（@thm:ury-manifold-embedding）回答了这个问题。本节对紧致流形给出光滑答案，并对$N$作出限制：每个紧致$n$维流形都与$\mathbb{R}^{2n+1}$中的一个子流形微分同胚。

## 某个欧几里得空间中的嵌入

回顾第三章的内容，光滑嵌入是指一个单射浸入，并且它是其像集上的同胚（@def:sie-smooth-embedding），其像集是一个嵌入子流形。

::: proposition prop:pou-compact-embedding (紧致流形可以嵌入。)
设$M$为一个紧致光滑$n$维流形。则存在一个光滑嵌入$F \colon M \to \mathbb{R}^N$，对应某个$N$。
:::

::: proof
每个点$p$都有一个图册$(U, \varphi)$和一个开邻域$V$，满足$\bar{V} \subseteq U$，比如某个小球的圆像。由紧性，有限多个这样的对$(U_i, \varphi_i)$，$V_i$，$i = 1, \dots, k$，覆盖$M$，其中$V_i$。由@prop:pou-cutoff，存在凸起函数$\rho_i$，对$\bar{V}_i$而言，支集在$U_i$内。令
$$ F = \big( \rho_1 \varphi_1, \ \dots, \ \rho_k \varphi_k, \ \rho_1, \ \dots, \ \rho_k \big) \colon M \to \mathbb{R}^{kn + k} , $$ {#eq:pou-compact-embedding}
其中$\rho_i \varphi_i$在$U_i$外部被设定为$0$。每个分量都是光滑的，由支撑的粘合规则保证。

$F$是单射。设$F(p) = F(q)$，并取$i$，使得$p \in V_i$。则$\rho_i(q) = \rho_i(p) = 1$，所以$q \in U_i$，从而$\varphi_i(q) = \rho_i \varphi_i(q) = \rho_i \varphi_i(p) = \varphi_i(p)$。由于$\varphi_i$是单射，得$q = p$。

$F$是浸入。设$p \in V_i$。在$p$附近，函数$\rho_i$是$1$，因此$F$的分量$\rho_i \varphi_i$在$p$附近与$\varphi_i$一致。微分$d(\varphi_i)_p$是同构，所以$dF_p$是单射的。

最后，$M$是紧致的，$\mathbb{R}^N$是豪斯多夫空间，因此连续单射$F$由@thm:tcpt-homeomorphism可知是其像上的同胚。所以$F$是一个光滑嵌入。
:::

::: lean prop:pou-compact-embedding
:::

这是G1中@thm:ury-manifold-embedding的证明，只是用光滑截断函数。界$N = k(n + 1)$依赖于坐标图的个数。对于$S^2$及其两个球极投影坐标图，这个界给出$N = 6$，而$S^2$位于$\mathbb{R}^3$中。

## 保持嵌入的投影

设$M \subseteq \mathbb{R}^N$为嵌入的紧致$n$维流形。对于单位向量$\mathbf{a} \in S^{N-1}$，令$\pi_{\mathbf{a}}(\mathbf{x}) = \mathbf{x} - (\mathbf{x} \cdot \mathbf{a}) \mathbf{a}$为到超平面$\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$的正交投影。当$\pi_{\mathbf{a}}$在$M$上的限制仍为嵌入时，条件是什么？

1. 当$\pi_{\mathbf{a}}(\mathbf{x}) \ne \pi_{\mathbf{a}}(\mathbf{y})$在$\mathbf{x} \ne \mathbf{y}$中于$M$成立时，它是单射的，即当$\mathbf{a}$不平行于任何割线$\mathbf{x} - \mathbf{y}$。
2. 当其在每个$\mathbf{x}$处的微分，即$\pi_{\mathbf{a}}$在切空间$T_{\mathbf{x}}M \subseteq \mathbb{R}^N$上的限制，是单射时，它是浸入。$\pi_{\mathbf{a}}$的核是$\mathbf{a}$所张成的直线，所以当对所有$\mathbf{x}$都有$\mathbf{a} \notin T_{\mathbf{x}}M$时，这一条件成立。

每个条件排除了一组方向，当$N$较大时，被排除的集合在维度上是较小的。割线方向是该映射的取值。
$$ \sigma \colon (M \times M \setminus \Delta) \times \mathbb{R} \to \mathbb{R}^N , \qquad \sigma(\mathbf{x}, \mathbf{y}, t) = t (\mathbf{x} - \mathbf{y}) , $$
其中$\Delta$是对角线。其定义域是$2n + 1$维流形，是乘积（@prop:smf-product，@prop:smf-open-subset）的开子集。切方向是该映射的取值。
$$ \tau \colon TM \to \mathbb{R}^N , \qquad \tau(\mathbf{x}, v) = d\iota_{\mathbf{x}}(v) , $$
其中$\iota$是包含映射。其定义域是切丛，维度为$2n$（@thm:tgt-tangent-bundle），并在自然坐标图中是光滑的。向量$\mathbf{a}$与一条割线平行，当且仅当$\mathbf{a}$是$\sigma$的一个取值，且$\mathbf{a}$位于某个切空间中，当且仅当$\mathbf{a}$是$\tau$的一个取值。

::: theorem thm:pou-whitney (惠特尼嵌入定理，紧形式) {lean="none: Mathlib has an embedding of each compact manifold in some Euclidean space, but not in dimension 2n plus 1"}
设$M$为一个紧致光滑$n$维流形。则存在$M$到$\mathbb{R}^{2n+1}$的一个光滑嵌入，以及$M$到$\mathbb{R}^{2n}$的一个光滑浸入。
:::

::: proof
由@prop:pou-compact-embedding，可取$M \subseteq \mathbb{R}^N$。假设$N > 2n + 1$。则$2n + 1 < N$，因此由@prop:pou-mini-sard，$\sigma$和$\tau$的像在$\mathbb{R}^N$中测度为零。它们的并集测度也为零，所以不是$\mathbb{R}^N \setminus \{ \mathbf{0} \}$的全部。选取一个向量，它不在两个像中，也不等于$\mathbf{0}$，再取$\mathbf{a}$为其长度为$1$的倍数。由于两个像都在数乘下封闭，$\mathbf{a}$不是$\sigma$或$\tau$的值。所以$\pi_{\mathbf{a}}$在$M$上的限制是到$\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$的单射浸入。由@thm:tcpt-homeomorphism，它是到其像上的同胚，因为$M$紧致。所以它是$M$到$\mathbb{R}^{N-1}$的嵌入。重复此过程，直到$N = 2n + 1$。

对于浸入，从$M \subseteq \mathbb{R}^{2n+1}$开始。映射$\tau$的定义域维数为$2n < 2n + 1$，因此其像的测度为零。一个位于其外的单位向量$\mathbf{a}$给出了$M$在$\mathbb{R}^{2n}$中的浸入$\pi_{\mathbf{a}}$。
:::

这是紧致流形的**惠特尼嵌入定理**。第一章问题的答案是肯定的：由坐标图定义的紧致流形与$\mathbb{R}^{2n+1}$中的一个子流形微分同胚，而抽象定义并未产生新的紧致流形。这仍然很重要。$\mathbb{R}P^2$和$SO(3)$无法自然地嵌入到欧几里得空间中，抽象定义使我们可以在不选择具体嵌入的情况下对其进行研究。

对于一条曲线，$n = 1$，该定理给出了它在$\mathbb{R}^3$中的嵌入和在$\mathbb{R}^2$中的浸入。曲线在$\mathbb{R}^3$中的割线方向可以填满方向球面上的一个开集，因为$\sigma$的定义域维数为$3$。因此，向平面的投影通常会出现交叉。切线方向构成曲线$\pm \gamma'(t)/\lVert \gamma'(t) \rVert$在$S^2$上的一个测度为零的集合，沿任何其他方向的投影都是浸入。@fig:pou-whitney-projection以三叶结展示了这一点。

::: figure fig:pou-whitney-projection {fig=g4-pou-whitney-projection width=1.0}
(a) $\mathbb{R}^3$中的三叶结$\gamma$。(b) 方向球面带两条曲线$\pm \gamma'/\lVert \gamma' \rVert$，即切方向构成的集合，是零测集。沿避开这些曲线的方向作投影，是一个浸入。(c) 把结沿避开曲线的方向投影到平面：得到一条有三次自交的闭浸入曲线。三叶结到任何平面的投影都不是单射。
:::

证明给出了不止一个方向：几乎每一个方向都适用。因此，对投影作微小改变后它仍保持嵌入性。@exr:pou-compute估计了三叶结在$S^2$的网格上的不良方向的测度。

## 一般定理

@thm:pou-whitney的两个改进是正确的，我们不加证明地陈述它们。

第一个去掉紧致性。设$M$为一个光滑的$n$维流形，不紧致。用同样的方法，在$M$的可数多个紧致部分上使用截断函数，可得到一个映入$\mathbb{R}^{2n+1}$的单射浸入。它未必是其像上的同胚。为解决这个问题，增加一个光滑的耗尽函数$f$（@prop:pou-exhaustion）作为额外坐标：映射$(F, f)$是正常的，且正常的单射浸入是嵌入，其像是闭集。通过更细致地选择投影方式，每一个光滑的$n$维流形都能作为闭子集光滑嵌入到$\mathbb{R}^{2n+1}$中[@whitney1936]，[@lee2013，定理6.15]。

第二个降低了维数。惠特尼于1944年证明，每一个光滑$n$维流形可嵌入到$\mathbb{R}^{2n}$中[@whitney1944]。同年，他在另一篇论文中证明，当$n > 1$时，它可浸入到$\mathbb{R}^{2n-1}$中。这便是强惠特尼嵌入定理。其证明通过一种现在称为惠特尼技巧的方法，逐个消除浸入在$\mathbb{R}^{2n}$中的重合点。对于$n = 2$和$\mathbb{R}P^2$，界$2n = 4$是最优的，我们现在来说明这一点。

## 四维射影平面

::: proposition prop:pou-rp2-r4 (一个射影平面的嵌入) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
映射$G \colon S^2 \to \mathbb{R}^4$、$G(x, y, z) = (x^2 - y^2, \ xy, \ xz, \ yz)$满足$G(-\mathbf{p}) = G(\mathbf{p})$。映射$F \colon \mathbb{R}P^2 \to \mathbb{R}^4$带有$F([\mathbf{p}]) = G(\mathbf{p})$是一个光滑嵌入。
:::

::: proof
$G$的每个分量都是二次型，所以$G(-\mathbf{p}) = G(\mathbf{p})$，且$F$是良定义的。由于商映射$\pi \colon S^2 \to \mathbb{R}P^2$是局部微分同胚（@prop:tgt-double-cover），且$F \circ \pi = G$，映射$F$是光滑的；当$G$是浸入时，它也是浸入。

$F$是单射。设$G(\mathbf{p}) = G(\mathbf{q})$，其中$\mathbf{p} = (x, y, z)$。用复数表示，$(x + iy)^2 = (x^2 - y^2) + 2ixy$，因此$G(\mathbf{p})$决定了$(x + iy)^2$。由此得到$x + iy$（差一个符号）、$x^2 + y^2$，进而得到$z^2 = 1 - x^2 - y^2$。若$z = 0$，则$\mathbf{p} = (x, y, 0)$在差一个符号的意义下已知。若$z \ne 0$，选择$z$的符号；于是由后两个分量可知$x = xz/z$和$y = yz/z$。两种情形下都有$\mathbf{q} = \pm \mathbf{p}$，所以$[\mathbf{q}] = [\mathbf{p}]$。

$G$是浸入映射。设$\mathbf{v} = (v^1, v^2, v^3)$在$\mathbf{p}$处与$S^2$相切，因此$\mathbf{p} \cdot \mathbf{v} = 0$，并假设$dG_{\mathbf{p}}(\mathbf{v}) = 0$：
$$ 2(x v^1 - y v^2) = 0 , \quad y v^1 + x v^2 = 0 , \quad z v^1 + x v^3 = 0 , \quad z v^2 + y v^3 = 0 . $$
前两个方程说明 $(x + iy)(v^1 + iv^2) = 0$。若 $x + iy \ne 0$，则 $v^1 = v^2 = 0$，后两个方程给出 $x v^3 = y v^3 = 0$，因此 $v^3 = 0$。若 $x = y = 0$，则 $z = \pm 1$，后两个方程给出 $v^1 = v^2 = 0$，且 $\mathbf{p} \cdot \mathbf{v} = z v^3 = 0$ 得到 $v^3 = 0$。所以 $dG_{\mathbf{p}}$ 在 $T_{\mathbf{p}}S^2$ 上是单射的。

$\mathbb{R}P^2$是紧致的，因为它是$S^2$的像。所以，由@thm:tcpt-homeomorphism可知，单射浸入$F$是嵌入。
:::

$\mathbb{R}P^2$不能嵌入$\mathbb{R}^3$。第九章证明，$\mathbb{R}^{n+1}$中的每个紧致超曲面都是可定向的，而$\mathbb{R}P^2$不可定向。它能浸入$\mathbb{R}^3$。@thm:pou-whitney只给出$\mathbb{R}^{2n} = \mathbb{R}^4$中的浸入，而强定理给出$\mathbb{R}^{2n-1} = \mathbb{R}^3$中的浸入。博伊于1901年作为希尔伯特的学生发现了这样的浸入[@boy1903]。三叶结图@fig:pou-boy画出了它。该曲面沿一条闭合曲线与自身相交，这条曲线有三个环，且这三个环都经过一个三重点。

::: figure fig:pou-boy {fig=g4-pou-boy width=1.0}
博伊曲面是$\mathbb{R}P^2$在$\mathbb{R}^3$中的浸入，按布莱恩特与库斯纳的参数化绘制，从两个方向观察。（a）沿其三重对称轴方向观察。（b）从侧面观察。它没有边界，也没有奇点，但沿曲线与自身相交。
:::

::: check chk:pou-whitney
1. 对于$S^1$使用两个立体投影坐标图，写出映射@eq:pou-compact-embedding。它落在哪个$\mathbb{R}^N$中？
2. 圆$x^2 + y^2 = 1$、$z = 0$在$\mathbb{R}^3$中的哪些投影到一个平面上是单射的？哪些是浸入？
3. 计算 $G(\mathbf{p})$ 在 @prop:pou-rp2-r4 中对于 $\mathbf{p} = (1, 0, 0)$、$(0, 1, 0)$ 和 $(0, 0, 1)$ 的值。
:::
