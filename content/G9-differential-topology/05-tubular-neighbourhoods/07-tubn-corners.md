---
title: 角
---

正方形$[0, 1] \times [0, 1]$是两个带边界流形的乘积，但在我们的意义下，它不是带边界的流形。它有四个角。圆盘没有角，但我们仍想说正方形“就是”圆盘。本节说明如何做到这一点。

## 角的产生

设$\mathbb{R}^n_{++}$为集合$[0, \infty)^2 \times \mathbb{R}^{n-2}$，其中$n \geq 2$。从它的一个开子集出发的映射称为光滑的，如果在每一点附近，它都能延拓为$\mathbb{R}^n$的某个开子集上的光滑映射。

::: definition def:tubn-corners (带角的流形) {lean="none: Mathlib has corners in the model EuclideanQuadrant, and no pair of sides"}
本章中的*带角流形*，是指一个第二可数豪斯多夫空间$W$，它带有一个坐标卡册，坐标卡映入$\mathbb{R}^n_{++}$的开子集，且坐标变换是光滑的。它有两个闭子集$\partial_0W$和$\partial_1W$，称为*边*。在每一点附近，都有一个坐标卡$(x_1, \dots, x_n)$，使得$\partial_0W$为空或为$\{ x_1 = 0 \}$，$\partial_1W$为空或为$\{ x_2 = 0 \}$，并且没有其他坐标带边界。集合$C = \partial_0W \cap \partial_1W$称为*角集*。
:::

坐标变换把角点映到角点。从一点出发并始终留在集合内的所有曲线，在该点的速度构成一个锥。内部点处是整个$\mathbb{R}^n$，某一条边上的点是半空间，角点处是集合$\{ v_1 \geq 0, v_2 \geq 0 \}$。没有线性同构能把这种锥中的一个映到另一个。所以$C$是闭集，并且是维数为$n - 2$的无边界流形。每条边都是带边界的流形$C$。

主要的例子是乘积。如果$X$和$Y$是带边界的流形，那么$W = X \times Y$的边是$\partial X \times Y$和$X \times \partial Y$，角集是$\partial X \times \partial Y$。这里每个角只有两条边相交。立方体上有些点是三条边相交的，我们不处理这些点。我们也不包含只有一个角的尖点：它的边界是一条从该角回到自身的弧，所以它没有两条边。

## 把角磨圆

这个想法在平面上。在极坐标中，象限由夹角$\alpha$介于$0$和$\pi/2$之间给出。把角度加倍：
$$ q(\rho \cos \alpha, \rho \sin \alpha) = (\rho \cos 2\alpha, \rho \sin 2\alpha) , \qquad q(s, t) = \frac{1}{\sqrt{s^2 + t^2}} \, (s^2 - t^2, \ 2st) . $$ {#eq:tubn-doubling}
这是从象限$[0, \infty)^2$到半平面$\{ (a, b) : b \geq 0 \}$的同胚，如@fig:tubn-corner所示。在角以外，它是微分同胚。在角处它不光滑：在$q$前面，边界拐过一个直角，而在它后面则沿直线前进。

::: figure fig:tubn-corner {fig=g9-tubn-corner width=0.95}
映射$q$见@eq:tubn-doubling。（a）角周围带有圆和射线的象限。（b）它们在半平面中的像。角处的所有角度都加倍了，到角的距离保持不变。
:::

一般情况下，我们需要角集的一个邻域（领）。它是一个微分同胚$c$，从$C \times [0, 1)^2$到$W$中$C$的一个开邻域，满足$c(y, 0, 0) = y$。点$c(y, 0, t)$位于$\partial_0W$中，点$c(y, s, 0)$位于$\partial_1W$中。

::: proposition prop:tubn-corners (光滑化角) {lean="none: Mathlib has no smoothing of corners"}
设$W$为带角的流形，其角集为$C$。

1. 角集有一个领 $c$。空间$W$上恰好有一种带边界的光滑流形结构，具有两个性质：它在$W \setminus C$上与给定的结构一致；$(\mathrm{id} \times q) \circ c^{-1}$是从$c$的像到$C \times \{ (a, b) : b \geq 0 \}$的某个开子集的微分同胚。我们把这个流形记作$W_c$。它的边界是$\partial_0W \cup \partial_1W$。
2. 设$C$紧，设$c'$是$C$的另一个领，设$U$是$C$的邻域。存在同胚$\Theta \colon W \to W$，它是从$W_c$到$W_{c'}$的微分同胚。它把每条边映到自身，并且在$C$上以及$U$之外都是恒等映射。
:::

::: proof
*第1部分，领。* 我们重复@thm:tubn-collar第1部分的证明。如那里一样，$C$到某个$\mathbb{R}^K$中的包含映射和一个收缩，给出一个从$C$的邻域到$C$的光滑映射$r$，并且在$C$上$r(y) = y$。用单位分解（它在这里存在，理由与带边界流形上相同），我们加上局部函数$x_1$，在不与$\partial_0W$相交的坐标卡中则加$1$。这样得到$W$上的光滑函数$b_0 \geq 0$，它恰好只在$\partial_0W$上为零。用同样的方法得到$b_1$，它恰好只在$\partial_1W$上为零。在角点附近，$b_0 = x_1 g_0$且$b_1 = x_2 g_1$，其中$g_0, g_1 > 0$光滑。

所以，$G = (r, b_0, b_1)$在$C$的点处的微分在$TC$上是恒等映射，并且把$\partial/\partial x_1$和$\partial/\partial x_2$分别映到最后分量为$(g_0, 0)$和$(0, g_1)$的向量。它是一个同构。把$g_0$、$g_1$和$r$延拓到$\mathbb{R}^n$的一个开子集上。延拓后的$b_0$和$b_1$分别与$x_1$和$x_2$同号。所以由逆函数定理，$G$把该点在$W$中的一个邻域微分同胚地映到$C \times [0, \infty)^2$的一个开子集上。证明的其余部分相同：$G$在$C$的一个邻域上是单射，它的像包含所有满足$s, t < \varepsilon(y)$的$(y, s, t)$，并且$c(y, s, t) = G^{-1}(y, \varepsilon(y)s, \varepsilon(y)t)$。

*第1部分，光滑结构。* 开集$W \setminus C$和$c(C \times [0, 1)^2)$覆盖$W$。前者是带边界的流形。后者赋予使$(\mathrm{id} \times q) \circ c^{-1}$成为微分同胚的结构。在交集上，两种结构一致，因为$c$是微分同胚，而$q$在角以外是微分同胚。

*第2部分。* 与@thm:tubn-collar第2部分一样，我们在显微镜下考察$C \times \{(0, 0)\}$附近的$f = c'^{-1} \circ c = (p, u, v)$。这里$p(y, 0, 0) = y$，并且$u = 0$恰好当$s = 0$时成立，$v = 0$恰好当$t = 0$时成立。所以$(u, v)$在$(y, 0, 0)$处的一阶导数组成一个对角矩阵，对角元为正数$u_s(y)$和$v_t(y)$。这些映射
$$ f_\tau(y, s, t) = \bigl( p(y, \tau s, \tau t), \ \tfrac1\tau u(y, \tau s, \tau t), \ \tfrac1\tau v(y, \tau s, \tau t) \bigr) , \qquad f_0(y, s, t) = (y, \ u_s(y) s, \ v_t(y) t) $$ {#eq:tubn-corner-microscope}
关于所有变量一起是光滑的，其中包括$\tau \in [0, 1]$。从$f_0$出发，我们通过把两个正因子与$1$作凸组合，逐步走到恒等映射。这条路径上的所有映射，都是从$C \times \{(0,0)\}$在$C \times [0,1)^2$中的一个邻域到开集的微分同胚，并且把集合$s = 0$和$t = 0$各自映到自身。取这个邻域足够小，使所有像都包含在$C \times [0, 1)^2$里。

点$c'(f_\tau(y, s, t))$的速度是一个在$C$附近依赖时间的场。它在$C$上为零，并且与两边相切。将其乘以一个在$U$内具有紧支集的函数，该函数在$C$附近满足$1$。@lem:tubn-time-flow的证明对这样的场在$W$上成立：一条从边上出发的曲线会保留在该边上，因为该场在边上限制为边上的一个场。因此，该场由$W$作为带角的流形的微分同胚构成流动。如同@thm:tubn-collar所述，其最终映射$\Theta$在$C \times \{(0, 0)\}$附近满足$\Theta \circ c = c'$。因此，在$C$附近的新的坐标系中，$\Theta$是$C \times \{ b \geq 0 \}$的恒等映射。在$C$之外，它是共同结构下的微分同胚。
:::

函数$2\alpha$只是众多选择之一。设$\lambda$为从$[0, \pi/2]$到$[0, \pi]$的任意微分同胚，且满足$\lambda(0) = 0$。它给出一个微分同胚的结果。要看出这一点，把象限中的点$(\rho, \alpha)$映到$(\rho, \mu_\rho(\alpha))$。这里，$\mu_\rho(\alpha)$在$\rho$很小时等于$\lambda^{-1}(2\alpha)$，在$\rho \geq 1/2$时等于$\alpha$，在两者之间是它们的凸组合。这个映射在角点之外是微分同胚，在角点附近它把一个新坐标图送到另一个。

反过来也成立。设$Y$为带边的光滑流形，闭子流形$C$⊂$\partial Y$的余维数为$1$，它将$\partial Y$分成两侧。$\partial Y$的领圈与$C$在$\partial Y$中的管状邻域给出$C$附近的坐标$(y, a, b)$，而$q^{-1}$在$C$处形成一个角。

## 两个圆盘的乘积

::: example ex:tubn-disc-product (两个圆盘的乘积是一个圆盘)
设$k, l \geq 1$，且$W = D^k \times D^l$。取$b_0 = 1 - |x|^2$和$b_1 = 1 - |y|^2$，映射
$$ c(u, w, s, t) = \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 - t} \, w \bigr) , \qquad u \in S^{k-1}, \ w \in S^{l-1}, \ s, t \in [0, 1) $$ {#eq:tubn-disc-corner}
是角点集$S^{k-1} \times S^{l-1}$的领圈。在它上面，$b_0 = s$且$b_1 = t$。我们证明$W_c$与$D^{k+l}$微分同胚。

*高度函数。* 设$b = 2b_0b_1 / \sqrt{b_0^2 + b_1^2}$，且在角点集上$b = 0$。由@eq:tubn-doubling可知，这是$q$的第二个坐标，因此$b$在$W_c$上光滑，且在角点集上$db \neq 0$。在其他点处，$b$是$b_0$和$b_1$的光滑函数，且
$$ \frac{\partial b}{\partial b_0} = \frac{2b_1^3}{(b_0^2 + b_1^2)^{3/2}} , \qquad \frac{\partial b}{\partial b_1} = \frac{2b_0^3}{(b_0^2 + b_1^2)^{3/2}} . $$ {#eq:tubn-height-derivatives}
由于$\sqrt{b_0^2 + b_1^2} \leq \sqrt2 \max(b_0, b_1)$，我们有$b \geq \sqrt2 \min(b_0, b_1)$。所以当$b \leq 1$时，$b_0$与$b_1$中有一个小于$1$。若$b_0 < 1$且$b_1 > 0$，则$db_0 \neq 0$且$db \neq 0$。若$b_1 = 0 < b_0$，则$db_1 \neq 0$且$db \neq 0$。其余情形把$b_0$和$b_1$互换即可。因此，在$b \leq 1$的地方，$b$没有临界点。

*向内推动。* 在$W_c$上选取一个度量。场$\operatorname{grad} b / |\operatorname{grad} b|^2$乘以一个截断函数，其流在区域$b \leq 3/4$中以速度$1$提升$b$。流从边界出发，并给出从$\partial W_c \times [0, 3/4]$到该区域的微分同胚。用一个从$[0, 3/4]$到$[1/2, 3/4]$、在$3/4$附近为恒等映射的微分同胚来改变高度。因此$W_c$与$Y = \{ b \geq 1/2 \}$微分同胚，且$Y$位于$W$内部，那里的光滑结构就是$\mathbb{R}^{k+l}$的光滑结构。

*该区域是星形的。* 在从原点出发的一条射线上，$b_0$和$b_1$不增长，且其中一个导数为负。由@eq:tubn-height-derivatives知，$b$以非零导数下降。在原点处$b = \sqrt2$。因此，沿方向$e \in S^{k+l-1}$的每条射线与$b = 1/2$恰交于一点$R(e)e$，且由隐函数定理，$R$是光滑且正的。由此得$Y = \{ \lambda e : 0 \leq \lambda \leq R(e) \}$。

*从星形到球。* 设$0 < \delta < \min(1, \min R)$，设$\chi \colon [0, \infty) \to [0, 1]$光滑，满足在$0$附近$\chi = 1$，且对$\lambda \geq \delta$有$\chi = 0$。设$g(\cdot, e)$为满足$g(0, e) = 0$且导数为$\chi + a(e)(1 - \chi)$的函数。这里$a(e) > 0$是使$g(R(e), e) = 1$成立的数。映射$\lambda e \mapsto g(\lambda, e)e$是从$Y$到$D^{k+l}$的微分同胚，且在原点附近是恒等映射。
:::

当$k = l = 1$时，这就是正方形与圆盘的情形。下一章需要一般情形：那里$D^k \times D^l$是粘到流形上的部分。

例题的最后一步本身也很有用。在$\mathbb{R}^n$中，一个星形且具有光滑正半径函数$R$的紧致区域与$D^n$是微分同胚的。

::: check chk:tubn-corners
1. 指出$[0, 1] \times [0, 1]$的两条边与角点集，以及$D^2 \times [0, 1]$的两条边与角点集。
2. 计算 $q(1, 1)$ 和 $q(3, 4)$。向量 $(s, t)$ 的像的长度是多少？
3. 在半平面中，哪条光滑曲线是象限的边界在$q$下的像？为什么$q^{-1}$沿这条曲线不光滑？
4. 在@prop:tubn-corners的第2部分中，为什么$(u, v)$的一阶导数矩阵是对角矩阵？
:::
