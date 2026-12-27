---
title: 圆盘与鼓面
---

## 贝塞尔方程

设$B$为$\mathbb{R}^2$中的单位圆盘。在极坐标下
$$ \Delta u = u_{rr} + \frac1r u_r + \frac{1}{r^2} u_{\theta\theta} . $$ {#eq:psv-polar}
我们寻找具有 $u = R(r) \Theta(\theta)$、$-\Delta u = \lambda u$ 和 $u = 0$ 的乘积，用于 $r = 1$。乘以 $\frac{r^2}{R\Theta}$ 并分离：
$$ \frac{r^2 R'' + r R'}{R} + \lambda r^2 = -\frac{\Theta''}{\Theta} = m^2 . $$
由于$\Theta$具有周期$2\pi$，$m$是整数$\ge 0$，且$\Theta$是由$\cos m\theta$和$\sin m\theta$组成的。$R$的方程是
$$ r^2 R'' + r R' + (\lambda r^2 - m^2) R = 0 . $$ {#eq:psv-radial}
对于$\lambda > 0$和$x = \sqrt\lambda \, r$，这是阶为$m$的贝塞尔方程。因此，方程@sec:frob-bessel来自圆盘，而$R(r) = J_m(\sqrt\lambda \, r)$是其解。边缘要求$J_m(\sqrt\lambda) = 0$。设$j_{m,1} < j_{m,2} < \cdots$为$J_m$的正零点。有无穷多个（@sec:frob-bessel-zeros），而@fig:psv-bessel显示了前几个。

::: figure fig:psv-bessel {fig=n9-psv-bessel width=0.8}
贝塞尔函数$J_0$、$J_1$和$J_2$在$[0, 12]$上的表现及其零点。前几个零点分别为$j_{0,1} = 2.40483$、$j_{1,1} = 3.83171$和$j_{2,1} = 5.13562$。
:::

::: theorem thm:psv-disc (圆盘的特征函数) {lean="none: Mathlib has no Bessel functions and no zeros of them"}
1. 对于每个整数$m \ge 0$，函数$R_{m,k}(r) = J_m(j_{m,k} r)$、$k \ge 1$在函数空间$H$中正交且完备，该空间包含在$(0, 1)$区间上满足$\int_0^1 f^2 \, r \, dr < \infty$的函数$f$，其内积为$\int_0^1 f g \, r \, dr$。此外
$$ \int_0^1 J_m(j_{m,k} r)^2 \, r \, dr = \tfrac12 J_{m+1}(j_{m,k})^2 . $$ {#eq:psv-bessel-norm}
2. $J_m(j_{m,k} r) \cos m\theta$、$m \ge 0$和$J_m(j_{m,k} r) \sin m\theta$、$m \ge 1$的函数，在$k \ge 1$下是正交且完备的，在$L^2(B)$中成立。
3. 每部分第2题中的每个函数$u$在$\mathbb{R}^2$上都有所有阶导数。它在$\partial B$上恒为零，并满足$-\Delta u = j_{m,k}^2 u$。
:::

方程@eq:psv-radial在$r = 0$处是奇点，因此@sec:strm-expansion的展开定理不适用。在$0$处的边界条件被替换为“$R$有界”。证明过程较长，因此这里给出大致思路。

1. 写出问题$-(rR')' + \frac{m^2}{r} R = r f$、$R$有界，$R(1) = 0$，作为$R = A_m f$的积分算子形式。
2. 证明$A_m$在$H$上是紧算子、自伴算子且单射。
3. 求其本征函数：它们是$R_{m,k}$。谱定理给出了第1部分。
4. 转到具有傅里叶系数$\theta$的圆盘上。

::: proof
*第一步.* 方程$(rR')' = \frac{m^2}{r} R$的解为$r^m$和$r^{-m}$，或$1$和$\log r$，对应$m = 0$。其中一个是$0$处有界的，一个组合在$1$处消失。对于$0 < r, s < 1$，设$a = \min(r, s)$、$b = \max(r, s)$和
$$ G_m(r, s) = \frac{1}{2m} a^m ( b^{-m} - b^m ) \quad (m \ge 1) , \qquad G_0(r, s) = -\log b . $$ {#eq:psv-disc-green}
设 $(A_m f)(r) = \int_0^1 G_m(r, s) f(s) \, s \, ds$对于 $f \in H$。由柯西-施瓦茨不等式 $\int_0^r s |f| \, ds \le \frac{r}{\sqrt2} \lVert f \rVert$，因此下面的积分存在。对于 $u = A_m f$和 $m \ge 1$我们有
$$ u(r) = \frac{r^{-m} - r^m}{2m} \int_0^r s^{m+1} f(s) \, ds + \frac{r^m}{2m} \int_r^1 (s^{-m} - s^m) \, s f(s) \, ds , $$ {#eq:psv-disc-solve}
并且 $u(r) = -\log r \int_0^r s f \, ds - \int_r^1 s \log s \, f \, ds$ 对 $m = 0$ 求导。在 $u'$ 中，含有 $f(r)$ 的项在几乎每一个 $r$ 处相互抵消。其余部分是连续的，而 $u$ 是它的积分，因此 $u$ 等于 $C^1$。二阶导数在几乎每一个 $r$ 处存在：
$$ (r u')' = \frac{m^2}{r} u - r f , \qquad u(1) = 0 . $$ {#eq:psv-disc-ode}

$0$处的行为。函数$u$是有界的。对于$m \ge 1$，@eq:psv-disc-solve中的第一个积分至多为$r^{m+1} \lVert f \rVert$。第二个积分至多为$\big( \int_r^1 s^{1-2m} ds \big)^{1/2} \lVert f \rVert$，在$m \ge 2$时至多为$|\log r|^{1/2} \lVert f \rVert$，在$m = 1$时至多为$r^{1-m} \lVert f \rVert$。对于$m = 0$，使用$r |\log r| \le 1$和$\int_0^1 s \log^2 s \, ds < \infty$。

*第二步.* 我们有 $0 \le G_m \le \frac{1}{2m}$ 对于 $m \ge 1$，以及 $\int_0^1 \int_0^1 \log^2 (\max(r, s)) \, r s \, dr \, ds < \infty$。映射 $f \mapsto \sqrt r f$ 将 $H$ 映到 $L^2(0, 1)$，并保持范数。它将 $A_m$ 变为核为 $\sqrt{rs} \, G_m(r, s)$ 的积分算子，该核是平方可积的、实值且对称的。因此 $A_m$ 是自伴的，并由 @thm:cst-hilbert-schmidt-kernel 和 @prop:cst-hs-compact 知其是紧算子。若 $A_m f = 0$，则 @eq:psv-disc-ode 给出 $r f = 0$ 几乎处处成立，所以 $f = 0$。因此 $A_m$ 是单射的。

*第三步，每个特征函数都是某个 $R_{m,k}$。* 设 $A_m f = \mu f$ 满足 $f \ne 0$。则 $\mu \ne 0$，且 $f = \frac1\mu A_m f$ 有界且连续。由 @eq:psv-disc-ode 知其在 $(0, 1]$ 上属于类 $C^2$，并满足 @eq:psv-radial，边界条件为 $\lambda = \frac1\mu$，且 $f(1) = 0$。方程 @eq:psv-radial 的一个解是幂级数
$$ f_1(r) = r^m \sum_{i=0}^\infty \frac{m!}{i! \, (i + m)!} \Big( -\frac{\lambda r^2}{4} \Big)^i . $$ {#eq:psv-regular-solution}
另一个解$f_2$与$f_1$无关，其朗斯基行列式为$f_1 f_2' - f_1' f_2 = \frac{c}{r}$，其中$c \ne 0$。因此$\big( \frac{f_2}{f_1} \big)' = \frac{c}{r f_1^2}$在$0$附近成立。这里$f_1$接近$r^m$，所以$\frac{f_2}{f_1}$的增长类似于$r^{-2m}$，或在$m = 0$时类似于$|\log r|$。因此$f_2$在两种情况下都无界。故$f$是$f_1$的倍数。若$\lambda < 0$，则@eq:psv-regular-solution的所有项都是$\ge 0$，且第一项为正，所以$f_1(1) > 0$，这与前提矛盾。因此$\lambda > 0$，$f_1$是$J_m(\sqrt\lambda \, r)$的倍数，且$\sqrt\lambda$是$J_m$的零点。

*第3步，每个$R_{m,k}$都是特征函数。* 设$j = j_{m,k}$，$R = R_{m,k}$和$v = j^2 A_m R - R$。由@eq:psv-disc-ode和@eq:psv-radial得$(rv')' = \frac{m^2}{r} v$。函数$v$是有界的，所以$v = C r^m$，且$v(1) = 0$给出$v = 0$。因此$A_m R = j^{-2} R$。属于不同特征值的特征函数正交，每个特征子空间的维数为$1$，且$A_m$是单射的。由@thm:cst-spectral可知，$R_{m,k}$在$H$中是完备的。

*范数。* 将 $r(rR')' + (j^2 r^2 - m^2) R = 0$ 与 $2R'$ 相乘，得到 $\big( (rR')^2 \big)' + (j^2 r^2 - m^2)(R^2)' = 0$。从 $0$ 到 $1$ 对第二项分部积分。包含 $R^2$ 的边界项消失，因为 $R(1) = 0$ 和 $m R(0) = 0$。因此得到 $R'(1)^2 = 2 j^2 \int_0^1 R^2 \, r \, dr$。由 @eq:frob-bessel-derivative，$J_m'(j) = -J_{m+1}(j)$ 在 $J_m$ 的零点 $j$ 处成立，所以 $R'(1)^2 = j^2 J_{m+1}(j)^2$。

*第4步.* 正交性由对$\theta$的积分以及第1部分得出。设$f \in L^2(B)$与第2部分中的所有函数正交。由极坐标下的菲比定理，$\alpha_m(r) = \int_0^{2\pi} f(r, \theta) \cos m\theta \, d\theta$几乎对每一个$r$存在。由柯西-施瓦茨不等式可知其属于$H$。它与所有$R_{m,k}$正交，因此在几乎处处成立$\alpha_m = 0$。同样的结论也适用于$\sin m\theta$。因此，对于几乎每一个$r$，函数$f(r, \cdot) \in L^2(0, 2\pi)$的所有傅里叶系数都为零。由@thm:hilb-trig-complete知，$f(r, \cdot) = 0$几乎处处成立，且$f = 0$在$L^2(B)$中成立。

*第三部分.* 函数$r^m \cos m\theta$是$(x + iy)^m$的实部，$r^m \sin m\theta$是虚部。由@eq:frob-bessel-series可知，$J_m(jr)$是$r^m$倍的$r^2 = x^2 + y^2$的幂级数，在整个平面内收敛。因此，$u$在$\mathbb{R}^2$上是光滑的。该方程在$r > 0$处由分离性成立，在$0$处由连续性成立。
:::

平面上数据的讨论还需补充一点。对于$\lambda = 0$，乘积为$r^m \cos m\theta$和$r^m \sin m\theta$，它们是调和的。借助它们，$\Delta u = 0$在单位圆盘内由边界值的傅里叶级数求解，正如@exr:psv-disc-data所示。这就是泊松公式。

## 鼓的音调

一个半径为$a$、波速为$c$的鼓，其边缘以$u_{tt} = c^2 \Delta u$和$u = 0$运动。乘积$J_m\big( j_{m,k} \frac ra \big) \cos m\theta \, \cos \omega t$可解出$\omega = \frac{c}{a} \, j_{m,k}$。@fig:psv-drum展示了其中六个最低的解。图中$m$的直径和$k - 1$的圆是节点集合。

::: figure fig:psv-drum {fig=n9-psv-drum width=0.95}
单位圆盘的六种振动模式，按音调顺序排列，分别为$J_m(j_{m,k} r) \cos m\theta$、$(m, k) = (0,1)$、$(1,1)$、$(2,1)$、$(0,2)$、$(3,1)$、$(1,2)$。数字表示比值$\frac{j_{m,k}}{j_{0,1}}$。深色部分为正，浅色部分为负。
:::

::: example ex:psv-drum (一个鼓没有明确的音高。)
四个最低音的频率分别为$1$、$1.5933$、$2.1355$和$2.2954$，单位是最低音频率$\frac{2.40483 \, c}{2\pi a}$。对于一根弦来说，这些数值是$1, 2, 3, 4$。弦的振动是周期性的，但鼓的振动频率比值并非简单的分数，因此人耳无法找到共同的周期。音调$1$来自一种没有节点线的振动模式。在弦的中心处敲击只会激发具有$m = 0$的振动模式，因为其他模式在此处消失。
:::

## 求零点

::: algorithm alg:psv-bessel-zeros (贝塞尔函数的零点)
输入：一个整数$m \ge 0$和一个上界$x_{\max}$。输出：$J_m$在$(0, x_{\max}]$中的所有零点，按递增顺序排列。

1. 从$x = 0$开始，以$1$为步长逐步推进，并在每一点计算$J_m$。在$0$附近，$J_m$的符号为正。
2. 每一步若符号发生改变，就把区间长度减半，直到长度小于$10^{-13} x$，并保留符号发生改变的那一半。将中点加入列表。
:::

长度为$1$的一步至多包含一个零点。当$m \ge 1$时，零点之间的距离至少为$\pi$（@sec:frob-bessel-zeros）。当$m = 0$时，级数在$(0, 2]$上给出$J_0 > 1 - \frac{x^2}{4} \ge 0$。当$x > 2$时，@eq:frob-bessel-normal中的系数至多为$1 + \frac{1}{16}$，因此用同样的比较可知，零点间距大于$3$。

```go file=examples/N9/eigen/eigen.go region=zeros
// Zeros returns the zeros of the Bessel function J_m in (0, max].
func Zeros(m int, max float64) []float64 {
    var zeros []float64
    for a := 0.0; a < max; a++ {
        l, r := a, math.Min(a+1, max)
        positive := math.Jn(m, l) >= 0
        if (math.Jn(m, r) >= 0) == positive {
            continue
        }
        for r-l > 1e-13*r {
            c := (l + r) / 2
            if (math.Jn(m, c) >= 0) == positive {
                l = c
            } else {
                r = c
            }
        }
        zeros = append(zeros, (l+r)/2)
    }
    return zeros
}
```

::: check chk:psv-disc
1. 一个半径为$2$的圆盘的三个最小不同的特征值是什么？它们的重数分别是多少？
2. 为何需要条件「$R$在$0$附近有界」？证明中在哪里使用了它？
3. 将$f = 1$在函数$J_0(j_{0,k} r)$中展开。使用$\big( x J_1(x) \big)' = x J_0(x)$。
4. 一个最低音为$100$赫兹的鼓，被另一个半径为它的两倍、且$c$相同的鼓替换。求这个新鼓的两个最低音。
:::
