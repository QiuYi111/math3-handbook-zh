---
title: 含有正弦和余弦的方程
---

这个方程
$$ a\sin x + b\cos x = c $$
包含同一个角的正弦和余弦，且两者均为一次幂。我们用两种方法求解：一种是第九章的式子$R\sin(x + \varphi)$，另一种是第十章的代换$t = \tan\frac{x}{2}$。

## 一个波

由@thm:afm-harmonic，$a\sin x + b\cos x = R\sin(x + \varphi)$与$R = \sqrt{a^2 + b^2}$。因此方程变为基本方程$\sin(x + \varphi) = \frac{c}{R}$。

::: example ex:teq-harmonic (方程 $\sin x + \sqrt3\cos x = 1$)
这里 $R = \sqrt{1 + 3} = 2$，加上 $\cos\varphi = \frac12$ 和 $\sin\varphi = \frac{\sqrt3}{2}$，所以 $\varphi = \frac{\pi}{3}$。方程是 $2\sin\left(x + \frac{\pi}{3}\right) = 1$，所以 $\sin\left(x + \frac{\pi}{3}\right) = \frac12$。由 @thm:teq-sine，
$$ x + \frac{\pi}{3} = \frac{\pi}{6} + 2k\pi \qquad \text{or} \qquad x + \frac{\pi}{3} = \frac{5\pi}{6} + 2k\pi . $$
所以 $x = -\frac{\pi}{6} + 2k\pi$ 或 $x = \frac{\pi}{2} + 2k\pi$。在 $[0, 2\pi)$ 中，解为 $\frac{\pi}{2}$ 和 $\frac{11\pi}{6}$，如 @fig:teq-harmonic 所示。
:::

::: figure fig:teq-harmonic {fig=s19-teq-harmonic width=0.85}
$y = \sin x + \sqrt3\cos x$的图像，即$y = 2\sin\left(x + \frac{\pi}{3}\right)$，以及直线$y = 1$。它们相交于$x = \frac{\pi}{2}$和$x = \frac{11\pi}{6}$。
:::

函数$R\sin(x + \varphi)$取遍从$-R$到$R$的所有值，不取其他值。由此可以立即判断方程何时有解。

::: proposition prop:teq-solvable (当方程有解时)
设$a$和$b$为数，不同时为0。方程$a\sin x + b\cos x = c$有解当且仅当$c^2 \le a^2 + b^2$。
:::

::: proof
由@thm:afm-harmonic，方程是$\sin(x + \varphi) = \frac{c}{R}$，其中$R = \sqrt{a^2 + b^2}$。由@thm:teq-sine，它有解当且仅当$-1 \le \frac{c}{R} \le 1$，也就是当$c^2 \le R^2$时。
:::

例如，$3\sin x + 4\cos x = 6$无解，因为$36 > 9 + 16$。$3\sin x + 4\cos x$的最大值是5。

## 半角代换

由@thm:dha-t得$\sin x = \frac{2t}{1 + t^2}$和$\cos x = \frac{1 - t^2}{1 + t^2}$，其中$t = \tan\frac{x}{2}$。于是方程变成关于$t$的方程，不再含正弦和余弦。

::: example ex:teq-half-angle (方程 $2\sin x - \cos x = 1$)
令$t = \tan\frac{x}{2}$，两边乘以$1 + t^2$：
$$ 4t - (1 - t^2) = 1 + t^2 , $$
所以$4t = 2$，因此$t = \frac12$。然后$\frac{x}{2} = \arctan\frac12 + k\pi$，从而$x = 2\arctan\frac12 + 2k\pi \approx 0.9273 + 2k\pi$。

值$x = \pi$没有$t$，所以我们单独检验它（@pit:dha-lost-pi）：$2\sin\pi - \cos\pi = 0 + 1 = 1$。因此$x = \pi + 2k\pi$也是解。通解是$x = 2\arctan\frac12 + 2k\pi$或$x = \pi + 2k\pi$。
:::

在这个例子中，方程$t$的次数为1，因为$t^2$项相互抵消了。当$x = \pi$是解时，它们恰好抵消。一般情况下，方程$t$的次数为2，因此它有0个、1个或2个根。

::: pitfall pit:teq-lost-pi (检验$t$遗漏的那个角)
代入$t = \tan\frac{x}{2}$会丢失所有形如$x = \pi + 2k\pi$的解。把$x = \pi$代入方程，可以在代入前或代入后检验它是否为解。
:::

## 哪种方法？

形式$R\sin(x + \varphi)$显示图像的形状和解的个数，当$\varphi$是第2章的角时，用这种形式很方便。代换法不需要角$\varphi$，并把方程变成代数问题。两种方法得到相同的解。在@ex:teq-half-angle中，$2\arctan\frac12$是正切为$\frac43$的角，如第11章所述。

::: check chk:teq-harmonic
1. 用形式$R\sin(x + \varphi)$求解$\sin x - \cos x = 1$。
2. 对于哪些数$c$，$5\sin x + 12\cos x = c$有解？
3. 用$t = \tan\frac{x}{2}$解$\sin x + \cos x = -1$。不要忘记检验$x = \pi$。
:::
