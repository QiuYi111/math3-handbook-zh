---
title: 平面的旋转
---

平面的旋转会将每个点绕一个固定中心转动一个固定的角度。点到中心的距离保持不变。绕$0$的旋转是乘法运算，绕其他中心的旋转则需要多一步操作。

## 绕原点的旋转

设 $u = \cos\alpha + i\sin\alpha$。则 $|u| = 1$ 和 $\arg u$ 与 $\alpha$ 的差是 $2\pi$ 的倍数。由 @thm:polar-product，乘以 $u$ 将每个 $z$ 绕 $0$ 旋转 $\alpha$，且不拉伸。因此，绕 $0$ 旋转 $\alpha$ 的变换是
$$ z \mapsto uz, \qquad u = \cos\alpha + i\sin\alpha. $$
两次关于$0$的旋转，先旋转$\alpha$，再旋转$\beta$，相当于一次旋转$\alpha + \beta$。用数表示：$(\cos\beta + i\sin\beta)(\cos\alpha + i\sin\alpha) = \cos(\alpha + \beta) + i\sin(\alpha + \beta)$。

::: example ex:polar-rotate-origin
将$z = 4 + 2i$绕$0$旋转$\pi/3$。用$u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$，
$$ uz = \left(\tfrac{1}{2} + \tfrac{\sqrt{3}}{2}\,i\right)(4 + 2i) = (2 - \sqrt{3}) + (1 + 2\sqrt{3})i. $$
检查：$|uz|^2 = (2 - \sqrt{3})^2 + (1 + 2\sqrt{3})^2 = 7 - 4\sqrt{3} + 13 + 4\sqrt{3} = 20 = |z|^2$.
:::

## 绕任意中心旋转

绕点$c$旋转时，先将$c$移到$0$，再绕$0$旋转，最后将$0$移回$c$（@fig:polar-rotate-about）。

::: proposition prop:polar-rotate-about (绕给定中心旋转)
绕点$c$旋转角$\alpha$，将$z$映到
$$ z' = c + u(z - c), \qquad u = \cos\alpha + i\sin\alpha. $$ {#eq:polar-rotate-about}
:::

::: proof
旋转保持到$c$的距离，并将从$c$指向$z$的箭头转过$\alpha$。从$c$到$z$的有向线段是复数$z - c$，从$c$到$z'$的有向线段是$z' - c$。所以$z' - c$是$z - c$绕$0$旋转$\alpha$，即$z' - c = u(z - c)$。
:::

::: lean prop:polar-rotate-about
:::

::: figure fig:polar-rotate-about {fig=s23-polar-rotate-about width=0.95}
绕$c = 3 + 2i$旋转$\pi/2$，作用于$z = 5 + 3i$。（a）将$c$移到$0$：$z - c = 2 + i$。（b）绕$0$旋转：$i(z - c) = -1 + 2i$。（c）将$0$移回$c$：$z' = c + i(z - c) = 2 + 4i$。
:::

::: example ex:polar-rotate
将$z = 5 + 3i$绕$c = 3 + 2i$旋转$\pi/2$。这里$u = i$，$z - c = 2 + i$，$i(2 + i) = -1 + 2i$。所以$z' = 3 + 2i + (-1 + 2i) = 2 + 4i$。验证：$|z' - c| = |-1 + 2i| = \sqrt{5} = |z - c|$。
:::

绕$c$的半周旋转，其中$u = -1$，将$z$映到$c - (z - c) = 2c - z$。这是关于点$c$的中心对称，且$c$是$z$与$2c - z$的中点。

## 正方形与等边三角形

旋转能快速得到正多边形的顶点。

::: example ex:polar-equilateral
设$a = 1 + i$，$b = 4 + 2i$。求以$ab$为边的等边三角形的第三个顶点$c$。

从$a$到$c$的有向线段，是从$a$到$b$的有向线段绕$a$旋转$\pi/3$得到的。取$u = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$和$b - a = 3 + i$，
$$ c = a + u(b - a) = 1 + i + \left(\tfrac{3 - \sqrt{3}}{2} + \tfrac{1 + 3\sqrt{3}}{2}\,i\right) = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
旋转$-\pi/3$得到第二个三角形，位于$ab$的另一侧：$c' = a + \overline{u}(b - a)$（@fig:polar-equilateral）。
:::

::: figure fig:polar-equilateral {fig=s23-polar-equilateral width=0.5}
以从$a = 1 + i$到$b = 4 + 2i$的有向线段为边的两个等边三角形。第三个顶点是$c = a + u(b - a)$或$c' = a + \overline{u}(b - a)$，其中$u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$。
:::

以$ab$为边的正方形，应改为旋转$\pi/2$。与$b$相邻的顶点是$b + i(b - a)$，与$a$相邻的顶点是$a + i(b - a)$。@exr:polar-square要求求出这两个正方形。

在第三章中，我们用点积检验直角。这里，直角对应一个因子$i$：对于除$c$外的点$p$和$q$，角$pcq$是直角当且仅当对某个实数$t \ne 0$有$q - c = t\,i\,(p - c)$。在第十章中，以$0$为中心的正多边形的顶点是某个模为$1$的数的幂。

::: check chk:polar-rotations
1. 将$3$绕$0$旋转$\pi/3$。
2. 将$2 + i$绕$1$旋转$\pi$。
3. 从$0$到$2$的线段是实轴上方一个正方形的一条边。求它的另两个顶点。
:::
