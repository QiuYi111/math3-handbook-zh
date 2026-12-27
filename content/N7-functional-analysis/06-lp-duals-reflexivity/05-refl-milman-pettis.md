---
title: 一致凸蕴含自反
---

第6.4节通过计算其对偶和二对偶证明了$L^p$是反射的。本节提供另一条途径，无需进行任何计算。一个一致凸空间是反射的。该证明需要一个$X$向量，它在有限多个函数上线性一致于给定的$\Phi \in X^{**}$。

## Helly 引理

::: lemma lem:refl-helly (Helly 引理)
设$X$为赋范空间，设$f_1, \dots, f_n \in X^*$，设$c_1, \dots, c_n$为实数，设$M \ge 0$。下列条件等价。

1. 对每个$\eta > 0$，存在$x \in X$，使得$\lVert x \rVert \le M + \eta$，且对$i = 1, \dots, n$有$f_i(x) = c_i$。
2. 对所有实数 $a_1, \dots, a_n$，
$$ \Big| \sum_{i=1}^n a_i c_i \Big| \le M \, \Big\lVert \sum_{i=1}^n a_i f_i \Big\rVert . $$
:::

::: lean lem:refl-helly
:::

@exr:refl-helly证明了引理。

设$\Phi \in X^{**}$，$f_1, \dots, f_n \in X^*$，$c_i = \Phi(f_i)$。则条件2以$M = \lVert \Phi \rVert$成立，因为$\big| \sum_i a_i \Phi(f_i) \big| = \big| \Phi \big( \sum_i a_i f_i \big) \big| \le \lVert \Phi \rVert \, \big\lVert \sum_i a_i f_i \big\rVert$。因此对每个$\eta > 0$，存在$x \in X$，使得
$$ \lVert x \rVert \le \lVert \Phi \rVert + \eta \quad \text{and} \quad f_i(x) = \Phi(f_i) \ \text{ for } i = 1, \dots, n . $$ {#eq:refl-helly-bidual}
二共轭空间中的向量在每个有限泛函集上与$X$中一个范数几乎相同的向量取值一致。第七章把这一说法转化为关于$X^{**}$上拓扑的陈述。在自反空间中，可取$x$，使得$\Phi = J x$且$\eta = 0$。

## 凸性的模

一致凸（@def:bsp-uniformly-convex）要求对每个$\varepsilon \in (0, 2]$都存在一个数$\delta > 0$。这样的数中最大者，衡量单位球有多圆。

::: definition def:refl-modulus (凸性模)
设$X$是赋范空间，且$X \ne \{ 0 \}$成立。$X$的**凸模**是函数
$$ \delta_X(\varepsilon) = \inf \Big\{ 1 - \Big\lVert \frac{x + y}{2} \Big\rVert : \lVert x \rVert \le 1, \ \lVert y \rVert \le 1, \ \lVert x - y \rVert \ge \varepsilon \Big\} \qquad (0 < \varepsilon \le 2) . $$
:::

::: lean def:refl-modulus
:::

所以$X$一致凸，当且仅当对每个$\varepsilon \in (0, 2]$有$\delta_X(\varepsilon) > 0$。对希尔伯特空间，@ex:bsp-l2-uniformly-convex给出$\delta_X(\varepsilon) \ge 1 - \sqrt{1 - \varepsilon^2/4}$。若维数至少为$2$，则满足$\lVert x - y \rVert = \varepsilon$的每对单位向量都使等号成立（由平行四边形法则）。对于取$\lVert \cdot \rVert_\infty$的$\mathbb{R}^2$，点$(1, 1)$和$(1, -1)$的中点是单位球面上的$(1, 0)$，所以对每个$\varepsilon \le 2$有$\delta_X(\varepsilon) = 0$。@fig:refl-uniform-convex展示了$\varepsilon = 1$时的两种情形。

::: figure fig:refl-uniform-convex {fig=n7-refl-uniform-convex width=0.9}
两个距离为$1$的单位向量$x$和$y$，以及它们的中点$m$。左：在圆盘内，$m$位于球面下方深度$\delta_X(1)$处，在虚线圆上。每对距离为$1$的单位向量的中点都落在这个圆上。右：在正方形中，$x = (1, \frac12)$和$y = (1, -\frac12)$的中点是球面上的$(1, 0)$。
:::

对于平面中的$\ell^p$，当$p < 2$时，凸性模没有简单公式，但程序可以求出它。在维数至少为$2$的空间中，在满足$\lVert x - y \rVert = \varepsilon$的单位向量对上取下确界，结果相同 [@goebelkirk1990]。在平面中，这样的向量对由单位球面上的一个向量$x$，以及沿球面转动到距离为$\varepsilon$的向量$y$来描述。

::: algorithm alg:refl-modulus ($\ell^p$ 在平面中的凸性模)
1. 给定$1 < p < \infty$、$0 < \varepsilon < 2$和角度取样数$K$
2. 对$k = 0, \dots, K - 1$，设$x$是$\lVert \cdot \rVert_p$的范数下、方向角为$\theta_k = 2 \pi k / K$的单位向量
3. 用二分法求出满足以下条件的角度$u \in (0, \pi)$：方向为$\theta_k + u$的单位向量$y$满足$\lVert x - y \rVert_p = \varepsilon$
4. 返回$1 - \lVert (x + y)/2 \rVert_p$中的最小值
:::

```go file=examples/N7/lpdual/lpdual.go region=modulus
best := 1.0
for k := 0; k < K; k++ {
    t := 2 * math.Pi * float64(k) / float64(K)
    x := unit(p, t)
    lo, hi := 0.0, math.Pi // the distance from x grows with the turn u
    for range 60 {
        mid := (lo + hi) / 2
        if norm(p, sub(x, unit(p, t+mid))) < eps {
            lo = mid
        } else {
            hi = mid
        }
    }
    y := unit(p, t+hi)
    best = math.Min(best, 1-norm(p, mid2(x, y)))
}
return best
```

对于$p = 2$和$\varepsilon = 1$，程序返回$0.13397$，这是希尔伯特空间公式的值$1 - \sqrt3/2$，见@ex:bsp-delta-numbers。@fig:refl-modulus展示了$p$取四个值时的凸性模。$\ell^2$的球最圆，$p = 3$和$p = 4$的凸性模更小。

::: figure fig:refl-modulus {fig=n7-refl-modulus width=0.8}
平面中$\ell^p$的凸性模$\delta_X(\varepsilon)$，由@alg:refl-modulus计算，对应$p = 1.5$、$2$、$3$和$4$。每条曲线在$\varepsilon = 0$处取$0$，在$\varepsilon = 2$处取$1$。
:::

## 米尔曼-佩蒂斯定理

在一致凸空间中，若单位球中两个向量使范数为$1$的泛函接近$1$，则这两个向量彼此接近。它们中点的范数接近$1$，因此离球面不远，而@def:refl-modulus给出它们距离的上界。

::: theorem thm:refl-milman-pettis (一致凸空间是自反的)
每个一致凸巴拿赫空间都是自反的。
:::

::: lean thm:refl-milman-pettis
:::

这是**米尔曼-佩蒂定理**[@milman1938; @pettis1939]。下面的证明参考了[@brezis2011, 第3.7节]。

::: proof
设$X$一致凸，$\Phi \in X^{**}$且$\lVert \Phi \rVert = 1$。由于$J(X)$在$X^{**}$中是闭的（@prop:hahn-bidual-isometry），所以对每个$\varepsilon \in (0, 2]$，只需找到$x_0 \in X$使$\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$成立。

设 $\delta = \delta_X(\varepsilon) > 0$。取 $f_0 \in X^*$，满足 $\lVert f_0 \rVert = 1$ 和 $\Phi(f_0) > 1 - \delta$；再取 $\eta \in (0, 1)$，满足 $\Phi(f_0) > (1 + \eta)(1 - \delta)$。取 $x, y \in X$，满足 $\lVert x \rVert, \lVert y \rVert \le 1 + \eta$ 和 $f_0(x) = f_0(y) = \Phi(f_0)$。于是 $f_0 \big( (x + y)/2 \big) > (1 + \eta)(1 - \delta)$，所以
$$ \Big\lVert \frac{x + y}{2(1 + \eta)} \Big\rVert > 1 - \delta . $$
由$\delta$的定义，单位球中的向量$x/(1 + \eta)$和$y/(1 + \eta)$的距离$< \varepsilon$。所以$\lVert x - y \rVert < (1 + \eta) \varepsilon \le 2 \varepsilon$。

对$f_0$应用@eq:refl-helly-bidual，存在$x_0$，满足$\lVert x_0 \rVert \le 1 + \eta$和$f_0(x_0) = \Phi(f_0)$。现在设$f \in X^*$。对$f_0$和$f$应用@eq:refl-helly-bidual，存在$x_f$，满足$\lVert x_f \rVert \le 1 + \eta$、$f_0(x_f) = \Phi(f_0)$和$f(x_f) = \Phi(f)$。于是$\lVert x_f - x_0 \rVert < 2 \varepsilon$，且
$$ |\Phi(f) - f(x_0)| = |f(x_f - x_0)| \le 2 \varepsilon \lVert f \rVert . $$
所以 $\lVert \Phi - J x_0 \rVert \le 2 \varepsilon$。
:::

向量$x_0$与$f$无关，这正是一致凸起作用的地方：在$f_0$处取值与$\Phi$相同的所有向量都彼此接近。

根据克拉克森定理（@prop:bsp-clarkson），$L^p(\mu)$在$1 < p < \infty$下是一致凸的。因此，米尔曼–佩蒂斯定理再次证明了$L^p(\mu)$是自反空间，无需@thm:refl-lp-dual。每个希尔伯特空间都是一致凸的，因此它也是自反空间。逆命题不成立。配备$\lVert \cdot \rVert_\infty$的平面是自反空间，但它不是一致凸的。

::: check chk:refl-milman-pettis
1. 设$X = c_0$，设$\Phi \in c_0^{**}$按@prop:refl-c0-bidual中的$\mathbf{1} \in \ell^\infty$给出，且设$f_i = \varphi_{e_i}$对$i = 1, \dots, n$成立。求一个向量$x$，如@eq:refl-helly-bidual所示，满足$\eta = 0$。
2. 求配备$\lVert \cdot \rVert_1$的平面的$\delta_X(1)$。
3. @thm:refl-milman-pettis的证明在哪一步用到了$X$的完备性？
:::
