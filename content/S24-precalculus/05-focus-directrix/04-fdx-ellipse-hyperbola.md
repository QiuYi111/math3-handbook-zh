---
title: 椭圆与双曲线的准线
---

@thm:fdx-eccentricity从一个焦点和一条准线出发，得到了椭圆或双曲线。本节则反过来进行。它从第4章中位于标准位置的椭圆和双曲线出发，求出它们的偏心率和准线。由于对称性，每条曲线都有两个焦点，因此也对应两条准线。

## 椭圆

取椭圆$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$，其中$a > b > 0$，焦点为$F_1 = (-c, 0)$和$F_2 = (c, 0)$，且$c^2 = a^2 - b^2$。设$e = \frac{c}{a}$。因为$0 < c < a$，所以数$e$在 0 和 1 之间。

::: theorem thm:fdx-ellipse-directrix (椭圆的准线)
椭圆$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$是满足$PF_2 = e \cdot d(P, \ell_2)$的点$P$的集合，其中$\ell_2$是直线$x = \frac{a}{e}$。同样，它也是满足$PF_1 = e \cdot d(P, \ell_1)$的点的集合，其中$\ell_1$是直线$x = -\frac{a}{e}$。所以它的离心率是$e = \frac{c}{a}$，准线是直线$x = \pm\frac{a}{e} = \pm\frac{a^2}{c}$。
:::

::: proof
条件$PF_2 = e\left|x - \frac{a}{e}\right| = |ex - a|$等价于其平方$(x - c)^2 + y^2 = (ex - a)^2$。展开两边，使用$ea = c$和$e^2 = \frac{c^2}{a^2}$：
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
$-2cx$项相互抵消。合并：$x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$，即$\frac{b^2}{a^2}x^2 + y^2 = b^2$。除以$b^2$得$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$。每一步均可逆向进行。左焦点与准线由反射$x \mapsto -x$得出，该反射将椭圆映射到自身。
:::

证明与@thm:con-ellipse-equation一致，它对椭圆上每一点都给出$PF_2 = a - \frac{c}{a}x = a - ex$。写成$PF_2 = e\left(\frac{a}{e} - x\right)$的形式，它说明焦半径是到直线$x = \frac{a}{e}$的距离的$e$倍。因为$e < 1$，所以准线$x = \frac{a}{e}$在顶点$(a, 0)$之外：椭圆的准线位于椭圆之外。

::: example ex:fdx-ellipse-numbers (椭圆 $\frac{x^2}{25} + \frac{y^2}{9} = 1$)
这里 $a = 5$、$b = 3$ 和 $c = 4$，因此 $e = \frac{4}{5}$，其准线为 $x = \pm\frac{25}{4}$。取椭圆上的点 $P = \left(3, \frac{12}{5}\right)$，如图 @fig:fdx-ellipse-dir所示。该点到 $F_2 = (4, 0)$ 的距离是 $\sqrt{1 + 5.76} = 2.6$。该点到右准线的距离是 $PQ = 6.25 - 3 = 3.25$，且确实有 $0.8 \times 3.25 = 2.6$。
:::

::: figure fig:fdx-ellipse-dir {fig=s24-fdx-ellipse-dir width=0.75}
椭圆$\frac{x^2}{25} + \frac{y^2}{9} = 1$，其中$e = 0.8$，其准线为$x = \pm 6.25$。对于点$P$，距离$PF_2 = 2.6$是到右准线的距离$PQ = 3.25$的$0.8$倍。
:::

## 双曲线

取双曲线$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$，其焦点为$(\pm c, 0)$和$c^2 = a^2 + b^2$。设$e = \frac{c}{a}$；此时$c > a$，所以$e > 1$。

::: proposition prop:fdx-hyperbola-directrix (双曲线的准线)
双曲线$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$是满足$PF_2 = e \cdot d(P, \ell_2)$的点$P$的集合，其中$\ell_2$是直线$x = \frac{a}{e}$；它也是满足$PF_1 = e \cdot d(P, \ell_1)$的点的集合，其中$\ell_1$是直线$x = -\frac{a}{e}$。它的离心率是$e = \frac{c}{a} > 1$。
:::

::: proof
代数运算与椭圆相同。对$PF_2 = |ex - a|$平方并展开，使用$ea = c$：
$$ x^2 - 2cx + c^2 + y^2 = \frac{c^2}{a^2}x^2 - 2cx + a^2. $$
合并：$x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$。此时$a^2 - c^2 = -b^2$，所以这是$-\frac{b^2}{a^2}x^2 + y^2 = -b^2$。除以$-b^2$得到$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$。左焦点和左准线由对称性得出。
:::

这与@thm:con-hyperbola-equation中的公式$PF_2 = \left|\frac{c}{a}x - a\right|$一致。因为$e > 1$，所以准线$x = \frac{a}{e}$位于中心与顶点$(a, 0)$之间：双曲线的准线位于它的两支之间。

::: example ex:fdx-hyperbola-numbers (双曲线 $\frac{x^2}{16} - \frac{y^2}{9} = 1$)
这里$a = 4$、$b = 3$和$c = 5$，所以$e = \frac{5}{4}$，准线为$x = \pm\frac{16}{5} = \pm 3.2$。点$P = \left(5, \frac{9}{4}\right)$在双曲线上，因为$\frac{25}{16} - \frac{81}{144} = \frac{25}{16} - \frac{9}{16} = 1$。它在$F_2 = (5, 0)$的正上方，所以$PF_2 = 2.25$。它到右准线的距离是$PQ = 5 - 3.2 = 1.8$，且$1.25 \times 1.8 = 2.25$。@fig:fdx-hyperbola-dir展示了这一点。
:::

::: figure fig:fdx-hyperbola-dir {fig=s24-fdx-hyperbola-dir width=0.75}
双曲线$\frac{x^2}{16} - \frac{y^2}{9} = 1$，其中$e = 1.25$，其准线$x = \pm 3.2$位于两支之间。对于点$P$，距离$PF_2 = 2.25$是距离$PQ = 1.8$的$1.25$倍。
:::

::: pitfall pit:fdx-ae (焦点在$\pm ae$，准线在$\pm\frac{a}{e}$)
两条曲线的焦点都在$x = \pm c = \pm ae$，准线在$x = \pm\frac{a}{e}$。两者很容易互换。一种记忆方法是：它们到中心的距离乘积为$ae \cdot \frac{a}{e} = a^2$，因此顶点$(a, 0)$位于两条曲线的右焦点与右准线之间。
:::

## 从$e$读出形状

偏心率决定了比值$\frac{b}{a}$，即形状。对于椭圆，$b^2 = a^2 - c^2 = a^2(1 - e^2)$，对于双曲线，$b^2 = c^2 - a^2 = a^2(e^2 - 1)$，所以
$$ \frac{b}{a} = \sqrt{1 - e^2} \quad\text{(ellipse)}, \qquad \frac{b}{a} = \sqrt{e^2 - 1} \quad\text{(hyperbola)}. $$
所以比值$\frac{b}{a}$确定了$e$，比值$e$确定了$\frac{b}{a}$。这证明了@prop:fdx-same-shape的逆命题：相似椭圆具有相同的比值$\frac{b}{a}$，因此也具有相同的$e$。表格显示，随着$e$的增大，椭圆逐渐变扁。

| $e$ | 0 | 0.3 | 0.6 | 0.8 | 0.95 | 0.99 |
|---|---|---|---|---|---|---|
| $\frac{b}{a}$ | 1 | 0.954 | 0.8 | 0.6 | 0.312 | 0.141 |

离心率$e = 0.3$的椭圆很难与圆区分，因为它比长度方向窄不到 5%。只有当$e$超过约 0.6 时，变扁才看得出来。对于双曲线，$e = \sqrt{2}$给出$b = a$，其渐近线$y = \pm x$互相垂直：这就是第 4 章中$xy = 1$的形状。

::: example ex:fdx-from-directrix (以焦点和准线定义的椭圆)
求以$(2, 0)$为焦点、以$x = 8$为准线、$e = \frac{1}{2}$的圆锥曲线。条件是$(x - 2)^2 + y^2 = \frac{1}{4}(x - 8)^2$。乘以 4 并展开：$4x^2 - 16x + 16 + 4y^2 = x^2 - 16x + 64$。$x$的项相消，得$3x^2 + 4y^2 = 48$，即$\frac{x^2}{16} + \frac{y^2}{12} = 1$。验证：$a = 4$、$c = \sqrt{16 - 12} = 2$、$e = \frac{2}{4}$和$\frac{a}{e} = 8$。
:::

::: check chk:fdx-ellipse-hyperbola
1. 求$\frac{x^2}{100} + \frac{y^2}{36} = 1$的偏心率和准线。
2. 求$\frac{x^2}{9} - \frac{y^2}{16} = 1$的偏心率和准线。
3. 一个椭圆有$a = 10$和$e = 0.6$。求$b$、焦点和准线。
4. 椭圆的准线能穿过椭圆吗？双曲线的准线能穿过双曲线吗？
:::
