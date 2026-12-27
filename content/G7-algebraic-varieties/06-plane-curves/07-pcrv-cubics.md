---
title: 三次曲线
---

## 含三项的三次曲线

三次曲线有十个系数，可逆矩阵有九个元素。所以可以预期会多出一个数，三次曲线没有单一的标准形，这与光滑二次曲线不同。我们能做到什么形式呢？

::: example ex:pcrv-fermat-weierstrass (另一种形式的费马三次曲线)
设$\operatorname{char} k \ne 2, 3$且$F = x^3 + y^3 + z^3$。点$[1 : -1 : 0]$是拐点，切线为$x + y = 0$。令$u = x + y$，$v = x - y$。则$x^3 + y^3 = \frac{1}{4}(u^3 + 3uv^2)$，所以
$$ F = \tfrac{3}{4}uv^2 + \tfrac{1}{4}u^3 + z^3 . $$
令$u = -\frac{4}{3}w$，上式变为$F = -\bigl(v^2w - z^3 + \frac{16}{27}w^3\bigr)$。所以曲线为$v^2w = z^3 - \frac{16}{27}w^3$。拐点移到了无穷远处。
:::

::: theorem thm:pcrv-cubics (三次曲线的标准形) {lean="none: this library has only one direction of the smoothness criterion, not the normal form"}
设$\operatorname{char} k \ne 2, 3$。设$F$是不可约三次多项式。

1. 经过射影坐标变换和乘以一个常数，
$$ F = y^2z - x^3 - axz^2 - bz^3 \qquad \text{with } a, b \in k . $$ {#eq:pcrv-normal-cubic}
2. 对所有的$a, b \in k$，形式@eq:pcrv-normal-cubic都是不可约的。它光滑当且仅当$4a^3 + 27b^2 \ne 0$。
3. 若不可约三次曲线不光滑，则恰有一个奇点，是结点或尖点。若是结点，则经过坐标变换和乘以常数后，$F$变为$y^2z - x^3 - x^2z$。若是尖点，则$F$以同样方式变为$y^2z - x^3$。
:::

@fig:pcrv-cubics展示了可能的实图形。

::: figure fig:pcrv-cubics {fig=g7-pcrv-cubics width=0.95}
四条实三次曲线$y^2 = x^3 + ax + b$及其对应的$4a^3 + 27b^2$值。从左到右，$(a, b)$依次是$(-3, 1)$、$(-3, 3)$、$(-3, 2)$和$(0, 0)$。前两个光滑，第三个有结点，最后一个有尖点。
:::

::: proof
*光滑情形下的 1.* 设 $F$ 为光滑的。由 @cor:pcrv-flex 知其有拐点。选取坐标系，使拐点为 $[0 : 1 : 0]$，且其切线为 $z = 0$。由于 $F$ 是不可约的，$z$ 不整除 $F$。因此 $F(x, y, 0)$ 是一个次数为 $3$ 的非零齐次多项式，在 $x = 0$ 处有阶数为 $3$ 的零点，即 $F(x, y, 0) = cx^3$ 且满足 $c \ne 0$。其余各项均含 $z$。在仿射部分 $y = 1$ 中，$F$ 在原点处的线性部分是 $z$ 的倍数，且不是 $0$。因此项 $y^2z$ 的系数为 $\alpha \ne 0$。
$$ F = \alpha y^2z + yz(\beta x + \gamma z) + cx^3 + c_1x^2z + c_2xz^2 + c_3z^3 . $$
把$y$换成$y - (\beta x + \gamma z)/(2\alpha)$。这消去含$yz$的项，只改变$c_1, c_2, c_3$。把$x$换成$x - c_1z/(3c)$。这消去项$x^2z$。现在$F = \alpha y^2z + cx^3 + c_2'xz^2 + c_3'z^3$。把$z$换成$-(c/\alpha)z$，再除以$-c$。就得到@eq:pcrv-normal-cubic。

*2 的证明。* @eq:pcrv-normal-cubic的因式分解会得到$f = y^2 - x^3 - ax - b$中的一种，因为$z$不整除形式（@lem:pvar-homogenization）。作为$y$在$k[x]$上的多项式，$f$是首一的，次数为$2$。非平凡分解应形如$(y - g)(y + g)$，其中$g \in k[x]$，$g^2 = x^3 + ax + b$。但$g^2$的次数是偶数。所以该形式不可约。

令$z = 0$，得到$x^3 = 0$，所以$[0 : 1 : 0]$是唯一的无穷远点。由于项$y^2z$，它是光滑的。在仿射平面中令$c(x) = x^3 + ax + b$。多项式$f$的导数为$2y$和$-c'(x)$。所以奇点是满足$(r, 0)$且$c(r) = c'(r) = 0$的点，即$r$是$c$的重根。若$r$是重根，则$c = (x - r)^2(x + 2r)$，因为根的和为$0$。所以
$$ a = -3r^2 , \qquad b = 2r^3 , \qquad 4a^3 + 27b^2 = -108r^6 + 108r^6 = 0 . $$ {#eq:pcrv-multiple-root}
反过来，设$4a^3 + 27b^2 = 0$。若$a = 0$，则$b = 0$，且$r = 0$是重根。若$a \ne 0$，令$r = -3b/(2a)$。则$r^2 = 9b^2/(4a^2) = -a/3$，因为$27b^2 = -4a^3$；又$2r^3 = 2r \cdot r^2 = b$。所以$a = -3r^2$和$b = 2r^3$，且$r$是$c = (x - r)^2(x + 2r)$的重根。这证明了 2。

*3 的证明。* 设$F$在$p$处奇异。若$q$是第二个奇点，则由@prop:pcrv-lines，过$p$和$q$的直线是一个分支，因为$2 + 2 > 3$。但$F$不可约，次数为$3$。所以$p$是唯一的奇点。把$p$放在$[0 : 0 : 1]$处。项$z^3$、$xz^2$、$yz^2$不出现，所以
$$ F = z\,Q(x, y) + B(x, y) , \qquad \deg Q = 2 , \quad \deg B = 3 . $$
若$Q = 0$，则$F = B$是三个一次形式的乘积（@prop:pvar-line-hypersurface），矛盾。所以$p$是二重点。形式$Q$有两个不同的一次因子，或一个二重一次因子；对$x$和$y$作线性变换后，它成为$xy$或$y^2$。

设$Q = xy$和$B = \alpha x^3 + \beta x^2y + \gamma xy^2 + \delta y^3$。把$z$换成$z - \beta x - \gamma y$。则$F = xyz + \alpha x^3 + \delta y^3$。这里$\alpha \ne 0$且$\delta \ne 0$，否则$y$或$x$整除$F$。把$x$和$y$分别除以$\alpha$和$\delta$的立方根，再缩放$z$，得到$F = xyz + x^3 + y^3$。所以所有有结点的不可约三次曲线都通过坐标变换互相等价。三次曲线$y^2z - x^3 - x^2z$是其中之一：如 2 中所证，它不可约，且在$[0 : 0 : 1]$处的最低次部分是$y^2 - x^2$。

如前，令$Q = y^2$且$B$。则$\alpha \ne 0$，否则$y$整除$F$。把$x$换成$x - \beta y/(3\alpha)$。这消去项$x^2y$。把$z$换成$z$减去$x$和$y$的线性组合。这消去$xy^2$和$y^3$。所以$F = y^2z + \alpha x^3$，再把$z$换成$-\alpha z$，得到$-\alpha(y^2z - x^3)$。在仿射部分$z = 1$中，这是$y^2 = x^3$，所以$p$是尖点。

*1 的奇异情形。* 尖点三次曲线形如@eq:pcrv-normal-cubic，其中$a = b = 0$。在$y^2z - x^3 - x^2z$中，把$x$换成$x - \frac{1}{3}z$。由于
$$ \left(x - \tfrac{1}{3}\right)^3 + \left(x - \tfrac{1}{3}\right)^2 = x^3 - \tfrac{1}{3}x + \tfrac{2}{27} , $$ {#eq:pcrv-node-normal}
便得到标准形，其中$a = -\frac{1}{3}$，$b = \frac{2}{27}$。
:::

作为验证，把@eq:pcrv-node-normal中的数代入，得到$4a^3 + 27b^2 = -\frac{4}{27} + \frac{4}{27} = 0$。所以一种标准形涵盖了两种奇异三次曲线：当$a = b = 0$时它有尖点；对其他满足$4a^3 + 27b^2 = 0$的$a, b$，它有结点，因为此时$r \ne 0$在@eq:pcrv-multiple-root中，且$y^2 = 3ru^2 + u^3$，其中$u = x - r$。

数$-(4a^3 + 27b^2)$是多项式$x^3 + ax + b$的判别式（@def:cgal-discriminant）。当它有三个不同的实根时，判别式为正，实曲线有两段，如@fig:pcrv-cubics的第一幅图所示。

## 标准形没有说明的事

数$a$和$b$不由曲线决定。把$x$换成$s^2x$，把$y$换成$s^3y$，其中$s \ne 0$，再除以$s^6$。这把$(a, b)$变为$(a/s^4, b/s^6)$。例如，取$s = \frac{1}{3}$，就把@ex:pcrv-fermat-weierstrass中的数$-\frac{16}{27}$变为$-432$。所以$x^3 + y^3 + z^3 = 0$也是曲线$y^2 = x^3 - 432$。对光滑三次曲线，比值$a^3 / (4a^3 + 27b^2)$在这样的替换下不变。可以证明，它只取决于曲线。它就是我们预期会多出的那个数，这里不需要再了解更多。

::: check chk:pcrv-cubics
1. 对哪些$b \in k$，$y^2 = x^3 - 3x + b$是光滑的？这里$\operatorname{char} k \ne 2, 3$。
2. 当$k = \mathbb{C}$时，$y^2z = x^3 + x^2z + z^3$光滑吗？
3. 哪些可约三次曲线有二重点但没有三重点？给出两个不射影等价的例子。
:::
