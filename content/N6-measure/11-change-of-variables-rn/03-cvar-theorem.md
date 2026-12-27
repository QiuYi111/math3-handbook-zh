---
title: 变量替换定理
---

$\mathbb{R}^n$的开集之间的微分同胚$\varphi : U \to V$是一个双射，并且$\varphi$和$\varphi^{-1}$都是$C^1$类的（@def:diffeomorphism）。@fig:cvar-opening的映射就是一个例子，其中$U = \{ x > 0 \}$，而$V$是去掉半直线$\{ (u, 0) : u \le 0 \}$的平面。

::: theorem thm:cvar-change-of-variables (变量替换)
设$U, V \subseteq \mathbb{R}^n$是开集，设$\varphi : U \to V$是一个$C^1$的微分同胚。

1. 对于每一个可测集合$E \subseteq U$，都有$m(\varphi(E)) = \int_E |\det D\varphi| \, dm$。
2. 对于每一个可测集$f : V \to [0, \infty]$，
$$ \int_V f \, dm = \int_U (f \circ \varphi) \, |\det D\varphi| \, dm . $$ {#eq:cvar-cov}
3. 一个可测函数$f : V \to \mathbb{R}$在$V$上可积当且仅当$(f \circ \varphi) |\det D\varphi|$在$U$上可积，此时@eq:cvar-cov成立。
:::

::: proof
计划有四个步骤。测度$E \mapsto m(\varphi(E))$具有密度$g$。小立方体和@prop:cvar-cube-image产生$g \le |\det D\varphi|$。单调收敛将不等式推广到函数。对$\varphi^{-1}$的相同不等式得到等式。

*一个测度。* 对可测集$E \subseteq U$定义$\nu(E) = m(\varphi(E))$，其定义为@cor:cvar-c1-measurable。由于$\varphi$是一一对应的，$\nu$是一个测度。若$m(E) = 0$，则$\nu(E) = 0$，因此$\nu \ll m$。紧集$K \subseteq U$的像$\varphi(K)$是紧集，所以$\nu(K) < \infty$，且$U$是可数个紧集的并。因此$\nu$是σ-有限的，由@thm:radn-radon-nikodym可知存在一个可测集$g : U \to [0, \infty)$，使得对任意可测集$E \subseteq U$都有$\nu(E) = \int_E g \, dm$。

密度至多为 $|\det D\varphi|$。设 $K \subseteq U$ 为紧集。则 $g \mathbf{1}_K$ 在 $\mathbb{R}^n$ 上可积，因为 $\nu(K) < \infty$，且由 @thm:ldiff-lebesgue-differentiation，几乎每一个点都是它的勒贝格点。可数多个这样的集合 $K$ 的内部覆盖了 $U$，对于 $x$ 在 $K$ 内，以 $x$ 为中心的小立方体位于 $K$ 中。立方体 $Q(x, s)$ 位于球体 $B(x, \sqrt{n} s)$ 内，并填满这些球体的固定部分，因此当 $s \to 0$（@def:ldiff-shrink-nicely）增大时，它们良好地收缩至 $x$。所以由 @prop:ldiff-nicely 和 @prop:cvar-cube-image，对几乎每一个 $x \in U$ 和每一个 $\varepsilon > 0$，
$$ g(x) = \lim_{s \to 0} \frac{1}{s^n} \int_{Q(x, s)} g \, dm = \lim_{s \to 0} \frac{m(\varphi(Q(x, s)))}{s^n} \le |\det D\varphi(x)| + \varepsilon . $$
所以几乎处处$g \le |\det D\varphi|$，且
$$ m(\varphi(E)) \le \int_E |\det D\varphi| \, dm \qquad \text{for every measurable } E \subseteq U . $$ {#eq:cvar-half}

*函数。* 设$f \ge 0$在$V$上可测。集合$\{ f \circ \varphi > t \}$是$\varphi^{-1}(\{ f > t \})$，由@cor:cvar-c1-measurable可知其可测，对$\varphi^{-1}$成立。对于$f = \mathbf{1}_{\varphi(E)}$，有$f \circ \varphi = \mathbf{1}_E$，因此@eq:cvar-half说明$\int_V f \le \int_U (f \circ \varphi) |\det D\varphi|$。这在简单函数$f$上成立（由线性性质），在每一个可测函数$f \ge 0$上由单调收敛定理（@thm:mct-monotone）成立。

*等式。* 反射 $\psi = \varphi^{-1} : V \to U$ 本身也是一个 $C^1$ 微分同胚。根据链式法则 $D\varphi(\psi(y)) \, D\psi(y) = I$，因此 $|\det D\varphi(\psi(y))| \, |\det D\psi(y)| = 1$。将不等式应用于 $\psi$ 以及函数 $h = (f \circ \varphi) |\det D\varphi|$ 在 $U$ 上的情形：
$$ \int_U (f \circ \varphi) |\det D\varphi| \, dm \le \int_V (h \circ \psi) |\det D\psi| \, dm = \int_V f \, dm . $$
所以@eq:cvar-cov对$f \ge 0$成立，第一部分是情形$f = \mathbf{1}_{\varphi(E)}$。对于第三部分，将第二部分应用于$|f|$、$f^+$和$f^-$。
:::

对紧的 Jordan 可测集$D$上的连续函数$f$，两边都是 Riemann 积分。$D$上的 Riemann 积分是$f \mathbf{1}_D$在长方体上的积分。@thm:lint-riemann的证明对$\mathbb{R}^n$中的长方体同样适用，再结合@prop:omeas-jordan，它表明这些 Riemann 积分与 Lebesgue 积分一致。所以@thm:cvar-change-of-variables包含 N2 的@thm:change-of-variables。证明中的密度$g$就是 Radon-Nikodym 导数$\frac{d\nu}{dm}$，而证明表明$\frac{d\nu}{dm} = |\det D\varphi|$。

::: example ex:cvar-square-map
对于映射 $\varphi(x, y) = (x^2 - y^2, 2xy)$，我们有 $\det D\varphi(x, y) = 4(x^2 + y^2)$。它在 $\{ x > 0 \}$上是一对一的。因此对于 $Q = [0.5, 1.5] \times [0, 1]$，
$$ m(\varphi(Q)) = \int_{0.5}^{1.5} \int_0^1 4(x^2 + y^2) \, dy \, dx = 4 \Big( \frac{1.5^3 - 0.5^3}{3} + \frac13 \Big) = \frac{17}{3} . $$
:::

@alg:cvar-image-area通过计算细网格中位于$\varphi(Q)$内的点数来验证这个数值。

::: algorithm alg:cvar-image-area (通过数格子计算图像面积)
1. 给定$\varphi$，正方形$Q$，一个边长为$a$的盒子$W$，可容纳$\varphi(Q)$，以及$k \ge 1$
2. 将$W$切成边长为$h = a / k$的$k^2$个正方形，设$c$为其中心点落在$\varphi(Q)$内的个数。
3. 返回 $c h^2$，并与 $|\det D\varphi|$ 在 $Q$ 上的中点和进行比较
:::

当一个中心$(u, v)$在$\varphi(Q)$中时，其与$x > 0$的平方根在$Q$中。

```go file=examples/N6/jacobian/jacobian.go region=area
for i := range n {
    for j := range n {
        u := u0 + (float64(i)+0.5)*h
        v := v0 + (float64(j)+0.5)*h
        if InImage(u, v) {
            count++
        }
    }
}
```

::: check chk:cvar-theorem
1. 设$\varphi(x) = 2x$在$\mathbb{R}^n$上。求$\int f(2x) \, dx$关于$\int f$的表达式。
2. 在证明中，为什么是$\nu \ll m$？
3. $\varphi(x) = x^3$是否是$C^1$在$\mathbb{R}$上的微分同胚？
:::
