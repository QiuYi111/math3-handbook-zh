---
title: 由函数给出的泛函
---

赫尔德不等式把$L^q$中的每个函数对应为$L^p$上的一个有界泛函。本节计算这个泛函的范数，并找出使该泛函取到范数的单位向量。

设 $1 \le p \le \infty$ 和 $g \in L^q(\mu)$。对于 $f \in L^p(\mu)$，设
$$ \varphi_g(f) = \int f g \, d\mu . $$
由@thm:lsp-holder，乘积$f g$可积，且$|\varphi_g(f)| \le \lVert g \rVert_q \lVert f \rVert_p$。所以$\varphi_g$是$L^p(\mu)$上的有界泛函，满足$\lVert \varphi_g \rVert \le \lVert g \rVert_q$，且映射$g \mapsto \varphi_g$从$L^q$到$(L^p)^*$是线性的。对$\mathbb{N}$上的计数测度，它就是第3章的映射$b \mapsto \varphi_b$。

## 取范函数

::: definition def:refl-norming (取范函数)
设$1 < p < \infty$，并设$f \in L^p(\mu)$满足$f \ne 0$。$f$的取范函数为
$$ u_f = \frac{|f|^{p - 1} \operatorname{sgn} f}{\lVert f \rVert_p^{p - 1}} , $$
其中$\operatorname{sgn} f$在$f$为正、零、负的点上分别为$1$、$0$、$-1$。
:::

::: lean def:refl-norming
:::

因为$(p - 1) q = p$，有$|u_f|^q = |f|^p / \lVert f \rVert_p^p$和$f u_f = |f|^p / \lVert f \rVert_p^{p - 1}$。积分得
$$ \lVert u_f \rVert_q = 1 , \qquad \varphi_{u_f}(f) = \int f u_f \, d\mu = \lVert f \rVert_p . $$
所以$\varphi_{u_f}$是$f$在@thm:hahn-norming意义下的取范泛函，且这里有具体公式。当$p = 2$时，取范函数是单位向量$f / \lVert f \rVert_2$，如Riesz-Fréchet定理（@thm:hilb-riesz-frechet）所述。该定义也适用于$g \in L^q$，只需交换$p$与$q$，此时$u_g \in L^p$。

由@thm:lsp-holder中等号成立的情形，赫尔德不等式取等号当且仅当$f g \ge 0$、$|f|^p$与$|g|^q$成比例。$f$与$u_f$这一对同时满足这两个条件，因为$|u_f|^q = |f|^p / \lVert f \rVert_p^p$。@fig:refl-holder-equality展示了这样一对，以及一对不成比例的。

::: figure fig:refl-holder-equality {fig=n7-refl-holder-equality width=0.9}
设函数$f(t) = 2 - 3t$属于$L^3[0, 1]$，以及两个函数$g$，满足$f g \ge 0$。左：$g = u_f$。曲线$|f|^3$与$|g|^{3/2}$成比例，且$\int_0^1 f g = \lVert f \rVert_3 \lVert g \rVert_{3/2}$。右：$g = f$。曲线不成比例，且$\int_0^1 f g < \lVert f \rVert_3 \lVert g \rVert_{3/2}$。
:::

## $\varphi_g$的范数

::: proposition prop:refl-holder-norm (由函数给出的泛函的范数)
设 $1 \le p \le \infty$ 和 $g \in L^q(\mu)$。对于 $p = 1$，设 $\mu$ 为 $\sigma$-有限。则 $\lVert \varphi_g \rVert = \lVert g \rVert_q$。对于 $1 < p < \infty$ 和 $g \ne 0$，范数在 $L^p$ 的单位球上恰好于 $f = u_g$ 处取得。
:::

::: proof
霍尔德不等式给出 $\lVert \varphi_g \rVert \le \lVert g \rVert_q$，我们可以令 $g \ne 0$。

设 $1 < p < \infty$。则 $\lVert u_g \rVert_p = 1$ 且 $\varphi_g(u_g) = \lVert g \rVert_q$。反之，设 $\lVert f \rVert_p = 1$ 且 $\int f g \, d\mu = \lVert g \rVert_q$。则 $\int f g \le \int |f g| \le \lVert f \rVert_p \lVert g \rVert_q$ 的两步均为等式。第一步给出 $f g \ge 0$ 几乎处处成立。第二步由 @thm:lsp-holder 中等式成立的情形得 $|f|^p = |g|^q / \lVert g \rVert_q^q$ 几乎处处成立。因此 $|f| = |u_g|$，且 $f$ 与 $g$ 同号。故 $f = u_g$。

设$p = \infty$和$q = 1$。则$f = \operatorname{sgn} g$具有$\lVert f \rVert_\infty \le 1$和$\varphi_g(f) = \int |g| \, d\mu = \lVert g \rVert_1$。

设 $p = 1$、$q = \infty$ 和 $0 < c < \lVert g \rVert_\infty$。集合 $A = \{ |g| > c \}$ 满足 $\mu(A) > 0$。由于 $\mu$ 是 $\sigma$-有限的，$A$ 有一个子集 $B$ 满足 $0 < \mu(B) < \infty$。设 $f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$。则 $\lVert f \rVert_1 = 1$ 且 $\varphi_g(f) = \mu(B)^{-1} \int_B |g| \, d\mu \ge c$。因此对每个 $c < \lVert g \rVert_\infty$ 都有 $\lVert \varphi_g \rVert \ge c$。
:::

::: lean prop:refl-holder-norm
:::

所以$g \mapsto \varphi_g$保持范数，且是单射。对于$p = 1$，需要关于$\mu$的假设，且范数不一定能取到（@exr:refl-l1-not-attained）。

::: example ex:refl-infinite-atom (无穷测度的点)
设 $\Omega = \{ a \}$ 与 $\mu(\{ a \}) = \infty$。函数 $f$ 若满足 $\int |f| \, d\mu < \infty$，必有 $f(a) = 0$，因此 $L^1(\mu) = \{ 0 \}$。每个常数都属于 $L^\infty(\mu)$，所以 $L^\infty(\mu)$ 就是直线 $\mathbb{R}$。每个 $\varphi_g$ 是 $L^1(\mu)$ 上的泛函 $0$，且对 $g \ne 0$ 有 $\lVert \varphi_g \rVert = 0 < \lVert g \rVert_\infty$。
:::

## 本章安排

映射 $g \mapsto \varphi_g$ 是 $L^q$ 到 $(L^p)^*$ 的等距映射；当$p = 1$成立且$\mu$是 $\sigma$-有限的时成立。问题是它是否为满射。第6.2节证明，对$1 < p < \infty$和任一测度，它是满射；第6.3节对$p = 1$和一个 $\sigma$-有限测度证明了同样的结论。对$p = \infty$，它不是满射。第6.4节接着定义自反空间，第6.5至6.7节研究这些空间。

对于 $[0, 1]$ 上的阶梯函数，其极值函数仍是阶梯函数，程序可以计算它。设 $f$ 在 $m$ 个长度为 $1 / m$ 的区间中的第 $i$ 个上取值 $f_i$。

::: algorithm alg:refl-norming (阶梯函数的极值函数)
1. 给定 $1 < p < \infty$ 以及阶梯函数 $f$ 的值 $f_1, \dots, f_m$，且不全为 $0$
2. 令 $N = \big( \frac1m \sum_i |f_i|^p \big)^{1/p}$，范数 $\lVert f \rVert_p$
3. 对每个 $i$，令 $g_i = (|f_i| / N)^{p - 1} \operatorname{sgn} f_i$，即在第 $i$ 个区间上 $u_f$ 的值
4. 返回 $g_1, \dots, g_m$ 和配对值 $\frac1m \sum_i f_i g_i$
:::

```go file=examples/N7/lpdual/lpdual.go region=norming
m := float64(len(f))
n := 0.0
for _, v := range f {
    n += math.Pow(math.Abs(v), p)
}
n = math.Pow(n/m, 1/p)
g := make([]float64, len(f))
pair := 0.0
for i, v := range f {
    g[i] = math.Copysign(math.Pow(math.Abs(v)/n, p-1), v)
    pair += v * g[i] / m
}
return g, pair
```

配对值等于 $N$（在舍入误差范围内），从而验证恒等式 $\int f u_f = \lVert f \rVert_p$。对于 $1 - 2t$ 在 $1000$ 个区间中点处的取值以及 $p = 3$，程序给出 $N \approx 0.62996$，接近 $4^{-1/3}$。

::: check chk:refl-examples
1. 求 $\mathbf{1}_{[0, 1/2]}$ 在 $L^p[0, 1]$ 中的极值函数，其中 $1 < p < \infty$。
2. 设 $g(t) = t^2$ 在 $[0, 1]$ 上。求 $\varphi_g$ 在 $L^4[0, 1]$ 上的范数，并找出该范数取得的单位向量。
3. 在 @ex:refl-infinite-atom 中，对 $1 < p < \infty$，$L^p(\mu)$ 是什么？这与 @prop:refl-holder-norm 矛盾吗？
:::
