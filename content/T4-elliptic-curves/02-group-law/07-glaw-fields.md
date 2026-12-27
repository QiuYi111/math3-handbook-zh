---
title: 其他域上的群
---

群律仅使用域运算，因此每个域都构成一个群。本节考察实数、复数和有限域。

## 更大的域给出更大的群

设$K \subset L$为域，设$E$为定义在$K$上的椭圆曲线。则$E$是定义在$L$上的椭圆曲线，具有相同的$\Delta \neq 0$，以及$E(K) \subset E(L)$。@prop:glaw-formulas的公式在$K$和$L$中给出相同的结果，因此$E(K)$是$E(L)$的一个子群。

对于定义在$\mathbb{Q}$上的曲线，这给出$E(\mathbb{Q}) \subset E(\mathbb{R}) \subset E(\mathbb{C})$；对于定义在$\mathbb{F}_p$上的曲线，这给出$E(\mathbb{F}_p) \subset E(\mathbb{F}_{p^n})$。

## 实数点

设$E$为$y^2 = x^3 + ax + b$加上$a, b \in \mathbb{R}$和$\Delta \neq 0$，并令$f(x) = x^3 + ax + b$。实点需要$f(x) \geq 0$，而$\Delta = 16\operatorname{disc}(f)$的符号决定$f$的实根个数。

- 若$\Delta < 0$，则$f$有一个实根$e$，实点在$[e, \infty)$上构成一条曲线。
- 若$\Delta > 0$，则$f$有实根$e_1 < e_2 < e_3$，实点在$[e_1, e_2]$处形成椭圆，并在$[e_3, \infty)$处形成一支。

在射影平面上，分支与$O$构成一条闭合曲线，因此$E(\mathbb{R})$是一条闭合曲线或两条（@fig:glaw-real）。写$E^0(\mathbb{R})$表示包含$O$的那一部分。

::: proposition prop:glaw-real-components (实点)
设$E$为$y^2 = x^3 + ax + b$对$\mathbb{R}$。则$E^0(\mathbb{R})$是$E(\mathbb{R})$的一个子群。若$\Delta < 0$，则它等于$E(\mathbb{R})$。若$\Delta > 0$，其指数为2，椭圆是它的另一个陪集。
:::

::: proof
对于$\Delta < 0$无需证明，因此设$\Delta > 0$。主要步骤是：一条实直线与椭圆相交于0个或2个点，计重数。

这对竖直线和无穷线成立。一条直线$y = mx + c$与$E$相交于$g(x) = f(x) - (mx + c)^2$为零处。选取$\xi$满足$e_2 < \xi < e_3$。则$g(\xi) \leq f(\xi) < 0$，而当$x$很大时，$g(x) > 0$。因此$g$在$(\xi, \infty)$中有奇数个根，这些就是分支上的点。其余的实根，即1或3减去这个奇数，是椭圆上的点。

现在设$P, Q \in E^0(\mathbb{R})$。过这两点的直线与椭圆相交于0个或2个点，因此$P * Q$不在该直线上。反射保持每一块，所以$P + Q$和$-P$位于$E^0(\mathbb{R})$中。

设$P$在椭圆上且$Q \in E^0(\mathbb{R})$。过它们的直线与椭圆相交于$P$，也交于$P * Q$，因此$P + Q$在椭圆上。反之，对于$P'$在椭圆上的点，过$P$和$P'$的直线其第三个交点为$E^0(\mathbb{R})$，故$P + P' \in E^0(\mathbb{R})$。由$P' = P$可得$2P \in E^0(\mathbb{R})$，所以$P' - P \in E^0(\mathbb{R})$，该指数为2。
:::

更进一步：$E^0(\mathbb{R})$ 与圆群 $\mathbb{R}/\mathbb{Z}$ 同构，所以
$$ E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \quad (\Delta < 0) , \qquad E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z} \quad (\Delta > 0) . $$
证明通过复点进行，这些点的晶格在复共轭作用下映射到自身；@exr:glaw-real-circles将其补全。

::: figure fig:glaw-real {fig=t4-glaw-real width=0.95}
上图：$y^2 = x^3 - 2$ 的实点（$\Delta < 0$）构成一个分支，该群是一个圆。下图：$y^2 = x^3 - x$ 的实点（$\Delta > 0$）构成过 $O$ 的分支 $E^0(\mathbb{R})$ 和一个椭圆，该群是两个圆。右侧把每个群画成圆，标出 $O$，并显示 2-挠点。
:::

$E(\mathbb{Q})$ 的有限子群落在 $E(\mathbb{R})$ 中，所以它是循环群，或是 $\mathbb{Z}/2\mathbb{Z}$ 与一个循环群的直积。对于 $y^2 = x^3 - x$，有理点 $O$、$(0, 0)$、$(\pm 1, 0)$ 构成 $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。

## 复数点

在 $\mathbb{C}$ 上，令 $Y = 2y$，曲线变成 $Y^2 = 4x^3 - g_2x - g_3$，其中 $g_2^3 - 27g_3^2 = \Delta \neq 0$。由 @thm:ell-uniformization，有格 $\Lambda$ 具有这些不变量，且 $\Phi(z) = (\wp(z), \wp'(z))$ 是到该曲线的群同构（@prop:ell-torus-curve，@eq:ell-group-law）。所以
$$ E(\mathbb{C}) \cong \mathbb{C}/\Lambda \cong \mathbb{R}/\mathbb{Z} \times \mathbb{R}/\mathbb{Z} . $$
所以阶数整除 $n$ 的点构成群 $\mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$，第八章详细说明这一点。

## 有限域上的点

在$\mathbb{F}_p$中有$p$个$x$的值，每个值最多对应两个$y$的值，因此$E(\mathbb{F}_p)$是一个有限阿贝尔群，最多有$2p + 1$个元素。它可表示为循环群的乘积（@thm:fab-structure），第六章证明只需两个因子即可。

::: example ex:glaw-f5-points (五元素域上的九个点)
在$\mathbb{F}_5$上考虑$y^2 = x^3 + x + 1$，它是由@ex:glaw-delta-f5给出的椭圆曲线。$\mathbb{F}_5$中的平方是$0$、$1 = (\pm 1)^2$和$4 = (\pm 2)^2$。

| $x$ | 0 | 1 | 2 | 3 | 4 |
|:---|---:|---:|---:|---:|---:|
| $x^3 + x + 1$ | 1 | 3 | 1 | 1 | 4 |
| $y$ | $1, 4$ | 无 | $1, 4$ | $1, 4$ | $2, 3$ |

所以有八个仿射点，加上$O$，该群共有9个元素。
:::

9阶群是$\mathbb{Z}/9\mathbb{Z}$或$\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$。在$\mathbb{F}_5$中，$P = (0, 1)$处切线的斜率为$1/2 = 3$，所以$x_3 = 9 \equiv 4$且$y_3 = -13 \equiv 2$。继续算下去，
$$ P = (0, 1), \; 2P = (4, 2), \; 3P = (2, 1), \; 4P = (3, 4), \; 5P = (3, 1), $$
$$ 6P = (2, 4), \; 7P = (4, 3), \; 8P = (0, 4), \; 9P = O . $$

::: proposition prop:glaw-f5-cyclic (九阶循环群)
$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上的群是9阶循环群，由$(0, 1)$生成。
:::

::: proof
这个列表显示了$3P \neq O$和$9P = O$，所以$P$的阶是9。
:::

经过$P$和$2P$的直线是$y = 4x + 1$。它在$\mathbb{F}_5^2$中的五个点里有三个在曲线上：$P$、$2P$和$(2, 4) = 6P$。因此$P + 2P = -6P = 3P$。在剩余类网格中，这条直线从上边缘穿出，又从下边缘穿回（@fig:glaw-fp-grid）。

::: figure fig:glaw-fp-grid {fig=t4-glaw-fp-grid width=0.7}
$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上的九个点画在5×5的剩余类网格中，用$P = (0, 1)$的倍数标注。经过$P$和$2P$的直线$y = 4x + 1$在网格中卷绕，它在曲线上的第三个点是$6P = (2, 4)$。
:::

`ellcurve`的测试文件检查共有九个点，且任意两点之和都在曲线上。它还$(0, 1)$的倍数与到$9P = O$为止的列表进行比较。第七章把$E(\mathbb{F}_p)$这类群用于密码学和因数分解。

::: check chk:glaw-fields
1. $E(\mathbb{R})$对于$y^2 = x^3 + 1$有多少个组成部分？
2. 在$\mathbb{F}_5$上，不用公式计算$P = (0, 1)$在$y^2 = x^3 + x + 1$上的$P + 8P$。
3. 为什么一条定义在$\mathbb{F}_p$上的曲线最多有$2p + 1$个点？
:::
