---
title: 正弦、余弦及其相关函数
---

在N1中，正弦和余弦的级数具有无限半径，因此它们在整个平面上定义了函数。

::: definition def:cps-sin-cos (复正弦与复余弦)
**复正弦** 和 **复余弦** 是定义在 $\mathbb{C}$ 上的函数，其
$$ \sin z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k+1}}{(2k + 1)!} , \qquad \cos z = \sum_{k=0}^{\infty} \frac{(-1)^k z^{2k}}{(2k)!} . $$ {#eq:cps-sin-cos}
复双曲正弦和复双曲余弦分别是 $\sinh z = (e^z - e^{-z})/2$ 和 $\cosh z = (e^z + e^{-z})/2$。
:::

::: lean def:cps-sin-cos
:::

@eq:cps-sin-cos 中的级数是 $e^{iz}$ 的级数中奇次项与偶次项的组合，与 @prop:cps-euler-formula 的证明中一样，只是现在 $z$ 是复数。所以
$$ e^{iz} = \cos z + i \sin z , \qquad \cos z = \frac{e^{iz} + e^{-iz}}{2} , \qquad \sin z = \frac{e^{iz} - e^{-iz}}{2i} $$ {#eq:cps-sin-cos-exp}
对所有复数 $z$成立。余弦是偶函数，正弦是奇函数。逐项求导得到 $\sin' = \cos$ 和 $\cos' = -\sin$，因此这两个函数在 $\mathbb{C}$ 上全纯。公式 @eq:cps-sin-cos-exp 也表明 $\cos(iz) = \cosh z$ 和 $\sin(iz) = i \sinh z$。

## 等式成立

N1 对实数证明的 sine、cosine 与指数函数之间的每个恒等式，对复数也成立。由公式@eq:cps-sin-cos-exp以及指数函数的加法法则可得
$$ \cos^2 z + \sin^2 z = \frac{(e^{iz} + e^{-iz})^2 - (e^{iz} - e^{-iz})^2}{4} = \frac{4 e^{iz} e^{-iz}}{4} = 1 , $$
同样地
$$ \sin(z + w) = \sin z \cos w + \cos z \sin w , \qquad \cos(z + w) = \cos z \cos w - \sin z \sin w . $$ {#eq:cps-addition}
指数的周期 $2\pi i$ 给出了 $\sin z$ 和 $\cos z$ 的周期 $2\pi$，因为 $e^{i(z + 2\pi)} = e^{iz} e^{2\pi i} = e^{iz}$。

## 实部与虚部

把加法公式 @eq:cps-addition 中的 $z = x$ 与 $w = iy$ 代入，得到实部和虚部：
$$ \sin(x + iy) = \sin x \cosh y + i \cos x \sinh y , \qquad \cos(x + iy) = \cos x \cosh y - i \sin x \sinh y . $$ {#eq:cps-sin-parts}
利用$\cosh^2 y = 1 + \sinh^2 y$和$\sin^2 x + \cos^2 x = 1$，模是
$$ |\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y , \qquad |\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y . $$ {#eq:cps-sin-modulus}
在实轴上，这两个函数都被$1$所限制。在平面上，它们完全无界：在虚轴上$|\sin(iy)| = |\sinh y|$，其增长类似于$e^{|y|}/2$，一般情况下为$|\sin z| \le \cosh(\operatorname{Im} z)$。第四章证明了在$\mathbb{C}$上任何有界的全纯函数都是常数，因此这种情况必然发生。

@fig:cps-sin-rectangle 展示了矩形在正弦函数下的像。由 @eq:cps-sin-parts，水平直线 $y = b > 0$ 映为半轴为 $\cosh b$ 和 $\sinh b$、焦点为 $\pm 1$ 的椭圆的上半部分。

::: figure fig:cps-sin-rectangle {fig=n5-cps-sin-rectangle width=0.8}
(a) 网格中的矩形 $-\pi/2 \le x \le \pi/2$、$0 \le y \le 1$。 (b) 在 $\sin z$ 作用下的像，即上半椭圆，其半轴为 $\cosh 1 = 1.543$ 和 $\sinh 1 = 1.175$。水平网格线映射为以 $\pm 1$ 为焦点的半椭圆，垂直网格线映射为以相同焦点的双曲线弧。
:::

## 零点

::: proposition prop:cps-trig-zeros (正弦和余弦的零点是实数)
$\sin z$在$\mathbb{C}$中的零点是数字$k\pi$，而$\cos z$的零点是数字$\pi/2 + k\pi$，其中$k$为整数。
:::

::: proof
由@eq:cps-sin-modulus可知，$\sin(x + iy) = 0$ 即 $\sin^2 x + \sinh^2 y = 0$。两项都 $\ge 0$，所以 $\sinh y = 0$ 且 $\sin x = 0$。第一式给出 $y = 0$，第二式由@prop:elem-periodic给出 $x = k\pi$。由$\cos z = \sin(\pi/2 - z)$得 @eq:cps-addition，所以它的零点是 $\pi/2 - k\pi$。
:::

::: lean prop:cps-trig-zeros
:::

## 正切与双曲函数

正切$\tan z = \sin z / \cos z$在余弦的零点$\pi/2 + k\pi$之外是全纯的，具有周期$\pi$。在余弦的每一个零点附近，$|\tan z| \to \infty$；第五章将这样的点称为极点。当$\operatorname{Im} z \to \infty$，$\tan z \to i$，因为
$$ \tan z = -i \, \frac{e^{2iz} - 1}{e^{2iz} + 1} $$
并且 $|e^{2iz}| = e^{-2 \operatorname{Im} z} \to 0$。函数 $\cosh z = \cos(iz)$ 的零点为 $i(\pi/2 + k\pi)$，而 $\sinh z$ 的零点为 $ik\pi$。

::: check chk:cps-trigonometric
1. 把$\cos i$和$\sin(\pi/2 + i)$当作实数来计算。
2. 证明 $\sin \bar z = \overline{\sin z}$ 对所有 $z$ 成立。
3. 求所有满足$z$的$\cos z = 3$。
:::
