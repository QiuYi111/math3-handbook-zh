---
title: 高斯定律与守恒定律
---

高斯定理将关于每一个闭合曲面的陈述转化为关于每一个点的陈述。物理中会双向使用它。在本节中，我们以这种方式推导出三条定律：电场的高斯定律、流体的连续性方程以及热传导方程。

我们需要一个引理：连续函数由它在小盒上的积分所确定。

::: lemma lem:sg-zero-integral (积分为零的函数)
设 $g$ 在开集 $U \subseteq \mathbb{R}^3$ 上连续，且对 $U$ 中的每个盒子 $Q$ 都有 $\iiint_Q g \, dV = 0$。则 $g = 0$ 在 $U$ 上成立。
:::

::: proof
假设在$U$中的点$\mathbf{p}$处有$g(\mathbf{p}) > 0$。由连续性，在$U$中存在一个以$\mathbf{p}$为中心的小立方体$Q$，使得$g > g(\mathbf{p})/2$在其中成立。于是有$\iiint_Q g \, dV \ge \frac{1}{2} g(\mathbf{p}) \operatorname{vol}(Q) > 0$，这与假设矛盾。若$g(\mathbf{p}) < 0$，对$-g$用同样的论证。
:::

::: lean lem:sg-zero-integral
:::

## 高斯定律

我们采用这样的单位制：位于点$\mathbf{p}$的点电荷$q$产生的电场为
$$ \mathbf{E}(\mathbf{x}) = q \, \frac{\mathbf{x} - \mathbf{p}}{\lVert \mathbf{x} - \mathbf{p} \rVert^3} , \quad \mathbf{x} \ne \mathbf{p} . $$
这是库仑定律。在国际单位制中，有一个额外的常数因子。多个电荷产生的电场是它们各自电场的总和。@fig:sg-gauss-law展示了一个闭合曲面，其中包含一个内部电荷和一个外部电荷。

::: figure fig:sg-gauss-law {fig=n2-gauss-law width=0.75}
穿过闭合曲面$\partial W$的一个截面，内有电荷$q_1$，外有电荷$q_2$，并画出每个电荷的电场线。$q_1$的每条电场线都从$\partial W$向外穿出。碰到$\partial W$的每条$q_2$的电场线，进入$W$后又从中离开。虚线圆是围绕$q_1$的小球，用于证明@prop:sg-gauss-law。
:::

::: proposition prop:sg-gauss-law (高斯定律) {lean="none: the proof needs Gauss's theorem in general, which this library has not stated yet"}
设$W$为如@thm:gauss-general所示的立体，$\mathbf{p}_1, \dots, \mathbf{p}_k$是不在$\partial W$上的点，带电荷$q_1, \dots, q_k$，$\mathbf{E}$是这些电荷的电场。则
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \sum_{\mathbf{p}_i \in W} q_i . $$ {#eq:sg-gauss-law}
:::

::: proof
两边都是对电荷求和，所以只需对一个位于点$\mathbf{p}$的电荷$q$证明这个公式。由@ex:sg-radial平移到点$\mathbf{p}$后，该电场在每一点$\mathbf{x} \ne \mathbf{p}$处的散度为 0。

如果$\mathbf{p}$不在$W$内，则该电场在包含$W$的开集上属于$C^1$类，由@thm:gauss-general得通量为 0。若$\mathbf{p}$在$W$内，由于它不在$\partial W$上，它就位于$W$内部。取$\varepsilon > 0$足够小，使以$\mathbf{p}$为中心、半径为$\varepsilon$的闭球$B$落在$W$内。令$W'$为$W$去掉$B$的内部所得。它的边界是$\partial W$加上球面$\partial B$，在$\partial B$上，$W'$的外法向指向$\mathbf{p}$。该电场在$W'$附近属于$C^1$类，所以从$W'$穿出的通量为 0：
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS - \iint_{\partial B} \mathbf{E} \cdot \frac{\mathbf{x} - \mathbf{p}}{\varepsilon} \, dS = 0 . $$
第二个积分是从电荷周围球面穿出的通量，由@ex:surf-inverse-square可知它等于$4\pi q$。
:::

这个陈述是**高斯定律**。通量只取决于封闭面内的电荷，而与表面的形状或电荷的位置无关。位于外部的电荷不产生贡献，因为每一条进入固体的电场线也会离开固体。

设电荷按连续密度$\rho$分布，即单位体积内的电荷量。高斯定律于是写成$\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_W \rho \, dV$。若$\mathbf{E}$属于$C^1$类，高斯定理把左边化为$\iiint_W \operatorname{div} \mathbf{E} \, dV$。这对每个小盒$W$都成立，所以由@lem:sg-zero-integral得
$$ \operatorname{div} \mathbf{E} = 4\pi \rho . $$ {#eq:sg-gauss-law-local}
这是定律在一点处的形式，是麦克斯韦方程组中的第一个方程。对引力也一样成立：把$\rho$换成质量密度，并加一个负号，因为质量相互吸引。

## 连续性方程

设流体在点$\mathbf{x}$、时刻$t$处的密度为$\rho(\mathbf{x}, t)$，速度场为$\mathbf{u}(\mathbf{x}, t)$。向量$\rho \mathbf{u}$是[质量通量]{.idx}：由@sec:surf-flux，单位时间内穿过一小块面积的质量为$\rho \mathbf{u} \cdot \mathbf{n} \, dS$。@fig:sg-continuity-equation画出了一个小盒中的质量平衡。

::: figure fig:sg-continuity-equation {fig=n2-continuity-equation width=0.7}
从上方看一个边长分别为$\Delta x$、$\Delta y$、$\Delta z$的小盒中的质量平衡。流体从左侧面流入，在$x$处的质量通量为$\rho u_1$；从右侧面流出，在$x + \Delta x$处的质量通量为$\rho u_1$。两者之差乘以该面的面积，近似等于$\partial(\rho u_1)/\partial x \, \Delta x \, \Delta y \, \Delta z$。另外两对相对的面给出散度的另外两项。
:::

固定一个小盒$Q$。时刻$t$时$Q$中流体的质量是$M(t) = \iiint_Q \rho \, dV$。质量既不会产生也不会消失，所以$M$的减少速率等于质量通过$\partial Q$流出的速率：
$$ M'(t) = -\iint_{\partial Q} \rho \mathbf{u} \cdot \mathbf{n} \, dS = -\iiint_Q \operatorname{div}(\rho \mathbf{u}) \, dV , $$
由@thm:gauss-box。设$\rho$和$\mathbf{u}$属于$C^2$类。则可在积分号下求导：$M'(t) = \iiint_Q \partial \rho / \partial t \, dV$，依据@lem:tech-differentiate-under的证明，该证明对三重积分同样适用。所以对每个小盒$Q$都有$\iiint_Q \big( \partial \rho / \partial t + \operatorname{div}(\rho \mathbf{u}) \big) dV = 0$，再由@lem:sg-zero-integral得到**连续性方程**
$$ \frac{\partial \rho}{\partial t} + \operatorname{div}(\rho \mathbf{u}) = 0 . $$ {#eq:sg-continuity}
如果流体不可压缩，如同水几乎不可压缩一样，那么$\rho$是常数，方程变为$\operatorname{div} \mathbf{u} = 0$。此类流体的速度场是无散的，且$\mathbf{u}$通过每一个闭合曲面的通量为0：进入每个区域的水量等于离开的水量。

同样的论证适用于每一个守恒量：质量、电荷、能量。如果$c$是其密度，$\mathbf{J}$是其通量，则$\partial c / \partial t + \operatorname{div} \mathbf{J} = 0$。这样的方程称为[守恒定律]{.idx}。

## 热传导方程

设$T(\mathbf{x}, t)$为固体中的温度。单位体积的热能为$\kappa T$，其中常数$\kappa > 0$是材料单位体积的热容。热量从热处流向冷处，傅里叶定律说热流为$\mathbf{J} = -k \nabla T$，其中常数$k > 0$是导热系数。守恒定律$\kappa \, \partial T / \partial t + \operatorname{div} \mathbf{J} = 0$变为
$$ \kappa \frac{\partial T}{\partial t} = k \operatorname{div} \nabla T = k \, \Delta T , $$ {#eq:sg-heat}
因为$\operatorname{div} \nabla T = T_{xx} + T_{yy} + T_{zz}$是@def:harmonic的拉普拉斯算子。这就是**热传导方程**。不随时间变化的温度满足$\Delta T = 0$：它是调和函数。奥斯特罗格拉德斯基在研究这个方程时得出了高斯定理的这种形式，本章的注释会讲到。

::: check chk:sg-applications
1. 一个电荷$q$位于立方体$[-1, 1]^3$的中心。利用对称性和高斯定律，求它的电场通过立方体一个面的通量。
2. 一种流体的速度为$\mathbf{u} = (x, y, -2z)$。该流动是否与恒定密度相容？
:::
