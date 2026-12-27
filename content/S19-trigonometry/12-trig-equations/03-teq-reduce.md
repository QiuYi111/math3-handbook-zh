---
title: 化为基本方程
---

许多三角方程经过一些代数运算后会变成基本方程。目标始终相同：得到$\sin u = a$、$\cos u = a$或$\tan u = a$形式的一个或多个方程。本节使用三种工具：代换、恒等式和因式分解。

## 二次方程

::: example ex:teq-quadratic (关于正弦的二次方程)
解 $2\sin^2 x - \sin x - 1 = 0$。

设 $s = \sin x$。则 $2s^2 - s - 1 = 0$，所以 $(2s + 1)(s - 1) = 0$，且 $s = 1$或$s = -\frac12$。现在我们解两个基本方程。由 $\sin x = 1$得 $x = \frac{\pi}{2} + 2k\pi$。由 $\sin x = -\frac12$得 $x = -\frac{\pi}{6} + 2k\pi$或$x = \frac{7\pi}{6} + 2k\pi$。在 $[0, 2\pi)$中，解为 $\frac{\pi}{2}$、$\frac{7\pi}{6}$和$\frac{11\pi}{6}$。
:::

二次方程的根$s$只有在$-1 \le s \le 1$时才能给出解$x$。例如，$\sin^2 x + \sin x - 2 = 0$给出$(s + 2)(s - 1) = 0$。根$s = -2$不给出解，解为$x = \frac{\pi}{2} + 2k\pi$。

如果方程中含有两个函数，恒等式可以消去其中一个。第八章在@ex:idn-equation中解过这样一个方程。常用的工具是规则$\cos^2 x = 1 - \sin^2 x$以及@eq:dha-double中$\cos 2x$的三种形式。

::: example ex:teq-cos2x (方程 $\cos 2x = \sin x$)
写出$\cos 2x = 1 - 2\sin^2 x$。利用$s = \sin x$，方程变为$1 - 2s^2 = s$，即$2s^2 + s - 1 = 0$。所以$(2s - 1)(s + 1) = 0$，且$s = \frac12$或$s = -1$。通解为
$$ x = \frac{\pi}{6} + 2k\pi , \qquad x = \frac{5\pi}{6} + 2k\pi \qquad \text{or} \qquad x = -\frac{\pi}{2} + 2k\pi . $$
:::

## 因式分解，以及除法的危险

::: example ex:teq-factor (方程 $\sin 2x = \sin x$)
由倍角公式得$2\sin x\cos x = \sin x$。把所有项移到一边，并提出公因式：
$$ \sin x\,(2\cos x - 1) = 0 . $$
一个乘积为0，当且仅当其中一个因数为0。所以$\sin x = 0$或$\cos x = \frac12$。通解是$x = k\pi$或$x = \pm\frac{\pi}{3} + 2k\pi$。在$[0, 2\pi)$中有四个解：$0$、$\frac{\pi}{3}$、$\pi$和$\frac{5\pi}{3}$。
:::

::: pitfall pit:teq-divide (除法可能丢失解)
在@ex:teq-factor中，很容易想用$2\sin x\cos x = \sin x$除以$\sin x$。这样会得到$\cos x = \frac12$，而解$x = k\pi$就丢了，这里$\sin x = 0$。只有当你确定一个式子不为0时，才能用它做除数；或者把它为0的情况单独处理。
:::

有时可以在检查之后进行除法。

::: example ex:teq-homogeneous (除以$\cos^2 x$)
解 $\sin^2 x - 3\sin x\cos x + 2\cos^2 x = 0$。

若$\cos x = 0$，则$\sin^2 x = 1$，左边等于1，而非0。因此没有解满足$\cos x = 0$，我们可以除以$\cos^2 x$。这得到$\tan^2 x - 3\tan x + 2 = 0$，所以$(\tan x - 1)(\tan x - 2) = 0$。通解为$x = \frac{\pi}{4} + k\pi$或$x = \arctan 2 + k\pi$。
:::

## 平方可能引入额外解。

对等式两边平方是允许的，但新方程可能比原方程有更多解。每个解都必须代入原方程检验。

::: example ex:teq-square (平方并检验)
解 $\sin x + \cos x = 1$。

两边平方：$\sin^2 x + 2\sin x\cos x + \cos^2 x = 1$，因此得到$1 + \sin 2x = 1$和$\sin 2x = 0$。这得出$2x = k\pi$，即$x = \frac{k\pi}{2}$。在$[0, 2\pi)$中，这些分别是$0$、$\frac{\pi}{2}$、$\pi$和$\frac{3\pi}{2}$。将它们代入原方程检验。对于$0$和$\frac{\pi}{2}$，左边等于1，但对于$\pi$和$\frac{3\pi}{2}$，左边是$-1$。所以解为$x = 2k\pi$和$x = \frac{\pi}{2} + 2k\pi$。
:::

::: pitfall pit:teq-square (二次方程有更多解)
方程$u = 1$和$u = -1$平方后相同。平方之后，要把每个解代入原方程检验。
:::

::: check chk:teq-reduce
1. 解 $2\cos^2 x + \cos x - 1 = 0$。
2. 解 $\sin 2x = \cos x$。不要除以 $\cos x$。
3. 解 $2\sin^2 x = 3\cos x$。使用 $\sin^2 x = 1 - \cos^2 x$。
:::
