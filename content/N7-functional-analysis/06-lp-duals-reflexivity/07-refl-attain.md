---
title: 达到范数的泛函
---

在$L^p$的单位球上（$1 < p < \infty$），每个有界泛函都在@prop:refl-holder-norm的范数化泛函处取得最大值。本节证明，在每个自反空间中，同样的结论也成立。在$c_0$、$\ell^1$和$C[0, 1]$中，这一点不成立，最近点的存在性也随之不成立。

## 自反空间

::: proposition prop:refl-attain (范数可达到)
设$X$为一个自反空间，且设$\varphi \in X^*$。则存在一个$x \in X$，满足$\lVert x \rVert \le 1$和$\varphi(x) = \lVert \varphi \rVert$。
:::

::: proof
若$\varphi = 0$，则取$x = 0$。否则，在赋范空间$X^*$中对向量$\varphi$应用@thm:hahn-norming的第 2 部分，得到一个$\Phi \in X^{**}$，满足$\lVert \Phi \rVert = 1$和$\Phi(\varphi) = \lVert \varphi \rVert$。由于$X$是自反空间，存在$x \in X$使$\Phi = J x$，且由@prop:hahn-bidual-isometry得$\lVert x \rVert = \lVert \Phi \rVert = 1$。所以$\varphi(x) = (J x)(\varphi) = \Phi(\varphi) = \lVert \varphi \rVert$。
:::

::: lean prop:refl-attain
:::

1964年，詹姆斯证明了巴拿赫情形的逆命题[@james1964]。如果一个巴拿赫空间上每一个有界泛函都在其单位球上达到范数，那么这个空间是自反的。证明较长，本书不予给出。上面证明的方向已足以说明某些空间不是自反的。

在$c_0$中令$a_k = 2^{-k}$。泛函$\varphi_a(x) = \sum_k 2^{-k} x_k$的范数为$\lVert a \rVert_1 = 1$。令$x^{(n)}$的前$n$项等于$1$，其余各项为$0$。则$\varphi_a(x^{(n)}) = 1 - 2^{-n}$，所以上确界$1$被趋近，但$c_0$的单位球中没有任何$x$满足$\varphi_a(x) = 1$（@ex:bsp-no-nearest）。在$\ell^1$中令$b_k = 1 - 1/k$。泛函$\varphi_b$的范数为$\lVert b \rVert_\infty = 1$，且对每个$x \ne 0$都有$|\varphi_b(x)| < \lVert x \rVert_1$。这两件事都来自@exr:bop-dual-c0-attain。由@prop:refl-attain，这再次证明了$c_0$和$\ell^1$不是自反的。

对$C[0, 1]$令
$$ \varphi(f) = \int_0^{1/2} f(t) \, dt - \int_{1/2}^1 f(t) \, dt . $$
然后$|\varphi(f)| \le \int_0^1 |f| \le \lVert f \rVert_\infty$。对$n \ge 1$，令$h_n$在$[0, \frac12 - \frac1{2n}]$上等于$1$，在$[\frac12 + \frac1{2n}, 1]$上等于$-1$，在两者之间线性插值。则$\lVert h_n \rVert_\infty = 1$且$\varphi(h_n) = 1 - \frac1{2n}$，因此$\lVert \varphi \rVert = 1$。假设$\lVert f \rVert_\infty \le 1$且$\varphi(f) = 1$。则
$$ \int_0^{1/2} (1 - f) + \int_{1/2}^1 (1 + f) = 1 - \varphi(f) = 0 , $$
且两个被积函数都连续，并且$\ge 0$。所以$f = 1$在$[0, \frac12]$上成立，$f = -1$在$[\frac12, 1]$上成立，但在$\frac12$处失效。泛函$\varphi$不达到其范数。@fig:refl-not-attained展示了这两种情形。

::: figure fig:refl-not-attained {fig=n7-refl-not-attained width=0.9}
左：在$c_0$中，对$n = 1, \dots, 8$，函数值$\varphi_a(x^{(n)}) = 1 - 2^{-n}$低于范数$1$。右：在$C[0, 1]$中，对$n = 1, 2, 4$，函数$h_n$；以及在$[0, \frac12)$上为$1$、在$[\frac12, 1]$上为$-1$的阶跃函数，它不连续。
:::

## 核中的最近点

一个不取得其范数的泛函会给出一个没有最近点的闭子空间。

::: proposition prop:refl-no-nearest (到核的距离)
设$X$为赋范空间，设$\varphi \in X^*$与$\varphi \ne 0$，且设$x_0 \in X$与$\varphi(x_0) \ne 0$。则
$$ \operatorname{dist}(x_0, \ker \varphi) = \frac{|\varphi(x_0)|}{\lVert \varphi \rVert} , $$ {#eq:refl-kernel-distance}
有些$z \in \ker \varphi$有$\lVert x_0 - z \rVert = \operatorname{dist}(x_0, \ker \varphi)$当且仅当$\varphi$在单位球上达到其范数。
:::

::: proof
对$z \in \ker \varphi$，我们有$|\varphi(x_0)| = |\varphi(x_0 - z)| \le \lVert \varphi \rVert \, \lVert x_0 - z \rVert$。故距离至少为$|\varphi(x_0)| / \lVert \varphi \rVert$。取$u \in X$满足$\lVert u \rVert \le 1$和$\varphi(u) \ne 0$，并令$z = x_0 - \frac{\varphi(x_0)}{\varphi(u)} u$。则$\varphi(z) = 0$且$\lVert x_0 - z \rVert \le |\varphi(x_0)| / |\varphi(u)|$。由于$|\varphi(u)|$可以任意接近$\lVert \varphi \rVert$，故@eq:refl-kernel-distance成立。若$\varphi(u) = \lVert \varphi \rVert$，则这个$z$就是最近点。

反之，设$z \in \ker \varphi$为最近点，且设$d = \lVert x_0 - z \rVert > 0$。则$u = (x_0 - z)/d$具有$\lVert u \rVert = 1$和$|\varphi(u)| = |\varphi(x_0)| / d = \lVert \varphi \rVert$。$u$与$-u$之中有一个达到范数。
:::

::: lean prop:refl-no-nearest
:::

在赋范空间中，每个点在每个核中都有最近点。对于$C[0, 1]$和上述的$\varphi$，设$x_0(t) = 2 - 4t$。则$\varphi(x_0) = 1$，因此从$x_0$到$\ker \varphi$的距离是$1$，且$\ker \varphi$中的任意一点都不在距离$1$处。证明给出了$n_k = x_0 - c_k h_k$点属于$\ker \varphi$，满足$c_k = 1 / \varphi(h_k)$和$\lVert x_0 - n_k \rVert = c_k \to 1$。@fig:refl-no-nearest展示了这些点。

::: figure fig:refl-no-nearest {fig=n7-refl-no-nearest width=0.8}
函数$x_0(t) = 2 - 4t$以及在$C[0, 1]$中的$\ker \varphi$的点$n_k = x_0 - c_k h_k$，其中$k = 2, 4, 8$。它们到$x_0$的距离分别为$\frac43$、$\frac87$和$\frac{16}{15}$。阴影带内的函数与$x_0$的距离不超过$1$，且没有任何$n_k$完全位于其中。
:::

## $C[0, 1]$上的近最大值点

设$w$是定义在$[0, 1]$上的分段常数函数，设$\varphi_w(f) = \int_0^1 f w$在$C[0, 1]$上成立。则$\lVert \varphi_w \rVert \le \int_0^1 |w|$成立。分段常数函数$\operatorname{sgn} w$可以达到这个上界，但它不连续。$\operatorname{sgn} w$在短区间上的平均值是连续的，并且除在$w$的跃变点附近外，它接近于$\operatorname{sgn} w$。

::: algorithm alg:refl-attain ($C[0, 1]$上泛函的近最大值点)
1. 给定$[0, 1]$上的阶梯函数$w$、整数$n \ge 1$以及点数$m$
2. 将$w$在$[0, 1]$处向外延伸，采用端点处的值。
3. 对每个$t$，令$f_n(t)$为$\operatorname{sgn} w$在$[t - \frac1{2n}, t + \frac1{2n}]$上的平均
4. 返回$\int_0^1 |w|$和$\varphi_w(f_n)$，均采用中点法则，使用$m$个点
:::

```go file=examples/N7/lpdual/lpdual.go region=attain
h := 1 / (2 * float64(n))
total, value := 0.0, 0.0
for j := 0; j < m; j++ {
    t := (float64(j) + 0.5) / float64(m)
    w := step(cuts, vals, t)
    total += math.Abs(w) / float64(m)
    value += sgnMean(cuts, vals, t-h, t+h) * w / float64(m)
}
return total, value
```

每个$f_n$都连续，且$\lVert f_n \rVert_\infty \le 1$，并在每个非跳跃点处$f_n \to \operatorname{sgn} w$。由控制收敛定理，$\varphi_w(f_n) \to \int_0^1 |w|$，故$\lVert \varphi_w \rVert = \int_0^1 |w|$。对$w = 1$在$[0, \frac12)$上、的$w = -1$在$[\frac12, 1]$上的情形，函数$f_n$就是上面的$h_n$，程序返回间隙$\int_0^1 |w| - \varphi_w(f_n) = \frac1{2n}$。

::: check chk:refl-attain
1. 在$\ell^2$中，设$b = e_1 + e_2$和$x_0 = e_1$。求$x_0$在$\ker \varphi_b$中的最近点。
2. $f \mapsto \int_0^1 t f(t) \, dt$是否在$C[0, 1]$的单位球上达到其范数？
3. 对本章的$\varphi$，求$C[0, 1]$中点$x_0(t) = t$到$\ker \varphi$的距离。它是否能达到？
:::
