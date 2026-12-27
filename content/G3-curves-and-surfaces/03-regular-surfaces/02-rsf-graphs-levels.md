---
title: 图像与水平集
---

逐张坐标图检查三个条件很慢。两个定理能一次判定本书的大多数曲面：函数图像是正则曲面，函数取正则值的水平集也是正则曲面。反过来，每个正则曲面在其每一点附近都是某个函数的图像。由此可得一个判据，说明圆锥在顶点处不是正则曲面。

## 图像

::: theorem thm:rsf-graph (函数图像是正则曲面)
设$U \subseteq \mathbb{R}^2$为开集，且$f \colon U \to \mathbb{R}$为光滑函数。则图形$\{ (x, y, f(x, y)) : (x, y) \in U \}$是一个正则曲面，其单参数化为$\mathbf{x}(u, v) = (u, v, f(u, v))$。
:::

::: proof
该图像是$\mathbb{R}^3$的开集$V = U \times \mathbb{R}$上的$V \cap S$，且$\mathbf{x}$把$U$满射到它上面。映射$\mathbf{x}$光滑。投影$\mathbf{g}(x, y, z) = (x, y)$在$V$上连续且是$\mathbf{x}$的逆，所以由@lem:rsf-continuous-inverse，条件2成立。最后，$\mathbf{x}_u = (1, 0, f_u)$和$\mathbf{x}_v = (0, 1, f_v)$线性无关，因为只看它们的前两个坐标即可。
:::

::: lean thm:rsf-graph
:::

对$x = f(y, z)$和$y = f(x, z)$形式的图像也一样。抛物面$z = x^2 + y^2$和双曲面$z = xy$都是只需一张坐标图的正则曲面。

## 水平集

::: theorem thm:rsf-level-set (正则值的水平集)
设$W \subseteq \mathbb{R}^3$为开集，$F \colon W \to \mathbb{R}$光滑，$c$是$F$的正则值。若集合$S = F^{-1}(c)$非空，则它是正则曲面。
:::

::: proof
设$\mathbf{p} \in S$。因为$c$是正则值，所以$\nabla F(\mathbf{p}) \ne \mathbf{0}$。假设$F_z(\mathbf{p}) \ne 0$；其他情形只需重新命名坐标。写$\mathbf{p} = (a, b, d)$。对$n = 3$和$m = 1$应用隐函数定理（@thm:implicit-function），得到$\mathbb{R}^2$的开集$U \ni (a, b)$、$\mathbb{R}^3$的开集$V \ni \mathbf{p}$，以及光滑函数$\varphi \colon U \to \mathbb{R}$，使得
$$ V \cap S = \{ (u, v, \varphi(u, v)) : (u, v) \in U \} . $$
所以$V \cap S$是函数图像，由@thm:rsf-graph，映射$(u, v, \varphi(u, v))$在它上面满足三个条件。因为$V \cap S$在$S$中是开的，所以这是$S$在$\mathbf{p}$处的坐标图。
:::

::: example ex:rsf-quadrics (椭球面与双曲面)
对$a, b, c > 0$，椭球面
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 $$
是$F^{-1}(1)$是左侧多项式$F$的水平集。它的梯度$2(x/a^2, y/b^2, z/c^2)$是$\mathbf{0}$，只在原点为零，而在原点$F = 0$。所以$1$是正则值，椭球面是正则曲面。单叶双曲面$x^2 + y^2 - z^2 = 1$和双叶双曲面$-x^2 - y^2 + z^2 = 1$同理也是正则曲面，梯度为$2(x, y, -z)$或其相反向量。@fig:rsf-level-sets画出了这三个曲面。
:::

::: figure fig:rsf-level-sets {fig=g3-rsf-level-sets width=1.0}
三个正则值的水平集：椭球面 $x^2/4 + y^2 + z^2/0.64 = 1$，单叶双曲面 $x^2 + y^2 - z^2 = 1$ 和 双叶双曲面 $-x^2 - y^2 + z^2 = 1$。
:::

::: example ex:rsf-torus-level (环面)
设$0 < r < a$。N2 中的环面是到平面$z = 0$内以$z$轴为轴、半径为$a$的圆周距离为$r$的点集。令$\rho = \sqrt{x^2 + y^2}$时，它是水平集$F = r^2$
$$ F(x, y, z) = (\rho - a)^2 + z^2 , $$
在开集$W = \{ \rho > 0 \}$上，其中$F$是光滑的。它的梯度为$2\big( (\rho - a)x/\rho, \ (\rho - a)y/\rho, \ z \big)$。它只有在$z = 0$且$\rho = a$时才为$\mathbf{0}$，也就是在圆本身上，此时$F = 0 \ne r^2$。所以环面是正则曲面。环面位于$W$中，因为它的点满足$\rho \ge a - r > 0$。
:::

## 每个曲面在局部上都是函数图像

@thm:rsf-graph的逆命题在每一点附近成立。

::: proposition prop:rsf-local-graph (正则曲面在局部上是函数图像)
设$S$是正则曲面，$\mathbf{p} \in S$。则存在$\mathbb{R}^3$的开集$V$，使$\mathbf{p} \in V$，且$V \cap S$是某个坐标平面上光滑函数的图像：$z = f(x, y)$，$y = f(x, z)$或$x = f(y, z)$。
:::

::: proof
设$\mathbf{x} = (x, y, z) \colon U \to S$是坐标图，$\mathbf{x}(\mathbf{q}) = \mathbf{p}$。$d\mathbf{x}_{\mathbf{q}}$的$3 \times 2$矩阵秩为$2$，所以其中某两行构成可逆的$2 \times 2$矩阵。设$x$和$y$就是这两行，于是雅可比行列式$\partial(x, y)/\partial(u, v)$在$\mathbf{q}$处不为$0$。设$\pi(x, y, z) = (x, y)$。由反函数定理（@thm:inverse-function），映射$\pi \circ \mathbf{x}$是开集$U_1 \ni \mathbf{q}$到$\mathbb{R}^2$的开集$D \ni \pi(\mathbf{p})$的微分同胚，且有光滑逆映射$\mathbf{h} \colon D \to U_1$（@rem:inv-ck）。

由条件2，$\mathbf{x}(U_1)$在$S$中是开的，所以存在$\mathbb{R}^3$的开集$V$，使$\mathbf{x}(U_1) = V \cap S$。对$(x, y) \in D$，点$\mathbf{x}(\mathbf{h}(x, y))$属于$V \cap S$，其前两个坐标为$(x, y)$。所以它是$(x, y, f(x, y))$，且$f = z \circ \mathbf{h}$光滑。$V \cap S$的每一点都可写成某个$\mathbf{w} \in U_1$的$\mathbf{x}(\mathbf{w})$，于是$\mathbf{w} = \mathbf{h}(\pi(\mathbf{x}(\mathbf{w})))$。所以$V \cap S$是$f$在$D$上的图像。换选另外两行，就得到另两个坐标平面上的图像。
:::

## 圆锥面

双圆锥面$x^2 + y^2 = z^2$是$F = x^2 + y^2 - z^2$的水平集$F = 0$。它的梯度$2(x, y, -z)$在顶点为$\mathbf{0}$，所以@thm:rsf-level-set在那里不适用。定理不适用并不能证明圆锥面不是正则曲面。平面$z = 0$是水平集$z^2 = 0$，在整个平面上梯度$(0, 0, 2z)$都是$\mathbf{0}$。用@prop:rsf-local-graph检验即可得出结论。

::: proposition prop:rsf-cone (圆锥面在顶点处不是正则曲面)
设 $C = \{ x^2 + y^2 = z^2 \}$。则 $C \setminus \{\mathbf{0}\}$是正则曲面，但 $C$不是。单叶 $C_+ = \{ z = \sqrt{x^2 + y^2} \}$也不是正则曲面。
:::

::: proof
在开集$\mathbb{R}^3 \setminus \{\mathbf{0}\}$上，$F$的梯度从不为$\mathbf{0}$，所以由@thm:rsf-level-set，$C \setminus \{\mathbf{0}\}$是正则曲面。

假设$C$是一个正则曲面。由@prop:rsf-local-graph可知，存在一个开集$V \ni \mathbf{0}$，使得$V \cap C$是某个坐标平面上的图形。取$\varepsilon > 0$，使以$\mathbf{0}$为中心、半径为$2\varepsilon$的球包含在$V$内。$C$上的点$(\varepsilon, 0, \pm\varepsilon)$位于$V$内，且它们的$x$和$y$都相同。因此，$V \cap C$不是$z = f(x, y)$的图形。点$(0, \pm\varepsilon, \varepsilon)$的$x$和$z$都相同，点$(\pm\varepsilon, 0, \varepsilon)$的$y$和$z$都相同。因此，$V \cap C$完全不是任何坐标平面上的图形，矛盾。

对于$C_+$，同样的点对排除了它是$xz$-平面和$yz$-平面上的图形。如果它是$xy$-平面上的图形，那么它在$(0, 0)$附近就是$\sqrt{x^2 + y^2}$的图形，因为$C_+$正是这个图形。这个函数在$(0, 0)$处对$x$没有偏导数，因为$\lvert x \rvert$在$0$处也没有偏导数。所以它不光滑，矛盾。
:::

@fig:rsf-cone展示了两种情形。高斯以圆锥的顶点为例，说明曲面上可能有这样的点：该点处没有切平面[@gauss1827，第3条]。

::: figure fig:rsf-cone {fig=g3-rsf-cone width=1.0}
左：双锥面$x^2 + y^2 = z^2$。过$(\varepsilon, 0, 0)$的竖直线在顶点附近与它有两个交点，所以在顶点附近，它不是$xy$-平面上的图形。右：用平面$y = 0$截它，截面是两条直线$z = \pm x$。点$(\varepsilon, \pm\varepsilon)$的$x$相同，点$(\pm\varepsilon, \varepsilon)$的$z$相同。
:::

::: check chk:rsf-graphs-levels
1. $1$是$F = x^2 + y^2$在$\mathbb{R}^3$上的正则值吗？水平集是什么？
2. 证明集合$z^3 = x$是正则曲面，并用两种方式：作为图形，以及作为等值面。
3. $c$取哪些值时，水平集$x^2 + y^2 - z^2 = c$由@thm:rsf-level-set可知是正则曲面？
:::
