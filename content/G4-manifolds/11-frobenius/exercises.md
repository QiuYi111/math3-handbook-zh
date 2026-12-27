---
title: 练习
---

::: exercise exr:frb-contact-forms {level=1}
对$\theta = dz - x \, dy + y \, dx$和$\theta = dz - \frac{1}{2}(x \, dy - y \, dx)$计算$\theta \wedge d\theta$。其中哪些是接触形式？证明第二个在绕$z$轴旋转时不变。
:::

::: exercise exr:frb-sphere-rank {level=1}
设$\mathcal{D}_p = p^\perp$在$\mathbb{R}^n \setminus \{0\}$上。求其秩，并在$(0, \dots, 0, 1)$附近给出满足@eq:frb-kernel-frame的局部框架。
:::

::: exercise exr:frb-which-involutive {level=1}
$\ker dz$、$\ker(dz + x \, dx)$和$\ker(dz + x \, dy)$中哪些在$\mathbb{R}^3$上是对合的？求其中对合者的积分曲面。
:::

::: exercise exr:frb-graph-frame {level=2}
设$h$在$\mathbb{R}^2$上光滑，设$\mathcal{D}$为曲面$z = h(x, y) + c$的切平面场。

1. 证明$X = \partial/\partial x + h_x \, \partial/\partial z$和$Y = \partial/\partial y + h_y \, \partial/\partial z$是$\mathcal{D}$的框架，且满足$[X, Y] = 0$。
2. 平面$p^\perp$在$(0, 0, 1)$附近的框架$L_x, L_y$不交换。说明为什么它的括号仍位于这些平面内，并给出@thm:frb-integrable-involutive作为依据。
:::

::: exercise exr:frb-radial-planes {level=2}
1. 证明：在$\mathbb{R}^3 \setminus \{0\}$上垂直于径向场$x \, \partial/\partial x + y \, \partial/\partial y + z \, \partial/\partial z$的平面是对合的，并利用@prop:frb-form-criterion。
2. 在$\mathbb{R}^3$上垂直于$-y \, \partial/\partial x + x \, \partial/\partial y + \partial/\partial z$的平面是对合的吗？
:::

::: exercise exr:frb-steering {level=2}
转向角为$\psi$的汽车，其位形为$(x, y, \varphi, \psi)$，且$\lvert \psi \rvert < \pi/2$。对于轴距$\ell > 0$，其前进场和转向场为
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} + \frac{\tan\psi}{\ell} \frac{\partial}{\partial \varphi} , \qquad S = \frac{\partial}{\partial \psi} . $$
计算$[V, S]$和$[V, [V, S]]$，并证明$V$、$S$以及这两个括号在每一点张成切空间。@thm:frb-chow说明了什么？
:::

::: exercise exr:frb-compat-exp {level=2}
证明$u_x = u$、$u_y = u$满足@eq:frb-compatibility，并用@prop:frb-total-equation中的方法求过$(0, 0, c)$的解。$u_x = u$、$u_y = 2u$相容吗？
:::

::: exercise exr:frb-rank-two {level=3}
对$\mathbb{R}^3$中$0$附近的对合平面场$\mathcal{D}$，直接证明@thm:frb-frobenius。

1. 利用@thm:vff-flow-box，在$\mathcal{D}$中得到坐标，使一个场为$\partial/\partial y^1$；在$\mathcal{D}$中得到另一个场$Y = a \, \partial/\partial y^2 + b \, \partial/\partial y^3$，满足$(a, b) \ne 0$。
2. 证明$[\partial/\partial y^1, Y]$是$Y$的倍数，并由此得出：由$(a, b)$张成的直线与$y^1$无关。
3. 在平面$(y^2, y^3)$中把场$a \, \partial/\partial y^2 + b \, \partial/\partial y^3$在$y^1 = 0$处拉直，并完成证明。
:::

::: exercise exr:frb-two-forms {level=3}
设$\theta^1$和$\theta^2$是$M$上的$1$-形式，且在每一点线性无关，并设$\mathcal{D} = \ker\theta^1 \cap \ker\theta^2$。证明：$\mathcal{D}$是对合的当且仅当对所有$a = 1, 2$有$d\theta^a \wedge \theta^1 \wedge \theta^2 = 0$。说明对两个形式而言，这就是@eq:frb-differential-ideal。
:::

::: exercise exr:frb-leaf-space {level=3}
设$\mathcal{D}$是@prop:frb-kronecker-leaves的克罗内克分布，$T^2/\mathcal{D}$是其叶的集合，赋予商拓扑。

1. 对有理数$\alpha$，证明$T^2/\mathcal{D}$同胚于圆周。
2. 对无理数$\alpha$，证明$T^2/\mathcal{D}$的开集只有空集和全空间。
3. 证明：对无理数$\alpha$，$T^2$上在每个叶上取常数的光滑函数只有常数函数。
:::

::: exercise exr:frb-frobenius1877 {level=4 source=frobenius1877}
弗罗贝尼乌斯处理了普法夫问题：用尽可能少的函数写出一个$1$-形式[@frobenius1877]。

1. 证明：若$\theta = g \, dh$且$g \ne 0$，则$\theta \wedge d\theta = 0$。
2. 反之，设$\theta$没有零点，且$\theta \wedge d\theta = 0$。证明在每一点附近，存在$\theta = g \, dh$，使$\ker\theta$的坐标图为平坦坐标图。
3. 证明：在任意点附近，$dz - y \, dx$都不具有形式$g \, dh$，但具有形式$dh_1 - h_2 \, dh_3$。
:::

::: exercise exr:frb-deahna1840 {level=4 source=deahna1840}
Deahna 首先证明了：满足特定条件的普法夫方程存在积分流形[@deahna1840]。在$\mathbb{R}^3$中，已知当方程$a \, dx + b \, dy + c \, dz = 0$存在积分因子时，它就有积分曲面。

1. 证明：在$\theta = a \, dx + b \, dy + c \, dz$时，$\theta \wedge d\theta = 0$表示：当$F = (a, b, c)$时，$F \cdot \operatorname{curl} F = 0$。
2. 检验$\theta = yz \, dx + 2xz \, dy + 3xy \, dz$的条件，找出一个满足$\mu\theta$且在$xyz \ne 0$处为恰当的函数$\mu$。积分曲面是什么？
3. 证明：若 $\theta$没有零点且 $\theta \wedge d\theta = 0$成立，则在每一点附近存在积分因子，且具有@exr:frb-frobenius1877。
:::

::: exercise exr:frb-reeb1952 {level=4 source=reeb1952}
Reeb 研究了紧叶@reeb1952附近的叶。他的稳定性定理指出：基本群有限的紧叶有一个邻域，该邻域是若干紧叶的并。

1. 在实心环面的 Reeb 叶状结构中，证明每个内部叶都是某个开圆盘的单射浸入的像，且该开圆盘的闭包包含边界环面。
2. 取横截于叶的弧$x \in [0, 1]$、$y = 0$、$z = 0$。从点$(x_0, 0, 0)$出发，沿一片叶绕环面一周，找出它下次与该弧的交点。
3. 解释为什么环面叶并不违背稳定性定理。
:::

::: exercise exr:frb-chow1939 {level=4 source=chow1939}
Chow 证明了线性偏微分方程组情形的@thm:frb-chow[@chow1939]。请对接触平面手工证明它。

1. 证明：从$(0, 0, 0)$出发、与$\ker(dz - y \, dx)$相切的曲线，能到达任意一点$(a, b, c)$。使用从$(0, 0)$到$(a, b)$的影子线段，以及一个面积合适的环。
2. 证明：若$\mathcal{D}$是对合的，则从$p$出发、与$\mathcal{D}$相切的曲线所能到达的点，都位于过$p$的叶上。
3. 在$\mathbb{R}^3$上，找出一个秩为$2$的分布，使它处处既非对合分布，也不是处处括号生成的。
:::

::: exercise exr:frb-compute-surface {level=2 compute=true}
使用包`examples/G4/frobenius`中的`SolveXY`和`SolveYX`。

1. 对于$u_x = yu$、$u_y = xu$、$u(0, 0) = 1$，在$[-1, 1]^2$中的点阵$(a, b)$上，将两个顺序与$e^{ab}$比较。误差如何随步数变化？
2. 对于接触平面$z_x = y$、$z_y = 0$，列出$(a, b)$处两个顺序之差，并与$ab$比较。
3. 对于$u_x = u$、$u_y = x$，二者不相容；计算在$(a, b)$处、小量$a$和$b$下两个顺序之差。证明：`SolveXY`减`SolveYX`等于$-ab$乘以$0$处的缺陷$f_y + f_u g - g_x - g_u f$，再加上高阶项，并在第2部分中检验相同的规则。
:::

::: exercise exr:frb-lean {level=2 lean=true}
雅可比恒等式@eq:vff-jacobi写成$[U, [V, W]] = [[U, V], W] + [V, [U, W]]$的形式，说明与$U$作括号运算也是括号的一个导子。在 Mathlib 中，这是`VectorField.leibniz_identity_lieBracket`，适用于赋范空间上的向量场$E \to E$。用它在文件中证明下面的命题；证明前先打开命名空间`VectorField`。

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  sorry
```
:::

::: lean exr:frb-lean
:::
