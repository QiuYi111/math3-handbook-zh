---
title: 极限、积分与导数
---

N1 证明了连续函数的积分在一致极限下仍保持（@thm:uniform-limit-integral），也证明了当导数一致收敛时，导数也能取极限（@thm:uniform-limit-derivative）。本节用赋范空间的语言重新表述这两个事实，并把第一个推广到黎曼可积函数。本节还证明了每个紧度量空间上的 Dini 定理。

## 积分

可积函数的一致极限可积，并且积分关于 sup 范数是连续的。

::: proposition prop:nsp-integral-limit (一致极限的积分)
设$f_n$在$[a, b]$上黎曼可积，且$f_n \to f$在$[a, b]$上一致成立。则$f$黎曼可积，并且
$$ \left| \int_a^b f_n - \int_a^b f \right| \le (b - a) \, \lVert f_n - f \rVert_\infty . $$
:::

::: proof
设$\delta_n = \lVert f_n - f \rVert_\infty$。函数$f$有界，因为$|f| \le |f_n| + \delta_n$。设$P$是$[a, b]$的一个划分。在$P$的每个区间上，$f$的上确界至多是$f_n$的上确界加上$\delta_n$，而$f$的下确界至少是$f_n$的下确界减去$\delta_n$。这些区间的长度之和为$b - a$，所以
$$ U(f, P) - L(f, P) \le U(f_n, P) - L(f_n, P) + 2 (b - a) \delta_n . $$
设$\varepsilon > 0$。选取$n$，使得$2(b - a)\delta_n < \varepsilon/2$，然后利用@thm:riemann-criterion选取$P$，使得$U(f_n, P) - L(f_n, P) < \varepsilon/2$。于是$U(f, P) - L(f, P) < \varepsilon$，且由@thm:riemann-criterion可知$f$可积。差$f_n - f$可积且取值在$[-\delta_n, \delta_n]$中，所以由@thm:integral-properties可知它的积分在$[-(b - a)\delta_n, (b - a)\delta_n]$中。
:::

因此，黎曼可积函数构成 Banach 空间$B([a, b])$的闭子空间$R[a, b]$，并且$R[a, b]$在 sup 范数下是 Banach 空间。积分$I(f) = \int_a^b f$是它上的线性映射，满足$|I(f)| \le (b - a) \lVert f \rVert_\infty$。由@prop:nsp-norm-metric可知$|I(f) - I(g)| \le (b - a) \lVert f - g \rVert_\infty$，所以$I$是 Lipschitz 映射。@sec:nsp-operators研究了具有这种界的线性映射。

对于逐点极限，所有这些结论都失效了。设$f_n(x) = n^2 x (1 - x)^n$在$[0, 1]$上。在每个$x$处，函数值趋近于$0$，但
$$ \int_0^1 f_n = \frac{n^2}{(n + 1)(n + 2)} \to 1 . $$
图像在$0$附近形成凸起。峰值在$x = 1/(n + 1)$，高度为$n \big( n/(n + 1) \big)^{n+1}$，其增长量级为$n/e$。因此$\lVert f_n \rVert_\infty \to \infty$，收敛不是一致的。

## 导数

$f_n$的一致收敛并不说明导数的情况。函数$\sin(nx)/n$一致趋于$0$，而它们的导数$\cos(nx)$在大多数点不收敛。sup 范数看不出导数，而$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$作为@ex:nsp-normed-spaces的范数可以看出。

::: proposition prop:nsp-derivative-limit (空间$C^1[a, b]$是完备的)
空间$C^1[a, b]$配备范数$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$是 Banach 空间。若用 sup 范数代替这个范数，它就不完备。
:::

::: proof
设$(f_n)$是$\lVert \cdot \rVert_{C^1}$下的柯西序列。$\lVert f_n - f_m \rVert_\infty$和$\lVert f_n' - f_m' \rVert_\infty$都不超过$\lVert f_n - f_m \rVert_{C^1}$。因此$(f_n)$和$(f_n')$是 Banach 空间$C[a, b]$中的柯西序列，分别有极限$f$和$g$。由@thm:uniform-limit-derivative可知，$f$可微，且$f' = g$，又$g$连续。所以$f \in C^1[a, b]$，并且
$$ \lVert f_n - f \rVert_{C^1} = \lVert f_n - f \rVert_\infty + \lVert f_n' - g \rVert_\infty \to 0 . $$
对于第二个命题，设 $f_n(x) = \sqrt{x^2 + 1/n}$ 在 $[-1, 1]$ 上。每个 $f_n$ 都位于 $C^1[-1, 1]$ 中，且
$$ 0 \le f_n(x) - |x| = \frac{1/n}{\sqrt{x^2 + 1/n} + |x|} \le \frac{1}{\sqrt n} . $$
所以将$f_n \to |x|$代入$C[-1, 1]$，且$(f_n)$在上确界范数下是柯西序列。其极限在$0$处不可导。若$(f_n)$在$C^1[-1, 1]$中关于上确界范数收敛至$h$，则$h = |x|$，矛盾。
:::

## 迪尼定理

连续函数组成的单调序列若极限连续，则在紧集上一致收敛。N1 用波尔查诺-魏尔斯特拉斯定理（@prop:fs-dini）在$[a, b]$上证明了这一点。用开覆盖，该证明对每个紧致度量空间都成立，而且更简短。

::: proposition prop:nsp-dini (迪尼定理)
设$K$为紧致度量空间，$f_n, f \colon K \to \mathbb{R}$为连续函数。若对所有$n$和$x$都有$f_n(x) \le f_{n+1}(x)$，且$f_n \to f$，则$f_n \to f$在$K$上一致成立。当对所有$n$和$x$都有$f_n(x) \ge f_{n+1}(x)$时，结论同样成立。
:::

::: proof
设 $g_n = f - f_n$。每个 $g_n$连续，$g_n \ge g_{n+1} \ge 0$，且对每个 $x$满足 $g_n(x) \to 0$。设 $\varepsilon > 0$，并设 $U_n = \{ x \in K : g_n(x) < \varepsilon \}$。每个 $U_n$是开集，因为它是连续映射的开集的原像。由于 $g_{n+1} \le g_n$，故有 $U_n \subseteq U_{n+1}$。每个 $x$都包含于某个 $U_n$中，因为 $g_n(x) \to 0$。因此，集合族 $U_n$构成 $K$的一个开覆盖，其中有限多个覆盖 $K$。这些集合是递增的，因此最大的那个，即 $U_N$，就是整个 $K$。对任意 $n \ge N$及所有 $x$，有 $0 \le g_n(x) \le g_N(x) < \varepsilon$。对递减的 $f_n$，将其应用于 $-f_n$。
:::

::: lean prop:nsp-dini
:::

这个证明需要全部四个假设。在$[0, 1)$上（它不紧致），函数$x^n$单调递减趋于连续极限$0$，但收敛不一致。在$[0, 1]$上，它们单调递减趋于一个不连续的极限。@exr:nsp-dini-fails要求给出没有单调性条件的例子。

::: example ex:nsp-dini-exp (一个递增序列)
设$f_n(x) = (1 + x/n)^n$定义在$[0, 1]$上。N1 表明，在每个$x$处都有$f_n(x) \to e^x$。该序列在$n$中递增，由算术平均与几何平均之间的不等式应用于$n + 1$个数$1, 1 + x/n, \dots, 1 + x/n$而得：
$$ \Big( 1 + \frac{x}{n} \Big)^n \le \Big( \frac{1 + n(1 + x/n)}{n + 1} \Big)^{n+1} = \Big( 1 + \frac{x}{n + 1} \Big)^{n+1} . $$
由迪尼定理，$f_n \to e^x$在$[0, 1]$上一致成立。@fig:nsp-dini表明$f_1$、$f_2$、$f_4$和$f_8$。误差$e^x - f_n(x)$随$x$增大而增大，其最大值$e - (1 + 1/n)^n$对于这些$n$约为$0.718$、$0.468$、$0.277$和$0.152$。
:::

::: figure fig:nsp-dini {fig=n3-nsp-dini width=0.6}
函数$(1 + x/n)^n$（$n = 1, 2, 4, 8$）在$[0, 1]$上递增趋于$e^x$，即那条粗曲线。它们都连续，所以由迪尼定理得一致收敛。最大的间隙在$x = 1$处。
:::

## 经过认证的上确界范数

要在计算机上验证一个一致估计，必须对给定的$f$在$[a, b]$上给$\lVert f \rVert_\infty$定界，例如$f = f_n - f$。有限多个点处$f$的值给出下界，但不给出上界，因为$f$可能在两点之间有一个又高又窄的峰。函数$f$的利普希茨常数$L$可以排除这样的峰。设$x < y$是网格上相邻的两点，满足$|f(x)| = u$和$|f(y)| = v$。它们之间的每个$t$都满足$|f(t)| \le u + L(t - x)$和$|f(t)| \le v + L(y - t)$。两个界取平均得
$$ |f(t)| \le \frac{u + v + L(y - x)}{2} \qquad (x \le t \le y) . $$

::: algorithm alg:nsp-certified-sup (上确界范数的认证界)
1. 给定$f$在$[a, b]$上，利普希茨常数为$L$，单元数$n \ge 1$
2. 设$h = (b - a)/n$，并设$x_i = a + ih$（$i = 0, \dots, n$）
3. 设 $m = \max_i |f(x_i)|$
4. 设 $M = \max_{i < n} \big( |f(x_i)| + |f(x_{i+1})| + Lh \big)/2$
5. 返回 $m$ 和 $M$，以及 $m \le \lVert f \rVert_\infty \le M$
:::

在每个单元上，第4步的界比两个值中较大的一个至多多出$Lh/2$，所以$M - m \le Lh/2$。该 Go 程序对网格遍历一次。

```go file=examples/N3/supnorm/supnorm.go region=grid
for i := 1; i <= n; i++ {
    x := a + float64(i)*h
    if i == n {
        x = b
    }
    v := math.Abs(f(x))
    r.Evals++
    if v > r.Lower {
        r.Lower, r.Arg = v, x
    }
    if c := (prev + v + lip*h) / 2; c > r.Upper {
        r.Upper = c
    }
    prev = v
}
```

间隔$\tau$需要大约$L(b - a)/(2\tau)$个值。这个程序包还有自适应版本：只有当某个单元的界比目前找到的最佳值大出超过$\tau$时，才把该单元一分为二。对$[0, 1]$上的$x^{20}(1 - x)$，取$L = 41$和$\tau = 10^{-6}$，网格需要$2.05 \times 10^7$个值，自适应版本使用$54441$。测试还求出了@ex:nsp-cosine-series的部分和$s_n$到其极限的距离，并确认它等于 M 判别法的余项$t_n$。

::: check chk:nsp-limits
1. 设 $f_n(x) = x^n/n$在$[0, 1]$上。$f_n$在$C[0, 1]$中收敛吗？在带范数$\lVert \cdot \rVert_{C^1}$的$C^1[0, 1]$中收敛吗？
2. 设$f_n(x) = n x^n (1 - x)$在$[0, 1]$上。求逐点极限和$\lVert f_n \rVert_\infty$。收敛是一致收敛吗？积分是否收敛到极限函数的积分？
3. 对$[0, 1]$上的$f(x) = x(1 - x)$，取$L = 1$和$n = 2$，手工运行@alg:nsp-certified-sup。
:::
