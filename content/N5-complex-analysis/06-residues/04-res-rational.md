---
title: 直线上的有理函数
---

整个实轴上的积分是$[-R, R]$上积分的极限。该线段不闭合，因此我们用上半圆$C(0, R)$将其闭合。
$$ S_R(t) = R e^{it} , \qquad 0 \le t \le \pi . $$
闭曲线$\Gamma_R = [-R, R] + S_R$沿半圆盘$\{|z| < R, \operatorname{Im} z > 0\}$的边界逆时针绕行一圈，如图@fig:res-opening所示。它关于半圆盘内每一点的卷绕数为$1$，关于闭半圆盘外每一点的卷绕数为$0$。若在$S_R$上的积分趋于$0$，则上半平面内的留数给出该直线上的积分。

## 圆弧估计

::: proposition prop:res-arc-estimate (大半圆上的积分)
设$f$对所有大的$R$都在$S_R$上连续，并设$M(R) = \max_{S_R} |f|$。若当$R \to \infty$时$R M(R) \to 0$，则$\int_{S_R} f(z) \, dz \to 0$。
:::

::: proof
$S_R$的长度是$\pi R$。根据长度估计（@thm:cint-estimate），$\big| \int_{S_R} f \, dz \big| \le \pi R M(R)$。
:::

::: lean prop:res-arc-estimate
:::

@fig:res-half-circle 针对 $f(z) = \frac{1}{1 + z^4}$ 比较了这个界与积分的真实大小。在 $S_R$ 上，当 $R > 1$ 时，有 $|1 + z^4| \ge R^4 - 1$，因此 $M(R) \le \frac{1}{R^4 - 1}$，而这个界 $\frac{\pi R}{R^4 - 1}$ 按 $R^{-3}$ 衰减。

::: figure fig:res-half-circle {fig=n5-res-half-circle width=0.6}
对于$f(z) = \frac{1}{1 + z^4}$，在$1.5 \le R \le 6$范围内以对数尺度展示：界$\frac{\pi R}{R^4 - 1}$（来自@prop:res-arc-estimate，上曲线）与$\int_{S_R} f \, dz$的模（下曲线）。在$R = 2$处，界为$0.419$，积分的模为$0.081$。两者都按$R^{-3}$衰减。
:::

## 有理函数

::: proposition prop:res-rational (有理函数的积分) {lean="none: rests on thm:res-residue-theorem"}
设$P$和$Q$是多项式，且$\deg Q \ge \deg P + 2$，并设$Q$没有实零点。则
$$ \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$ {#eq:res-rational}
其中求和遍历$Q$在上半平面的零点。
:::

::: proof
当$|x|$很大时，被积函数以$K/x^2$为界，所以这个反常积分绝对收敛（@prop:improper-comparison），并且它是$\int_{-R}^{R}$的极限。取$R$大于$Q$的所有零点的模。由@eq:res-inside，
$$ \int_{-R}^{R} \frac{P(x)}{Q(x)} \, dx + \int_{S_R} \frac{P(z)}{Q(z)} \, dz = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) . $$
在$S_R$上，当$R$很大时，$|P/Q| \le K/R^2$，所以$R M(R) \to 0$，并且第二个积分由@prop:res-arc-estimate趋于$0$。令$R \to \infty$。
:::

::: example ex:res-quartic-integral ($1/(1 + x^4)$的积分)
$1 + z^4$在上半平面的零点是$a_0 = e^{i\pi/4}$和$a_1 = e^{3i\pi/4}$，留数分别为$-\frac{a_0}{4}$和$-\frac{a_1}{4}$（@ex:res-quartic）。这里$a_0 + a_1 = i\sqrt2$，所以
$$ \int_{-\infty}^{\infty} \frac{dx}{1 + x^4} = 2\pi i \Big( -\frac{i\sqrt2}{4} \Big) = \frac{\pi}{\sqrt2} \approx 2.2214 . $$
被积函数是偶函数，所以 $\int_0^\infty \frac{dx}{1 + x^4} = \frac{\pi}{2\sqrt2}$。在N1中，这个积分需要分解为带有两个二次因式的部分分式。
:::

::: example ex:res-two-quadratics (两个二次因式)
设 $f(z) = \frac{1}{(z^2 + 1)(z^2 + 4)}$。上半平面的极点为 $i$ 和 $2i$，且均为一阶极点。由 @eq:res-simple-pole，
$$ \operatorname{Res}(f, i) = \frac{1}{2i \cdot 3} = \frac{1}{6i} , \qquad \operatorname{Res}(f, 2i) = \frac{1}{(-3) \cdot 4i} = -\frac{1}{12i} . $$
和为$\frac{1}{12i}$，由@eq:res-rational得$\int_{-\infty}^{\infty} \frac{dx}{(x^2 + 1)(x^2 + 4)} = \frac{2\pi i}{12i} = \frac{\pi}{6}$。作为检验，$\frac{1}{(x^2 + 1)(x^2 + 4)} = \frac13 \big( \frac{1}{x^2 + 1} - \frac{1}{x^2 + 4} \big)$，两个积分分别为$\pi$和$\frac{\pi}{2}$，所以其值为$\frac13 \cdot \frac{\pi}{2} = \frac{\pi}{6}$。
:::

答案是实数，这一点是必然的。实有理函数的极点成共轭对出现，而在$a$和$\bar a$处的留数互为共轭。因此，把曲线在下方闭合并按顺时针方向绕行，用下半平面也会得到相同的值。

## 主值

::: definition def:res-principal-value (柯西主值)
1. 设$f$在$\mathbb{R}$上连续。其在$\mathbb{R}$上的主值为
$$ \operatorname{PV} \int_{-\infty}^{\infty} f(x) \, dx = \lim_{R \to \infty} \int_{-R}^{R} f(x) \, dx , $$
如果极限存在。
2. 设$f$在$[a, b]$上除一点$c \in (a, b)$外连续。它在$[a, b]$上的主值为
$$ \operatorname{PV} \int_a^b f(x) \, dx = \lim_{\varepsilon \to 0^+} \Big( \int_a^{c - \varepsilon} f(x) \, dx + \int_{c + \varepsilon}^{b} f(x) \, dx \Big) , $$
如果极限存在。
:::

::: lean def:res-principal-value
:::

两者都称为**柯西主值**。N1 意义下的反常积分（@def:improper-integral）允许两个端点各自独立趋近。如果它收敛，则主值存在，并且值相同。反之不成立。函数$\frac{x}{1 + x^2}$是奇函数，所以$\int_{-R}^{R} = 0$，主值为$0$，但$\int_0^R \frac{x \, dx}{1 + x^2} = \frac12 \ln(1 + R^2) \to \infty$。同样，$\operatorname{PV} \int_{-1}^{1} \frac{dx}{x} = 0$，而$\int_0^1 \frac{dx}{x}$发散。

沿$\Gamma_R$的围道积分是在对称区间$[-R, R]$上取的，因此计算的是主值。当被积函数只按$\frac1x$的量级衰减时，半圆上的积分不再趋于$0$。

::: example ex:res-pv-arc (一条不消失的弧)
设 $f(z) = \frac{z}{1 + z^2}$。它在 $i$ 处的留数为 $\frac{i}{2i} = \frac12$，所以当 $R > 1$ 时，$\int_{-R}^{R} f \, dx + \int_{S_R} f \, dz = \pi i$ 成立。在 $S_R$ 上，把 $f(z) = \frac1z - \frac{1}{z(1 + z^2)}$ 写成两部分的差。第一项给出 $\int_0^\pi i \, dt = \pi i$，第二项至多给出 $\frac{\pi R}{R(R^2 - 1)} \to 0$。所以 $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x \, dx}{1 + x^2} = \pi i - \pi i = 0$，如上所述。
:::

## 查验一个值

用留数算出的值，可以用直接积分来核对；留数本身也可以数值计算。由@eq:res-residue-integral，留数是一个沿小圆的积分。用@alg:cint-trapezoid中的梯形法则计算它，误差随点数按几何级数下降。半径$\rho$必须小于极点到其他奇点的距离。

::: algorithm alg:res-numeric (利用留数与数值积分计算实积分)
1. 给定$f$、它在上半平面的极点$a_1, \dots, a_k$、半径$\rho$和点数$N$
2. 对于$j = 1, \dots, k$
3. | 设定 $r_j = \frac{1}{N} \sum_{m=0}^{N-1} f(a_j + w_m) \, w_m$，其中 $w_m = \rho e^{2\pi i m/N}$
4. 设 $I_{\mathrm{res}} = 2\pi i \, (r_1 + \dots + r_k)$
5. 给定$L$和步数$n$，将$I_{\mathrm{quad}}$设为$\int_{-L}^{L} f$的辛普森求和。
6. 返回 $I_{\mathrm{res}}$ 和 $I_{\mathrm{quad}}$
:::

第三步是用梯形法则求出的留数。

```go file=examples/N5/residues/residues.go region=residue
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n))
    s += f(a+w) * w
}
return s / complex(float64(n), 0)
```

对于$\frac{1}{1 + z^4}$，取 $\rho = \frac12$ 和 $N = 32$ 时，两个留数的误差都小于 $10^{-9}$，并且 $I_{\mathrm{res}}$ 与 $\frac{\pi}{\sqrt2}$ 一致。在 $[-100, 100]$ 上的辛普森求和漏掉了两个尾部，它们合计约为 $\frac{2}{3L^3} \approx 6.7 \cdot 10^{-7}$。包的测试会核对这两个数值，@exr:res-quadrature-compute要求这类运行。

::: check chk:res-rational
1. 计算$\int_{-\infty}^{\infty} \frac{dx}{x^2 + 4}$，其中@prop:res-rational。
2. 为什么@prop:res-rational不适用于$\frac{x^2}{1 + x^2}$？
3. 计算 $\operatorname{PV} \int_{-2}^{1} \frac{dx}{x}$。
:::
