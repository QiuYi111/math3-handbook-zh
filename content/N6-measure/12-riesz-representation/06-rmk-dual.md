---
title: 「$C_0(X)$的对偶与弱收敛」
---

连续函数$f : X \to \mathbb{R}$称为在无穷远处消失，如果对每个$\varepsilon > 0$，集合$\{|f| \ge \varepsilon\}$都是紧的。这些函数构成空间$C_0(X)$，范数为一致范数$\lVert f \rVert_X$。在$\mathbb{R}$上，$e^{-x^2}$属于$C_0(\mathbb{R})$但不属于$C_c(\mathbb{R})$，常数$1$两者都不属于。$C_0(X)$中函数的一致极限属于$C_0(X)$：若$\lVert f - g \rVert_X < \varepsilon/2$，则$\{|f| \ge \varepsilon\}$是紧集$\{|g| \ge \varepsilon/2\}$的闭子集。

$C_c(X)$在$C_0(X)$中稠密。设$f \in C_0(X)$且$\varepsilon > 0$，取$\varphi$，使$\{|f| \ge \varepsilon\} \prec \varphi$。则$\varphi f \in C_c(X)$，且$|f - \varphi f| = (1 - \varphi) |f| < \varepsilon$在每一点成立。

在$C_0(X)$上的有界线性泛函是满足$\Lambda$的线性映射，且对某些$M$有$|\Lambda f| \le M \lVert f \rVert_X$。这样的$M$中最小的一个称为其范数$\lVert \Lambda \rVert$。对有符号测度$\nu$在$\mathcal{B}(X)$（@def:radn-signed）上，若其乔丹分解为$\nu = \nu^+ - \nu^-$，则定义$\int f \, d\nu = \int f \, d\nu^+ - \int f \, d\nu^-$。我们称$\nu$为有符号的雷东测度，当且仅当它的总变差$|\nu| = \nu^+ + \nu^-$是雷东测度。

::: theorem thm:rmk-dual ($C_0(X)$的对偶)
对于定义在 $X$ 上的有符号 Radon 测度 $\nu$，映射 $\Lambda_\nu f = \int f \, d\nu$ 是 $C_0(X)$ 上的有界线性泛函，且满足 $\lVert \Lambda_\nu \rVert = |\nu|(X)$。每一个定义在 $C_0(X)$ 上的有界线性泛函都恰好对应唯一的有符号 Radon 测度 $\nu$，即该泛函是 $\Lambda_\nu$。
:::

我们先对正泛函证明该定理，即对$f \ge 0$满足$\Lambda f \ge 0$的泛函。$C_0(X)$上的正泛函是有界的，其测度为有限拉东测度$\mu$，且满足$\lVert \Lambda \rVert = \mu(X)$。

::: proof
设$\Lambda$在$C_0(X)$上为正。假设$\Lambda f$在满足$\lVert f \rVert_X \le 1$的函数$f \ge 0$上无界，则存在这样的$f_n$，使$\Lambda f_n \ge 4^n$。级数$g = \sum_n 2^{-n} f_n$一致收敛，所以$g \in C_0(X)$，而$g \ge 2^{-n} f_n$给出$\Lambda g \ge 2^n$对每个$n$都成立，这是错误的。所以对这些$f$，$\Lambda f \le M$，并且对所有$f$，$|\Lambda f| \le \Lambda f^+ + \Lambda f^- \le 2M \lVert f \rVert_X$。

在$C_c(X)$上，该泛函为正，所以@thm:rmk-riesz给出拉东测度$\mu$，使$\Lambda f = \int f \, d\mu$对$f \in C_c(X)$成立。于是$\mu(X) = \sup \{\Lambda f : f \prec X\} \le \lVert \Lambda \rVert$。所以$\mu$有限，且$|\int f \, d\mu| \le \mu(X) \lVert f \rVert_X$对$f \in C_0(X)$成立。两个有界泛函$\Lambda$和$f \mapsto \int f \, d\mu$在稠密集$C_c(X)$上一致，所以它们在$C_0(X)$上一致，从而$\lVert \Lambda \rVert \le \mu(X)$。另一个这样的测度将在$C_c(X)$上表示$\Lambda$，所以由@thm:rmk-riesz可知它等于$\mu$。
:::

一般的$\Lambda$可分解为$\Lambda = \Lambda^+ - \Lambda^-$，其中$\Lambda^\pm$为正【@folland1999, 引理7.16】。对$f \ge 0$，令$\Lambda^+ f = \sup \{\Lambda g : 0 \le g \le f\}$；一般情形令$\Lambda^+ f = \Lambda^+ f^+ - \Lambda^+ f^-$，并令$\Lambda^- = \Lambda^+ - \Lambda$。$\Lambda^\pm$的测度$\mu^\pm$给出$\nu = \mu^+ - \mu^-$。事实上，$\nu \mapsto \Lambda_\nu$是有界线性泛函空间$C_0(X)$上的等距同构，所以$\nu$唯一【@folland1999, 定理7.17】。

## 弱收敛

该定理把有限拉东测度与正泛函对应起来。因此，当连续函数在测度下的积分接近时，可以称这些测度接近。

::: definition def:rmk-weak-convergence (弱收敛)
设$\mu$和$\mu_1, \mu_2, \dots$是$X$上的有限拉东测度。若对每个有界连续函数$f : X \to \mathbb{R}$都有$\int f \, d\mu_n \to \int f \, d\mu$，则称序列$\mu_n$**弱收敛**到$\mu$。
:::

若只用$f \in C_c(X)$检验，这种收敛称为淡收敛。淡收敛允许质量逃逸到无穷：$\delta_n$在$\mathbb{R}$上淡收敛到$0$，但不弱收敛（@exr:rmk-dirac-limit）。黎曼和正是对有限个原子测度的积分。

::: proposition prop:rmk-riemann-sums (黎曼和作为测度)
设$\mu_n = \frac1n (\delta_{1/n} + \delta_{2/n} + \dots + \delta_{n/n})$在$[0, 1]$上。若$|f(x) - f(y)| \le L |x - y|$在$[0, 1]$上，则
$$ \Big| \int f \, d\mu_n - \int_0^1 f \, dx \Big| \le \frac{L}{2n} . $$
测度$\mu_n$弱收敛到$[0, 1]$上的勒贝格测度。
:::

::: proof
差值是 $\sum_{k=1}^{n} \int_{(k-1)/n}^{k/n} (f(k/n) - f(x)) \, dx$。每一项的绝对值最多为 $\int_{(k-1)/n}^{k/n} L (k/n - x) \, dx = L/(2n^2)$，共有 $n$ 项。现在设 $f$ 连续且 $\varepsilon > 0$。它是一致连续的，因此函数 $g$ 在点 $j/N$ 处与 $f$ 相等，并在这些点之间线性连接，当 $N$ 足够大时具有 $\lVert f - g \rVert_X < \varepsilon$。它满足利普希茨条件，存在某个常数 $L$，使得 $f$ 的差值小于 $2 \varepsilon + L/(2n)$。
:::

::: algorithm alg:rmk-weak (对黎曼和测度的积分)
1. 给定函数$f$在$[0, 1]$上且$n \ge 1$
2. 设 $s = 0$
3. 对于$k = 1, \dots, n$
4. | 将$f(k/n)$加到$s$
5. 返回 $s/n$
:::

```go file=examples/N6/riesz/riesz.go region=weak
s := 0.0
for k := 1; k <= n; k++ {
    s += f(float64(k) / float64(n))
}
return s / float64(n)
```

@fig:rmk-weak展示了测量值及误差。对于$f(x) = x^2$，结合$L = 2$，误差为$\frac1{2n} + \frac1{6n^2}$，约为上限的一半。对于$f(x) = \sin \pi x$，它接近$\pi/(6n^2)$，因为$f(0) = f(1)$使总和等于梯形法则。

::: figure fig:rmk-weak {fig=n6-rmk-weak width=0.95}
左图：@prop:rmk-riemann-sums在点$k/n$处的三个量$\mu_4$、$\mu_8$和$\mu_{16}$，作为茎线。右图：在对数坐标轴上，$n = 4, 8, \dots, 1024$的误差$|\int f \, d\mu_n - \int_0^1 f \, dx|$，对应$x^2$和$\sin \pi x$，虚线为$\frac1{2n}$和$\pi/(6n^2)$。
:::

弱收敛并不保证在每一个博雷尔集上收敛。每个$\mu_n$都集中在有理点上，因此对每一个$n$有$\mu_n(\mathbb{Q} \cap [0, 1]) = 1$，而极限则赋予该集合测度$0$。

::: check chk:rmk-dual
1. $f(x) = 1/(1 + x^2)$是否在$C_0(\mathbb{R})$中？是否在$\sin x$中？
2. 设$\Lambda f = 2 f(0)$在$C_0(\mathbb{R})$上。求其测度及$\lVert \Lambda \rVert$。
3. 求$\frac12 (\delta_{-1/n} + \delta_{1/n})$在$\mathbb{R}$上的弱极限。
:::
