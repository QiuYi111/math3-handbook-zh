---
title: 值域与暂态增长
---

特征值决定$k$和$t$较大时$A^k$和$e^{tA}$的行为，但对非正规矩阵，它们对中等大小的$k$和$t$说明不了什么。值域控制$t$较小时$e^{tA}$的行为，Kreiss定理把矩阵的幂与伪谱联系起来。

## 值域

::: definition def:ept-field-of-values (值域)
$A$的**值域**（也称数值范围）是如下集合：
$$ W(A) = \{ x^{*} A x : x \in \mathbb{C}^n, \ \lVert x \rVert = 1 \} . $$
:::

::: proposition prop:ept-spectrum-in-field (基本性质)
设$A$是$n \times n$矩阵。

1. $A$的每一个特征值都在$W(A)$中。
2. $W(A)$是紧集，对酉矩阵$U$有$W(U^{*} A U) = W(A)$，对复数$\alpha$和$\beta$有$W(\alpha A + \beta I) = \alpha W(A) + \beta$。
3. 若$A$是正规矩阵，$W(A)$是其特征值的凸包。若$A$是Hermite矩阵，则$W(A) = [\lambda_n, \lambda_1]$。
:::

::: proof
对于满足$A x = \lambda x$的单位特征向量$x$，有$x^{*} A x = \lambda$，这就证明了第一个结论。其余结论见@exr:ept-field-basic。
:::

对于$2 \times 2$矩阵，$W(A)$有精确的描述。

::: proposition prop:ept-elliptical-range (椭圆盘定理)
设$A$为$2 \times 2$，其特征值为$\lambda_1$和$\lambda_2$。则$W(A)$是焦点为$\lambda_1$和$\lambda_2$、短轴长度为$\operatorname{dep}(A)$的闭合椭圆盘。若$\operatorname{dep}(A) = 0$，则为从$\lambda_1$到$\lambda_2$的线段。
:::

::: proof
由酉Schur型可得$A = Q \begin{pmatrix} \lambda_1 & c \\ 0 & \lambda_2 \end{pmatrix} Q^{*}$，其中$\lvert c \rvert = \operatorname{dep}(A)$。平移、旋转和对角酉相似变换会以同样的方式改变焦点和$W(A)$（@prop:ept-spectrum-in-field），所以可设$A = \begin{pmatrix} a & b \\ 0 & -a \end{pmatrix}$，且$a, b \ge 0$。

除去模为1的因子，每个单位向量都可写成$x = (\cos t, e^{i \varphi} \sin t)$，其中$0 \le t \le \pi / 2$。令$s = 2 t$，$B = b / 2$，则
$$ x^{*} A x = a \cos s + B \sin s \, e^{i \varphi} , \qquad 0 \le s \le \pi . $$ {#eq:ept-2x2-field}
设该点为$u + i v$，并令$R^{2} = a^{2} + B^{2}$。我们断言$W(A)$就是由$u^{2} / R^{2} + v^{2} / B^{2} \le 1$给出的集合$\mathcal{E}$，其焦点为$\pm a$，短轴长为$2 B = \operatorname{dep}(A)$。

$W(A) \subseteq \mathcal{E}$：由Cauchy-Schwarz不等式，$u^{2} = (a \cos s + B \sin s \cos \varphi)^{2} \le R^{2} (\cos^{2} s + \sin^{2} s \cos^{2} \varphi)$。所以$u^{2} / R^{2} \le 1 - \sin^{2} s \sin^{2} \varphi = 1 - v^{2} / B^{2}$。

$\mathcal{E} \subseteq W(A)$：固定$s$后，点@eq:ept-2x2-field构成以$a \cos s$为圆心、半径为$B \sin s$的圆。点$(u, v)$在这个圆上当且仅当$h = u^{2} + v^{2} - B^{2} - 2 a u \gamma + R^{2} \gamma^{2}$为零，其中$\gamma = \cos s$。当$\gamma = \pm 1$时，$h = (u \mp a)^{2} + v^{2} \ge 0$。当$\gamma = a u / R^{2}$时，$h = B^{2} (u^{2} / R^{2} + v^{2} / B^{2} - 1) \le 0$在$\mathcal{E}$上。所以$h$有零点。若$b = 0$，这些点填满线段$[-a, a]$。
:::

::: theorem thm:ept-toeplitz-hausdorff (托普利茨与豪斯多夫)
每个方阵的值域都是凸集。
:::

::: proof
设$z_1 = x_1^{*} A x_1$和$z_2 = x_2^{*} A x_2$的单位向量为$x_1$和$x_2$，且二者互不为倍数。设$n \times 2$矩阵$P$的列向量正交归一，分别张成$x_1$和$x_2$。张成空间中的单位向量为$P w$（其中$\lVert w \rVert = 1$）和$(P w)^{*} A (P w) = w^{*} P^{*} A P w$。因此$W(P^{*} A P)$是$W(A)$的子集，包含$z_1$和$z_2$。由@prop:ept-elliptical-range可知它是凸集，所以包含从$z_1$到$z_2$的线段。
:::

## 计算边界

由于 $\operatorname{Re} x^{*} A x = x^{*} H x$ 与 $H = (A + A^{*}) / 2$，$W(A)$ 上最大的实部为 $\lambda_1(H)$，出现在 $H$ 的单位特征向量 $x$ 处。将 $A$ 旋转 $e^{-i \phi}$ 可得到其他方向（@exr:ept-support）。

::: algorithm alg:ept-field-boundary (值域的边界)
1. 对于$\phi = 2 \pi k / m$、$k = 0, \dots, m - 1$：
2. | $H \leftarrow (e^{-i \phi} A + e^{i \phi} A^{*}) / 2$
3. | $x \leftarrow$ 属于$H$的最大特征值的单位特征向量
4. | $z_k \leftarrow x^{*} A x$
5. 返回点$z_0, \dots, z_{m - 1}$，按逆时针顺序排列
:::

`FieldBoundary`在`examples/C3/pspec/`中将$H = P + i Q$写成一个实对称矩阵，其块为$P$、$-Q$、$Q$和$P$，该矩阵的特征值重复出现两次，并采用雅可比求解器。@fig:ept-field展示了两个特征值域。

::: figure fig:ept-field {fig=c3-ept-field width=0.9}
(a) $W(A)$ 对于行$(1, 2)$和$(0, 3)$：椭圆盘$(u - 2)^{2} / 2 + v^{2} \le 1$（着重色），焦点为 1 和 3（黑色）。灰点是$x^{*} A x$，对应 400 个随机单位向量$x$。(b) 一个 8 阶随机实矩阵$R$：由 180 个方向求得的$W(R)$边界，以及特征值。数值横坐标为$0.548$（虚线），与特征值的$0.427$对比。数值半径为$0.723$，且 $\lVert R \rVert = 0.954$。
:::

## 数值横坐标与指数

**数值横坐标** $\omega(A) = \max \operatorname{Re} W(A) = \lambda_1(H)$控制$e^{tA}$的起始阶段：
$$ \lVert e^{tA} \rVert \le e^{t \omega(A)} \quad (t \ge 0) , \qquad \frac{d}{dt} \lVert e^{tA} \rVert \Big|_{t = 0^{+}} = \omega(A) . $$ {#eq:ept-omega}
对于上界，$x(t) = e^{tA} x_0$有$\frac{d}{dt} \lVert x \rVert^{2} = 2 \operatorname{Re} x^{*} A x \le 2 \omega(A) \lVert x \rVert^{2}$。对于斜率，$(I + t A)^{*} (I + t A) = I + 2 t H + t^{2} A^{*} A$的最大特征值是$1 + 2 t \omega(A) + O(t^{2})$。

谱横坐标$\alpha(A) = \max \operatorname{Re} \lambda_i \le \omega(A)$控制$e^{tA}$在$t \to \infty$时的行为。若$\alpha(A) < 0 < \omega(A)$，范数先增大后减小，这称为**瞬时增长**。正规矩阵没有这种现象，因为$\lVert e^{tA} \rVert = e^{t \alpha(A)}$且$\lVert A^k \rVert = \rho(A)^k$。

## 幂与克雷伊斯矩阵定理

对于幂次，当谱半径$\rho(A)$小于 1 时，$\lVert A^k \rVert \to 0$。 $\lVert A^k \rVert$能先上升的最大幅度（@fig:ept-transient）由Kreiss常数衡量。
$$ K(A) = \sup_{\lvert z \rvert > 1} (\lvert z \rvert - 1) \, \lVert (z I - A)^{-1} \rVert . $$ {#eq:ept-kreiss}
就伪谱而言，当$\Lambda_\varepsilon(A)$包含一个具有$\lvert z \rvert > 1 + \eta$的点时，$K(A) > \eta / \varepsilon$成立。

::: theorem thm:ept-kreiss (Kreiss 矩阵定理)
对于每一个 $n \times n$ 矩阵 $A$，
$$ K(A) \le \sup_{k \ge 0} \lVert A^k \rVert \le e \, n \, K(A) . $$
:::

对于下界，有 $M = \sup_k \lVert A^k \rVert < \infty$。对于 $\lvert z \rvert > 1$，Neumann 级数 $(z I - A)^{-1} = \sum_{k \ge 0} A^k / z^{k + 1}$ 的范数至多为 $M / (\lvert z \rvert - 1)$。上界更难（@exr:ept-kreiss）。

::: figure fig:ept-transient {fig=c3-ept-transient width=0.9}
(a) $\lVert A^k \rVert$ 对于行$(0.9, 5)$和$(0, 0.8)$。它在$k = 6$时上升到$13.48$，然后衰减。虚线曲线为$0.9^{k}$，即谱半径的衰减速率。虚线为$K(A) = 8.61$。(b) $\lVert e^{tB} \rVert$ 对于$B = A - I$，其谱横坐标为$-0.1$。它的初始斜率为$\omega(B) = 2.35$（黑色段），并在$t = 6.9$附近、大小为$12.5$处达到峰值。
:::

在（a）图中，@thm:ept-kreiss的边界为$8.61 \le 13.48 \le 46.8$。特征值并不表明增长了13倍。值域预测了$\lVert e^{tB} \rVert$的开始，伪谱对其大小进行了约束。

::: check chk:ept-field
1. 求$A = \operatorname{diag}(1, i)$的$W(A)$和$\omega(A)$。
2. 具有行$(0, 2)$和$(0, 0)$的矩阵，其$\omega(A)$是什么？它说明了小$t$时的$\lVert e^{tA} \rVert$是怎样的？
3. 由Neumann级数证明：当$\lvert z \rvert > \lVert A \rVert$时，$\lVert (z I - A)^{-1} \rVert \le 1 / (\lvert z \rvert - \lVert A \rVert)$。这说明了$\Lambda_\varepsilon(A)$的什么？
:::
