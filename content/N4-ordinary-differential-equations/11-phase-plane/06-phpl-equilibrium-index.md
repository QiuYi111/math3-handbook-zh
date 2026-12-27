---
title: 平衡点的索引
---

孤立平衡点周围小圆的索引与半径无关。对于线性类型的平衡点，其索引为$+1$或$-1$；而大曲线的索引等于其内部（含曲线上）所有平衡点索引之和。结合闭轨的索引$1$，就得到排除闭轨的判据。

::: definition def:phpl-index-equilibrium (平衡点的索引)
设$\mathbf{p}$为$\mathbf{f}$的平衡点，设$r_0 > 0$使得以$\mathbf{p}$为中心、半径为$r_0$的闭圆盘包含于$W$内，且不含其他平衡点。平衡点$\mathbf{p}$的**索引**定义为$I_{\mathbf{f}}(\mathbf{p}) = I_{\mathbf{f}}(\gamma_r)$，其中$\gamma_r(s) = \mathbf{p} + r(\cos 2\pi s, \sin 2\pi s)$，且$0 < r \le r_0$。
:::

::: lean def:phpl-index-equilibrium
:::

由@thm:phpl-index-homotopy的第1部分，取$H(s, \lambda) = \gamma_{r + \lambda(r' - r)}(s)$，可知索引与$r$无关。对满足$\mathbf{f}(\mathbf{p}) \ne \mathbf{0}$的点$\mathbf{p}$作同样的定义，由@cor:phpl-index-disc可得$0$。

::: proposition prop:phpl-index-types (简单平衡点的指数)
设$\mathbf{p}$为平衡点，且$A = D\mathbf{f}(\mathbf{p})$满足$\det A \ne 0$。则$\mathbf{p}$是孤立平衡点，且$I_{\mathbf{f}}(\mathbf{p}) = \operatorname{sign} \det A$。因此鞍点的索引为$-1$，而线性系统中的结点、焦点或中心的索引为$+1$。
:::

::: proof
设$m = \min \{ \lVert A\mathbf{u} \rVert : \lVert \mathbf{u} \rVert = 1 \}$，它是正数。由于$\mathbf{f}(\mathbf{p} + \mathbf{u}) = A\mathbf{u} + o(\lVert \mathbf{u} \rVert)$，存在$r > 0$，使得当$0 < \lVert \mathbf{u} \rVert \le r$时$\lVert \mathbf{f}(\mathbf{p} + \mathbf{u}) - A\mathbf{u} \rVert < m \lVert \mathbf{u} \rVert \le \lVert A\mathbf{u} \rVert$。于是该处$\mathbf{f}(\mathbf{p} + \mathbf{u}) \ne \mathbf{0}$，所以$\mathbf{p}$是孤立的。对曲线$\mathbf{f}(\gamma_r(s))$和$A(\gamma_r(s) - \mathbf{p})$应用@lem:phpl-dog，可知$\mathbf{p}$的索引等于线性场$A\mathbf{u}$下单位圆$\mathbf{u}(\varphi) = (\cos\varphi, \sin\varphi)$的索引。

对这个向量场，@eq:phpl-index-integral成立。取$F + iG = A\mathbf{u}$，则有$F G' - G F' = \det(A\mathbf{u}, A\mathbf{u}') = \det A \cdot \det(\mathbf{u}, \mathbf{u}') = \det A$，因为$\mathbf{u}' = (-\sin\varphi, \cos\varphi)$。所以
$$ I = \frac{\det A}{2\pi} \int_0^{2\pi} \frac{d\varphi}{\lVert A\mathbf{u}(\varphi) \rVert^2} . $$
这里$\lVert A\mathbf{u} \rVert^2 = \mathbf{u}^T M \mathbf{u}$，其中$M = A^T A$是正定矩阵，且$\det M = (\det A)^2$。由谱定理，$M = R \operatorname{diag}(\mu_1, \mu_2) R^T$，其中$R$是旋转，而旋转只把$\varphi$平移一个常数，这对一个周期上的积分没有影响。所以积分是
$$ \int_0^{2\pi} \frac{d\varphi}{\mu_1 \cos^2\varphi + \mu_2 \sin^2\varphi} = 4 \int_0^{\infty} \frac{dt}{\mu_1 + \mu_2 t^2} = \frac{2\pi}{\sqrt{\mu_1 \mu_2}} = \frac{2\pi}{|\det A|} , $$
在周期的每一四分之一段上有$t = \tan\varphi$。因此$I = \det A / |\det A|$。其中行列式对鞍点为负，对@thm:lsys-classification中的其他类型为正。
:::

@fig:phpl-index-types展示了四种情况。对于鞍点，场方向顺时针旋转一圈，而点则围绕圆周逆时针运动一圈。具有$\det A = 0$的平衡点可以有任意索引：场$z^n$在$0$处的索引为$n$，而$\bar z^n$的索引为$-n$，由@fig:phpl-index-curve的计算可得。

::: figure fig:phpl-index-types {fig=n4-phpl-index-types panels=4 cols=4 width=1.0}
四个线性平衡点周围圆周上的向量场，并画出若干条灰色轨道。(a) 鞍点$(x, -y)$的索引为$-1$。(b) 结点$(-x, -2y)$、(c) 焦点$(-x/4 - y, \, x - y/4)$和 (d) 中心$(-y, x)$的索引为$+1$。
:::

## 索引之和

::: theorem thm:phpl-index-sum (曲线的索引等于内部平衡点的索引之和)
设$\mathbf{f}$属于类$C^2$，设$\gamma$是一条分段$C^1$的简单闭曲线，沿逆时针方向，使得$\gamma$及其内部都在$W$内。设$\mathbf{f}$在$\gamma$上没有零点，其零点$\mathbf{p}_1, \dots, \mathbf{p}_k$都在$\gamma$内部。则
$$ I_{\mathbf{f}}(\gamma) = \sum_{j=1}^k I_{\mathbf{f}}(\mathbf{p}_j) . $$
:::

::: proof
在$\mathbf{f} \ne \mathbf{0}$的集合$W_0$上，令$\omega = (f \, dg - g \, df)/(f^2 + g^2)$为@eq:phpl-index-integral所给的形式。它是向量场$\mathbf{A}(\mathbf{f})$（由@eq:green-angle-field给出）与$\mathbf{f}$复合，再与$d\mathbf{f}$配对得到的。在角度场的定义域$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$的每一点附近，角度场是角度函数$\Theta$(属于类$C^\infty$)的梯度。所以在$W_0$的每一点附近，形式$\omega$是函数$\Theta \circ \mathbf{f}$(属于类$C^2$)的微分；由二阶导数的对称性，它的标量旋度为$0$。

选取足够小的半径$r_j$，使得以$\mathbf{p}_j$为圆心、半径为$r_j$的闭圆盘$D_j$都位于$\gamma$内且两两不相交。位于$\gamma$与圆周$\partial D_j$之间的区域$D$包含于$W_0$中，包含该区域的一个开集也是如此，因为$\mathbf{f}$的零点构成闭集。由@thm:green-general，
$$ \oint_\gamma \omega - \sum_{j=1}^k \oint_{\partial D_j} \omega = \iint_D 0 \, dA = 0 , $$
所有曲线均逆时针方向运行。除以$2\pi$，并使用@eq:phpl-index-integral。
:::

::: example ex:phpl-index-sum (圆内三个平衡点)
阻尼 Dufﬁng 系统@eq:phpl-duffing有索引为$-1$的鞍点$(0, 0)$和索引为$+1$的焦点$(\pm 1, 0)$。由@thm:phpl-index-sum，以原点为中心、半径为$2$的圆的索引为$1 + 1 - 1 = 1$；用$256$个点对方程`Index`运行函数 Index，它返回$1$。另一方面，当$(x, y)$很大时，$\mathbf{f}$的表现像$(y, -x^3)$，在大圆上该向量场转一圈，与之相符。@fig:phpl-index-sum画出了该向量场在大圆和三个小圆上的情况。
:::

::: figure fig:phpl-index-sum {fig=n4-phpl-index-sum width=0.9}
阻尼 Dufﬁng 系统@eq:phpl-duffing的向量场，画在半径为$2$的圆上（亮色箭头）和围绕平衡点、半径为$0.3$的圆上（深色箭头）。从左到右各小圆的索引为$+1$、$-1$、$+1$，它们的和$1$是大圆的索引。
:::

## 闭合轨道

沿闭轨的向量场就是解的速度，因此与轨道相切。环路的索引是简单闭曲线切线的转数。

::: lemma lem:phpl-hopf (切线的转数)
设$\gamma \colon [0, 1] \to \mathbb{R}^2$为类$C^1$的简单闭曲线，且$\gamma'(s) \ne \mathbf{0}$、$\gamma'(0) = \gamma'(1)$。若$\gamma$沿逆时针方向，则$\gamma'$关于$\mathbf{0}$的环绕数为$+1$；若沿顺时针方向，则为$-1$。
:::

这里不证明这个引理。它的证明（用 Hopf 的割线映射）见@exr:phpl-hopf；关于曲线和曲面的第三卷 G3 在第二章把它作为切线转数定理证明。

::: theorem thm:phpl-orbit-encloses (闭轨环绕平衡点)
设$\Gamma$是@eq:phpl-system的闭轨，沿逆时针方向，其内部在$W$内。则$I_{\mathbf{f}}(\Gamma) = 1$。若$\mathbf{f}$属于类$C^2$，则$\Gamma$的内部含有一个平衡点；若只含有限个，它们的索引之和为$1$。
:::

::: proof
设$\mathbf{x}$是$\Gamma$上最小周期为$T$的解，令$\gamma(s) = \mathbf{x}(Ts)$。则$\gamma$是类$C^1$的简单闭曲线，且$\gamma' = T \mathbf{f}(\gamma) \ne \mathbf{0}$，其中$\gamma'(0) = \gamma'(1)$。所以$\mathbf{f} \circ \gamma$是$\gamma'$的正倍数；由@lem:phpl-hopf，它的环绕数为$\pm 1$，符号与$\gamma$的方向一致。若$\mathbf{x}$沿逆时针方向，则环绕数为$I_{\mathbf{f}}(\Gamma) = 1$。若沿顺时针方向，环绕数为$-1$，而按逆时针方向走$\Gamma$会改变符号，所以仍为$I_{\mathbf{f}}(\Gamma) = 1$。

设$\mathbf{f}$属于$C^2$类。若在$\Gamma$内部不存在平衡点，则@thm:phpl-index-sum结合$k = 0$将得出$I_{\mathbf{f}}(\Gamma) = 0$。最后这一结论是@thm:phpl-index-sum。
:::

所以，一个闭轨不能与它的内部一起位于没有平衡点的区域中，也不能环绕一个鞍点且除此之外再无其他平衡点。它仍可以位于一个没有平衡点的环状区域内，只要该环的孔洞内包含一个平衡点。

::: example ex:phpl-lv-index (周期轨道环绕共存点)
在@thm:phpl-lotka-volterra中，周期轨道环绕$\mathbf{p} = (c/d, a/b)$。在$\mathbf{p}$处的雅可比矩阵为$\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$，行列式$ac > 0$，因此$I_{\mathbf{f}}(\mathbf{p}) = 1$，与@thm:phpl-orbit-encloses一致。
:::

::: example ex:phpl-competition-no-cycle (竞争物种不会发生振荡)
对于竞争种群@eq:phpl-competition，闭合轨道不可能与坐标轴相交，因为坐标轴是不变集，且由轨道构成。因此，它位于开象限$Q$内。$Q$的补集是连通的、无界的，并且与轨道不相交，故位于外部，而轨道内部位于$Q$。$Q$中的唯一平衡点是鞍点$(1, 1)$，其索引为$-1$。由@thm:phpl-orbit-encloses可知，不存在闭合轨道。
:::

::: check chk:phpl-equilibrium-index
1. 系统$x' = 2x + y$、$y' = x - 3y$的平衡点$(0, 0)$的索引是多少？
2. 类$C^2$的向量场恰有两个平衡点，都是鞍点。它能有闭轨吗？
3. 一条闭轨环绕三个满足$\det D\mathbf{f} \ne 0$的平衡点。它们之中最多有几个可以是鞍点？
:::
