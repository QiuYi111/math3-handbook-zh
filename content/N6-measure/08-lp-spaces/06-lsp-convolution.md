---
title: 卷积与光滑化函数
---

第7章定义了$\mathbb{R}^n$上两个可积函数的卷积$(f * g)(x) = \int f(x - y) \, g(y) \, dy$（@def:fub-convolution）。同一公式对$f \in L^1$中的$g \in L^p$定义了$f * g$，在每个使积分绝对收敛的$x$处成立。由@prop:lint-translation，变量替换$y \mapsto x - y$给出$(f * g)(x) = \int f(y) \, g(x - y) \, dy$。因此$f * g$是$g$的平移的平均，权重为$f(y)$。

## 杨不等式

::: proposition prop:lsp-young-convolution (卷积的杨不等式)
设 $1 \le p \le \infty$、$f \in L^1(\mathbb{R}^n)$ 和 $g \in L^p(\mathbb{R}^n)$。则 $(f * g)(x)$在几乎每一个 $x$处绝对收敛，且
$$ \lVert f * g \rVert_p \le \lVert f \rVert_1 \, \lVert g \rVert_p . $$ {#eq:lsp-young-convolution}
:::

::: proof
对于$p = \infty$，$\int |f(y)| \, |g(x - y)| \, dy \le \lVert f \rVert_1 \lVert g \rVert_\infty$在每一个$x$处。设$p < \infty$，其中$q$是$p$的共轭，且设$F(x) = \int |f(y)| \, |g(x - y)| \, dy$。对于$p > 1$，写出$|f| \, |g(x - \cdot)| = |f|^{1/q} \cdot |f|^{1/p} |g(x - \cdot)|$。霍尔德不等式给出
$$ F(x)^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \, |g(x - y)|^p \, dy , $$
对$p = 1$（此时$\frac{p}{q} = 0$），这是等号。对$x$积分，并用托内利定理交换积分次序，其中$f$和$g$取博雷尔版本，如@prop:fub-convolution-l1所示：
$$ \int F^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \Big( \int |g(x - y)|^p \, dx \Big) dy = \lVert f \rVert_1^{p/q + 1} \lVert g \rVert_p^p = \lVert f \rVert_1^p \, \lVert g \rVert_p^p . $$
所以几乎处处成立$F < \infty$，而$|f * g| \le F$给出@eq:lsp-young-convolution。
:::

## 光滑化函数

用总质量为$1$的窄凸起做卷积，会把$g$的每个值替换为附近值的平均。这会使$g$变光滑，并且对它的改变很小。

::: definition def:lsp-mollifier (光滑化函数)
$\mathbb{R}^n$上的**光滑化核**是满足如下条件的函数$\varphi \ge 0$：它各阶导数都存在，在$|x| \ge 1$上为$0$，并且满足$\int \varphi = 1$。对$\varepsilon > 0$，它给出$\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$。
:::

函数$\varphi_\varepsilon$在$|x| \ge \varepsilon$上为$0$，由@prop:lint-translation有$\int \varphi_\varepsilon = 1$。标准例子是：$|x| < 1$时$\varphi(x) = c \, e^{-1/(1 - |x|^2)}$，其余情形$\varphi(x) = 0$。如同$e^{-1/t}$在$t = 0$处一样，它各阶导数都存在。在$\mathbb{R}$上，常数为$c \approx 2.2523$。

取$\mathbb{R}$上的$g = \mathbf{1}_{[0, 1]}$。则$(g * \varphi_\varepsilon)(x) = \int_{x - 1}^{x} \varphi_\varepsilon(y) \, dy$，它在$[-\varepsilon, \varepsilon]$上从$0$升到$1$，再在$[1 - \varepsilon, 1 + \varepsilon]$上落回。@fig:lsp-mollifier对三个$\varepsilon$画出了它。

::: figure fig:lsp-mollifier {fig=n6-lsp-mollifier width=0.95}
左图：$\mathbb{R}$上的光滑化核$\varphi_\varepsilon$，$\varepsilon = \frac12, \frac14, \frac18$各取一个，每个面积为$1$。右图：$\mathbf{1}_{[0, 1]}$（虚线）及同一组$\varepsilon$对应的光滑化$\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$。每个光滑化版本只在两个跳跃点附近的$\varepsilon$范围内与$\mathbf{1}_{[0, 1]}$不同。
:::

对$\varepsilon \le \frac12$$L^1$误差为$2 \varepsilon \int |y| \varphi(y) \, dy \approx 0.669 \, \varepsilon$（@exr:lsp-mollify-error）。@alg:lsp-mollify在网格上算出它。

::: algorithm alg:lsp-mollify (平滑一个分段常数函数)
1. 给定$\varepsilon$和网格步长$h = \frac1N$
2. 列出点 $y_j = j h$ 与 $|y_j| < \varepsilon$，以及权重 $w_j = \varphi(y_j / \varepsilon)$，再除以它们的和。
3. 每个网格的中点$x_i$在$[-1, 2]$上
4. | 集合 $u_i = \sum_j w_j \, g(x_i - y_j)$ 与 $g = \mathbf{1}_{[0, 1]}$
5. 返回 $E = h \sum_i |u_i - g(x_i)|$，误差为 $L^1$
:::

第2到第5步对应 Go 包`lp`中的这些代码行。

```go file=examples/N6/lp/lp.go region=mollify
var ys, ws []float64
total := 0.0
for j := -n; j <= n; j++ {
    y := float64(j) * h
    if w := Bump(y / eps); w > 0 {
        ys, ws = append(ys, y), append(ws, w)
        total += w
    }
}
errL1 := 0.0
for i := 0; i < 3*n; i++ {
    x := -1 + (float64(i)+0.5)*h
    u := 0.0
    for j, y := range ys {
        u += ws[j] / total * f(x-y)
    }
    errL1 += math.Abs(u-f(x)) * h
}
```

取$N = 4096$时，对$\varepsilon = \frac12, \frac14, \frac18, \frac1{16}$分别返回约$0.334$、$0.167$、$0.084$和$0.042$。误差随$\varepsilon$减半，该包的测试将它与$0.669 \, \varepsilon$比较。

::: proposition prop:lsp-mollify (平滑化)
设$\varphi$是光滑化核，$1 \le p < \infty$，$g \in L^p(\mathbb{R}^n)$。则$g * \varphi_\varepsilon$在$\mathbb{R}^n$上处处有定义且连续，并且当$\varepsilon \to 0$时$\lVert g * \varphi_\varepsilon - g \rVert_p \to 0$。
:::

::: proof
设$q$为$p$的共轭。由霍尔德不等式，$\int |g(x - y)| \varphi_\varepsilon(y) \, dy \le \lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$，其值有限。因此$g * \varphi_\varepsilon(x)$在每一个$x$处有定义，同样地
$$ |g * \varphi_\varepsilon(x + z) - g * \varphi_\varepsilon(x)| \le \int |g(x + z - y) - g(x - y)| \, \varphi_\varepsilon(y) \, dy \le \lVert \tau_z g - g \rVert_p \lVert \varphi_\varepsilon \rVert_q , $$
当$z \to 0$由@prop:lsp-translation时，它趋近于$0$。

对于第二个命题，$g * \varphi_\varepsilon(x) - g(x) = \int \big( g(x - y) - g(x) \big) \varphi_\varepsilon(y) \, dy$，因为$\int \varphi_\varepsilon = 1$。测度$\varphi_\varepsilon(y) \, dy$是概率测度，且$t \mapsto |t|^p$是凸的。因此詹森不等式给出，对几乎每一个$x$，
$$ |g * \varphi_\varepsilon(x) - g(x)|^p \le \int |g(x - y) - g(x)|^p \, \varphi_\varepsilon(y) \, dy . $$
在$x$上积分，并使用Tonelli定理：
$$ \lVert g * \varphi_\varepsilon - g \rVert_p^p \le \int \lVert \tau_{-y} g - g \rVert_p^p \, \varphi_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon} \lVert \tau_{-y} g - g \rVert_p^p , $$ {#eq:lsp-mollify-bound}
当$\varepsilon \to 0$由@prop:lsp-translation时，它趋近于$0$。
:::

事实上，$g * \varphi_\varepsilon$具有所有阶的导数：对$\int g(y) \varphi_\varepsilon(x - y) \, dy$在积分号下求导（@thm:mct-parameter-derivative）。在点$x_0$附近，包络是$|g|$在球$|y - x_0| \le \varepsilon + 1$上乘以$\varphi_\varepsilon$的导数的一个界，且$|g|$在球上可积，由@prop:lsp-inclusions可知。若$g$在有界集外为$0$，则$g * \varphi_\varepsilon$亦然。由@thm:lsp-dense可知，具有紧支集且所有阶导数存在的函数在$L^p(\mathbb{R}^n)$中稠密，对$p < \infty$成立。

::: check chk:lsp-convolution
1. 设 $f = \mathbf{1}_{[0, 1]}$ 和 $g = \mathbf{1}_{[0, 2]}$。检验 @eq:lsp-young-convolution 对于 $p = \infty$ 和 对于 $p = 1$。
2. 当$\varepsilon < \frac12$时，$\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$在何处等于$1$？
3. 为什么$g * \varphi_\varepsilon(x)$对每个$x$都有定义，而不是仅几乎处处有定义？
:::
