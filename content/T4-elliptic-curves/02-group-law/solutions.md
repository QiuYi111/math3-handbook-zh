---
title: 答案与解法
---

## 自我检测

::: answer chk:glaw-group
1. 过这两点的直线$x = 0$的第三点是$O$，所以和是$O * O = O$。2. 直线$y = x + 1$经过$P = (2, 3)$、$2P = (0, 1)$和$3P = (-1, 0)$。所以$P + 2P = O * 3P = -3P$。3. 它等于自己的镜像，因此是自身的逆元，并且它不是$O$。
:::

::: answer chk:glaw-formulas
1. 斜率是$\lambda = (0 - 3)/(-1 - 2) = 1$。于是$x_3 = 1 - 2 - (-1) = 0$和$y_3 = -(1 \cdot (0 - 2) + 3) = -1$。所以$(2, 3) + (-1, 0) = (0, -1)$，在@fig:glaw-e1-table的表中等于$P + 3P = 4P$。2. 这里$-(x, y) = (x, -y - 1)$。所以$-(1, 0) = (1, -1)$和$-(-1, -1) = (-1, 0)$。3. 阶为 2 的点等于其自身的逆元：$y_1 = -y_1 - a_1x_1 - a_3$，即$2y_1 + a_1x_1 + a_3 = 0$。
:::

::: answer chk:glaw-associativity
1. 对两边都应用$O * {\cdot}$。由于$A + B = O * (A * B)$，左边变成$(P + Q) + R$，右边变成$P + (Q + R)$。2. 直线$\ell_2$经过$P + Q$、$R$和$X$；直线$m_3$经过$P$、$Q + R$和$Y$。证明之后，$X = Y$在这两条直线上。3. 九个点都在$E$上，而任何不是$E$的组成成分的直线，由@lem:glaw-line-divides可知，与它最多交于三点。
:::

::: answer chk:glaw-weierstrass
1. 这个方程是 $[1, 0, 1, 0, 0]$。因此 $b_2 = 1 + 0 = 1$、$b_4 = 0 + 1 \cdot 1 = 1$ 和 $b_6 = 1 + 0 = 1$。2. 不是。它的判别式是 $-432 = -16 \cdot 27$，在 $\mathbb{F}_3$ 中等于 0。事实上 $x^3 + 1 = (x + 1)^3$ 在特征为 3 的情况下成立。3. 有重量为 2 的 $x$ 和重量为 3 的 $y$，每一项的重量都是 6。系数 $a_5$ 会乘以一个重量为 1 的单项式，而这样的单项式并不存在。
:::

::: answer chk:glaw-j-invariant
1. 这个方程满足$a = 0$，所以$c_4 = 0$且$j = 0$。2. 缩放$[\tfrac12, 0, 0, 0]$，即$x = x'/4$和$y = y'/8$。由此得到$y'^2 = x'^3 + 64$。3. 对实数$u$，数$u^6 = (u^3)^2$至少为 0。在$\mathbb{C}$中，每个数都有六个六次方根。
:::

::: answer chk:glaw-nagell
1. $F$在$P = [0 : 1 : 0]$处对$z$的导数是$d$，另外两个偏导数在该处为 0。该点是非奇点，所以$d \neq 0$。2. 取$k = 9$，有$X = 12 \cdot 9/3 = 36$和$Y = 36 \cdot 9 \cdot 1/3 = 108$。于是$(2, 1)$映到$(36, 108)$。3. 它把$Y$映到$-Y$，并保持$X$不变。在这个模型上，它就是映射$P \mapsto -P$。
:::

::: answer chk:glaw-fields
1. 一个是。它的判别式是$-432 < 0$，所以$x^3 + 1$只有一个实根，即$-1$。2. $P + 8P = 9P = O$，因为$P$的阶为 9。3. $x$的$p$个值中，每个值最多对应两个$y$的值，而$O$又增加一个。
:::

## 习题

::: solution exr:glaw-double-three-five
这里 $\lambda = 27/10$。然后 $x_3 = \lambda^2 - 2x_1 = 729/100 - 6 = 129/100$，和
$$ y_3 = -\left( \lambda(x_3 - x_1) + y_1 \right) = -\left( \frac{27}{10} \cdot \left( -\frac{171}{100} \right) + 5 \right) = -\frac{383}{1000} . $$
所以 $2P = (129/100, -383/1000)$。在曲线上： $(129/100)^3 - 2 = 146689/10^6 = (383/1000)^2$。
:::

::: solution exr:glaw-37a-inverse
这里 $a_1 = 0$ 和 $a_3 = 1$，所以 $-(x, y) = (x, -y - 1)$，且 $-(2, -3) = (2, 2)$。两者都得到 $y^2 + y = 6 = x^3 - x$。
:::

::: solution exr:glaw-delta-32a
这个方程是$[0, 0, 0, -1, 0]$。因此$b_2 = 0$、$b_4 = -2$、$b_6 = 0$和$b_8 = -1$。于是$c_4 = 0 - 24(-2) = 48$、$c_6 = 0$和$\Delta = -8(-2)^3 = 64$。又有$j = 48^3/64 = 110592/64 = 1728$。由于$\Delta = 64 > 0$，三次式$x^3 - x$有三个实根$-1, 0, 1$，所以$E(\mathbb{R})$有两个连通分支：一个是在$[-1, 0]$上的椭圆环，另一个是在$[1, \infty)$上的无界分支。
:::

::: solution exr:glaw-collinear-sum
如果$P$、$Q$、$R$三点共线，那么$R = P * Q$，因此$P + Q = O * R = -R$和$P + Q + R = O$。反过来，如果$P + Q + R = O$，那么$R = -(P + Q) = O * (O * (P * Q))$。由于$O * (O * S) = S$，这就是$R = P * Q$。特别地，$P * Q = -(P + Q)$。
:::

::: solution exr:glaw-lean-delta
`simp` 集将`Δ`展开为$a_i$，再由`norm_num`对结果求值。

```lean
import Mathlib.AlgebraicGeometry.EllipticCurve.Weierstrass

/-- The curve y^2 = x^3 - x over the rationals. -/
def E32 : WeierstrassCurve ℚ := { a₁ := 0, a₂ := 0, a₃ := 0, a₄ := -1, a₆ := 0 }

example : E32.Δ = 64 := by
  norm_num [E32, WeierstrassCurve.Δ, WeierstrassCurve.b₂, WeierstrassCurve.b₄,
    WeierstrassCurve.b₆, WeierstrassCurve.b₈]
```
:::

::: solution exr:glaw-37a-multiples
这里$a_3 = 1$、$a_4 = -1$，其余系数为 0。对$4P = 3P + P$，过$(-1, -1)$和$(0, 0)$的弦是$y = x$，有$\lambda = 1$和$\nu = 0$。所以$x_3 = 1 + 1 - 0 = 2$和$y_3 = -2 - 0 - 1 = -3$，即$4P = (2, -3)$。对$5P$，过$(2, -3)$和$(0, 0)$的弦是$y = -\tfrac32 x$。所以$x_3 = \tfrac94 - 2 = \tfrac14$和$y_3 = \tfrac32 \cdot \tfrac14 - 1 = -\tfrac58$，即$5P = (\tfrac14, -\tfrac58)$。对$6P$，过$(\tfrac14, -\tfrac58)$和$(0, 0)$的弦是$y = -\tfrac52 x$。所以$x_3 = \tfrac{25}{4} - \tfrac14 = 6$和$y_3 = \tfrac52 \cdot 6 - 1 = 14$，即$6P = (6, 14)$。
:::

::: solution exr:glaw-xy-weierstrass
这里$b_2 = 1$、$b_4 = 0$、$b_6 = -4$和$b_8 = -1$，以及$\eta = 2y + x$时，曲线是$\eta^2 = 4x^3 + x^2 - 4$。然后$c_4 = 1$和$c_6 = 863$，代入$x = (X - 3)/36$、$\eta = Y/108$得
$$ Y^2 = X^3 - 27X - 46602 . $$
原方程的判别式是$\Delta = -1 \cdot (-1) - 27 \cdot 16 = -431$，且$j = c_4^3/\Delta = -1/431$。对新方程，$-16(4 \cdot (-27)^3 + 27 \cdot 46602^2) = -938193186816 = 6^{12} \cdot (-431)$。这个变换的$u = 1/6$，所以这是$u^{-12}\Delta$，正如@prop:glaw-delta-scale所述。
:::

::: solution exr:glaw-j-zero-f7
由@alg:glaw-short-form，每条曲线都可化为短形式，而$j = 0$意味着$a = 0$，其中$b \neq 0$。两个短形式之间的变换是缩放，有$b' = u^{-6}b = b$，因为$u^6 = 1$在$\mathbb{F}_7^\times$中。所以六条曲线$y^2 = x^3 + b$两两不同构。它们的点数分别是 12、9、13、3、7 和 4。
:::

::: solution exr:glaw-order-f5
倍数列于@sec:glaw-fields：$P = (0, 1)$，$2P = (4, 2)$，$3P = (2, 1)$，$4P = (3, 4)$，$5P = (3, 1)$，$6P = (2, 4)$，$7P = (4, 3)$，$8P = (0, 4)$和$9P = O$。点$(2, 1) = 3P$的阶为$9/\gcd(3, 9) = 3$，点$(3, 4) = 4P$的阶为$9/\gcd(4, 9) = 9$。
:::

::: solution exr:glaw-flex-order-three
由@exr:glaw-collinear-sum，有$P * P = -2P$。点$P$是拐点，当且仅当它在$P$处的切线只与$E$交于$P$，也就是当$P * P = P$成立时。这表示$-2P = P$，即$3P = O$。在$y^2 = x^3 + 1$上，群$\mathbb{Z}/6\mathbb{Z}$中@prop:glaw-e1-z6的 3 阶点是$2P = (0, 1)$和$4P = (0, -1)$。这些点处的切线是$y = \pm 1$，它与曲线相交于$x^3 = 0$，而且是三重交点。点$O$始终是拐点，所以有理拐点是$O$、$(0, 1)$和$(0, -1)$。
:::

::: solution exr:glaw-sum-cubes-26
用$k = 26$，点$(3, -1)$映到$X = 12 \cdot 26/2 = 156$和$Y = 36 \cdot 26 \cdot 4/2 = 1872$，位于$Y^2 = X^3 - 292032$上。该处的切线斜率是$39/2$，所以$2P = (273/4, -1287/8)$。反方向映射给出
$$ u = \frac{936 - 1287/8}{6 \cdot 273/4} = \frac{53}{28} , \qquad v = \frac{936 + 1287/8}{6 \cdot 273/4} = \frac{75}{28} . $$
确实 $53^3 + 75^3 = 148877 + 421875 = 570752 = 26 \cdot 28^3$。因此 $26 = (53/28)^3 + (75/28)^3$。
:::

::: solution exr:glaw-assoc-thousand
测试`TestAssociativityThousand`在`examples/T4/ellcurve/ellcurve_test.go`中用固定种子运行。全部 1000 组三元组都通过。$30P$的$x$坐标是最大的和，整数部分有 528 位数字，小数部分有 526 位数字。这个测试检验的是代码，而不是定律（@pit:glaw-assoc-numbers）。
:::

::: solution exr:glaw-cayley-bacharach-distinct
(a) 如果直线$L = 0$包含其中四个点，那么$F_1$和$F_2$会在这条直线的四个点处为零。对$d = 3$使用@lem:glaw-line-divides，形式$L$就会同时整除二者，即它们是公因子。

(b) 设$Q$是通过七个点的圆锥曲线。如果$Q$在$K$上分解为两条直线，其中一条会含四个点，与 (a) 矛盾。在$\bar K$上两条共轭直线至多共有一个$K$点。因此$Q$在$\bar K$上不可约；又因为$2 \neq 0$，它的对称矩阵可逆。在$\bar K$上，由@prop:cubc-bezout-conic，它与没有公共分量的三次曲线至多交于六点。所以$Q$同时整除$F_1$和$F_2$，与无公因式矛盾。

(c) 形式$F_1$和$F_2$互不为倍数，因为它们没有公因式。由 (a) 和 (b)，对九个点的任意次序，@thm:glaw-cayley-bacharach的条件都成立。
:::

::: solution exr:glaw-delta-scale
平移，然后剪切，然后缩放组合得到$x = u^2x' + r$，$y = u^3y' + su^2x' + t$。

（b）在缩放下，由@eq:glaw-change-a得$a_i' = u^{-i}a_i$，因此$b_i' = u^{-i}b_i$，因为$b_i$的权重为$i$。在剪切下，直接展开得$b_i' = b_i$。在平移下，$b_2' = b_2 + 12r$、$b_4' = b_4 + rb_2 + 6r^2$、$b_6' = b_6 + 2rb_4 + r^2b_2 + 4r^3$和$b_8' = b_8 + 3rb_6 + 3r^2b_4 + r^3b_2 + 3r^4$。

（c）缩放按权重将$c_4$、$c_6$和$\Delta$分别乘以$u^{-4}$、$u^{-6}$和$u^{-12}$。剪切不改变任何东西。对于平移，代入$c_4 = b_2^2 - 24b_4$：
$$ (b_2 + 12r)^2 - 24(b_4 + rb_2 + 6r^2) = b_2^2 - 24b_4 . $$
将相同的代换代入$c_6$和@eq:glaw-delta中，得到$c_6' = c_6$和$\Delta' = \Delta$。这些是具有整数系数的恒等式，因此在任意域上都成立。
:::

::: solution exr:glaw-j-classifies
相同的 j-不变量给出$a^3b'^2 = a'^3b^2$，正如@thm:glaw-j-classifies的证明那样。由于$K$是代数闭域，存在$u$使得$u^4 = a/a'$。于是
$$ (u^6)^2 = u^{12} = \frac{a^3}{a'^3} = \frac{b^2}{b'^2} , $$
所以$u^6 = \pm b/b'$。如果符号为$-$，就把$u$换成$iu$，其中$i^2 = -1$。这保持$u^4$不变，并改变$u^6$的符号。现在$a' = u^{-4}a$且$b' = u^{-6}b$，因此由@eq:glaw-short-scaling，伸缩$[u, 0, 0, 0]$把第一条曲线变成第二条曲线。

在$\mathbb{Q}$上取$y^2 = x^3 + x + 1$和$y^2 = x^3 + 4x + 8$。两者都有$4a^3/(4a^3 + 27b^2) = 4/31$，所以有相同的$j$。在$\mathbb{Q}$上的同构必将是一个满足$u^4 = 1/4$和$u^6 = 1/8$的伸缩，因此$u^2 = \tfrac12$。没有有理数的平方等于$\tfrac12$。
:::

::: solution exr:glaw-real-circles
（a）对级数进行共轭运算可知，$\bar\Lambda$具有实不变量$g_2$和$g_3$。两个晶格具有相同的$j$，因此$\bar\Lambda = c\Lambda$对于某个$c \neq 0$成立，依据@thm:ell-uniformization和@prop:ell-similar-lattices。由@eq:ell-scaling可知，$c^4 = 1$当且仅当$g_2 \neq 0$，且$c^6 = 1$当且仅当$g_3 \neq 0$。若$g_2g_3 \neq 0$，则$c = \pm 1$。若$g_3 = 0$或$g_2 = 0$，则$\Lambda$与$\Lambda_i$或$\Lambda_\rho$相似，后者在四次或六次单位根作用下保持稳定。在所有情形下$c\Lambda = \Lambda$，因此$\bar\Lambda = \Lambda$。

（b）从该级数可知，$\Phi(\bar z) = \overline{\Phi(z)}$。所以$\Phi(z)$是实数当且仅当$\Phi(\bar z) = \Phi(z)$，即当且仅当$\bar z - z \in \Lambda$。

（c）设$\omega_1 > 0$生成$\Lambda \cap \mathbb{R}$，$i\omega_2$生成$\Lambda \cap i\mathbb{R}$且$\omega_2 > 0$。由于$2\omega = (\omega + \bar\omega) + (\omega - \bar\omega)$，要么是矩形情形$\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}i\omega_2$，要么$\Lambda$也包含$(\omega_1 + i\omega_2)/2$。条件$\bar z - z = -2i \operatorname{Im} z \in \Lambda$说明$\operatorname{Im} z \in \tfrac{\omega_2}{2}\mathbb{Z}$。在矩形情形下，模$\Lambda$的解是两个圆$\mathbb{R}/\mathbb{Z}\omega_1$和$\tfrac{i\omega_2}{2} + \mathbb{R}/\mathbb{Z}\omega_1$，群是$\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。在另一种情形下，$\tfrac{i\omega_2}{2} \equiv -\tfrac{\omega_1}{2}$模$\Lambda$，因此第二个圆就是第一个圆，群是$\mathbb{R}/\mathbb{Z}$。

（d）群$\mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$有三个阶为 2 的元素，而$\mathbb{R}/\mathbb{Z}$有一个。阶为 2 的实点$(e, 0)$在$\Delta > 0$时有三个，在$\Delta < 0$时有一个。
:::

::: solution exr:glaw-poincare
（a）和（b）对任意$A$和$B$，@exr:glaw-collinear-sum给出$A * B = -(A + B)$。所以
$$ P \oplus Q = T * (P * Q) = -\big( T - (P + Q) \big) = P + Q - T . $$
双射$\varphi(P) = P - T$满足$\varphi(P \oplus Q) = \varphi(P) + \varphi(Q)$，所以$\oplus$是以$T$为零元的群运算，且$\varphi$是同构。

（c）群$(E(\mathbb{Q}), \oplus)$和群$(E(\mathbb{Q}), +)$是同构的，因此它们具有相同的结构，需要相同数量的生成元。
:::

::: solution exr:glaw-nagell
（a）由@sec:glaw-group的事实 2，过$P$的切线的第三个点$Q$是有理点，且$Q \neq P$，因为$P$不是挠点。

（b）取$Q = [0 : 1 : 0]$时，$y^3$的系数为$F(0, 1, 0) = 0$，因此$F = y^2L + yM + N$，其中$L$、$M$和$N$分别是$x$和$z$中次数为 1、2、3 的齐次多项式。

（c）展开得$(2Ly + M)^2 = 4L^2y^2 + 4LMy + M^2 = 4L(F - N) + M^2$。因此$4LF = (2Ly + M)^2 - G$，其中$G = M^2 - 4LN$。过$Q$的直线为$\beta x = \alpha z$，这种直线与其他两个点重合，恰好当判别式$G(\alpha, \beta)$为零时。过$Q$与$P$的直线是$P$处的切线，所以$G$在该处为零。该根是单根。在$z = 1$中取$P$，并令$f = F(x, y, 1)$。在$P$处，$f = 0$且$f_y = 2Ly + M = 0$，因此对$4Lf = (2Ly + M)^2 - G$关于$x$求导得$4Lf_x = -G_x$。这里$f_x \neq 0$，因为$P$是非奇异的；又$L \neq 0$在$P$处，否则$Q$处的切线（即$L = 0$）也会是$P$处的切线。所以在$P$处有$G_x \neq 0$。

（d）写成$g(x) = g_1(x - r) + g_2(x - r)^2 + g_3(x - r)^3 + g_4(x - r)^4$，其中$g_1 = g'(r) \neq 0$。令$x = r + 1/t$，$w = \eta t^2$。于是
$$ w^2 = g_1t^3 + g_2t^2 + g_3t + g_4 . $$
乘以$g_1^2$，并代入$W = g_1t$、$V = g_1w$：
$$ V^2 = W^3 + g_2W^2 + g_1g_3W + g_1^2g_4 , $$
得到一个魏尔斯特拉斯方程。根$x = r$变为$t = \infty$，即点$O$。
:::
