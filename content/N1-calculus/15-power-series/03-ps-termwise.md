---
title: 逐项求导与逐项积分
---

逐项求几何级数的导数：
$$ \frac{d}{dx} \bigl(1 + x + x^2 + x^3 + \cdots\bigr) \overset{?}{=} 1 + 2x + 3x^2 + \cdots . $$
左边是 $1/(1 - x)$ 的导数，由 @thm:derivative-rules 可知它是 $1/(1 - x)^2$。右边是 $\sum (n + 1) x^n$，当 $|x| < 1$ 时，由 @ex:ser-cauchy-geometric 可知其和为 $1/(1 - x)^2$。这条法则对一般的函数级数不成立（第14章），但对幂级数在收敛半径内成立。

我们称$\sum_{n=1}^\infty n c_n x^{n-1}$为$\sum_{n=0}^\infty c_n x^n$的导出级数；它是各项导数构成的级数。积分级数$\sum_{n=0}^\infty c_n x^{n+1}/(n + 1)$是各项在0处为零的反导数构成的级数。

::: lemma lem:ps-derived-radius (相同的半径)
幂级数、它的导级数和它的积分级数具有相同的收敛半径。
:::

::: proof
当 $x \ne 0$ 时，导出级数是 $\frac1x \sum n c_n x^n$，积分级数是 $x \sum c_n x^n/(n + 1)$。所以只需比较 $\sum c_n x^n$、$\sum n c_n x^n$ 和 $\sum c_n x^n/(n + 1)$ 的收敛半径。由 @thm:cauchy-hadamard 可知，我们比较
$$ \rho = \limsup \sqrt[n]{|c_n|} , \qquad \limsup \sqrt[n]{n} \sqrt[n]{|c_n|} , \qquad \limsup \frac{\sqrt[n]{|c_n|}}{\sqrt[n]{n + 1}} . $$
这里由 @prop:seq-nth-root-n 得 $\sqrt[n]{n} \to 1$，又由 @prop:seq-root-of-constant 得 $\sqrt[n]{n} \le \sqrt[n]{n + 1} \le \sqrt[n]{2} \sqrt[n]{n}$ 和 $\sqrt[n]{2} \to 1$，所以 $\sqrt[n]{n + 1} \to 1$。

还需证明：若 $u_n \ge 0$ 且 $v_n \to 1$，则 $\limsup u_n v_n = \limsup u_n = \rho$。设 $0 < \varepsilon < 1$。从某一项起，有 $(1 - \varepsilon) u_n \le u_n v_n \le (1 + \varepsilon) u_n$。因此当 $\rho < \infty$ 时，$(1 - \varepsilon)\rho \le \limsup u_n v_n \le (1 + \varepsilon)\rho$，而 $\varepsilon$ 任意。当 $\rho = \infty$ 时，左边的式子表明两者都等于 $\infty$。
:::

::: lean lem:ps-derived-radius
:::

::: theorem thm:power-series-differentiable (逐项求导)
设$f(x) = \sum_{n=0}^\infty c_n x^n$的收敛半径为$R > 0$。则$f$在$(-R, R)$上可导，且
$$ f'(x) = \sum_{n=1}^\infty n c_n x^{n-1} \qquad\text{for } |x| < R , $$ {#eq:ps-derivative}
其中导出级数具有相同的半径 $R$。
:::

::: proof
取 $x_0$ 满足 $|x_0| < R$，并取 $r$ 满足 $|x_0| < r < R$。部分和 $s_N(x) = \sum_{n=0}^N c_n x^n$ 的导数是导出级数的部分和 $s_N'$。由 @lem:ps-derived-radius 可知，该级数的半径为 $R$，所以由 @thm:ps-uniform 可知，$s_N'$ 在 $[-r, r]$ 上一致收敛到它的和 $g$。又 $s_N(0) = c_0$ 收敛。于是由 @thm:uniform-limit-derivative 可知，$f = \lim s_N$ 在 $[-r, r]$ 上可导，且 $f' = g$。由于 $x_0$ 在 $(-r, r)$ 内部，这就是 $f$ 在 $x_0$ 处的导数。
:::

导出级数仍是半径为$R$的幂级数，因此该定理对其再次适用。

::: corollary cor:ps-smooth (幂级数是光滑的)
设 $f(x) = \sum c_n x^n$ 的收敛半径为 $R > 0$。则 $f$ 在 $(-R, R)$ 上有各阶导数，所以对每个 $k$，它属于 $C^k$ 类（@def:class-ck），并且
$$ f^{(k)}(x) = \sum_{n=k}^\infty n(n - 1) \cdots (n - k + 1) \, c_n x^{n-k} . $$
特别地，$f^{(k)}(0) = k! \, c_k$，即
$$ c_k = \frac{f^{(k)}(0)}{k!} \qquad\text{for } k = 0, 1, 2, \dots $$ {#eq:ps-coefficient}
:::

::: proof
对 $k$ 归纳证明，用到 @thm:power-series-differentiable。每个 $f^{(k)}$ 都可导，因此连续。在 $x = 0$ 处，只有 $n = k$ 的项不为零，它等于 $k!\, c_k$。
:::

::: corollary cor:ps-uniqueness (系数的唯一性)
若级数 $\sum a_n x^n$ 和 $\sum b_n x^n$ 都收敛，且在区间 $(-\delta, \delta)$ 上（其中 $\delta > 0$）有相同的和，则对所有的 $n$，$a_n = b_n$。
:::

::: proof
公共和 $f$ 由 @eq:ps-coefficient 得 $a_n = f^{(n)}(0)/n! = b_n$。在 0 处的导数只用到 $f$ 在 0 附近的值。
:::

唯一性说的是，用不同方法为一个函数求幂级数，得到的系数都相同。逐项积分可由逐项求导推出。

::: proposition prop:ps-integrate (逐项积分)
设$f(x) = \sum c_n x^n$的半径为$R > 0$。对于$|x| < R$，
$$ \int_0^x f(t) \, dt = \sum_{n=0}^\infty \frac{c_n}{n + 1} x^{n+1} . $$
:::

::: proof
设 $F$ 为积分级数的和。由 @lem:ps-derived-radius 可知它的半径为 $R$，其导出级数为 $\sum c_n x^n$，所以由 @thm:power-series-differentiable，在 $(-R, R)$ 上 $F' = f$。函数 $f$ 连续，由 @thm:ftc-second 得 $\int_0^x f = F(x) - F(0) = F(x)$。
:::

@thm:uniform-limit-integral给出了另一种证明方法。对几何级数进行积分，得到两个新的级数。

::: example ex:ps-log-arctan (两个通过积分得到的级数)
1. 当 $|t| < 1$ 时，由 @prop:ser-geometric 得 $\frac{1}{1 + t} = \sum_{n=0}^\infty (-1)^n t^n$。在 @prop:ps-integrate 成立时，从 0 到 $x$ 积分，并平移下标：
$$ L(x) = \int_0^x \frac{dt}{1 + t} = \sum_{n=1}^\infty \frac{(-1)^{n+1}}{n} x^n = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots \qquad\text{for } |x| < 1 . $$ {#eq:ps-log-series}
第16章说明了$L(x) = \ln(1 + x)$。
2. 同样地，当 $|t| < 1$ 时，$\frac{1}{1 + t^2} = \sum (-1)^n t^{2n}$，积分得
$$ A(x) = \int_0^x \frac{dt}{1 + t^2} = \sum_{n=0}^\infty \frac{(-1)^n}{2n + 1} x^{2n+1} = x - \frac{x^3}{3} + \frac{x^5}{5} - \cdots \qquad\text{for } |x| < 1 . $$ {#eq:ps-arctan-series}
第16章说明了$A(x) = \arctan x$。
:::

@fig:ps-termwise 画出了几何级数的导出级数。

::: figure fig:ps-termwise {fig=n1-termwise-derivative width=1}
逐项求导几何级数。（a）$f(x) = 1/(1 - x)$及其部分和$s_4$与$s_8$。（b）$f'(x) = 1/(1 - x)^2$及其导数$s_4'$与$s_8'$，它们分别是求导后级数的部分和。两者都在$(-1, 1)$上收敛；在端点附近，导数收敛得更慢。
:::

级数@eq:ps-log-series在$x = -\frac12$处给出$\ln 2$的一个快速级数，因为$L(-\tfrac12) = \ln \tfrac12 = -\ln 2$。
$$ \ln 2 = \sum_{n=1}^\infty \frac{1}{n \, 2^n} = \frac12 + \frac18 + \frac{1}{24} + \cdots . $$

::: example ex:ps-ln2 (ln 2 的十个项)
$N$项之后的尾部是
$$ \sum_{n > N} \frac{1}{n \, 2^n} \le \frac{1}{N + 1} \sum_{n > N} \frac{1}{2^n} = \frac{1}{(N + 1) \, 2^N} . $$
对于$N = 10$，部分和是$0.693064856\dots$，误差界是$8.88 \times 10^{-5}$。由于$\ln 2 = 0.693147180\dots$，误差是$8.23 \times 10^{-5}$，接近误差界。二十项可使误差低于$4.6 \times 10^{-8}$。
:::

::: pitfall pit:ps-termwise-ends
在端点处，一个级数及其导出级数可能不同。级数$\sum x^n/n^2$在$[-1, 1]$处收敛，但其导出级数$\sum x^{n-1}/n$在$x = 1$处发散。积分可以增加端点：$\sum (-1)^n x^n$在$x = 1$处发散，但@eq:ps-log-series在那里收敛。此外请注意索引：导出级数从$n = 1$开始。
:::

::: check chk:ps-termwise
1. 对$\sum_{n=0}^\infty x^n$求二阶导数，以得到$2/(1 - x)^3$的幂级数。
2. 求 $f^{(5)}(0)$ 对 $f(x) = \sum_{n=0}^\infty (n + 1)^2 x^n$ 的导数。
3. 求$\int_0^x \frac{dt}{1 - t^2}$在$(-1, 1)$上的幂级数展开。
:::
