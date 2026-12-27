---
title: 一个点有许多名称
---

在直角坐标系中，每个点恰好有一组坐标$(x, y)$。在极坐标系中，这种情况不成立。一艘距离为5公里、位于角度$\frac{\pi}{9}$的船，也位于角度$\frac{\pi}{9} + 2\pi$，因为雷达波束旋转一圈后会回到同一射线。本节列出了一个点的所有极坐标表示，并允许负值$r$。

## 完整转圈

由@def:plr-coordinates可知，角$\theta$可以是终边为射线$OP$的任意角。加上$2\pi$不会改变这条射线，因此对每一个整数$k$，$(r, \theta)$与$(r, \theta + 2\pi k)$表示同一个点。极点是极端情况：对每一个$\theta$，$(0, \theta)$都表示它。

## 负半径

若$r$也可以为负，极坐标方程会更简单。思路是面向$\theta$的方向，然后向后走$|r|$。

::: definition def:plr-negative (负半径)
对于$r < 0$，数对$(r, \theta)$表示极坐标为$(|r|, \theta + \pi)$的点。该点位于$O$的距$|r|$处，处于与角度为$\theta$的射线相反方向的射线上。
:::

@prop:plr-convert的转换公式仍然成立。对于$r < 0$，该点是
$$ \big(|r|\cos(\theta + \pi),\ |r|\sin(\theta + \pi)\big) = \big(-|r|\cos\theta,\ -|r|\sin\theta\big) = (r\cos\theta,\ r\sin\theta). $$
所以从现在起，每一对实数$(r, \theta)$表示点$(r\cos\theta, r\sin\theta)$，该点到$O$的距离是$|r|$。

::: pitfall pit:plr-negative-direction (负半径指向相反方向)
名为$\left(-2, \frac{\pi}{3}\right)$的点不在$\frac{\pi}{3}$的方向上。它在$\frac{4\pi}{3}$的反方向上，位于第三象限：$\left(-2\cos\frac{\pi}{3}, -2\sin\frac{\pi}{3}\right) = (-1, -\sqrt{3})$。
:::

现在我们可以列出一个点的所有名称。

::: proposition prop:plr-names (一个点的所有名称)
设$P \neq O$称为$(r, \theta)$。命名$P$的数对恰好是
$$ (r,\ \theta + 2\pi k) \quad\text{and}\quad (-r,\ \theta + \pi + 2\pi k), \qquad k \text{ an integer}. $$
:::

::: proof
两组数对都表示$P$：第一组是因为$\cos$和$\sin$以$2\pi$为周期重复，第二组是因为$-r\cos(\theta + \pi) = r\cos\theta$和$-r\sin(\theta + \pi) = r\sin\theta$。

反过来，设$(s, \varphi)$表示$P$。与$O$的距离给出$|s| = |r|$，所以$s = r$或$s = -r$，且$s \neq 0$。若$s = r$，则$r\cos\varphi = r\cos\theta$且$r\sin\varphi = r\sin\theta$。除以$r$：角度$\varphi$和$\theta$具有相同的余弦和正弦。如同@sec:argument，它们相差整数个整圈，因此$\varphi = \theta + 2\pi k$。若$s = -r$，则$\cos\varphi = -\cos\theta = \cos(\theta + \pi)$，正弦也相同，因此$\varphi = \theta + \pi + 2\pi k$。
:::

::: example ex:plr-names (四个名字)
点$P = (1, \sqrt{3})$有$r = 2$和$\theta = \frac{\pi}{3}$。它的$-2\pi \le \theta < 2\pi$名称是
$$ \left(2, \tfrac{\pi}{3}\right), \quad \left(2, -\tfrac{5\pi}{3}\right), \quad \left(-2, \tfrac{4\pi}{3}\right), \quad \left(-2, -\tfrac{2\pi}{3}\right). $$
@fig:plr-names展示了带有$r = -2$的名称如何到达$P$：面向角度为$\frac{4\pi}{3}$的射线，再穿过$O$向后走。
:::

::: figure fig:plr-names {fig=s24-plr-names width=0.4}
点 $P = (1, \sqrt{3})$ 和它的两个名称。名称 $\left(2, \frac{\pi}{3}\right)$ 沿射线 $\frac{\pi}{3}$ 向前走 2 步。名称 $\left(-2, \frac{4\pi}{3}\right)$ 面向虚线射线 $\frac{4\pi}{3}$，向后走 2 步，经过 $O$，到达同一个点 $P$。
:::

## $r$和$\theta$中的方程

由于$x = r\cos\theta$、$y = r\sin\theta$和$x^2 + y^2 = r^2$对点的每个名称都成立，形如$x$和$y$的方程可以改写为$r$和$\theta$，也可以反过来。因为一个点有许多名称，我们需要一个规则来理解$r$和$\theta$中的方程。规则是：如果一个点的至少一个名称满足该方程，则该点满足这个方程。

例如，方程 $r = 3$ 描述以 $O$ 为圆心、半径为 3 的圆。点 $(-3, 0)$ 具有名称 $(-3, 0)$，该点不满足 $r = 3$，但它也具有名称 $(3, \pi)$，该点满足该方程。因此 $(-3, 0)$ 位于该圆上，这是理所当然的。方程 $r = -3$ 描述同一个圆，因为 $(r, \theta)$ 满足 $r = 3$ 当且仅当 $(-r, \theta + \pi)$ 满足 $r = -3$。

方程$\theta = \frac{\pi}{4}$描述了所有$\left(r, \frac{\pi}{4}\right)$，其中$r$为任意实数。当$r$为负时，这不只是一条射线：它是经过$O$的整条直线$y = x$。

::: proposition prop:plr-circle-pole (过极点的圆)
设$a \neq 0$。以$(a, 0)$为圆心、$|a|$为半径的圆被描述为
$$ r = 2a\cos\theta. $$
同样地，$r = 2b\sin\theta$与$b \neq 0$描述以$(0, b)$为圆心、半径为$|b|$的圆。
:::

::: proof
一点$(x, y)$在圆上当且仅当$(x - a)^2 + y^2 = a^2$，即当且仅当$x^2 + y^2 = 2ax$。对任意点$(r, \theta)$，这可表示为$r^2 = 2ar\cos\theta$，或$r(r - 2a\cos\theta) = 0$。

若点$P \neq O$在圆上，则其每一种名称都满足$r \neq 0$，因此每一种名称都满足$r = 2a\cos\theta$。极点也在圆上，而其名称$\left(0, \frac{\pi}{2}\right)$满足$r = 2a\cos\theta$。反过来，若某点的一个名称满足$r = 2a\cos\theta$，则它也满足$r^2 = 2ar\cos\theta$，所以该点在圆上。第二个命题的证明相同，只需将$x$换成$y$。
:::

::: check chk:plr-names
1. 再写出点$\left(3, \frac{\pi}{4}\right)$的两个名称，其中一个是$r$为负值的名称。
2. 求名为$\left(-4, \frac{\pi}{2}\right)$的点的直角坐标。
3. 将方程$x^2 + y^2 = 6y$化为极坐标形式，并说明它表示的曲线。
4. 点$P$的名称为$(-2, 0)$。它在曲线$r = 2$上吗？在曲线$\theta = 0$上吗？
:::
