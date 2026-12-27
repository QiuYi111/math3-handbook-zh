---
title: 海森堡不等式
---

对于$f \in L^2(\mathbb{R})$，$f \ne 0$，函数$\frac{|f|^2}{\lVert f \rVert^2}$是一个概率密度。它的均值说明$f$的位置，它的标准差说明$f$从这里延伸多远。

::: definition def:uncp-spread (均值与离散程度)
设 $f \in L^2(\mathbb{R})$，并带有 $f \ne 0$ 和 $xf \in L^2(\mathbb{R})$。$f$ 的均值与离散程度是
$$ \mu(f) = \frac{1}{\lVert f \rVert^2} \int_{\mathbb{R}} x \, |f(x)|^2 \, dx , \qquad \Delta(f) = \frac{\lVert (x - \mu(f)) f \rVert}{\lVert f \rVert} . $$ {#eq:uncp-spread}
如果$xf \notin L^2(\mathbb{R})$，我们设$\Delta(f) = \infty$。
:::

::: lean def:uncp-spread
:::

第一个积分由柯西-施瓦茨不等式收敛。平移$f$会改变$\mu(f)$，但不改变$\Delta(f)$；乘以因子$e^{2\pi i \eta x}$两者都不改变。

## 施瓦茨函数的情形

设 $f \in \mathcal{S}(\mathbb{R})$。函数 $|f|^2 = \overline f f$ 的导数为 $2 \operatorname{Re}(\overline f f')$。分部积分得
$$ \lVert f \rVert^2 = \int_{\mathbb{R}} |f(x)|^2 \, dx = -2 \operatorname{Re} \int_{\mathbb{R}} x \, \overline{f(x)} \, f'(x) \, dx \le 2 \, \lVert xf \rVert \, \lVert f' \rVert . $$ {#eq:uncp-parts}
$f'$的变换是$2\pi i \xi \hat f$（@prop:ftr-derivative），所以由普朗歇尔定理，$\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$。于是$\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$。为了推广到$L^2(\mathbb{R})$，我们需要在仅有假设$\xi \hat f \in L^2(\mathbb{R})$的情况下证明$f$有导数。

::: lemma lem:uncp-derivative (L² 中的导数) {lean="none: Mathlib has no weak derivative in L2 by the transform"}
设 $f \in L^2(\mathbb{R})$ 与 $\xi \hat f \in L^2(\mathbb{R})$。设 $g \in L^2(\mathbb{R})$ 为具有 $\hat g = 2\pi i \xi \hat f$ 的函数。在零测集上作改变后，$f$ 连续，且对所有 $a < b$ 有 $f(b) - f(a) = \int_a^b g(x) \, dx$。
:::

::: proof
对$\frac{1}{1 + |\xi|}$和$(1 + |\xi|) |\hat f|$应用柯西-施瓦茨不等式，可知$\hat f$可积。于是由@thm:plch-plancherel的两部分，$f$几乎处处等于$\hat f$的逆变换，由该积分给出，而该积分连续。我们取$f$为这个函数。由于$e^{2\pi i b \xi} - e^{2\pi i a \xi} = 2\pi i \xi \int_a^b e^{2\pi i x \xi} \, dx$，而最后一个积分是$\mathbf{1}_{[a, b]}$的变换的共轭，
$$ f(b) - f(a) = \int_{\mathbb{R}} \overline{\widehat{\mathbf{1}_{[a, b]}}(\xi)} \; 2\pi i \xi \hat f(\xi) \, d\xi = \langle \widehat{\mathbf{1}_{[a, b]}}, \hat g \rangle = \langle \mathbf{1}_{[a, b]}, g \rangle = \int_a^b g(x) \, dx , $$
由@thm:plch-plancherel的第一部分可知。
:::

所以在每个有界区间上，$f$是$g$的积分，其实部和虚部都是绝对连续的（@thm:ldiff-ftc）。

::: theorem thm:uncp-heisenberg (海森堡不等式) {lean="none: Mathlib has no Heisenberg uncertainty inequality"}
设 $f \in L^2(\mathbb{R})$ 与 $f \ne 0$。则
$$ \lVert f \rVert^2 \le 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert , $$ {#eq:uncp-heisenberg}
其中若某个函数不属于$L^2(\mathbb{R})$，则右边相应的因子为$\infty$。此外
$$ \Delta(f) \, \Delta(\hat f) \ge \frac{1}{4\pi} . $$ {#eq:uncp-heisenberg-spread}
:::

::: proof
我们在$[-R, R]$上分部积分，证明边界项趋于$0$，然后平移和调制，得到第二种形式。

@eq:uncp-heisenberg中的两个因子都不是$0$：因为$xf = 0$几乎处处成立只在$f = 0$时才有，而由@thm:plch-plancherel可知$\hat f \ne 0$。所以只要有一个因子是$\infty$，不等式就成立。设两个因子都有限，并按@lem:uncp-derivative取$f$和$g$。在$[-R, R]$上绝对连续函数的乘积仍绝对连续。因此$x|f|^2$是其导数$|f|^2 + 2x \operatorname{Re}(\overline f g)$的积分（@thm:ldiff-ftc），且
$$ R \big( |f(R)|^2 + |f(-R)|^2 \big) = \int_{-R}^{R} |f|^2 \, dx + 2 \operatorname{Re} \int_{-R}^R x \, \overline{f} \, g \, dx . $$ {#eq:uncp-boundary}
函数$|f|^2$和$x \overline f g$可积，因为$f$、$xf$和$g$都在$L^2(\mathbb{R})$中。因此当$R \to \infty$时，右边有极限$L$，而由左边可知$L \ge 0$。若$L > 0$，则对所有充分大的$R$都有$|f(R)|^2 + |f(-R)|^2 \ge \frac{L}{2R}$。这与$|f|^2$的可积性矛盾。所以$L = 0$，且
$$ \lVert f \rVert^2 = -2 \operatorname{Re} \langle xf, g \rangle \le 2 \, \lVert xf \rVert \, \lVert g \rVert = 4\pi \, \lVert xf \rVert \, \lVert \xi \hat f \rVert . $$ {#eq:uncp-cs}

对于第二种形式，我们可以假设两个展宽都是有限的。设$h = \mu(f)$，$\eta = \mu(\hat f)$和$k(x) = e^{-2\pi i \eta x} f(x + h)$。由@prop:ftr-rules（按连续性延拓到$L^2(\mathbb{R})$），得$|\hat k(\xi)| = |\hat f(\xi + \eta)|$。所以$\lVert k \rVert = \lVert f \rVert$，$\lVert xk \rVert = \Delta(f) \lVert f \rVert$以及$\lVert \xi \hat k \rVert = \Delta(\hat f) \lVert f \rVert$。现在把@eq:uncp-heisenberg应用于$k$。
:::

不等式@eq:uncp-heisenberg-spread是**海森堡不确定性原理**。在量子力学中，$|f|^2$是粒子位置的密度，而$|\hat f|^2$给出其动量的密度$p = h\xi$，其中$h$是普朗克常数。它说明，位置与动量的标准差的乘积至少为$\frac{h}{4\pi}$。

::: proposition prop:uncp-equality (等号的情况) {lean="none: Mathlib has no Heisenberg inequality and no case of equality"}
设$f \in L^2(\mathbb{R})$，其中$f \ne 0$。

1. @eq:uncp-heisenberg取等号当且仅当$f(x) = c \, e^{-\pi a x^2}$几乎处处成立，其中$a > 0$，且$c \ne 0$。
2. @eq:uncp-heisenberg-spread取等号当且仅当$f(x) = c \, e^{2\pi i \eta x} e^{-\pi a (x - h)^2}$几乎处处成立，其中$a > 0$，且$h, \eta \in \mathbb{R}$、$c \ne 0$。
:::

::: proof
设@eq:uncp-heisenberg取等号。两个因子都是有限的，且@eq:uncp-cs是等式。因此柯西–施瓦茨不等式在负内积的情形下取等号，并且对某个常数$\lambda > 0$有$g = -\lambda x f$。于是$g$连续。由@lem:uncp-derivative，$f$可微且$f' = -\lambda x f$，因此$(f e^{\lambda x^2 / 2})' = 0$。所以$f = c \, e^{-\lambda x^2/2}$，且$a = \frac{\lambda}{2\pi}$。

反过来，设$f(x) = e^{-\pi a x^2}$。则$|f|^2 = e^{-2\pi a x^2}$是方差为$\frac{1}{4\pi a}$的正态密度的倍数，所以$\lVert xf \rVert^2 = \frac{1}{4\pi a} \lVert f \rVert^2$。其变换是$e^{-\pi \xi^2 / a}$的倍数，所以$\lVert \xi \hat f \rVert^2 = \frac{a}{4\pi} \lVert f \rVert^2$。两根之积为$\frac{1}{4\pi} \lVert f \rVert^2$。

第二部分由第一部分应用于@thm:uncp-heisenberg的证明中的函数$k$得到。反过来，注意平移后的高斯函数的均值为$h$和$\eta$，所以它的$k$是$e^{-\pi a x^2}$的倍数。
:::

所以，平移后的高斯函数在第二种形式中取等号，但在第一种形式中不取等号。

## 例子与计算

::: example ex:uncp-exponential (双侧指数分布)
设$f(x) = e^{-|x|}$。则$\lVert f \rVert^2 = 1$和$\lVert xf \rVert^2 = 2 \int_0^\infty x^2 e^{-2x} \, dx = \frac12$。由@ex:ftr-four，$\xi \hat f(\xi) = \frac{2\xi}{1 + 4\pi^2\xi^2}$属于$L^2(\mathbb{R})$。所以@lem:uncp-derivative适用，其中$g(x) = -\operatorname{sgn}(x) e^{-|x|}$，且$2\pi \lVert \xi \hat f \rVert = \lVert g \rVert = 1$。两个均值都是$0$，且
$$ \Delta(f) \, \Delta(\hat f) = \frac{1}{\sqrt2} \cdot \frac{1}{2\pi} = \frac{\sqrt2}{4\pi} = 0.1125395 . $$
这是$\sqrt2$倍的界$\frac{1}{4\pi} = 0.0795775$。@fig:uncp-heisenberg用平面中的盒子展示了$x$和$\xi$的展宽。
:::

::: figure fig:uncp-heisenberg {fig=n8-uncp-heisenberg width=0.9}
盒子为$[-\Delta(f), \Delta(f)] \times [-\Delta(\hat f), \Delta(\hat f)]$。左图：$e^{-\pi x^2}$（填充）和$e^{-\pi x^2/4}$（虚线）两种情况，最小面积都等于$\frac1\pi = 0.3183$。右图：$e^{-|x|}$的情形，面积为$\frac{\sqrt2}{\pi} = 0.4502$，最小面积盒子的顶点都位于这条曲线上。
:::

对于盒子 $\mathbf{1}_{[-1/2, 1/2]}$，$\Delta(f) = \frac{1}{\sqrt{12}}$。但 $|\xi \hat f(\xi)| = \frac{|\sin \pi \xi|}{\pi}$不具备平方可积性，所以 $\Delta(\hat f) = \infty$。跳跃会导致频率的无限扩散。

$\lVert \xi \hat f \rVert$的积分在$f$有角点时收敛很慢。该算法使用$\lVert f' \rVert = 2\pi \lVert \xi \hat f \rVert$和差商代替。

::: algorithm alg:uncp-spreads (二次求积的两种展开方式)
1. 输入：$f$，两个均值都为$0$，在$[-R, R]$外很小，并给出一个数$N$
2. 设$h = \frac{2R}{N}$，$x_j = -R + jh$和$y_j = f(x_j)$，其中$j = 0, \dots, N$
3. 设$n_0 = h \sum_j |y_j|^2$和$n_1 = h \sum_j x_j^2 |y_j|^2$
4. 设$n_2 = \frac1h \sum_{j < N} |y_{j+1} - y_j|^2$
5. 返回 $\sqrt{n_1 / n_0}$ 和 $\frac{1}{2\pi} \sqrt{n_2 / n_0}$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=spreads
h := 2 * r / float64(n)
var n0, n1, n2 float64
for j := 0; j <= n; j++ {
    x := -r + float64(j)*h
    y := f(x)
    n0 += h * y * y
    n1 += h * x * x * y * y
    if j < n {
        d := f(x+h) - y
        n2 += d * d / h
    }
}
return math.Sqrt(n1 / n0), math.Sqrt(n2/n0) / (2 * math.Pi)
```

取$R = 20$和$N = 100000$时，高斯函数的乘积为$0.0795775$，而对$e^{-|x|}$为$0.1125395$。对于矩形函数，第二个输出无界增长：当$h = 10^{-2}$时它为$2.2508$，当$h = 10^{-4}$时它为$22.508$。

::: check chk:uncp-heisenberg
1. 当$f(x)$被替换为$f(2x)$时，$\Delta(f)$和$\Delta(\hat f)$会发生怎样的变化？
2. 求$f(x) = e^{-\pi x^2}$的$\Delta(f)$和$\Delta(\hat f)$。
3. 为什么不存在满足$\lVert xf \rVert \le \frac{1}{10} \lVert f \rVert$和$\lVert \xi \hat f \rVert \le \frac12 \lVert f \rVert$的$f \ne 0$？
:::
