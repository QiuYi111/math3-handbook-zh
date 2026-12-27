---
title: 奇点与非奇点三次曲线
---

@sec:cubc-intersection找出梯度为零的点，使得经过这些点的任意直线都与曲线相交两次。弦-切线法则在这些点上失效。本节将寻找这些点，并说明三次函数$y^2 = f(x)$在什么情况下没有这样的点。

## 奇点

::: definition def:cubc-singular (奇点)
设 $C : F = 0$ 是 $K$ 上的射影平面曲线。若 $F_X(R) = F_Y(R) = F_Z(R) = 0$，则 $C$ 上含有 $K$ 的域上的点 $R$ 称为 $C$ 的**奇点**。若曲线 $C$ 在 $K$ 的代数闭包 $\overline{K}$ 上没有奇点，则称它是**非奇异曲线**。
:::

该条件不依赖于$R$的坐标，因为每个偏导数都是齐次的。在非奇异点$R$处，曲线具有唯一的切线$F_X(R)X + F_Y(R)Y + F_Z(R)Z = 0$。奇点的坐标可能位于$K$之外，因此$\overline{K}$。在该坐标图中，两个导数就足够了。

::: theorem thm:cubc-singular-test (图表中的梯度检验)
设$C : F = 0$为次数为$d$和$f(x, y) = F(x, y, 1)$的曲线。图表上的点$(a, b)$是$C$的奇点，当且仅当$f(a, b) = f_x(a, b) = f_y(a, b) = 0$成立。若$(a, b)$是$C$的非奇点，则其切线为$f_x(a, b)(x - a) + f_y(a, b)(y - b) = 0$。
:::

证明使用了欧拉恒等式@lem:cubc-taylor来推导$F_Z$（@exr:cubc-singular-test-proof）。第二个结论是微积分中的正切函数，其斜率为$-f_x/f_y$当$f_y \neq 0$时。

::: example ex:cubc-singular-e1 (小域上的第一条曲线)
设$f = y^2 - x^3 + 2$，所以$f_x = -3x^2$和$f_y = 2y$。在$\mathbb{Q}$上，$f_y = 0$导致$y = 0$，而$f_x = 0$导致$x = 0$，但$f(0, 0) = 2 \neq 0$。点$O$由@ex:cubc-o-flex可知是光滑的。因此该曲线在$\mathbb{Q}$上是光滑的，在$\mathbb{F}_p$上对$p \geq 5$也成立，理由相同。

在$\mathbb{F}_3$上，导数$f_x$处处为0，$f_y = 0$得出$y = 0$，而$x^3 = 2$得出$x = 2$。因此$(2, 0)$是奇点。在$\mathbb{F}_2$上，$f_y$处处为0，且$f_x = x^2 = 0$与$f = 0$给出奇点$(0, 0)$。方程$x^3 - 2$的判别式$-108 = -2^2 \cdot 3^3$解释了这两个素因子（@prop:cubc-weierstrass-smooth）。
:::

## 节点与尖点

把平面三次曲线的奇点$R$移到原点。由梯度判别法，$f$没有常数项和一次项，因此$f = f_2 + f_3$，其中$f_i$是$i$次齐次式。直线$y = mx$给出$f(x, mx) = x^2(f_2(1, m) + x f_3(1, m))$，所以当$f_2(1, m) = 0$时，它与$C$在$R$处至少相交三次，否则恰好相交两次。

::: definition def:cubc-node-cusp (节点与尖点)
设$R$为平面三次曲线$C$的一个奇点，该奇点已平移到原点，其中$f = f_2 + f_3$和$f_2 \neq 0$如上所述。则$R$是一个**节点**，当$f_2$是$\overline{K}$上两个不共线的线性形式的乘积时；是一个**尖点**，当$f_2$是某个常数乘以一个线性形式的平方时。$f_2$的线性因子给出$R$处的切线。
:::

若$f_2 = 0$，则$C$是过$R$的三条直线。否则$f_2$在$\overline{K}$上可因式分解，所以$R$是一个节点或一个尖点。

::: proposition prop:cubc-node-cusp (节点与尖点)
设$K$是一个具有$2 \neq 0$的域。

1. 曲线$y^2 = x^3 + x^2$在$(0, 0)$处有一个节点，切线为$y = x$和$y = -x$，且无其他奇点。映射$t \mapsto (t^2 - 1, t^3 - t)$将$K$映射到该曲线在$K$上的仿射点。它将$1$和$-1$分别映射到$(0, 0)$，并在$t$的其他值上是一一对应的。
2. 曲线$y^2 = x^3$在$(0, 0)$处有尖点，切线为$y = 0$，且无其他奇点。映射$t \mapsto (t^2, t^3)$是从$K$到该曲线在$K$上的仿射点的一一对应。
:::

::: proof
我们证明第2部分；第1部分是@exr:cubc-node-param。设$f = y^2 - x^3$，所以$f_x = -3x^2$和$f_y = 2y$。在奇点$f_y = 0$给出$y = 0$，然后$f = 0$给出$x = 0$。因此$(0, 0)$是该坐标图中的唯一奇点，而$O$是光滑的。这里$f_2 = y^2$，是$y$的平方，所以原点是一个尖点，其切线为$y = 0$。

点$(t^2, t^3)$在曲线上。如果$(x, y) \neq (0, 0)$在曲线上，则$x \neq 0$。代入$t = y/x$。则$t^2 = x^3/x^2 = x$和$t^3 = tx = y$，且$t = t^3/t^2$是唯一的这样的$t$。只有$t = 0$趋近于$(0, 0)$。
:::

@fig:cubc-node-cusp展示了两条曲线。

::: figure fig:cubc-node-cusp {fig=t4-cubc-node-cusp width=0.9}
左图：节点$y^2 = x^3 + x^2$，在原点处的切线$y = x$和$y = -x$。该环路位于$-1 \leq x \leq 0$之上。右图：尖点$y^2 = x^3$，在原点处的唯一切线$y = 0$。
:::

## 韦伊斯特拉斯三次曲线

对于本书中的韦伊斯特拉斯三次曲线，该判别法简化为 A5（@def:cgal-discriminant）的判别式（$\Delta(f) = c^4\prod_{i<j}(\alpha_i-\alpha_j)^2$），其中$\alpha_1, \alpha_2, \alpha_3$是$f$在$\overline{K}$中的根，$c$为其首项系数。当且仅当$f$有重根时，该判别式为 0。

::: proposition prop:cubc-weierstrass-smooth (韦伊斯特拉斯三次曲线)
设$K$是一个具有$2 \neq 0$的域，设$f \in K[x]$是首一三次多项式。曲线$y^2 = f(x)$是非奇异的，当且仅当$f$在$\overline{K}$中没有重根，即当且仅当$\Delta(f) \neq 0$。对于$f = x^3 + ax + b$，有$\Delta(f) = -4a^3 - 27b^2$。
:::

证明是@exr:cubc-weierstrass-smooth-proof，使用A5的@thm:sepn-multiple-root；公式是@prop:cgal-cubic-formula。运行曲线给出以下数值。

| 曲线 | $f(x)$ | $\Delta(f)$ |
|---|---|---|
| $y^2 = x^3 - 2$ | $x^3 - 2$ | $-108$ |
| $y^2 = x^3 + 1$ | $x^3 + 1$ | $-27$ |
| $y^2 = x^3 - x$ | $x^3 - x$ | $4$ |
| $y^2 + y = x^3 - x$ | $x^3 - x + 1/4$ | $37/16$ |

第四条曲线是$(y + 1/2)^2 = x^3 - x + 1/4$。四条曲线在$\mathbb{Q}$上都没有奇点。若素数$p \geq 3$不整除$\Delta$的分子，曲线在$\mathbb{F}_p$上仍无奇点。第二条曲线在$\mathbb{F}_3$上有一个奇点，位于$(2, 0)$；第四条曲线在$\mathbb{F}_{37}$上也有奇点。

::: pitfall pit:cubc-char-two (特征 2)
在满足$2 = 0$的域上，每条曲线$y^2 = f(x)$都是奇异的。此时$f_y = 0$，于是在$\overline{\mathbb{F}_2}$中取$x_0$，使$f'(x_0) = 0$，并取$y_0$为$f(x_0)$的平方根。第三条曲线在$\mathbb{F}_2$上的$(1, 0)$处奇异。一般魏尔斯特拉斯方程的$a_1xy$项和$a_3y$项避免了这种情况。第四条曲线$y^2 + y = x^3 - x$在$\mathbb{F}_2$上有$f_y = 2y + 1 = 1$，因此在那里非奇异。
:::

## 在有限域上寻找奇点

::: algorithm alg:cubc-singular (梯度法求奇点)
1. 给定一个齐次三次多项式 $F$ 和一个素数 $p$
2. 对$\mathbb{P}^2(\mathbb{F}_p)$中的每个点$[x : y : z]$，按@alg:cubc-proj的方式列出
3. | 若$F$、$F_X$、$F_Y$和$F_Z$在$\mathbb{F}_p$中的点$(x, y, z)$处都为零，输出$[x : y : z]$
:::

程序包中的函数`SingularPoints`实现这一操作。它的测试在$\mathbb{F}_3$上的第一条曲线上找到$[2 : 0 : 1]$，在$\mathbb{F}_2$上的第三条曲线上找到$[1 : 0 : 1]$，在$\mathbb{F}_2$上的第四条曲线上一个也没找到。当$y^2 = f(x)$且$p$为奇数时，不会漏掉任何点，因为三次多项式在$\mathbb{F}_p$上的重根属于$\mathbb{F}_p$（@exr:cubc-weierstrass-smooth-proof）。

判别式也给出了实点的形状。实点都落在满足$f(x) \geq 0$的点集上。当有三个实根时，$\Delta(f) > 0$，该点集为$[\alpha_1, \alpha_2] \cup [\alpha_3, \infty)$：一个卵形部分和一个无界部分。当只有一个实根$\alpha$和一对共轭复根$\beta$、$\bar\beta$时，因子$(\beta - \bar\beta)^2$为负，因此$\Delta(f) < 0$，曲线只有一片（@fig:cubc-shapes）。

::: figure fig:cubc-shapes {fig=t4-cubc-shapes width=1}
四条运行曲线的实点。前两条满足$\Delta < 0$，各只有一片。第三、第四条满足$\Delta > 0$，各有一个卵形部分和一个无界部分。第四条曲线按$(y + 1/2)^2 = x^3 - x + 1/4$绘制，关于直线$y = -1/2$对称。
:::

::: check chk:cubc-singular
1. 求$y^2 = x^3 - 3x + 2$在$\mathbb{Q}$上的奇点，并判断每个奇点是节点还是尖点。
2. 对于哪些素数 $p$，$y^2 = x^3 - x$在$\mathbb{F}_p$上是奇异的？
3. 三次曲线$y^2 = x^3 + 1$在$\mathbb{F}_2$上是否有奇点？用梯度检验找出它。
:::
