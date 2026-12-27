---
title: 找单位
---

我们怎样找到单位？又怎样知道它们是基本的？这是两个不同的问题。搜索可以解决第一个问题，单位的下界可以解决第二个问题。

## 由两个相等的理想得到单位

@lem:unth-one-large的证明包含一种手工操作的方法。收集范数较小的元素，分解它们生成的理想，寻找两个这样的元素乘积所生成的理想相同。它们的商是一个单位。

::: example ex:unth-cube-root-5 ($\mathbb{Q}(\sqrt[3]5)$的一个单位)
设$\theta = \sqrt[3]5 = 1.709\ldots$。对于有理数$x, y, z$，其在$\mathbb{Q}(\sqrt[3]m)$中的范数是
$$ \operatorname{N}(x + y\theta + z\theta^2) = x^3 + my^3 + m^2z^3 - 3mxyz . $$ {#eq:unth-pure-norm}
所以$\operatorname{N}(\theta - 1) = 4$，且$\operatorname{N}(3 - \theta^2) = 27 - 25 = 2$。由第2章，环$\mathcal{O}_K$就是$\mathbb{Z}[\theta]$（@prop:nrmd-pure-cubic）。模$2$有$x^3 - 5 = (x - 1)(x^2 + x + 1)$，所以$2$上方有两个素理想：$\mathfrak{p}$，范数为$2$，且$\theta \equiv 1$；以及$\mathfrak{q}$，范数为$4$（@thm:ramk-kummer-dedekind）。范数为$2$的理想$(3 - \theta^2)$是$\mathfrak{p}$。范数为$4$的理想$(\theta - 1)$是$\mathfrak{p}^2$或$\mathfrak{q}$，而$\theta - 1 \in \mathfrak{p}$，所以它是$\mathfrak{p}^2$。因此
$$ \varepsilon = \frac{\theta - 1}{(3 - \theta^2)^2} = 41 + 24\theta + 14\theta^2 = 122.975\ldots $$
是一个单位。
:::

两个范数分别为$4$和$2$的元素得到一个系数大得多的单位。这很典型：当小范数的元素很小时，单位可以很大。

$\varepsilon$是不是基本单位？设$\varepsilon_1 > 1$为基本单位。则$\varepsilon = \varepsilon_1^k$，其中$k \geq 1$。如果知道一个数$A$满足$\varepsilon_1 > A$，那么$A^k < \varepsilon$，只剩有限多个$k$需要检验。

## 三次单位的下界

设$K$是只有一个实嵌入的三次域。我们把$K$看作$\mathbb{R}$的子域。符号差为$(1, 1)$，所以$r = 1$且$d_K < 0$。如果单位$u > 1$很小，那么它的共轭也很小，于是$\mathbb{Z}[u]$的判别式也很小。但这个判别式是$d_K$的倍数。

::: lemma lem:unth-artin (阿廷界) {lean="none: the bound of Artin on the discriminant through a unit is a long real estimate that Mathlib does not have"}
设$K \subset \mathbb{R}$是三次域，$d_K < 0$，并设$u > 1$是$K$的一个单位。那么
$$ \lvert d_K\rvert < 4u^3 + 24 . $$
:::

证明时，把$u$的另外两个共轭写成$x^{-1}e^{\pm i\varphi}$，其中$x = \sqrt u$。于是$\mathbb{Z}[u]$的判别式是$x$和$\varphi$的函数，对$\varphi$求最大值就得到这个界。@exr:unth-artin要求写出步骤。我们设
$$ A_K = \Bigl( \frac{\lvert d_K\rvert - 24}4 \Bigr)^{1/3} $$ {#eq:unth-artin-bound}
对于$\lvert d_K\rvert > 24$。引理说明每一个单位$u > 1$都大于$A_K$。如果$u$是基本单位的幂次$\varepsilon_1^k$，且$k \geq 2$成立，则
$$ u > A_K^k \geq A_K^2, \qquad \varepsilon_1 = u^{1/k} \leq \sqrt u . $$ {#eq:unth-artin-power}
到$A_K^2$这一步需要$A_K \geq 1$，即$\lvert d_K\rvert \geq 28$。因此，满足$1 < u \leq A_K^2$的单位$u$是基本单位。

::: example ex:unth-pure-cubics (三个单纯三次域)
1. 设$K = \mathbb{Q}(\sqrt[3]2)$。这里$d_K = -108$（@ex:nrmd-cube-root-10），所以$A_K = 21^{1/3} = 2.758\ldots$且$A_K^2 = 7.61\ldots$。单位$1 + \sqrt[3]2 + \sqrt[3]4 = 3.847\ldots$小于$A_K^2$。因此它是基本单位，且$R_K = \log 3.847\ldots = 1.347\ldots$。
2. 设$K = \mathbb{Q}(\sqrt[3]7)$。由@prop:nrmd-pure-cubic可知$d_K = -27 \cdot 49 = -1323$，因为$7 \not\equiv \pm1 \pmod 9$。所以$A_K = (1299/4)^{1/3} = 6.87\ldots$且$A_K^2 = 47.24\ldots$。单位$4 + 2\sqrt[3]7 + \sqrt[3]{49} = 11.485\ldots$是$2 - \sqrt[3]7$的逆，并且小于$A_K^2$。因此它是基本单位，且$R_K = 2.441\ldots$。
3. 设$K = \mathbb{Q}(\sqrt[3]5)$，其中$d_K = -675$，且$A_K = 5.45\ldots$。对于@ex:unth-cube-root-5中的$\varepsilon = 122.97\ldots$，这个界不能直接判定：$A_K^2 < \varepsilon < A_K^3 = 162.75$。因此对基本单位$\varepsilon_1$有$\varepsilon$等于$\varepsilon_1$或$\varepsilon_1^2$。模$11$时，数$\theta$可以等于$3$，因为$3^3 = 27 \equiv 5$。所以存在环同态$\mathbb{Z}[\theta] \to \mathbb{Z}/11\mathbb{Z}$，使$\theta \mapsto 3$。它把$\varepsilon$映到$41 + 72 + 126 \equiv 8$。模$11$的平方是$0, 1, 3, 4, 5, 9$，所以$\varepsilon$不是平方。因此$\varepsilon$是基本单位，且$R_K = 4.811\ldots$。
:::

@fig:unth-cubic展示了第一个域的单位在两个嵌入下的情形。

::: figure fig:unth-cubic {fig=t2-unth-cubic width=0.85}
$\mathbb{Q}(\sqrt[3]2)$的基本单位$\varepsilon^k$的幂。左边是实嵌入下的$\log\varepsilon^k$。右边是复平面中的点$\sigma_2(\varepsilon^k)$，其中$k = -2, \dots, 2$。离$0$最近的点属于$k = 2$。当$\varepsilon^k$变小时，这些点绕$0$转动并远离它，因为$\lvert\sigma_2(\varepsilon^k)\rvert^2 = \varepsilon^{-k}$。
:::

这个界对$\lvert d_K\rvert \leq 24$没有给出信息。我们用到这样一个情形：$x^3 - x - 1$的根$a = 1.324\ldots$是判别式为$d_K = -23$的域中的单位。@exr:unth-minus-23表明$a$是基本单位。所以那里$R_K = \log a = 0.281\ldots$。

## 搜索

对于域$\mathbb{Q}(\sqrt[3]m)$，我们现在有了一个完整的方法。设$\theta = \sqrt[3]m$，并把$\mathcal{O}_K$的元素按@prop:nrmd-pure-cubic的整基$1, \theta, \omega$写成$\alpha = x + y\theta + c\omega$。对单位$u > 1$，其复共轭的绝对值是$u^{-1/2} < 1$。这样对每个$c$，只剩少数几对$(x, y)$。$\alpha\theta$的迹是$Tc$，其中$T$是正整数，因为$1 \cdot \theta$和$\theta \cdot \theta$的迹都是$0$。对单位$u > 1$，它的迹与实数$u\theta$相差不到$2\theta$。因此
$$ \frac{\theta(u - 2)}T < c < \frac{\theta(u + 2)}T . $$ {#eq:unth-column}
搜索遍历$c = 1, 2, 3, \dots$，在找到的第一个单位$u > 1$处停止。Artin的界证明这个单位是基本单位。首先，$\lvert d_K\rvert \geq 108$对所有这些域成立。确实，$\lvert d_K\rvert$是$27h^2k^2$或$3h^2k^2$，且与$m = hk^2$互素。对于$hk \leq 5$，数$m$是$2, 3, 4, 5, 9$或$25$，而这些都不是$\pm1$模$9$的剩余。因此，基本单位是$\varepsilon_1 > 21^{1/3} > 2.7$，其系数$c$为正。若$u = \varepsilon_1^k$与$k \geq 2$互素，则$u > 7$且$\varepsilon_1 \leq \sqrt u$。对于$u > 7$，有$\sqrt u + 2 < u - 2$。由@eq:unth-column可知，$\varepsilon_1$的系数小于$u$的系数，因此搜索会在$\varepsilon_1$处停止。

::: algorithm alg:unth-cubic (纯立方域的基本单位) {lean="none: the algorithm certifies the unit by the bound of Artin, which Mathlib does not have"}
一个无立方因子的整数 $m \geq 2$。输出 $\mathbb{Q}(\sqrt[3]m)$ 的基本单位 $\varepsilon_1 > 1$。该程序使用浮点数来选择候选值，并用整数检验每个范数。

```go file=examples/T2/units/units.go region=cubic
// Fundamental returns the fundamental unit of the field of t, the cube root
// of the cube-free number m > 1. The third basis element is
// (p + q*t + t^2/k)/s.
func Fundamental(m int64) Elem {
    _, k := split(m)
    p, q, s := int64(0), int64(0), int64(1)
    if m%9 == 1 {
        p, q, s = k, k, 3
    } else if m%9 == 8 {
        p, q, s = k, -k, 3
    }
    t, d := math.Cbrt(float64(m)), k*s
    for c := int64(1); ; c++ {
        // The conjugate is X + Y*t*w + Z*t^2*w^2 with a cube root of unity w.
        z := float64(c) / float64(d)
        y0 := z*t - float64(c*q)/float64(s) // near this y the imaginary part is 0
        for y := math.Ceil(y0 - 1.2/t); y <= y0+1.2/t; y++ {
            Y := y + float64(c*q)/float64(s)
            x0 := (Y*t+z*t*t)/2 - float64(c*p)/float64(s)
            for x := math.Ceil(x0 - 1); x <= x0+1; x++ {
                X := x + float64(c*p)/float64(s)
                re, im := X-(Y*t+z*t*t)/2, (Y-z*t)*t*math.Sqrt(3)/2
                u := X + Y*t + z*t*t
                if u <= 1 || (re*re+im*im)*u > 4 { // the exact value is 1
                    continue
                }
                e := Elem{int64(x)*d + c*k*p, int64(y)*d + c*k*q, c, d}
                if e.IsUnit(m) {
                    return e
                }
            }
        }
    }
}
```
:::

搜索结束，因为单位由@thm:unth-dirichlet存在。它可能很慢，因为步骤数量随$\varepsilon_1$增长，而非其位数。对于$m = 23$，需要$267901370$步，而对于$m = 29$则约需$10^{16}$（@exr:unth-pure-table）步。大域中的方法结合了理想之间的许多关系，如我们例子中的$\sqrt[3]5$。它们同时求出类群和单位[@cohen1993]。

::: check chk:unth-finding
1. 在$\mathbb{Z}[\sqrt{10}]$中计算$4 + \sqrt{10}$和$2 + \sqrt{10}$的范数。你能用它们构造一个单位向量吗？
2. 证明$\sqrt[3]9 - 2$是$\mathbb{Q}(\sqrt[3]3)$的基本单位。这里$d_K = -243$。
3. 设$K$为一个三次域，且$d_K = -200$成立，设$u = 13.5$，经四舍五入后为一个单位。哪些幂次$u = \varepsilon_1^k$在@lem:unth-artin之后是可能的？
:::
