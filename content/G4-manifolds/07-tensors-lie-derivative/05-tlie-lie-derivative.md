---
title: 李导数
---

向量场$X$沿其流$\theta$移动$M$上的点，并随之移动$M$上的每一个对象：函数、向量场和张量场。李导数是该对象在此运动下的变化率。为比较$\theta_t(p)$处的对象与$p$处的对象，我们通过流将其拉回至$p$。

## 沿流拉回

设$X$是$M$上的光滑向量场，流为$\theta \colon \mathcal{D} \to M$（@def:vff-flow）。流定义域$\mathcal{D}$是开集且包含$\{0\} \times M$，因此对每个$p$，存在开集$V \ni p$和$\varepsilon > 0$，使得$(-\varepsilon, \varepsilon) \times V \subseteq \mathcal{D}$。对于$\lvert t \rvert < \varepsilon$，由@thm:vff-fundamental-flows，$\theta_t$是将包含$V$的开集与其像集之间的微分同胚。因此，在$V$的各点处，以下拉回均有定义。

- 对于一个函数 $f$：$(\theta_t^* f)(p) = f(\theta_t(p))$。
- 对于向量场 $Y$: $(\theta_t^* Y)_p = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big)$，在 $\theta_t(p)$处的向量被带回 $p$。
- 对于协变$k$-张量场$A$：$(\theta_t^* A)_p(v_1, \dots, v_k) = A_{\theta_t(p)}\big( d(\theta_t)_p v_1, \dots, d(\theta_t)_p v_k \big)$，如@eq:tlie-pullback-tensor所示。

每种情况下，$(\theta_t^* \cdot)_p$对所有$t$都位于一个向量空间中：$\mathbb{R}$，$T_pM$或$T^k(T_p^*M)$。因此，我们可以对其在$t$中求导。

::: definition def:tlie-lie-derivative (李导数) {lean="none: Mathlib has the Lie bracket of vector fields, but not the Lie derivative of tensor fields"}
设$X$是$M$上的光滑向量场，流为$\theta$。光滑函数$f$、光滑向量场$Y$或光滑协变张量场$A$沿$X$的**李导数**为
$$ (\mathcal{L}_X f)(p) = \frac{d}{dt}\Big|_{t = 0} f(\theta_t(p)) , \qquad (\mathcal{L}_X Y)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* Y)_p , \qquad (\mathcal{L}_X A)_p = \frac{d}{dt}\Big|_{t = 0} (\theta_t^* A)_p . $$ {#eq:tlie-lie-derivative}
:::

这些导数存在且光滑。在包含$p$的坐标图中，$(\theta_t^* A)_{\mathbf{x}}$的分量为
$$ (\theta_t^* A)_{i_1 \dots i_k}(\mathbf{x}) = \sum_{j_1, \dots, j_k} A_{j_1 \dots j_k}(\theta_t(\mathbf{x})) \, \frac{\partial \theta_t^{j_1}}{\partial x^{i_1}}(\mathbf{x}) \cdots \frac{\partial \theta_t^{j_k}}{\partial x^{i_k}}(\mathbf{x}) , $$
其中应用了@prop:tlie-change-of-components于$\theta_t$。流在$(t, \mathbf{x})$中是光滑的，故这些分量在$(t, \mathbf{x})$中光滑。它们在$t$中于$t = 0$处的导数在$\mathbf{x}$中光滑。对$\theta_t^* Y$的分量$D\theta_{-t}(\theta_t(\mathbf{x})) \, Y(\theta_t(\mathbf{x}))$同理。因此$\mathcal{L}_X A$是与$A$同阶的光滑张量场，而$\mathcal{L}_X Y$是光滑向量场。

对于函数，$t \mapsto \theta_t(p)$是过$p$的积分曲线，其在$0$处的速度为$X_p$。因此$(\mathcal{L}_X f)(p) = X_p f$，且
$$ \mathcal{L}_X f = Xf . $$ {#eq:tlie-lie-function}

## 向量场

在向量场上，李导数是第五章的括号。@prop:vff-lie-derivative在坐标下证明了这一点。这里给出一个不依赖坐标的证明，通过在函数上检验两边来验证。

::: theorem thm:tlie-lie-bracket (向量场的李导数) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
对于在$M$上的光滑向量场$X$和$Y$，有$\mathcal{L}_X Y = [X, Y]$。
:::

::: proof
固定$p$和定义在$M$上的光滑函数$f$。两边在$p$处都是$T_pM$中的向量，因此只需证明它们在$f$上相等。向量$(\theta_t^* Y)_p$作用于$f$的方式为
$$ (\theta_t^* Y)_p f = d(\theta_{-t})\big( Y_{\theta_t(p)} \big) f = Y_{\theta_t(p)}(f \circ \theta_{-t}) . $$
将向量作用于$f$是一个线性映射$T_pM \to \mathbb{R}$，因此它与$t$中的导数可交换，且$(\mathcal{L}_X Y)_p f$是$t$的函数在$t = 0$处的导数。
$$ H(t, s) = Y_{\theta_t(p)}(f \circ \theta_{-s}) = \big( Y (f \circ \theta_{-s}) \big)(\theta_t(p)) $$
其中$(t, s)$在$(0, 0)$附近。映射$(s, q) \mapsto f(\theta_{-s}(q))$是光滑的，故在坐标图中$Y(f \circ \theta_{-s})(q) = \sum_i Y^i(q) \, \partial_i (f \circ \theta_{-s})(q)$关于$(s, q)$光滑，从而$H$光滑。由链式法则，$t \mapsto H(t, t)$在$0$处的导数为$\partial_t H(0, 0) + \partial_s H(0, 0)$。又$H(t, 0) = (Yf)(\theta_t(p))$，故由@eq:tlie-lie-function得$\partial_t H(0, 0) = X_p(Yf)$。对于另一项，$s$中的偏导数与坐标图中的偏导数可交换，且
$$ \partial_s H(0, s) \big|_{s = 0} = Y_p\Big( \frac{\partial}{\partial s}\Big|_{s = 0} f \circ \theta_{-s} \Big) = Y_p(-Xf) . $$
所以 $(\mathcal{L}_X Y)_p f = X_p(Yf) - Y_p(Xf) = [X, Y]_p f$。
:::

由此可得$\mathcal{L}_X Y = -\mathcal{L}_Y X$，这一点从定义本身并不显然。对于$\mathbb{R}^n$上的$X = \partial/\partial x$，流是平移，$\theta_t^* Y$是场$Y$沿$t$平移后的结果，且$\mathcal{L}_X Y = \partial Y/\partial x$如@exr:tlie-bracket-translation所示。@fig:tlie-lie-derivative展示了流使向量转向的情形。

::: figure fig:tlie-lie-derivative {fig=g4-tlie-lie-derivative width=1.0}
常向量场$Y = \partial_x$沿平面旋转场$X = -y \, \partial_x + x \, \partial_y$在$p = (1, 0)$处的李导数。(a) 过$p$的$X$的流线，点$\theta_t(p)$处在$t = 0$、$0.5$和$1$时的向量$Y$，以及由旋转$-t$即$d\theta_{-t}$把这些向量拉回$p$。(b) 在$p$处，拉回向量的端点$(\cos t, -\sin t)$在单位圆上移动。它们在$t = 0$时的速度为$(\mathcal{L}_X Y)_p = (0, -1) = [X, Y]_p$。
:::

## 坐标中的张量场

设$A$是$\mathbb{R}^n$的开集上的$2$-张量场，则李导数有用$A$和$X$的分量表示的公式。也将$A$记作矩阵$(A_{ij})$。流满足$\theta_t(\mathbf{x}) = \mathbf{x} + tX(\mathbf{x}) + O(t^2)$。其导数满足$\partial_t D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$，故$D\theta_t(\mathbf{x}) = I + t \, DX(\mathbf{x}) + O(t^2)$。$\theta_t^* A$在$\mathbf{x}$处的矩阵为$D\theta_t(\mathbf{x})^{\mathsf T} \, A(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$，其在$t = 0$处的导数为$DX^{\mathsf T} A + \sum_k X^k \, \partial_k A + A \, DX$。按分量写，
$$ (\mathcal{L}_X A)_{ij} = \sum_k \Big( X^k \, \frac{\partial A_{ij}}{\partial x^k} + A_{kj} \, \frac{\partial X^k}{\partial x^i} + A_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) . $$ {#eq:tlie-lie-2-tensor}
第一项是各分量沿$X$的变化。其余两项反映流如何拉伸和旋转坐标向量。在流形的坐标图中同一公式成立，因为$X$局部代表的流就是该流的局部代表。

::: example ex:tlie-round-rotation (沿旋转的圆度量)
设$Z = (-y, x, 0)$为$S^2$绕$z$轴的旋转场（@ex:vff-sphere-rotation）。其流$\theta_t$是转角$t$的旋转，是圆度量$g$的等距变换（@ex:tlie-sphere-isometries）。因此对所有$t$有$\theta_t^* g = g$，且$\mathcal{L}_Z g = 0$。

这个公式得到相同的结果。在立体投影图上，$Z$是场$-v \, \partial_u + u \, \partial_v$（@eq:vff-stereographic-rotation），且$g = \lambda \, (du^2 + dv^2)$，其中$\lambda = 4/(1 + u^2 + v^2)^2$。函数$\lambda$只依赖于$u^2 + v^2$，所以$Z\lambda = -v\lambda_u + u\lambda_v = 0$。矩阵$DZ$的两行是$(0, -1)$和$(1, 0)$，所以$DZ^{\mathsf T} + DZ = 0$。由@eq:tlie-lie-2-tensor可知，$\mathcal{L}_Z g = (Z\lambda) I + \lambda (DZ^{\mathsf T} + DZ) = 0$。
:::

同一投影图上的缩放场$S = u \, \partial_u + v \, \partial_v$有$DS = I$和$S\lambda = -16(u^2 + v^2)/D^3$，其中$D = 1 + u^2 + v^2$。所以$\mathcal{L}_S g = 8(1 - u^2 - v^2) D^{-3} (du^2 + dv^2)$，它不等于$0$。它的流把$S^2$上的点推离南极，并改变长度。

::: check chk:tlie-lie-derivative
1. 设$X = x \, \partial_x$在$\mathbb{R}$上，其流为$\theta_t(x) = e^t x$。由流计算$f(x) = x^2$的$\mathcal{L}_X f$，并与$Xf$比较。
2. 设$X = x \, \partial_y$在$\mathbb{R}^2$上，其流为$\theta_t(x, y) = (x, y + tx)$。计算$\theta_t^* dx$和$\theta_t^* dy$，再计算$\mathcal{L}_X dx$和$\mathcal{L}_X dy$。
3. 设$S = x \, \partial_x + y \, \partial_y$在$\mathbb{R}^2$上。求$\theta_t^* (dx^2 + dy^2)$和$\mathcal{L}_S (dx^2 + dy^2)$。
:::
