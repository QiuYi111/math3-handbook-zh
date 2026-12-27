---
title: 光滑映射的秩
---

光滑映射的微分$dF_p$是切空间之间的线性映射。它的秩，也就是其像的维数，是了解$F$在$p$附近的首要数值。本节给出它的定义，在例子中计算它，并命名那些秩已达到最大可能的映射。

## 秩、浸入与浸没

::: definition def:sie-rank (光滑映射的秩)
设$F \colon M \to N$是流形之间的光滑映射，且$p \in M$。**光滑映射的秩**$F$在$p$处是线性映射$dF_p \colon T_pM \to T_{F(p)}N$的秩，记作$\operatorname{rank}_p F$。如果对$M$的每一点$p$都有$\operatorname{rank}_p F = r$，则称映射$F$具有**常秩**$r$。
:::

::: lean def:sie-rank
:::

由@prop:tgt-jacobian可知，$dF_p$在切向量坐标下的矩阵是局部代表$\hat{F} = \psi \circ F \circ \varphi^{-1}$在$\varphi(p)$处的雅可比矩阵。因此$\operatorname{rank}_p F$是该矩阵的秩，并且我们可在任意一组坐标图中计算它。另一组坐标图会同时用过渡映射的可逆雅可比矩阵乘以该矩阵的左右部分，这不会改变其秩。

设$M$的维数为$m$，$N$的维数为$n$。由于$dF_p$是从$m$维空间到$n$维空间的映射，其秩至多为$\min(m, n)$。这两种最大秩的情形各有名称。

::: definition def:sie-immersion (浸入)
光滑映射$F \colon M \to N$是**浸入**，当且仅当$dF_p$在每一点$p \in M$处都是单射，即对所有$p$有$\operatorname{rank}_p F = \dim M$。
:::

::: lean def:sie-immersion
:::

::: definition def:sie-submersion (淹没)
光滑映射$F \colon M \to N$是**淹没**，当且仅当$dF_p$在每一点$p \in M$处都是满射，即对所有$p$有$\operatorname{rank}_p F = \dim N$。
:::

::: lean def:sie-submersion
:::

我们还说，$F$在$p$处是浸入，或在$p$处是淹没，是指该条件在单点$p$处成立。浸入要求$m \le n$，淹没要求$m \ge n$。既浸入又淹没的映射是局部微分同胚，这可由逆函数定理得出（@thm:tgt-inverse-function）。

以下是标准例题。

- 包含映射$\mathbb{R}^m \to \mathbb{R}^n$，$\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$，当$m \le n$时，是浸入。其雅可比矩阵是$I_m$和一个零块。
- 投影$\mathbb{R}^m \to \mathbb{R}^n$，$(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$，当$m \ge n$时，是淹没。其雅可比矩阵是$I_n$和一个零块。
- 包含关系$\iota \colon S^n \to \mathbb{R}^{n+1}$是一个浸入：由@prop:tgt-level-set可知，$d\iota_p$是$T_pS^n$到平面$p^\perp$的同构。
- 积的投影$M \times N \to M$是一个淹没。在积坐标卡中，它是把$\mathbb{R}^{m+n}$投影到$\mathbb{R}^m$上的映射。
- 商映射$S^2 \to \mathbb{R}P^2$是局部微分同胚（@prop:tgt-double-cover），因此既是浸入也是淹没。
- 曲线$c(t) = (t^2, t^3)$在$\mathbb{R}^2$中是光滑的，但$c'(0) = (0, 0)$。因此它在$0$处不是浸入，其像在该点有尖点。

开区间上的光滑曲线$\gamma \colon J \to M$是浸入，当且仅当其速度$\gamma'(t)$永不为零，因为$d\gamma_t$把$d/dt$映到$\gamma'(t)$（@def:tgt-velocity）。光滑函数$f \colon M \to \mathbb{R}$在$p$处是淹没，当且仅当$df_p \ne 0$。

## 环面的高度

::: example ex:sie-torus-height (一个竖直环面的高度函数)
把环面@eq:smf-torus竖立起来，使其边缘的半径为$a = 2$和$b = 1$。我们交换坐标$y$与$z$，这是$\mathbb{R}^3$的一个线性同构，因此环面$T$是下式的像：
$$ X(u, v) = \big( (2 + \cos v)\cos u, \ \sin v, \ (2 + \cos v)\sin u \big) , $$ {#eq:sie-upright-torus}
它的轴是$y$轴。由@ex:smf-torus可知，$X$在边长$2\pi$的开正方形上的限制是坐标图的逆映射，即角度坐标图。高度$h(x, y, z) = z$限制在$T$上，在角度坐标图中，其局部表达式为
$$ \hat{h}(u, v) = (2 + \cos v) \sin u , \qquad \nabla \hat{h} = \big( (2 + \cos v)\cos u, \ -\sin v \sin u \big) . $$
由于$2 + \cos v \ge 1$，第一个分量只在$\cos u = 0$处为零，所以$\sin u = \pm 1$。于是第二个分量只在$\sin v = 0$处为零。因此$dh_p = 0$在四个点$(u, v) = (\pi/2, 0)$、$(\pi/2, \pi)$、$(-\pi/2, \pi)$和$(-\pi/2, 0)$处成立，对应的高度分别是$3$、$1$、$-1$和$-3$。在其他所有点处$\operatorname{rank}_p h = 1$，而$h$在那里是淹没。
:::

这四个点是环面的顶和底，以及其孔洞的顶和底，如@fig:sie-torus-height所示。介于相邻两个临界高度之间的等高线$h = c$是一个圆或两个圆；当$c$经过$\pm 1$或$\pm 3$时，它的形状会改变。在高度$\pm 1$处，它是八字形，在秩下降的点处自交。由@thm:sie-regular-level-set可知，等高线只能在秩下降的点处自交。

::: figure fig:sie-torus-height {fig=g4-sie-torus-height width=1.0}
竖直环面@eq:sie-upright-torus上的高度函数。（a）环面及其高度等高线和四个临界点，从顶部起算，临界点的高度依次为$3$、$1$、$-1$和$-3$。（b）同一组等高线在角坐标正方形$(u, v)$中的表示，并标出临界点处的值。高度$\pm 1$处的等高线在临界点处自交；正方形的上边和下边被粘合。
:::

## 八字形

::: example ex:sie-figure-eight (八字形是浸入)
设$\beta(t) = (\sin 2t, \sin t)$，其中$-\pi < t < \pi$，这是@fig:sie-opening（a）中的曲线。其速度为$\beta'(t) = (2\cos 2t, \cos t)$。若$\cos t = 0$，则$\cos 2t = 2\cos^2 t - 1 = -1$，所以速度永不为零，$\beta$是浸入。令$s = \cos^2 t$，则速度的平方为$4(2s - 1)^2 + s$，它在$s = 15/32$处最小，最小值为$31/64$。因此速度至少为$\sqrt{31}/8 \approx 0.696$。

这个映射也是单射。若$\sin t_1 = \sin t_2$且$\sin 2t_1 = \sin 2t_2$，则$\sin t_1 \cos t_1 = \sin t_2 \cos t_2$。当$\sin t_1 \ne 0$时，由此得到$\cos t_1 = \cos t_2$，所以$t_1 = t_2$。当$\sin t_1 = 0$时，两个$t_i$都落在$\{ 0 \}$中，而这是$\sin$在$(-\pi, \pi)$中唯一的零点。
:::

区间的两端都到达点$\beta(0) = (0, 0)$，因为当$t \to \pm\pi$时$\beta(t) \to (0, 0)$。所以像是自交的闭曲线，尽管$\beta$是一一的。@sec:sie-embeddings表明，这使得$\beta$不能很好地描述它的像。

## 某点附近的秩

秩可以在某点下降，例如在环面的四个点上，但不能在某点附近下降。

::: proposition prop:sie-rank-semicontinuous (秩只能在附近上升) {lean="none: this library has not stated it yet"}
设$F \colon M \to N$光滑，且$\operatorname{rank}_p F = r$。则$p$在$U$处有邻域，使得对所有$q \in U$有$\operatorname{rank}_q F \ge r$。特别地，若$F$在$p$处是浸入或淹没，则它在$p$的一个邻域内也是浸入或淹没。
:::

::: proof
在$p$和$F(p)$处的坐标图中，$dF_q$的秩就是雅可比矩阵$D\hat{F}$在$\varphi(q)$处的秩。矩阵的秩至少为$r$，当且仅当某个$r \times r$阶子式不为零。在$p$处，有这样的一个子式不为零。它是$D\hat{F}$元素的多项式，因此是$q$的连续函数，并在$p$的邻域内保持不为零。若$r = \dim M$或$r = \dim N$，则秩不能超过$r$，所以它在这个邻域内等于$r$。
:::

因此，$F$为淹没的点构成开集，$F$为浸入的点也构成开集。秩小于其最大值的点集是闭集。下一节的秩定理需要常秩，而本命题为浸入和淹没提供了常秩。

::: check chk:sie-rank
1. 求$F(x, y) = (x^2, y)$在$\mathbb{R}^2$各点处的秩。$F$在哪里是淹没？
2. 曲线$t \mapsto (\cos t, \sin t, t)$在$\mathbb{R}^3$中是浸入吗？从$\mathbb{R}^3$到$\mathbb{R}$的映射$(x, y, z) \mapsto x^2 + y^2$是淹没吗？
3. 为何不存在从$S^3$到$\mathbb{R}^2$的浸入？
:::
