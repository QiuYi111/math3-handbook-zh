---
title: 等周不等式
---

把平面上的点$(x, y)$写成$z = x + iy$。在时间$2\pi$内绕行一次的闭合曲线，就是周期为$2\pi$的函数$z(\theta)$。它的长度和面积都可以由它的傅里叶系数求和得到。

## 由系数求长度与面积

设$z = x + iy$在$\mathbb{R}$上为$C^1$类，周期为$2\pi$，并设$c_n = \hat z(n)$。这条曲线不必是简单曲线。我们称
$$ \mathcal{A}(z) = \frac12 \int_{-\pi}^{\pi} \big( x(\theta) y'(\theta) - y(\theta) x'(\theta) \big) \, d\theta $$ {#eq:fwrk-signed-area}
为该曲线的有向面积。对于逆时针绕行的简单闭曲线，格林公式的形式@prop:area-line-integral说明$\mathcal{A}(z)$就是曲线所围区域的面积。

::: proposition prop:fwrk-area (长度与面积的系数法) {lean="none: Mathlib has no area of a closed curve"}
设$z$在$\mathbb{R}$上属于类$C^1$，周期为$2\pi$，且设$c_n = \hat z(n)$。则
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} |z'(\theta)|^2 \, d\theta = \sum_{n \in \mathbb{Z}} n^2 |c_n|^2 , \qquad \mathcal{A}(z) = \pi \sum_{n \in \mathbb{Z}} n |c_n|^2 . $$ {#eq:fwrk-area}
:::

::: proof
由@prop:fser-derivative有$\widehat{z'}(n) = in c_n$，再对$z'$用帕塞瓦尔恒等式，得到第一个公式。对于第二个公式，$\overline{z} z' = (x - iy)(x' + iy') = (x x' + y y') + i (x y' - y x')$，因此$x y' - y x' = \operatorname{Im}(\overline{z} z')$。帕塞瓦尔恒等式的极化形式（@thm:hilb-parseval的第4部分）给出
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{z(\theta)} \, z'(\theta) \, d\theta = \langle z, z' \rangle = \sum_{n} \overline{c_n} \, (in c_n) = i \sum_n n |c_n|^2 . $$
级数绝对收敛，因为$|n| \, |c_n|^2 \le n^2 |c_n|^2$。取虚部，再乘以$\frac12 \cdot 2\pi = \pi$。
:::

带$n$和$-n$的项有几何意义。这对项$c_n e^{in\theta} + c_{-n} e^{-in\theta}$绕半轴为$|c_n| + |c_{-n}|$和$\big| |c_n| - |c_{-n}| \big|$的椭圆转$|n|$圈，其有向面积为$n \pi (|c_n|^2 - |c_{-n}|^2)$。所以@eq:fwrk-area说明，$\mathcal{A}(z)$是这些椭圆有向面积之和。@fig:fwrk-curve画出一条曲线和它的前几个椭圆。对于椭圆$z = a \cos\theta + i b \sin\theta$本身，$c_{\pm 1} = \frac{a \pm b}{2}$，其余系数为零，所以$\mathcal{A}(z) = \pi \big( \frac{(a + b)^2}{4} - \frac{(a - b)^2}{4} \big) = \pi a b$。

::: figure fig:fwrk-curve {fig=n8-fwrk-curve panels=2 width=1.0}
(a) 闭曲线$z = e^{i\theta} + 0.3 e^{-i\theta} + 0.15 i e^{2i\theta} + 0.05 e^{-2i\theta} + 0.03 e^{3i\theta} + 0.08 e^{-3i\theta}$（实线）、它的部分和$S_1 z$（虚线，一个椭圆）以及$S_2 z$（点线）。该曲线有$L = 6.80456$和$A = 2.93268$，所以$4\pi A/L^2 = 0.79593$。(b) $n = \pm 2$和$n = \pm 3$两对项给出的椭圆（放大五倍），有向面积分别为$0.12566$和$-0.05184$。加上$S_1 z$的面积$2.85885$，得到$A$。
:::

## 不等式

$C^1$类曲线的长度为$L = \int |z'|$。当速度$|z'|$为常数时，@eq:fwrk-area的第一个公式直接给出$L$，弧长就在此引入。

::: theorem thm:fwrk-isoperimetric (等周不等式) {lean="none: Mathlib has no area enclosed by a simple closed curve and no isoperimetric inequality"}
设$C$是简单闭曲线，由$\mathbb{R}$上的$C^1$类周期映射参数化，且速度处处非零。设$L$为其长度，$A$为其内部区域的面积。则
$$ 4\pi A \le L^2 , $$
当且仅当$C$是圆时，等号成立。
:::

::: proof
设$\gamma : [0, L] \to \mathbb{C}$为按弧长参数化的曲线，沿逆时针方向。它是$C^1$类，且$|\gamma'| = 1$，因为原参数化的速度不为零。由于原映射是周期的且为$C^1$类，$\gamma$可延拓到$\mathbb{R}$上，周期为$L$，且仍为$C^1$类。令$z(\theta) = \gamma(L\theta/2\pi)$。则$z$具有周期$2\pi$，速度恒为$|z'(\theta)| = L/2\pi$。由@prop:area-line-integral，$A = \mathcal{A}(z)$。所以由@eq:fwrk-area，
$$ \frac{L^2}{4\pi^2} = \sum_n n^2 |c_n|^2 , \qquad A = \pi \sum_n n |c_n|^2 , $$
因此
$$ L^2 - 4\pi A = 4\pi^2 \sum_{n \in \mathbb{Z}} (n^2 - n) |c_n|^2 . $$ {#eq:fwrk-deficit}
对任意整数$n$，$n^2 - n = n(n - 1) \ge 0$，因为$n$和$n - 1$从不为异号。所以$4\pi A \le L^2$。等号成立当且仅当对所有满足$n(n - 1) \ne 0$的$n$都有$c_n = 0$，即对所有$n \ne 0, 1$成立。于是$z$和$c_0 + c_1 e^{i\theta}$都是连续的，且傅里叶系数相同，由@thm:fser-uniqueness知它们相等。所以$C$是以$c_0$为圆心、$|c_1|$为半径的圆。反之，半径为$r$的圆满足$L^2 = 4\pi^2 r^2 = 4\pi A$。
:::

这是赫尔维茨1902年的证明[@hurwitz1902]。韦尔廷格不等式一行就给出该不等式，但不含等号成立的情形。平移曲线使$c_0 = 0$。则$A = \frac12 \operatorname{Im} \int \overline{z} z' \le \frac12 \int |z| \, |z'|$，由柯西-施瓦茨不等式和@thm:fwrk-wirtinger得
$$ A \le \pi \lVert z \rVert_2 \lVert z' \rVert_2 \le \pi \lVert z' \rVert_2^2 = \pi \frac{L^2}{4\pi^2} = \frac{L^2}{4\pi} . $$

@eq:fwrk-deficit中的亏量$L^2 - 4\pi A$刻画$C$离圆有多远，而@exr:fwrk-stability把它转化为距离的估计。对于自交的闭曲线，@eq:fwrk-deficit仍给出有向面积满足$4\pi \mathcal{A}(z) \le L^2$。G3 第2章用施密特比较圆证明了分段$C^1$曲线的等周不等式，该不等式对所有可求长闭曲线也成立[@hurwitz1902]。

半轴为$2$和$1$的椭圆表示亏缺的大小。其长度是椭圆积分$L = 9.68845$，面积为$2\pi$，因此$4\pi A/L^2 = 0.84117$（@exr:fwrk-ellipse）。

::: algorithm alg:fwrk-area (由系数求长度与面积)
1. 输入：闭曲线的系数$c_n$（$|n| \le N$），以及样本点数$M > 2N$
2. $A \leftarrow \pi \sum_{|n| \le N} n |c_n|^2$
3. 对$j = 0, \dots, M - 1$：$\theta_j \leftarrow 2\pi j/M$和$v_j \leftarrow \big| \sum_{|n| \le N} in c_n e^{in\theta_j} \big|$
4. $L \leftarrow \frac{2\pi}{M} \sum_j v_j$
5. 返回 $L$、$A$ 和比值 $4\pi A/L^2$
:::

第4步是对$\int |z'|$用梯形法则。当$z'$不为零时，$|z'|$光滑且周期，所以收敛很快。

```go file=examples/N8/heat/heat.go region=area
area = 0.0
for n, cn := range c {
    area += float64(n) * real(cn*cmplx.Conj(cn))
}
area *= math.Pi
length = 0.0
for j := 0; j < m; j++ {
    theta := 2 * math.Pi * float64(j) / float64(m)
    var v complex128
    for n, cn := range c {
        v += complex(0, float64(n)) * cn * cmplx.Exp(complex(0, float64(n)*theta))
    }
    length += cmplx.Abs(v)
}
length *= 2 * math.Pi / float64(m)
```

::: check chk:fwrk-isoperimetric
1. 使用@eq:fwrk-area求$z(\theta) = e^{-i\theta}$的有向面积。符号意味着什么？
2. 对于$0 < \varepsilon < 1$，曲线$z = e^{i\theta} + \varepsilon e^{-i\theta}$是一个椭圆。求其半轴，并从@eq:fwrk-area求其面积。
3. 证明中何时使用了$n$是整数这一条件？
:::
