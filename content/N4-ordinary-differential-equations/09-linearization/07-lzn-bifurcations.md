---
title: 平衡点的分岔
---

第一章研究了带参数 $r$ 的方程 $x' = f(x, r)$，并找出了相线发生变化时 $r$ 的值（即 @def:foe-bifurcation）。在平面情形中也会出现同样的问题，线性化提示我们该从哪里入手。本节说明，在双曲平衡点附近不会发生任何变化。然后介绍平衡点失去双曲性的两种最简单方式：一个特征值经过 $0$，或一对复特征值穿越虚轴。

## 双曲平衡点的持续性

设$\mathbf{f}(\mathbf{x}, \mu)$是$(\mathbf{x}, \mu)$上的$C^1$映射，且$\mathbf{p}_0$是$\mathbf{x}' = \mathbf{f}(\mathbf{x}, \mu_0)$的双曲平衡点。则$0$不是$D_{\mathbf{x}} \mathbf{f}(\mathbf{p}_0, \mu_0)$的特征值，因此该矩阵可逆。由@thm:implicit-function可知，存在$\mu_0$和$\mathbf{p}_0$的邻域以及一个$C^1$映射$\mu \mapsto \mathbf{p}(\mu)$，满足$\mathbf{p}(\mu_0) = \mathbf{p}_0$，使得当$\mu$接近$\mu_0$时，$\mathbf{p}(\mu)$是$\mathbf{p}_0$附近的唯一平衡点。$D_{\mathbf{x}} \mathbf{f}(\mathbf{p}(\mu), \mu)$的特征值是某个特征多项式的根，其系数连续依赖于$\mu$，因此这些特征值连续变化。当$\mu$接近$\mu_0$时，特征值都不会到达虚轴，且两侧的特征值个数保持不变。具有相同维数的$E^s$和$E^u$的两个双曲线性流是拓扑共轭的[@teschl2012，第9.3节]。因此，由@thm:lzn-hartman-grobman可知，当$\mu$在$\mu_0$附近变化时，$\mathbf{p}(\mu)$附近的相图类型不变。

因此，平衡点处的局部相图只有在平衡点非双曲的参数处才可能发生变化。在平面上，这意味着雅可比矩阵有特征值$0$，或有一对$\pm i\omega$，且$\omega > 0$。

## 鞍结分岔

这个系统
$$ x' = r - x^2 , \qquad y' = -y $$ {#eq:lzn-saddle-node}
由@prop:foe-saddle-node的鞍结方程和一个独立的衰减方程$y$组成。当$r < 0$时，它没有平衡点。当$r > 0$时，它有两个平衡点$(\pm \sqrt r, 0)$，其雅可比矩阵为
$$ \begin{pmatrix} -2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{at } (\sqrt r, 0) , \qquad \begin{pmatrix} 2\sqrt r & 0 \\ 0 & -1 \end{pmatrix} \quad \text{at } (-\sqrt r, 0) . $$
所以$(\sqrt r, 0)$是稳定结点，$(-\sqrt r, 0)$是鞍点。当$r$减小到$0$时，它们彼此靠近，并在$r = 0$处合并成唯一的平衡点$\mathbf{0}$；该点的雅可比矩阵$\operatorname{diag}(0, -1)$有特征值$0$。当$r < 0$时，两者都消失了。这是平面中的鞍结分岔：一个结点和一个鞍点一起产生，一维情形的名称现在用来描述这两个平衡点。对于许多系统，当一个实特征值经过$0$时，也会出现同样的情况。

## 霍普夫分岔

当一对复特征值穿越虚轴时，平衡点依隐函数定理得以保持，但由稳定焦点变为不稳定焦点。必须出现另一现象：那些现在离开平衡点的解仍被三阶项所束缚。模型例子是
$$ x' = \mu x - y - x(x^2 + y^2) , \qquad y' = x + \mu y - y(x^2 + y^2) . $$ {#eq:lzn-hopf-example}
在$\mathbf{0}$处，雅可比矩阵为$\begin{pmatrix} \mu & -1 \\ 1 & \mu \end{pmatrix}$，其特征值为$\mu \pm i$。如同@prop:lzn-center-fails的证明一样，极坐标满足
$$ r' = \mu r - r^3 , \qquad \theta' = 1 . $$
当 $\mu \le 0$ 时，对所有 $r > 0$ 都有 $r' < 0$，并且所有解都螺旋趋近于 $\mathbf{0}$；当 $\mu = 0$ 时，它们仍然螺旋趋近，但很慢，如 @prop:lzn-center-fails 中 $\varepsilon = -1$ 的情形所示。当 $\mu > 0$ 时，方程 $r' = r(\mu - r^2)$ 有平衡点 $r = \sqrt\mu$，并且由 @thm:foe-phase-line 可知，每个满足 $r_0 > 0$ 的解都趋向于它。因此，半径为 $\sqrt\mu$ 的圆是一条周期为 $2\pi$ 的周期轨道，除 $\mathbf{0}$ 外的所有解都从内部和外部螺旋趋近于它（@fig:lzn-hopf）。

::: figure fig:lzn-hopf {fig=n4-lzn-hopf width=1.0}
@eq:lzn-hopf-example 在 $\mu = -0.2$、$0$ 和 $0.2$ 时的系统。当 $\mu = -0.2$ 时，原点是稳定焦点，解快速螺旋趋近。当 $\mu = 0$ 时，线性化是中心，解仍然螺旋趋近，但很慢。当 $\mu = 0.2$ 时，原点是不稳定焦点，来自内部和外部的解都趋近于半径为 $\sqrt{0.2}$ 的周期轨道（强调）。
:::

**霍普夫分岔** 是从一个平衡点诞生周期轨道的现象，表现为一对复特征值穿越虚轴。该定理说明这个例子是典型的。

::: theorem thm:lzn-hopf (霍普夫分岔定理)
设$\mathbf{f}(\mathbf{x}, \mu)$是从$\mathbb{R}^2 \times \mathbb{R}$到$\mathbb{R}^2$的$C^\infty$映射，且对所有$\mu$都有$\mathbf{f}(\mathbf{0}, \mu) = \mathbf{0}$。假设$D_{\mathbf{x}} \mathbf{f}(\mathbf{0}, \mu)$的特征值为$\alpha(\mu) \pm i\omega(\mu)$，满足$\alpha(0) = 0$、$\omega(0) \ne 0$和$\alpha'(0) > 0$。在$\mathbf{0}$附近经过光滑坐标变换后，系统具有极坐标形式
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^4) , \qquad \theta' = \omega(\mu) + O(r) , $$
其中$a(\mu)$是连续函数。数$a = a(0)$由$\mathbf{f}(\cdot, 0)$在$\mathbf{0}$处的$2$阶和$3$阶导数决定。假设$a \ne 0$。若$a < 0$，则当$\mu > 0$ 较小时，$\mathbf{0}$ 附近恰有一条周期轨道；它吸引附近的解，其半径的主项为$\sqrt{\alpha'(0) \mu / |a|}$。若$\mu \le 0$ 较小，则不存在这样的轨道。若$a > 0$，则结论相同，只需把$\mu > 0$换成$\mu < 0$，此时周期轨道是排斥的。
:::

证明通过一系列多项式坐标变换将系统化为极坐标形式，然后像例题中那样比较$r'$与$\alpha r + a r^3$。证明见@marsden1976，其中还收录了霍普夫1942年论文的译文。对于@eq:lzn-hopf-example 且 $\alpha(\mu) = \mu$、$\omega = 1$、$a = -1$，半径恰为$\sqrt\mu$。情形$a < 0$称为超临界。在亚临界情形$a > 0$中，例如$r' = \mu r + r^3$，当$\mu < 0$ 时，一条半径为$\sqrt{-\mu}$ 的排斥周期轨道包围着稳定焦点。当$\mu \to 0$ 时，它收缩到平衡点上；当$\mu > 0$ 时，附近的解完全离开该邻域（@exr:lzn-hopf-polar）。吸引或排斥邻近解的周期轨道是第12章的主题。

::: check chk:lzn-bifurcations
1. 对于哪些$r$，$x' = r + x^2$、$y' = -y$ 有平衡点？各是什么类型？
2. 对于@eq:lzn-hopf-example与$\mu = 0.25$，周期轨道的半径和周期是多少？
3. 为何在$\mu$变化时，若特征值始终不落在虚轴上，就不会出现靠近稳定焦点的周期轨道？
:::
