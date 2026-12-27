---
title: 梯度与升、降映射
---

在 N2 中，函数在 $\mathbb{R}^n$ 上的梯度是由它的各偏导数组成的向量，微分是线性映射 $\mathbf{v} \mapsto \nabla f \cdot \mathbf{v}$。点积把余向量 $df_{\mathbf{p}}$ 变成向量 $\nabla f(\mathbf{p})$。在流形上没有点积，所以 $df$ 没有与之对应的向量。黎曼度量为它提供了一个。

## 降低和升高指标

设$V$是一个带有内积$\langle \cdot, \cdot \rangle$的向量空间。每个向量$v$给出余向量$v^\flat = \langle v, \cdot \rangle$。映射$v \mapsto v^\flat$作为从$V$到$V^*$的映射是线性的且是单射，因为当$v \ne 0$时，$v^\flat(v) = \lvert v \rvert^2 > 0$。两个空间的维数相同，所以它是同构。记它的逆为$\omega \mapsto \omega^\sharp$：$\omega^\sharp$是满足对所有$w$都有$\langle \omega^\sharp, w \rangle = \omega(w)$的向量。在使内积的矩阵为$G = (g_{ij})$、其逆矩阵为$G^{-1} = (g^{ij})$的基下，
$$ (v^\flat)_i = \sum_j g_{ij} \, v^j , \qquad (\omega^\sharp)^i = \sum_j g^{ij} \, \omega_j . $$ {#eq:tlie-musical}
向量的分量指标写在上方，余向量的分量指标写在下方，所以$\flat$把指标降下来，$\sharp$把指标升上去。在正交归一基下$G = I$，这两个映射保持分量不变。

设$(M, g)$为黎曼流形。在每个切空间上，$g_p$给出映射$\flat \colon T_pM \to T_p^*M$和$\sharp \colon T_p^*M \to T_pM$。在坐标图中，它们由@eq:tlie-musical给出，其中$g_{ij}$是光滑的，$g^{ij}$也是光滑的，这来自用余子式和行列式表示的逆矩阵公式。所以$\flat$是光滑映射$TM \to T^*M$，它在每个纤维上是线性的、双射的，且逆映射$\sharp$也是光滑的。它是向量丛的同构（@lem:vbd-fibrewise-iso）。这两个映射称为**音乐同构**，名字来自音乐中的$\flat$和$\sharp$记号。光滑向量场$X$给出光滑余向量场$X^\flat$；光滑余向量场$\omega$给出光滑向量场$\omega^\sharp$。

对$\mathbb{R}^n$上的$\bar{g}$，$g_{ij} = \delta_{ij}$，所以向量场和它的余向量场有相同的分量。这就是N2能把向量场$\mathbf{F}$的线积分写成形式$F_1 \, dx^1 + \dots + F_n \, dx^n$的积分的原因。在黎曼流形上，$X^\flat$沿$\gamma$的线积分是$\int_a^b \langle X, \gamma' \rangle_g \, dt$，即场$X$沿$\gamma$做的功。

## 梯度

::: definition def:tlie-gradient (梯度)
设$(M, g)$为黎曼流形，$f \in C^\infty(M)$。函数$f$的**黎曼梯度**是光滑向量场$\operatorname{grad} f = (df)^\sharp$。所以，在每一点$p$，
$$ \langle \operatorname{grad} f(p), v \rangle_g = df_p(v) = v f \qquad \text{for all } v \in T_pM . $$ {#eq:tlie-gradient}
:::

::: lean def:tlie-gradient
:::

在坐标图中，@eq:tlie-musical和$df$的分量$\partial f/\partial x^j$给出
$$ \operatorname{grad} f = \sum_{i, j} g^{ij} \, \frac{\partial f}{\partial x^j} \, \frac{\partial}{\partial x^i} . $$ {#eq:tlie-gradient-coordinates}
对于$\bar{g}$，这就是N2中的梯度。在极坐标下，取$g = dr^2 + r^2 \, dt^2$和$g^{-1} = \operatorname{diag}(1, r^{-2})$，梯度为$\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$。$r^{-2}$这一项说明，梯度不是偏导数组成的向量，除非坐标图是正交归一的。

N2中梯度的性质来自@eq:tlie-gradient，并且在每个黎曼流形上都成立。

1. $\operatorname{grad} f(p) = 0$ 当且仅当 $df_p = 0$，也就是说，在 $f$ 的临界点处。
2. 若$v$与过$p$的$f$的等值集相切，则$vf = 0$，所以$v$与$\operatorname{grad} f(p)$正交。
3. 对单位向量$v$，由柯西-施瓦茨不等式，$vf = \langle \operatorname{grad} f, v \rangle_g \le \lvert \operatorname{grad} f \rvert_g$，当$v$是梯度方向的单位向量时取等号。所以梯度指向增长最快的方向，它的长度就是该增长率。
4. 沿$\operatorname{grad} f$的积分曲线$\gamma$，$(f \circ \gamma)' = df(\gamma') = \lvert \operatorname{grad} f \rvert_g^2 \ge 0$，所以$f$增加。

梯度依赖度量，而微分不依赖。在$\mathbb{R}^N$的带有诱导度量的子流形上，它是投影。

::: proposition prop:tlie-gradient-height (球面上高度的梯度) {lean="none: this library has not stated it yet"}
设$M \subseteq \mathbb{R}^N$为带有诱导度量的嵌入子流形，设$f = F|_M$为定义在包含$M$的$\mathbb{R}^N$的一个开集上的光滑函数$F$。则$\operatorname{grad} f(p)$是$\nabla F(p)$在$T_pM$上的正交投影。对于球面$S^2$上的高度$h(x, y, z) = z$，
$$ \operatorname{grad} h(p) = \mathbf{e}_3 - z \, p , \qquad p = (x, y, z) . $$ {#eq:tlie-gradient-height}
该场仅在$0$处位于极点。在其他各点，它都与过$p$的经线相切，指向北极，且长度为$\sqrt{1 - z^2}$。
:::

::: proof
设$P \nabla F(p)$为投影。对于$v \in T_pM$、$\langle P\nabla F(p), v \rangle = \nabla F(p) \cdot v = dF_p(v) = df_p(v)$，由于$\nabla F(p) - P\nabla F(p)$垂直于$T_pM$。由@eq:tlie-gradient得$P\nabla F(p) = \operatorname{grad} f(p)$。在$S^2$上，$T_pS^2 = p^\perp$，且$\nabla h = \mathbf{e}_3$的投影为$\mathbf{e}_3 - (\mathbf{e}_3 \cdot p) \, p = \mathbf{e}_3 - zp$。其长度平方为$1 - 2z^2 + z^2 = 1 - z^2$，仅当$z = \pm 1$时等于$0$。在其他点，该向量位于通过$0$、$p$和$\mathbf{e}_3$的平面内；该平面截$S^2$所得的截线是过$p$的经线。它与$S^2$相切，因此也与该大圆相切。它与$\mathbf{e}_3$的乘积为$1 - z^2 > 0$，因此它指向正北方向。
:::

因此$\operatorname{grad} h$的积分曲线是经线，从南极延伸到北极。每条曲线在$t \to -\infty$时趋于$h$的最小值，在$t \to +\infty$时趋于最大值。它永远到不了极点，因为场在那里为$0$。在从北极出发的球极投影图$\varphi_N$中，梯度是径向场$u \, \partial_u + v \, \partial_v$（@exr:tlie-sphere-gradient）。它的积分曲线是射线$t \mapsto e^t (u_0, v_0)$，从原点出发伸向无穷远。

::: example ex:tlie-torus-gradient (环面上高度的梯度)
设$T$为竖直环面@eq:sie-upright-torus，其高度$h = (2 + \cos v) \sin u$由@ex:sie-torus-height给出。它是取$a = 2$和$b = 1$的环面@eq:smf-torus，其中坐标轴$y$与$z$互换。此交换保持点积，故诱导度量$(2 + \cos v)^2 \, du^2 + dv^2$由@eq:tlie-torus-metric给出。根据@eq:tlie-gradient-coordinates，
$$ \operatorname{grad} h = \frac{\cos u}{2 + \cos v} \, \frac{\partial}{\partial u} - \sin u \sin v \, \frac{\partial}{\partial v} . $$ {#eq:tlie-torus-gradient}
它恰在$\cos u = 0$和$\sin v = 0$成立处等于$0$：即在@ex:sie-torus-height的四个临界点处，高度分别为$3$、$1$、$-1$和$-3$。@fig:tlie-gradient绘制了该场及其部分积分曲线。
:::

::: figure fig:tlie-gradient {fig=g4-tlie-gradient width=1.0}
竖直环面上高度的梯度。（a）带有$\operatorname{grad} h$箭头的环面及其四个零点：顶部、孔的上缘、孔的下缘以及底部。（b）角度$(u, v)$构成的方形区域中的场@eq:tlie-torus-gradient，附积分曲线。大多数曲线当$t \to -\infty$时趋向最小值$(-\pi/2, 0)$，当$t \to +\infty$时趋向最大值$(\pi/2, 0)$。在每个高度为$\pm 1$的零点处，有两条曲线当$t \to -\infty$时趋向它，另有两条当$t \to +\infty$时趋向它。
:::

梯度流的大多数积分曲线从底部出发，趋向顶部。少数曲线趋向于高度为$\pm 1$的两个点，这些点是$h$的水平曲线自交处。没有曲线在有限时间内到达零点。在这些点上，经过该点的曲线在某些方向上升、在其他方向下降，如同鞍点。莫尔斯理论通过这类图像研究流形：这里每类零点的数量——一个极小值点、两个鞍点和一个极大值点——与$M$的形状相关联。

::: check chk:tlie-gradient
1. 在$\mathbb{R}^2$上，以度量$g = 4 \, dx^2 + dy^2$，求$(\partial_x)^\flat$、$(dx)^\sharp$和$\operatorname{grad}(x + y)$。
2. 使用@eq:tlie-gradient-height求$h$在$S^2$上的点$p = (0.6, 0, 0.8)$处的梯度，并验证它与$S^2$相切。
3. 在环面@eq:tlie-torus-metric上，求函数$f = \cos v$的$\operatorname{grad} f$。
:::
