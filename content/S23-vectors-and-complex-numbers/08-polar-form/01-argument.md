---
title: 辐角
---

平面上的一个点有两个坐标。我们也可以用点到原点的距离和从原点出发的方向来确定这个点。对于复数$z = a + bi$，它到$0$的距离是第7章中的模$|z| = \sqrt{a^2 + b^2}$。在本节中，我们测量方向。

我们从正实轴出发，逆时针方向以弧度为单位测量角度。负角则顺时针旋转。角度$\theta$对应单位圆上的点$\cos\theta + i\sin\theta$。当$z \ne 0$时，数$z/|z|$的模为$1$，因此它也位于单位圆上，是射线从$0$经过$z$与圆的交点。

::: definition def:polar-argument (辐角)
设$z = a + bi$为一个复数，且满足$z \ne 0$。复数$z$的一个**辐角**是实数$\theta$，使得
$$ \cos\theta = \frac{a}{|z|} \quad\text{and}\quad \sin\theta = \frac{b}{|z|}. $$
:::

::: lean def:polar-argument
:::

所以，当从$0$出发、角度为$\theta$的射线经过$z$时，$\theta$就是$z$的一个辐角。每个$z \ne 0$都有辐角，因为$z/|z|$是单位圆上的一点，而单位圆上的每个点都是某个角$\theta$的$\cos\theta + i\sin\theta$。数$0$没有辐角：它没有方向。

一个论点并不唯一。正弦和余弦在角度加上$2\pi$时不变，因此以$\theta$为基准，数字$\theta + 2\pi$、$\theta - 2\pi$、$\theta + 4\pi$，以及以此类推，也是论点（@fig:polar-argument）。反过来，若两个角具有相同的正弦和相同的余弦，则它们在单位圆上对应同一个点，因此它们相差一个整数个完整的旋转。所以，$z$的论点恰好是数字$\theta + 2\pi k$，其中$k$是整数。

::: figure fig:polar-argument {fig=s23-polar-argument width=0.95}
$z = -1 + \sqrt{3}\,i$的三个辐角。（a）转过$2\pi/3$。（b）再多转一整圈，即$2\pi/3 + 2\pi$。（c）顺时针转$-4\pi/3$。这三个转动都终止在同一条射线上。
:::

## 主辐角

为每个$z$只选一个数，我们选择一个辐角。

::: definition def:polar-principal-argument (主辐角)
设 $z \ne 0$。$z$的**主辐角**，记作 $\arg z$，是$z$的一个辐角 $\theta$，满足 $-\pi < \theta \le \pi$。
:::

::: lean def:polar-principal-argument
:::

这样的辐角只有一个。$z$的辐角彼此相差$2\pi$，区间$(-\pi, \pi]$的长度为$2\pi$，并且只包含它的一个端点。上半平面给出的主辐角从$0$到$\pi$，下半平面给出的主辐角在$-\pi$与$0$之间。在负实轴上，主辐角是$\pi$，不是$-\pi$。

::: example ex:polar-four-quadrants
坐标轴上的四个数分别是$\arg 1 = 0$、$\arg i = \pi/2$、$\arg(-1) = \pi$和$\arg(-i) = -\pi/2$。

四个数$\pm 2 \pm 2i$的模都是$2\sqrt{2}$，每个都在坐标轴的对角线上（@fig:polar-quadrants）。所以$\arg(2 + 2i) = \pi/4$，$\arg(-2 + 2i) = 3\pi/4$。在下半平面我们顺时针转：$\arg(-2 - 2i) = -3\pi/4$，$\arg(2 - 2i) = -\pi/4$。
:::

::: figure fig:polar-quadrants {fig=s23-polar-quadrants width=0.55}
$\pm 2 \pm 2i$的主辐角。在实轴上方的为正，在实轴下方的为负。在负实轴上（用颜色画出），主辐角是$\pi$。
:::

## 计算主辐角

对于满足$a \ne 0$的$z = a + bi$，辐角$\theta$满足$\tan\theta = \sin\theta / \cos\theta = b/a$。反正切给出一个正切值为这个值的角，它在$-\pi/2$和$\pi/2$之间。只有当$z$位于虚轴右侧时，这个角才是所求的角。

::: proposition prop:polar-arg-formula (用反正切求主辐角)
设 $z = a + bi$，且 $z \ne 0$。则
$$ \arg z = \begin{cases} \arctan(b/a) & \text{if } a > 0, \\ \arctan(b/a) + \pi & \text{if } a < 0 \text{ and } b \ge 0, \\ \arctan(b/a) - \pi & \text{if } a < 0 \text{ and } b < 0, \\ \pi/2 & \text{if } a = 0 \text{ and } b > 0, \\ -\pi/2 & \text{if } a = 0 \text{ and } b < 0. \end{cases} $$ {#eq:polar-arg-formula}
:::

::: lean prop:polar-arg-formula
:::

证明的思路：先用恒等式$1 + \tan^2\theta = 1/\cos^2\theta$证明情形$a > 0$。再由位于右侧的$-z$，得到情形$a < 0$。

::: proof
设$a > 0$和$\theta = \arctan(b/a)$。则$-\pi/2 < \theta < \pi/2$，所以$\cos\theta > 0$，且
$$ \cos\theta = \frac{1}{\sqrt{1 + \tan^2\theta}} = \frac{1}{\sqrt{1 + b^2/a^2}} = \frac{a}{\sqrt{a^2 + b^2}} = \frac{a}{|z|}. $$
另外 $\sin\theta = \tan\theta\cos\theta = (b/a)(a/|z|) = b/|z|$。所以$\theta$是$z$的一个辐角，并且它位于$(-\pi, \pi]$。

设 $a < 0$。数 $-z = -a - bi$ 的实部为正，等于 $-a$，且 $(-b)/(-a) = b/a$。由第一种情况可知，$\theta = \arctan(b/a)$ 是 $-z$ 的一个辐角。由于 $\cos(\theta \pm \pi) = -\cos\theta$ 且 $\sin(\theta \pm \pi) = -\sin\theta$，因此 $\theta + \pi$ 和 $\theta - \pi$ 都是 $z$ 的辐角。若 $b \ge 0$，则 $b/a \le 0$，所以 $-\pi/2 < \theta \le 0$，且 $\theta + \pi$ 在 $(\pi/2, \pi]$ 中。若 $b < 0$，则 $b/a > 0$，所以 $0 < \theta < \pi/2$，且 $\theta - \pi$ 在 $(-\pi, -\pi/2)$ 中。

设 $a = 0$。则 $z = bi$，并且 $\cos\theta = 0$连同$\sin\theta = b/|b|$给出：当$b > 0$时$\theta = \pi/2$，当$b < 0$时$\theta = -\pi/2$。
:::

::: example ex:polar-arg-compute
对于$z = -3 + 4i$我们有$a < 0$和$b \ge 0$，所以$\arg z = \arctan(-4/3) + \pi \approx -0.927 + 3.142 = 2.214$，关于$126.9^\circ$。对于$z = -3 - 4i$我们有$a < 0$和$b < 0$，所以$\arg z = \arctan(4/3) - \pi \approx 0.927 - 3.142 = -2.214$。
:::

::: pitfall pit:polar-arg-range (辐角的取值范围)
下面三个错误都来自取值范围$(-\pi, \pi]$。

1. 有些书和计算器改用范围$[0, 2\pi)$。在那里$\arg(-i) = 3\pi/2$，而在本书中$\arg(-i) = -\pi/2$。这两个角对应同一条射线。使用时一定要说明采用哪个范围。
2. 反正切函数仅给出位于$-\pi/2$到$\pi/2$之间的角度。对于$-1 - i$，我们有$b/a = 1$和$\arctan 1 = \pi/4$，但$-1 - i$位于第三象限，且$\arg(-1 - i) = -3\pi/4$（@fig:polar-arctan）。先确定象限，然后使用@eq:polar-arg-formula。
3. 和 $\arg z + \arg w$ 可能超出范围。这时它不是 $\arg(zw)$，但它仍是 $zw$ 的一个辐角。第3节中的 @rem:polar-arg-product 给出了一个例子和正确的规则。
:::

::: figure fig:polar-arctan {fig=s23-polar-arctan width=0.5}
数$1 + i$和$-1 - i$在同一条过$0$的直线上，所以对两者都有$b/a = 1$。反正切对两者都给出$\pi/4$，但$\arg(-1 - i) = -3\pi/4$。
:::

::: check chk:polar-argument
1. 求 $\arg(3i)$、$\arg(-5)$ 和 $\arg(1 - i)$。
2. 求 $\arg(-1 + \sqrt{3}\,i)$。
3. 朋友写的是$\arg(-2) = -\pi$。这正确吗？
4. 写出$i$的三个不同的辐角。
:::
