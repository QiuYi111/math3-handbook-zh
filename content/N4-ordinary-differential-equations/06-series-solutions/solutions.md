---
title: 答案与解法
---

## 自我检测

::: answer chk:frob-ordinary
1. 除以$t(1 - t)$后，系数为$\frac{1 - 2t}{t(1 - t)}$和$\frac{1}{t(1 - t)}$。它们在$0$和$1$处不解析，这些是奇点。
2. 这里$p = t$，$q = 1$，所以@eq:frob-recurrence中的和只含$k a_k$和$a_k$两项，并且$a_{k+2} = -\frac{a_k}{k + 2}$。因此$a_2 = -\frac{a_0}{2}$，$a_3 = -\frac{a_1}{3}$和$a_4 = \frac{a_0}{8}$。由$a_0 = 1$和$a_1 = 0$，这些是$1, -\frac12, \frac18$的系数，即$e^{-t^2/2} = 1 - \frac{t^2}{2} + \frac{t^4}{8} - \cdots$，它是一个解。
3. 系数$\frac{1}{4 - t^2} = \frac14 \sum_m (t^2/4)^m$的收敛半径为$2$，因此解至少对$|t| < 2$收敛。
:::

::: answer chk:frob-legendre
1. 取$n = 3$，得$a_3 = \frac{(1 - 3)(1 + 4)}{3 \cdot 2} a_1 = -\frac53$，且$a_5 = 0$。所以$y = t - \frac53 t^3$，其中$y(1) = -\frac23$，并且$P_3 = -\frac32 y = \frac12 (5t^3 - 3t)$。
2. $\int_{-1}^1 t \cdot \frac12 (5t^3 - 3t) \, dt = \frac12 \big( 5 \cdot \frac25 - 3 \cdot \frac23 \big) = 0$.
3. $P_2 = \frac32 t^2 - \frac12$给出$t^2 = \frac13 P_0 + \frac23 P_2$。
:::

::: answer chk:frob-hermite-airy
1. 取$\mu = 4$，得$a_2 = \frac{2(0 - 4)}{2} a_0 = -4 a_0$和$a_4 = \frac{2(2 - 4)}{12} a_2 = \frac43 a_0$，且$a_6 = 0$。该多项式为$a_0 (1 - 4t^2 + \frac43 t^4)$。首项系数$16$需要$a_0 = 12$，由此得$H_4 = 16 t^4 - 48 t^2 + 12$。
2. 由$u' = -t u$得$u'' = (t^2 - 1) u$，所以$-u'' + t^2 u = u$。能量为$1$，对应情形$n = 0$，即$\mu = 0$。
3. $\cos(\zeta - \frac{\pi}{4})$的第一个零点在$\zeta = \frac{3\pi}{4}$处，即$\frac23 t^{3/2} = \frac{3\pi}{4}$和$t = (\frac{9\pi}{8})^{2/3} = 2.3203$。这比$2.33811$低$0.8$%。
:::

::: answer chk:frob-regular-singular
1. 对于$t^3 y'' + y = 0$，唯一的奇点是$0$，且$t^2 q(t) = \frac1t$在该点不解析，因此$0$是不规则奇点。对于第二个方程，$p = \frac{1}{t(1 - t)}$和$q = -\frac{1}{t^2 (1 - t)}$，奇点为$0$和$1$。两者都是规则奇点：$t p = \frac{1}{1 - t}$和$t^2 q = -\frac{1}{1 - t}$在$0$处解析，$(t - 1) p = -\frac1t$和$(t - 1)^2 q = \frac{t - 1}{t^2}$在$1$处解析。
2. 这里$p_0 = 3$，$q_0 = 1$，所以$F(r) = r(r - 1) + 3r + 1 = (r + 1)^2$。指数$-1$是二重根。
3. 在普通点处，@eq:frob-second-order乘$t^2$得$t^2 y'' + t \, (t p(t)) \, y' + t^2 q(t) \, y = 0$。系数$t p(t)$和$t^2 q(t)$在$0$处为零，所以$p_0 = q_0 = 0$，解得$F(r) = r(r - 1)$，其根为$0$和$1$。
:::

::: answer chk:frob-method
1. 除以$2$后，方程有$p = \frac12$和$q = -\frac12 - \frac{t}{2}$。所以$F(r) = r^2 - \frac r2 - \frac12 = (r - 1)(r + \frac12)$，且@eq:frob-frobenius-recurrence给出$a_k = \frac{a_{k-1}}{2F(r + k)}$，其中$2F(r) = (r - 1)(2r + 1)$。对于$r = 1$，$2F(1 + k) = k(2k + 3)$，且$y_1 = t \big( 1 + \frac{t}{5} + \frac{t^2}{70} + \cdots \big)$。对于$r = -\frac12$，$2F(k - \frac12) = k(2k - 3)$，且$y_2 = t^{-1/2} \big( 1 - t - \frac{t^2}{2} - \cdots \big)$。两根之差$\frac32$不是整数，所以没有对数项。
2. $F(r) = r^2 - 1$，根为$1$和$-1$。所以$N = 2$，第二种情况。
3. 证明需要$|F(r_2 + k)| \ge \delta k^2$，其中$\delta > 0$，对所有$k \ge 1$成立。对于$d = r_1 - r_2 = N$，因子$F(r_2 + k) = k(k - N)$在$k = N$处为$0$，所以不存在这样的$\delta$，一般也不能由递推关系求出$a_N$。
:::

::: answer chk:frob-bessel
1. $J_2(x) = \frac{x^2}{8} - \frac{x^4}{96} + \frac{x^6}{3072} - \cdots$。于是$J_0 + J_2 = 1 - \frac{x^2}{4} + \frac{x^2}{8} + O(x^4) = 1 - \frac{x^2}{8} + O(x^4)$，并且$\frac2x J_1 = 1 - \frac{x^2}{8} + O(x^4)$。
2. @eq:frob-bessel-derivative与$\nu = 1$之间的第一个关系是$(x J_1)' = x J_0$。
3. $J_{1/2}$在$\sin x = 0$处消失，于$x = k\pi$处，以及在$J_{-1/2}$处的$\cos x = 0$，于$x = (k - \frac12)\pi$处，对于$k \ge 1$而言。在顺序$\frac{\pi}{2} < \pi < \frac{3\pi}{2} < 2\pi < \cdots$中，它们交替出现。
:::

::: answer chk:frob-bessel-zeros
1. 对于$\nu = 1$，@eq:frob-bessel-normal的系数为$1 - \frac{3}{4x^2} < 1$，所以由@sec:frob-bessel-zeros的论证，相邻零点至少相隔$\pi$。表中给出的距离$3.18388$、$3.15788$和$3.15022$都大于$\pi = 3.14159$。
2. $J_0(100) \approx \sqrt{\frac{2}{100\pi}} \cos(100 - \frac{\pi}{4}) = 0.0201$；真值是 $0.0200$。近似值为 $j_{1,10} \approx 10.25 \pi = 32.201$；真值是 $32.190$。
3. 频率与$j_{n,k}$成正比。模式$(1, 1)$的频率为$100 \cdot \frac{3.83171}{2.40483} = 159.3$赫兹，模式$(0, 2)$的频率为$100 \cdot \frac{5.52008}{2.40483} = 229.5$赫兹。
:::

## 练习题

::: solution exr:frob-airy-recurrence
1. 递推式为$a_{k+3} = \frac{a_k}{(k + 2)(k + 3)}$，且$a_2 = 0$。所以下标模$3$余$2$的系数为$0$。对于$y_1$，$a_1 = 0$，从$a_0 = 1$起每一步乘以$\frac{1}{(3m - 1)(3m)}$，共$k = 3m - 3$。对于$y_2$，$a_0 = 0$，从$a_1 = 1$起每一步乘以$\frac{1}{(3m)(3m + 1)}$，共$k = 3m - 2$。
2. 相邻非零项的比值为$\frac{|t|^3}{(3m - 1)(3m)}$或$\frac{|t|^3}{(3m)(3m + 1)}$，对每个$t$而言，它趋近于$0$。
3. 部分和为$y_1 \approx 1 + \frac16 + \frac{1}{180} = 1.172222$和$y_2 \approx 1 + \frac{1}{12} = 1.083333$。取$c_1 = 0.355028$和$c_2 = 0.258819$，和为$0.135784$，比$\mathrm{Ai}(1)$大$4.9 \cdot 10^{-4}$。第一个被省略的项分别为$c_1/12960$和$c_2/504$。
:::

::: solution exr:frob-rodrigues-small
1. $\frac{1}{8} \frac{d^2}{dt^2} (t^4 - 2t^2 + 1) = \frac18 (12 t^2 - 4) = \frac12 (3t^2 - 1)$。并且 $\frac{1}{48} \frac{d^3}{dt^3} (t^6 - 3t^4 + 3t^2 - 1) = \frac{1}{48} (120 t^3 - 72 t) = \frac12 (5t^3 - 3t)$。
2. 函数$(t^2 - 1)^n$是偶函数，其$n$阶导数具有$n$的奇偶性：若$g(-t) = g(t)$，则$g^{(n)}(-t) = (-1)^n g^{(n)}(t)$。$(t^2 - 1)^n$的首项$t^{2n}$的$n$阶导数为$\frac{(2n)!}{n!} t^n$，所以$P_n$的首项系数为$\frac{(2n)!}{2^n n! \, n!}$。
:::

::: solution exr:frob-indicial-three
1. 奇点是 $0$ 和 $1$。在 $0$ 处，$t p = \frac{c - (a + b + 1) t}{1 - t}$ 和 $t^2 q = -\frac{ab \, t}{1 - t}$ 是解析的，具有 $p_0 = c$ 和 $q_0 = 0$。因此 $F(r) = r(r - 1 + c)$，其指数为 $0$ 和 $1 - c$。在 $1$ 处，$(t - 1) p = \frac{(a + b + 1) t - c}{t}$ 和 $(t - 1)^2 q = \frac{ab (t - 1)}{t}$ 是解析的，具有 $p_0 = a + b + 1 - c$ 和 $q_0 = 0$。因此 $F(r) = r(r + a + b - c)$，其指数为 $0$ 和 $c - a - b$。
2. 唯一的奇点是 $0$。将方程乘以 $t$ 得到 $t^2 y'' + t (1 - t) y' + \lambda t \, y = 0$，其中包含 $p_0 = 1$ 和 $q_0 = 0$。因此 $F(r) = r^2$，而 $0$ 是一个二重指数。
:::

::: solution exr:frob-radius
1. 在$0$处：$\frac{t}{4 - t^2} = \frac{t}{4} \sum_m (t^2/4)^m$的半径为$2$。在$1$处，令$s = t - 1$，得$4 - t^2 = (1 - s)(3 + s)$，用部分分式得$\frac{1}{4 - t^2} = \frac14 \big( \frac{1}{1 - s} + \frac{1}{3 + s} \big)$。两项的级数半径分别为$1$和$3$，所以界为$1$。
2. $\frac{1}{1 + t^3} = \sum_m (-1)^m t^{3m}$的半径是$1$。
3. $e^{-t}$的半径为$\infty$，所以该级数对所有$t$收敛。
:::

::: solution exr:frob-bessel-half
1. 对于$\nu = -\frac12$，$\Gamma(m + \frac12) = \frac{(2m)!}{4^m m!} \sqrt{\pi}$，与证明中的乘积相同。所以$m! \, \Gamma(m + \frac12) = \frac{(2m)!}{4^m} \sqrt{\pi}$，且@eq:frob-bessel-series的第$m$项为
$$ \frac{(-1)^m \, 4^m}{(2m)! \sqrt{\pi}} \cdot \frac{x^{2m - 1/2}}{2^{2m - 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m}}{(2m)!} . $$
和是 $\sqrt{2/(\pi x)} \cos x$。
2. 取$\nu = \frac12$，@eq:frob-bessel-three-term的第一个关系为$J_{-1/2} + J_{3/2} = \frac1x J_{1/2}$，所以$J_{3/2} = \frac1x J_{1/2} - J_{-1/2} = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$。
3. 对于$x > 0$，$J_{3/2}(x) = 0$即$\sin x = x \cos x$。在零点$\cos x \ne 0$处，否则$\sin x = 0$也成立。所以条件是$\tan x = x$。
:::

::: solution exr:frob-bessel-recurrence
1. $J_0' = -J_1$，并且由@eq:frob-bessel-three-term结合$\nu = 1$，得$J_1' = J_0 - \frac1x J_1$。所以$J_0'' = -J_0 + \frac1x J_1$。进一步$J_2 = \frac2x J_1 - J_0$和$J_3 = \frac4x J_2 - J_1 = \big( \frac{8}{x^2} - 1 \big) J_1 - \frac4x J_0$。
2. 由@eq:frob-bessel-derivative，得$x J_0 = (x J_1)'$和$x^2 J_1 = (x^2 J_2)'$。分部积分得$\int x^2 \cdot x J_0 \, dx = x^3 J_1 - \int 2x \cdot x J_1 \, dx = x^3 J_1 - 2x^2 J_2 + C$。
:::

::: solution exr:frob-hermite-recurrence
设 $E = e^{-t^2}$，因此 $E^{(n)} = (-1)^n e^{-t^2} H_n$。

1. 求导得$E^{(n+1)} = (-1)^n e^{-t^2} (H_n' - 2t H_n)$，所以$H_{n+1} = (-1)^{n+1} e^{t^2} E^{(n+1)} = 2t H_n - H_n'$。由于$H_0 = 1$，归纳可知$H_n$是$n$次多项式，首项系数为$2^n$：项$2t H_n$提高次数并使首项系数加倍，而$H_n'$次数较低。
2. 根据莱布尼茨法则，$E^{(n+1)} = \frac{d^n}{dt^n} (-2t E) = -2t E^{(n)} - 2n E^{(n-1)}$。乘以$(-1)^{n+1} e^{t^2}$得$H_{n+1} = 2t H_n - 2n H_{n-1}$。与第一部分比较得$H_n' = 2n H_{n-1}$。
3. 对第1部分求导：$H_{n+1}' = 2 H_n + 2t H_n' - H_n''$。由第2部分，$H_{n+1}' = 2(n + 1) H_n$。所以$H_n'' - 2t H_n' + 2n H_n = 0$。在$\mu = n$条件下，@eq:frob-hermite的多项式解在相差一个常数因子的意义下唯一，且两边首项系数相同。
:::

::: solution exr:frob-irregular
1. $\ln y_1 = -\ln t - \frac1t$，所以$y_1' = y_1 \frac{1 - t}{t^2}$和$y_1'' = y_1 \frac{1 - 4t + 2t^2}{t^4}$。于是
$$ t^2 y_1'' + (3t - 1) y_1' + y_1 = \frac{y_1}{t^2} \big( (1 - 4t + 2t^2) + (3t - 1)(1 - t) + t^2 \big) = 0 . $$
取$s = 1/t$，当$s \to \infty$时$y_1/t^r = s^{r+1} e^{-s} \to 0$，对每个$r$成立。
2. 写成形式$y'' + p y' + q y = 0$，则$p = \frac{3}{t} - \frac{1}{t^2}$。所以$w(t) = \exp\big( -\int_1^t p \big) = e \, t^{-3} e^{-1/t}$和$w / y_1^2 = e \cdot \frac{e^{1/t}}{t}$。去掉常数因子后，
$$ y_2(t) = \frac{e^{-1/t}}{t} \int_1^t \frac{e^{1/s}}{s} \, ds . $$
3. 对于$0 < t < 1$，令$X = 1/t$，$u = 1/s$。则$\int_1^t \frac{e^{1/s}}{s} \, ds = -\int_1^X \frac{e^u}{u} \, du$和$\frac{e^{-1/t}}{t} = X e^{-X}$，所以
$$ y_2 = -\frac{\int_1^X e^u u^{-1} \, du}{e^X / X} . $$
当$X \to \infty$时，分子与分母都趋于$\infty$。两者导数之商为$\frac{e^X / X}{e^X (X - 1) / X^2} = \frac{X}{X - 1} \to 1$，因此由洛必达法则，当$t \to 0^+$时有$y_2(t) \to -1$。发散级数$-\sum_k k! \, t^k$of@sec:frob-regular-singular在$0$附近把该解描述为渐近展开，N23对此作了解释。
:::

::: solution exr:frob-legendre-second
当$\lambda = 2$时，递推关系为$a_{k+2} = \frac{k(k + 1) - 2}{(k + 2)(k + 1)} a_k = \frac{k - 1}{k + 1} a_k$。由$a_0 = 1$可得$a_2 = -1$、$a_4 = -\frac13$、$a_6 = -\frac15$，并由数学归纳法，一般地，对$m \ge 1$有$a_{2m} = -\frac{1}{2m - 1}$。因此对$|t| < 1$有
$$ y = 1 - t \Big( t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots \Big) = 1 - \frac{t}{2} \ln \frac{1 + t}{1 - t} , $$
其级数如下@ex:frob-legendre-zero。这是$-Q_1$。它在两端都趋于$-\infty$，而$P_1 = t$是有界的。
:::

::: solution exr:frob-analytic-direct
1. 当$A$为常数时，有$A_0 = A$，且对$m \ge 1$有$A_m = 0$，所以@eq:frob-system-recurrence是$(k + 1) \mathbf{x}_{k+1} = A \mathbf{x}_k$。由数学归纳法得$\mathbf{x}_k = A^k \mathbf{x}_0 / k!$，该级数是$e^{tA} \mathbf{x}_0$。
2. 条件$\lVert A_m \rVert \le M r^{-m}$对$r$的每个取值都成立：当$m = 0$时取$M = \lVert A \rVert$，当$m \ge 1$时成立是因为$A_m = 0$。证明给出$\lVert e^{tA} \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_0 \rVert (1 - |t|/r)^{-\lVert A \rVert r}$对$|t| < r$成立。由于$r \to \infty$时有$-r \ln(1 - |t|/r) \to |t|$，所以上界趋于$\lVert \mathbf{x}_0 \rVert e^{\lVert A \rVert |t|}$。
:::

::: solution exr:frob-j0-compute
1. $16$位数，$J_0(1) = 0.7651976865579666$，$J_0(5) = -0.1775967713143383$，$J_0(10) = -0.2459357644513483$ 和 $J_0(20) = 0.1670246643405832$。`BesselJ` 在四个点上与这些值一致至 $10^{-16}$。浮点数级数在 $x = 1$ 和 $x = 5$ 上一致至 $2 \cdot 10^{-16}$，但在 $x = 10$ 和 $2.6 \cdot 10^{-10}$ 上的 $x = 20$ 处误差为 $2.6 \cdot 10^{-14}$，损失了约七位数字。在 $x = 20$ 处最大的项为 $7.6 \cdot 10^6$，其舍入误差约为 $10^{-9}$。
2. 对$[2, 3]$、$[5, 6]$和$[8, 9]$进行二分法得到$j_{0,1} = 2.404825558$、$j_{0,2} = 5.520078110$和$j_{0,3} = 8.653727913$，与表格结果一致。近似值$(k - \frac14)\pi$给出$2.356$、$5.498$和$8.639$，对应的误差为$0.049$、$0.022$和$0.014$。
:::

::: solution exr:frob-lean
引理 `hasDerivAt_pow` 结合 `HasDerivAt.const_mul`、`HasDerivAt.sub_const` 和 `HasDerivAt.div_const` 得到每个点处的一阶导数 $3s$，`HasDerivAt.deriv` 将其转化为关于 `deriv` 的陈述。二阶导数 $3$ 由 `simp` 得出，`ring` 验证了恒等式 $(1 - t^2) \cdot 3 - 2t \cdot 3t + 3(3t^2 - 1) = 0$。该文件已与 Mathlib 比对。

```lean
open Real

theorem frob_legendre_p2 (t : ℝ) :
    (1 - t ^ 2) * deriv (deriv fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      - 2 * t * deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      + 6 * ((3 * t ^ 2 - 1) / 2) = 0 := by
  have h1 : deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) = fun s => 3 * s := by
    funext s
    have h : HasDerivAt (fun s : ℝ => (3 * s ^ 2 - 1) / 2) (3 * s) s := by
      have h0 := (((hasDerivAt_pow 2 s).const_mul 3).sub_const 1).div_const 2
      convert h0 using 1
      ring
    exact h.deriv
  have h2 : deriv (fun s : ℝ => 3 * s) t = 3 := by
    simp
  rw [h1, h2]
  ring
```
:::

::: solution exr:frob-legendre-norm
1. $u = (t - 1)^n (t + 1)^n$在$1$和$-1$处有阶数为$n$的零点。根据莱布尼茨法则，$u^{(k)}$中的每一项若含$k < n$，则包含因子$(t - 1)^{n - i}$乘以$i \le k < n$，因此$u^{(k)}(1) = 0$，同样地$u^{(k)}(-1) = 0$。
2. 分部积分，将一个导数从第一个因子移到第二个因子：
$$ \int_{-1}^1 u^{(n)} u^{(n)} \, dt = \Big[ u^{(n-1)} u^{(n)} \Big]_{-1}^1 - \int_{-1}^1 u^{(n-1)} u^{(n+1)} \, dt . $$
边界项按第1部分为$0$。经过$n$步后，积分为$(-1)^n \int_{-1}^1 u \, u^{(2n)} \, dt$。多项式$u$的次数为$2n$，首项系数为$1$，所以$u^{(2n)} = (2n)!$。由于$(-1)^n u = (1 - t^2)^n$，结果为$(2n)! \, I_n$。
3. $I_n = \int (1 - t^2)(1 - t^2)^{n-1} \, dt = I_{n-1} - \int t \cdot t (1 - t^2)^{n-1} \, dt$。在最后一个积分中，$t (1 - t^2)^{n-1}$是$-\frac{(1 - t^2)^n}{2n}$的导数，分部积分得$\frac{1}{2n} I_n$。所以$I_n (1 + \frac{1}{2n}) = I_{n-1}$，即$I_n = \frac{2n}{2n + 1} I_{n-1}$。由$I_0 = 2$，
$$ I_n = 2 \cdot \frac{2n \cdot (2n - 2) \cdots 2}{(2n + 1)(2n - 1) \cdots 3} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} . $$
由罗德里格公式$P_n = u^{(n)} / (2^n n!)$，得$\int_{-1}^1 P_n^2 \, dt = \frac{(2n)! \, I_n}{(2^n n!)^2} = \frac{2 \, (2n)!}{(2n + 1)!} = \frac{2}{2n + 1}$。对于$n = 0$，公式直接成立。
:::

::: solution exr:frob-generating
1. 设 $G = \exp\big( \frac{x}{2} (z - \frac1z) \big)$。则 $\partial G / \partial z = \frac{x}{2} (1 + z^{-2}) G$。一个在所有 $z \ne 0$上收敛的洛朗级数可以逐项求导，所以
$$ \sum_n n J_n z^{n-1} = \frac{x}{2} \sum_n J_n (z^n + z^{n-2}) . $$
$z^{n-1}$的系数给出$n J_n = \frac{x}{2} (J_{n-1} + J_{n+1})$。
2. 令$z = e^{i\theta}$，则$z - 1/z = 2i \sin\theta$，所以$e^{ix \sin\theta} = \sum_n J_n(x) e^{in\theta}$。@eq:frob-bessel-series中每一项的绝对值至多为$\frac{(x/2)^n}{n!} \frac{(x/2)^{2m}}{m!}$，由此得到该界。因此$\sum_n |J_n(x)|$收敛，且级数在$\theta$上一致收敛。乘以$e^{-in\theta}$，并在$[-\pi, \pi]$上逐项积分。只有$n$这一项保留下来：
$$ J_n(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i(x \sin\theta - n\theta)} \, d\theta = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , $$
由于$\theta$的虚部是奇函数，实部是偶函数。
3. 被积函数的绝对值至多为$1$，所以对$n \ge 0$有$|J_n(x)| \le 1$，而$J_{-n} = \pm J_n$涵盖了负的$n$。
:::

::: solution exr:frob-bessel-y0
1. 设$L y = x^2 y'' + x y' + x^2 y$。由$(J_0 \ln x)'' = J_0'' \ln x + \frac{2}{x} J_0' - \frac{1}{x^2} J_0$得$L(J_0 \ln x) = \ln x \, L J_0 + 2x J_0' = 2x J_0'$。此外$L x^k = k^2 x^k + x^{k+2}$。所以$L y_2 = 0$意为
$$ \sum_{k \ge 1} (k^2 b_k + b_{k-2}) x^k = -2x J_0'(x) = \sum_{m \ge 1} \frac{(-1)^{m+1} \, 4m}{4^m (m!)^2} x^{2m} , $$
其中$b_0 = b_{-1} = 0$。右边只有偶次幂。对$k = 1$，得$b_1 = 0$，于是所有奇次$b_k$都为零。对$k = 2$，$4 b_2 = 1$；对$k = 4$，$16 b_4 + \frac14 = -\frac18$，所以$b_4 = -\frac{3}{128}$。一般公式对$m$用归纳法证明：设$b_{2m-2}$如所断言，
$$ (2m)^2 b_{2m} = \frac{(-1)^{m+1} 4m}{4^m (m!)^2} - b_{2m-2} = \frac{(-1)^{m+1}}{4^m (m!)^2} \big( 4m + 4m^2 H_{m-1} \big) = \frac{(-1)^{m+1} \, 4m^2 H_m}{4^m (m!)^2} , $$
因为$4m + 4m^2 H_{m-1} = 4m^2 (H_{m-1} + \frac1m)$。
2. 由第1部分可知，$\sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} (\frac{x}{2})^{2m} = y_2 - J_0 \ln x$。因此，@eq:frob-y0的括号为$(\ln x - \ln 2 + \gamma) J_0 + y_2 - J_0 \ln x = y_2 + (\gamma - \ln 2) J_0$。
:::

::: solution exr:frob-hermite-orthogonal
1. $(e^{-t^2} y')' = e^{-t^2} (y'' - 2t y')$，所以方程是 $(e^{-t^2} H_n')' + 2n e^{-t^2} H_n = 0$。如同证明 @thm:frob-legendre-orthogonal一样，
$$ \big( e^{-t^2} (H_n' H_m - H_m' H_n) \big)' = 2(m - n) e^{-t^2} H_m H_n . $$
对$[-T, T]$积分，并令$T \to \infty$。左边得到$e^{-T^2}$乘以$T$的多项式，该多项式趋于$0$。所以$\int H_m H_n e^{-t^2} \, dt = 0$对$m \ne n$成立。
2. $\int H_n^2 e^{-t^2} \, dt = (-1)^n \int H_n \, \frac{d^n}{dt^n} e^{-t^2} \, dt$。分部积分$n$次。边界项是多项式乘以$e^{-t^2}$，在$\pm\infty$处为零，且每步都改变符号。结果得$\int H_n^{(n)} e^{-t^2} \, dt = 2^n n! \int e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$，因为首项系数给出$H_n^{(n)} = 2^n n!$。
:::

::: solution exr:frob-frobenius-paper
1. 对阶为$0$的贝塞尔方程，有$F(r) = r^2$，递推关系为$(r + k)^2 a_k = -a_{k-2}$，其中$a_{-1} = 0$。所以对奇数的$k$有$a_k = 0$，而$a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$。其对数导数为$-\sum_{j=1}^m \frac{2}{r + 2j}$，在$r = 0$处等于$-H_m$。取$a_{2m}(0) = \frac{(-1)^m}{4^m (m!)^2}$时，
$$ a_{2m}'(0) = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} = b_{2m} . $$
所以$\partial Y / \partial r$在$r = 0$处就是@exr:frob-bessel-y0的解$y_2$。
2. 这里$F(r) = r(r - 1)$，$F(r + k) a_k = a_{k-1}$，所以$a_k(r) = \prod_{j=1}^k \frac{1}{(r + j)(r + j - 1)}$。如同@sec:frob-method，$t^2 Y_{tt} - t Y = F(r) t^r$，再乘以$r$得到$t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$。因子$r$消去了$a_k$在$r = 0$处的极点：
$$ Z(t, r) = r t^r + \sum_{k \ge 1} c_k(r) t^{r+k} , \qquad c_k(r) = \frac{1}{(r + 1)} \prod_{j=2}^k \frac{1}{(r + j)(r + j - 1)} . $$
在$r = 0$处，有$c_k(0) = \frac{1}{k! \, (k - 1)!}$和$Z(t, 0) = \sum_{k \ge 1} \frac{t^k}{k! (k - 1)!} = y_1(t)$。$r^2 (r - 1) t^r$关于$r$的导数在$r = 0$处为零，所以$\partial Z / \partial r$在$r = 0$处是一个解：
$$ \frac{\partial Z}{\partial r}(t, 0) = 1 + y_1(t) \ln t + \sum_{k \ge 1} c_k'(0) t^k . $$
由$c_1 = \frac{1}{r + 1}$和$c_2 = \frac{1}{(r + 1)^2 (r + 2)}$得$c_1'(0) = -1$和$c_2'(0) = \frac12 \big( -2 - \frac12 \big) = -\frac54$。解的形式如@prop:frob-log-case，其中$b_0 = 1$和$c = 1$，如同@ex:frob-log-needed。
:::

::: solution exr:frob-watson-paper
1. 由于$\frac{dM}{dE} = 1 - e \cos E \ge 1 - e > 0$，所以$M$是$E$的增函数，把$\mathbb{R}$映到$\mathbb{R}$上，并且有增的逆函数$E(M)$。这些恒等式对$M(E)$成立：$M(E + 2\pi) = M(E) + 2\pi$，$M(-E) = -M(E)$，$M(0) = 0$和$M(\pi) = \pi$。所以它们对逆函数也成立。
2. 系数是 $A_n = \frac{2}{\pi} \int_0^{\pi} (E - M) \sin(nM) \, dM$。分部积分，以 $-\frac{\cos(nM)}{n}$ 为 $\sin(nM)$ 的原函数。边界项消失，因为 $E - M = 0$ 在 $M = 0$ 和 $M = \pi$ 处成立。所以
$$ A_n = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, \frac{d(E - M)}{dM} \, dM = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dE - \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dM . $$
最后一个积分是 $0$。在第一个积分中，以 $E$为变量：$nM = nE - ne \sin E$，因此由贝塞尔积分得 $\pi J_n(ne)$。故有 $A_n = \frac{2}{n} J_n(ne)$。函数 $E - M$连续且分段光滑，所以其傅里叶级数收敛于该函数。
3. 从$E = M$开始迭代$E = M + e \sin E$得到$E = 1.498701$。含`BesselJ`的级数前$60$项之和与它在$10^{-14}$精度内一致。
:::
