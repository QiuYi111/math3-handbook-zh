---
title: 练习
---

::: exercise exr:cubc-third-point {level=1}
点$(-1, 0)$和点$(0, 1)$位于$y^2 = x^3 + 1$上。求过这两点的直线与曲线的第三个交点，并用弦–切线法则求$(-1, 0) + (0, 1)$。
:::

::: exercise exr:cubc-p2-f3 {level=1}
列出$\mathbb{P}^2(\mathbb{F}_3)$中的点（每个点取最后一个非零坐标为 1 的坐标），并数一数共有多少个。每条线上有多少个点？共有多少条直线？
:::

::: exercise exr:cubc-node-check {level=1}
三次曲线$y^2 = x^3 + 3x^2$是否非奇异？求它的奇点，说明每个奇点是节点还是尖点，并求该处的切线。然后用直线$y = tx$对该曲线参数化。
:::

::: exercise exr:cubc-homogenize {level=1}
写出第四条曲线$y^2 + y = x^3 - x$的齐次形式$F$。求它的无穷远点，在每个无穷远点处计算$\nabla F$，并证明$O$是拐点，切线为$Z = 0$。
:::

::: exercise exr:cubc-lean-point {level=1 lean=true}
用 Lean 证明$(3, 5)$位于$y^2 = x^3 - 2$上。在 Mathlib 中，`WeierstrassCurve`的系数为$a_1, a_2, a_3, a_4, a_6$，而`WeierstrassCurve.Affine.equation_iff`展开了`WeierstrassCurve.Affine.Equation`。

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Affine.Basic

/-- The curve y^2 = x^3 - 2 over ℚ, with a₆ = -2. -/
def E : WeierstrassCurve ℚ := ⟨0, 0, 0, 0, -2⟩

example : E.toAffine.Equation 3 5 := by
  sorry
```
:::

::: exercise exr:cubc-tangent-17 {level=2}
点$(-1, 4)$位于$y^2 = x^3 + 17$上。求该点处的切线、切线与曲线的第三个交点，以及$2 \cdot (-1, 4)$。
:::

::: exercise exr:cubc-flexes-e2 {level=2}
求$y^2 = x^3 + 1$在$\mathbb{C}$上方的拐点。其中哪些是有理点？（在$(x_0, y_0)$处且$y_0 \neq 0$时，在$x_0$处对$f(x) - (y_0 + m(x - x_0))^2$求二阶导数，其中$f = x^3 + 1$，且$m$是切线斜率。）
:::

::: exercise exr:cubc-node-param {level=2}
证明@prop:cubc-node-cusp的第 1 部分。在满足$2 \neq 0$的域上，曲线$y^2 = x^3 + x^2$在$(0, 0)$处有节点，切线为$y = \pm x$，且没有其他奇点。映射$t \mapsto (t^2 - 1, t^3 - t)$满射到其仿射点，除$\pm 1$都映到$(0, 0)$外是一一对应的。
:::

::: exercise exr:cubc-pq-count {level=2}
设$q$为一个素数幂。证明$\mathbb{P}^2(\mathbb{F}_q)$有$q^2 + q + 1$个点和$q^2 + q + 1$条线，每条线有$q + 1$个点，每个点位于$q + 1$条线上。
:::

::: exercise exr:cubc-e4-multiples {level=2}
设$P = (0, 0)$位于$y^2 + y = x^3 - x$上。继续@ex:cubc-e4-multiples的计算：算出$4P = P + 3P$和$5P = P + 4P$。然后算出$2P + 2P$，并与$4P$比较。
:::

::: exercise exr:cubc-chord-sequence {level=2 compute=true}
用`examples/T4/cubic`中的`Multiples`计算$y^2 = x^3 + 17$上$P = (-2, 3)$的$P, 2P, \ldots, 10P$。分母$x(nP)$的位数增长得有多快？每个分母都是平方吗？
:::

::: exercise exr:cubc-singular-test-proof {level=3}
证明@thm:cubc-singular-test。（先证明$F_X(x, y, 1) = f_x(x, y)$和$F_Y(x, y, 1) = f_y(x, y)$，然后用@lem:cubc-taylor的欧拉恒等式求出$F_Z(a, b, 1)$。）
:::

::: exercise exr:cubc-rational-third-proof {level=3}
证明@thm:cubc-rational-third。（选取$p$、$q \in K^3$张成该直线，或当$P = Q$时取切线，使得$P = [p]$，并考察$G(s, t) = F(sp + tq)$在$K[s, t]$中的因式。）
:::

::: exercise exr:cubc-weierstrass-smooth-proof {level=3}
证明@prop:cubc-weierstrass-smooth。然后说明，域$\mathbb{F}_p$上三次多项式$f$的重根在$p$为奇数时属于$\mathbb{F}_p$，因此域$\overline{\mathbb{F}_p}$上三次曲线$y^2 = f(x)$的奇点坐标属于$\mathbb{F}_p$。
:::

::: exercise exr:cubc-bezout-conic-param {level=3}
证明关于@sec:cubc-intersection中映射$\varphi$的断言，其中任意域都满足$2 \neq 0$。

1. 没有一条直线包含在$Q$中。
2. $\varphi(s, t)$在$Q$上，且对$(s, t) \neq (0, 0)$不为0。
3. $[s : t] \mapsto [\varphi(s, t)]$是从$\mathbb{P}^1(K)$到$Q$上所有点的$K$上的双射。
:::

::: exercise exr:cubc-nine-flexes {level=3}
设$C : F = 0$是$\mathbb{C}$上的非奇异平面三次曲线，$H = \det(\partial^2F/\partial X_i\partial X_j)$是它的黑森式，即三次或零次齐次多项式。

1. 设曲线$C$上的点$R = [0 : 0 : 1]$的切线为$Y = 0$，使得$F(x, y, 1) = y + ax^2 + bxy + cy^2 + (\text{terms of degree } 3)$。证明：$R$是挠点当且仅当$a = 0$，当且仅当$H(R) = 0$。
2. 射影坐标变换$F \mapsto F \circ A$将$H$变为$(\det A)^2 \, H \circ A$。由此推出：曲线$C$上的点是挠点当且仅当$H$在该点为零。
3. 运用贝祖定理（@rem:cubc-bezout）可证明$C$至多有九个挠点。
:::

::: exercise exr:cubc-newton {level=4 source=newton1704}
牛顿1704年的《三次曲线枚举》将实三次曲线分为72类@newton1704。其中一类是发散抛物线$y^2 = ax^3 + bx^2 + cx + d$（其中$a \neq 0$），他指出这类曲线有五种形态。

1. 取 $a = 1$。按其实根对三次多项式 $f = x^3 + bx^2 + cx + d$进行分类：三个互异实根、一个单实根和两个复根、一个二重实根位于单实根之上或之下、一个三重实根。绘制每种情况下的图形 $y^2 = f(x)$。
2. 在每种情况下，判断曲线是否非奇异；若奇异，判断它是节点还是尖点。牛顿五种形态中，哪一种的奇点是一个孤立的实点？为什么按@def:cubc-node-cusp的定义它是一个节点？
:::

::: exercise exr:cubc-fermat-tangent {level=4 source=weil1984}
费马在$y^2 = x^3 - 2$上的切线法，按韦尔的讲述[@weil1984, 第二章]，可由一个有理点得到另一个有理点。

1. 证明：曲线$y^2 = x^3 + c$上有理点$(x, y)$处的切线（其中$y \neq 0$）与曲线再次交于一点，该点的第一坐标为$x' = (x^4 - 8cx)/(4y^2)$。
2. 对于$c = -2$，从$(3, 5)$出发，应用公式两次。检验@sec:cubc-examples中$129/100$和$2\,340\,922\,881/58\,675\,600$的值。
3. 设$v(r)$为非零有理数$r$中2的指数。若$v(x) = -2k$且$k \geq 1$，则$v(y) = -3k$且$v(x') = -2k - 2$。由此可推知，从$(3, 5)$开始重复使用的切线法会得到无穷多个有理点。
:::
