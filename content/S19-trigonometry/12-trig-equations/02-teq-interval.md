---
title: 区间内的解
---

大多数问题要求在某个区间内求解，例如$[0, 2\pi)$或一天的小时数。该方法有三个步骤：

1. 画出图形和直线，并统计它们的交点个数；
2. 求通解；
3. 试代入值$k = 0, \pm1, \pm2, \ldots$，并保留区间内的解。

步骤3得到的解的个数必须与步骤1的计数一致。

## 含有$kx$或$x + c$的方程

如果未知数以$2x$或$x - \frac{\pi}{4}$的形式出现，我们先求出这个表达式，再求$x$。

::: example ex:teq-double (方程 $\sin 2x = \frac{\sqrt3}{2}$)
求在$[0, 2\pi)$中的解。

函数$\sin 2x$具有周期$\pi$，所以在$[0, 2\pi)$上形成两个波形。每个波形与直线$y = \frac{\sqrt3}{2}$相交两次，如图@fig:teq-interval所示。我们预期有四个解。

由@thm:teq-sine与$u = 2x$，$2x = \frac{\pi}{3} + 2k\pi$或$2x = \frac{2\pi}{3} + 2k\pi$。所以
$$ x = \frac{\pi}{6} + k\pi \qquad \text{or} \qquad x = \frac{\pi}{3} + k\pi . $$
$k = 0$和$k = 1$给出$\frac{\pi}{6}$、$\frac{\pi}{3}$、$\frac{7\pi}{6}$和$\frac{4\pi}{3}$。其他$k$的值会得到$[0, 2\pi)$范围之外的数值。
:::

::: figure fig:teq-interval {fig=s19-teq-interval width=0.85}
$y = \sin 2x$在$[0, 2\pi]$上的图像与直线$y = \frac{\sqrt3}{2}$相交于四个点。
:::

::: pitfall pit:teq-divide-late (也将周期划分一下)
在@ex:teq-double中，项$2k\pi$除以2后变为$k\pi$。如果你写出$x = \frac{\pi}{6} + 2k\pi$，就会发现仅得到$[0, 2\pi)$中的四个解中的两个。
:::

## 潮汐

现在我们回答开头提出的问题。

::: example ex:teq-tide (船什么时候可以进？)
设 $u = \frac{2\pi(t - 3)}{12.4}$。方程为 $\cos u = -\frac{0.7}{1.9}$，计算器给出 $\beta = \arccos\left(-\frac{0.7}{1.9}\right) \approx 1.9481$。由 @thm:teq-cosine得 $u = \pm\beta + 2k\pi$。乘以 $\frac{12.4}{2\pi}$并加 3：
$$ t \approx 3 \pm 3.8446 + 12.4k . $$
在$[0, 24]$中得到$t \approx 6.84$、$11.56$、$19.24$和$23.96$，这与@fig:teq-tide的四个点一致。大约从6:51到11:33，以及从19:15到23:57，深度小于2米。一天中的其他时间，船都可以进。
:::

## 相等值

方程的两边常常都是正弦值，例如$\sin 3x = \sin x$。此时我们不需要使用反正弦函数。

::: proposition prop:teq-equal (正弦相等且余弦相等)
对所有实数$u$和$v$：

（a）$\sin u = \sin v$当且仅当存在整数$k$，使$u = v + 2k\pi$或$u = \pi - v + 2k\pi$成立；

（b）$\cos u = \cos v$当且仅当存在整数$k$，使$u = \pm v + 2k\pi$成立。
:::

::: proof
（a）设$a = \sin v$和$\alpha = \arcsin a$。由@thm:teq-sine知，$v$出现在@eq:teq-sine的两个列表之一中。若$v = \alpha + 2m\pi$，则$v$的列表就是$\alpha$的列表。若$v = \pi - \alpha + 2m\pi$，则$\alpha = \pi - v + 2m\pi$，且两个列表互换位置。在两种情况下，@thm:teq-sine均得到（a）。（b）的证明类似，只需将@thm:teq-cosine替换即可。
:::

::: example ex:teq-equal (方程 $\sin 3x = \sin x$)
由@prop:teq-equal得$3x = x + 2k\pi$或$3x = \pi - x + 2k\pi$。第一式给出$x = k\pi$，第二式给出$4x = \pi + 2k\pi$，所以$x = \frac{\pi}{4} + \frac{k\pi}{2}$。在$[0, 2\pi)$中有六个解：$0$、$\pi$、$\frac{\pi}{4}$、$\frac{3\pi}{4}$、$\frac{5\pi}{4}$和$\frac{7\pi}{4}$。
:::

像$\sin x = \cos 2x$这样的方程也适用，因为$\cos 2x = \sin\left(\frac{\pi}{2} - 2x\right)$。第3节用另一种方法求解它。

## 三角形的角

在三角形中，每一个角都位于$(0, \pi)$。在这个区间内，$\sin A = a$与$0 < a < 1$有两个解，即$\alpha$和$\pi - \alpha$。例如，$\sin A = 0.6$给出$A \approx 36.87^\circ$或$A \approx 143.13^\circ$。这就是为什么已知两条边及其中一条边的对角时，可能形成两个三角形（@prop:law-ssa）。方程$\cos A = a$在$(0, \pi)$内只有一个解，即$\arccos a$。

::: check chk:teq-interval
1. 求$\cos 2x = \frac12$在$[0, 2\pi)$中的解。根据草图，你预计有多少个解？
2. 求$\tan\left(x - \frac{\pi}{4}\right) = 1$在$[0, 2\pi)$中的解。
3. 解 $\cos 3x = \cos x$。
:::
