---
title: 傅里叶积分
---

形式为$\int_{-\infty}^{\infty} f(x) e^{iax} \, dx$且具有实数$a$的积分称为傅里叶积分。其实部和虚部分别给出具有$\cos ax$和$\sin ax$的积分。当$a > 0$与$z = x + iy$位于上半平面时，$|e^{iaz}| = e^{-ay} \le 1$成立，因此该因子有助于上半圆周$S_R$的计算。本节表明，若函数具有如$\frac{1}{|z|}$所示的$f$衰减，则已足够。

## 乔丹引理

证明基于不等式
$$ \sin \theta \ge \frac{2\theta}{\pi} , \qquad 0 \le \theta \le \frac{\pi}{2} . $$ {#eq:res-sine-chord}
正弦函数在$[0, \frac{\pi}{2}]$上是凹的，因此其图像位于从$(0, 0)$到$(\frac{\pi}{2}, 1)$的弦的上方，如@fig:res-jordan所示。

::: figure fig:res-jordan {fig=n5-res-jordan width=0.55}
$\sin \theta$在$[0, \pi]$上的图像与$\frac{2\theta}{\pi}$在$[0, \frac{\pi}{2}]$上的弦，及其在$[\frac{\pi}{2}, \pi]$上的镜像对称部分。间隙在$\theta = \arccos \frac{2}{\pi} \approx 0.881$处最大，约为$0.211$。
:::

::: theorem thm:res-jordan-lemma (乔丹引理)
设 $a > 0$，设 $f$ 在 $S_R$ 上连续，且满足 $M(R) = \max_{S_R} |f|$。那么
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le \frac{\pi}{a} M(R) . $$ {#eq:res-jordan}
特别地，若当 $R \to \infty$ 时 $M(R) \to 0$，则积分趋于 $0$。
:::

::: proof
在$S_R$上，$z = R e^{i\theta}$，$|e^{iaz}| = e^{-aR \sin \theta}$，$|dz| = R \, d\theta$。被积函数关于$\theta = \frac{\pi}{2}$对称。由@lem:cint-modulus-integral和@eq:res-sine-chord，
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le M(R) \, 2 \int_0^{\pi/2} e^{-aR \sin \theta} R \, d\theta \le 2 M(R) \int_0^{\pi/2} e^{-2aR\theta/\pi} R \, d\theta = \frac{\pi}{a} M(R) \big( 1 - e^{-aR} \big) . $$
最后一个因数小于 $1$。
:::

::: lean thm:res-jordan-lemma
:::

这是**乔丹引理**。长度估计给出界 $\pi R M(R)$，乔丹引理则去掉了因子 $R$。原因是$e^{iaz}$在弧的大部分上都很小，只有靠近两端时，它的模才接近$1$。

::: example ex:res-cauchy-fourier (积分$\cos ax/(1 + x^2)$)
设$a > 0$，并设$f(z) = \frac{e^{iaz}}{1 + z^2}$。上半平面内唯一的极点是$i$，留数为$\frac{e^{-a}}{2i}$。在$S_R$上，因子$\frac{1}{1 + z^2}$至多为$\frac{1}{R^2 - 1}$，所以沿弧的积分趋于$0$。因此
$$ \int_{-\infty}^{\infty} \frac{e^{iax}}{1 + x^2} \, dx = 2\pi i \cdot \frac{e^{-a}}{2i} = \pi e^{-a} . $$
实部给出$\int_{-\infty}^{\infty} \frac{\cos ax}{1 + x^2} \, dx = \pi e^{-a}$。虚部是$0$，因为正弦部分是奇函数。该积分是$a$的偶函数，所以对所有实数$a$，它的值都是$\pi e^{-|a|}$。
:::

我们不对$\frac{\cos az}{1 + z^2}$本身积分。在上半平面中，$\cos az = \frac12 (e^{iaz} + e^{-iaz})$，其中第二项按 $e^{ay}$ 增长。在概率论中，这个结论说明柯西密度$\frac{1}{\pi(1 + x^2)}$的特征函数是$e^{-|a|}$。

## 缩进的围道

若在 $0$ 处把被积函数$\frac{\sin x}{x}$的值定为 $1$，它在$\mathbb{R}$上连续。乔丹引理要用到函数$\frac{e^{iz}}{z}$，它在直线上的 $0$ 处有极点。我们沿一个小半圆绕过这个极点。这个**缩进的围道**是闭合曲线
$$ [-R, -\varepsilon] + (-T_\varepsilon) + [\varepsilon, R] + S_R , $$
其中$T_\varepsilon$是圆周$C(0, \varepsilon)$从$\varepsilon$到$-\varepsilon$的上半部分，所以$-T_\varepsilon$从$-\varepsilon$到$\varepsilon$顺时针方向走。@fig:res-indented画出了它。极点位于曲线所围区域之外。

::: figure fig:res-indented {fig=n5-res-indented width=0.6}
$\frac{e^{iz}}{z}$ 的带凹陷的路径包含 $\varepsilon = 0.3$ 和 $R = 2$：线段 $[-R, -\varepsilon]$，位于 $0$ 上方的小小半圆顺时针方向运行，线段 $[\varepsilon, R]$ 以及大半圆 $S_R$。极点 $0$ 位于闭合曲线之外，该闭合曲线围成一个半环形区域。
:::

::: lemma lem:res-small-arc (围绕单极点的半圆)
设$f$在$c$处有单极点，留数为$b$，并设$T_\varepsilon(t) = c + \varepsilon e^{it}$，$0 \le t \le \pi$。那么当$\varepsilon \to 0$时，$\int_{T_\varepsilon} f(z) \, dz \to \pi i b$。
:::

::: proof
在$c$附近，$f(z) = \frac{b}{z - c} + g(z)$，其中$g$是全纯的，所以在$c$附近的一个小圆盘上，$|g| \le K$。第一项给出$\int_0^\pi \frac{b}{\varepsilon e^{it}} \, i \varepsilon e^{it} \, dt = \pi i b$。由长度估计，第二项至多为$\pi \varepsilon K$。
:::

::: lean lem:res-small-arc
:::

半圆得到留数的一半。其他角度的弧见@exr:res-small-arc。

::: proposition prop:res-dirichlet-integral (缩进的围道) {lean="none: the Dirichlet integral is not in Mathlib; the proof with an indented contour is long"}
$$ \int_0^\infty \frac{\sin x}{x} \, dx = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} . $$
:::

::: proof
函数$\frac{e^{iz}}{z}$在$U = \mathbb{C} \setminus \{0\}$上是全纯的。缩进围道位于闭上半平面内，并且避开了$0$；从$0$沿负虚轴向下的射线不与它相交。因此$0$位于补集的无界连通分支中，它关于$0$的指数为$0$（@thm:cint-index-integer）。由@thm:cint-general，
$$ \int_{-R}^{-\varepsilon} \frac{e^{ix}}{x} \, dx - \int_{T_\varepsilon} \frac{e^{iz}}{z} \, dz + \int_\varepsilon^R \frac{e^{ix}}{x} \, dx + \int_{S_R} \frac{e^{iz}}{z} \, dz = 0 . $$
代换 $x \mapsto -x$ 把第一个积分变成 $-\int_\varepsilon^R \frac{e^{-ix}}{x} \, dx$。所以第一个和第三个积分合起来是 $\int_\varepsilon^R \frac{e^{ix} - e^{-ix}}{x} \, dx = 2i \int_\varepsilon^R \frac{\sin x}{x} \, dx$。由@lem:res-small-arc，当$\varepsilon \to 0$时，第二项趋于$-\pi i$。由取$M(R) = \frac1R$的乔丹引理，当$R \to \infty$时，第四项趋于$0$。所以 $2i \int_0^\infty \frac{\sin x}{x} \, dx - \pi i = 0$。
:::

积分收敛，但不绝对收敛，因为$\int_0^\infty \frac{|\sin x|}{x} \, dx$发散。在这里，留数定理同时给出了收敛性和积分的值。

## 矩形与高斯函数

柯西定理本身可以把积分路径移到另一条直线上。由N1（@thm:gaussian-integral），高斯函数$e^{-x^2}$在$\mathbb{R}$上的积分是$\sqrt\pi$；而用矩形可以把这一积分平移到一条平行的直线上。

::: proposition prop:res-gaussian-fourier (高斯函数的傅里叶变换)
对于每一个实数 $\xi$，
$$ \int_{-\infty}^{\infty} e^{-x^2} e^{-i\xi x} \, dx = \sqrt\pi \, e^{-\xi^2/4} . $$ {#eq:res-gaussian-fourier}
:::

::: proof
设$b = \frac{\xi}{2}$，并沿顶点为$-R$、$R$、$R + ib$、$-R + ib$的矩形@fig:res-rectangle积分整函数$e^{-z^2}$。由柯西定理（@thm:cint-cauchy-disc），这个积分为$0$。在高度为$b$的一边上，$z = x + ib$，而且
$$ e^{-z^2} = e^{-x^2 + b^2 - 2ibx} = e^{b^2} e^{-x^2} e^{-i\xi x} . $$
在两条竖直边$z = \pm R + it$上，$t$在$0$与$b$之间取值，$|e^{-z^2}| = e^{-R^2 + t^2} \le e^{-R^2 + b^2}$。竖边的长度是$|b|$，所以它们上的积分趋于$0$。这条边从右向左走，所以
$$ \int_{-R}^{R} e^{-x^2} \, dx - e^{b^2} \int_{-R}^{R} e^{-x^2} e^{-i\xi x} \, dx \to 0 . $$
第一个积分趋于$\sqrt\pi$，且 $e^{-b^2} = e^{-\xi^2/4}$。
:::

::: lean prop:res-gaussian-fourier
:::

::: figure fig:res-rectangle {fig=n5-res-rectangle width=0.6}
顶点为$\pm R$和$\pm R + ib$的矩形（这里$R = 3$、$b = 0.8$）按逆时针方向绕行。在两条竖直边上，$|e^{-z^2}| \le e^{-R^2 + b^2} \approx 2.3 \cdot 10^{-4}$。沿顶边的积分等于高斯函数的傅里叶积分在$\xi = 2b = 1.6$处的值乘以$e^{b^2} \approx 1.896$。
:::

所以，高斯的傅里叶变换仍是高斯函数；N8在开头就用了这个事实。@eq:res-gaussian-fourier的实部是$\int_{-\infty}^{\infty} e^{-x^2} \cos \xi x \, dx = \sqrt\pi \, e^{-\xi^2/4}$。

::: check chk:res-fourier
1. 用乔丹引理，对 $R > 1$ 估计 $\big| \int_{S_R} \frac{e^{2iz}}{z + i} \, dz \big|$ 的上界。
2. 为什么@prop:res-dirichlet-integral的证明用$\frac{e^{iz}}{z}$，而不用$\frac{\sin z}{z}$？
3. 计算 $\int_{-\infty}^{\infty} e^{-x^2} \cos 2x \, dx$。
:::
