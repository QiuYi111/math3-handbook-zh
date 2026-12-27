---
title: Berry-Esseen 定理
---

P1 陈述了 Berry-Esseen 界，常数为 $0.4748$，但没有给出证明（@prop:berry-esseen）。本节以常数 $3$ 证明它，这就是 **Berry-Esseen 定理**。证明需要一个新工具：把特征函数的界转化为分布函数的界的不等式。

## 二项分布的精确误差

::: example ex:lind-binomial-error (二项分布，p = 0.1)
设 $S_n$ 服从参数为 $n$ 和 $p = 0.1$ 的二项分布，并设 $d_n = \sup_x \lvert \mathbb{P}(S_n \le x) - \Phi((x - np)/\sqrt{npq}) \rvert$。二项分布是格点分布，所以上确界在某个原子点上取到，可从左侧或右侧取。算法 @alg:lind-berry-esseen 由精确分布算出它。一次试验时，$\rho/\sigma^3 = (p^2 + q^2)/\sqrt{pq} = 2.7333$。表中给出 $d_n$、乘积 $\sqrt{n} \, d_n$，以及 $d_n$ 与 $\rho/(\sigma^3 \sqrt{n})$ 的比值。

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
|:---|---:|---:|---:|---:|
| $d_n$ | $0.23610$ | $0.08316$ | $0.02660$ | $0.00842$ |
| $\sqrt{n} \, d_n$ | $0.7466$ | $0.8316$ | $0.8411$ | $0.8421$ |
| $d_n \sigma^3 \sqrt{n} / \rho$ | $0.2732$ | $0.3042$ | $0.3077$ | $0.3081$ |

对于公平硬币，$\rho/\sigma^3 = 1$和$\sqrt{n} \, d_n$是$0.3891$，$0.3979$、$0.3988$和$0.3989$。因此$d_n$的分布如同$1/\sqrt{n}$，而$\rho/(\sigma^3 \sqrt{n})$前面的常数在两种情况下都保持在$0.4$之下。
:::

::: algorithm alg:lind-berry-esseen (二项分布的精确误差)
```go file=examples/P3/clt/clt.go region=berryesseen
m, s := float64(n)*p, math.Sqrt(float64(n)*p*(1-p))
return KolmogorovLattice(Binomial(n, p), m, s)
```
:::

`Binomial`利用伽马函数的对数计算概率$\binom{n}{k} p^k q^{n-k}$，并`KolmogorovLattice`在每个原子处将分布函数与$\Phi$从两侧进行比较。它需要$O(n)$步。@fig:lind-berry-esseen绘制$n = 100$的间隙以及$\sqrt{n} \, d_n$的乘积，对应于$p$的两个取值。

::: figure fig:lind-berry-esseen {fig=p3-lind-berry-esseen width=1.0 panels=2}
(a) 标准化二项分布（$n = 100$、$p = 0.1$）的分布函数与 $\Phi$ 的比较。最大间隙为 $0.083$，出现在跳跃点处。(b) 乘积 $\sqrt{n} \, d_n$ 随 $\log_{10} n$ 的变化，$p = 0.1$（点）和 $p = 0.5$（圈），虚线为 Berry-Esseen 界 $0.4748 \rho/\sigma^3$。
:::

## 平滑不等式

分布函数 $F$ 不光滑，其特征函数也不一定可积。思路是加上一个小的独立变量 $Y$，它的分布光滑，特征函数在 $[-T, T]$ 外为零。这样，反演公式就可用于 $X + Y$，而 $Y$ 带来的误差为 $1/T$ 量级。$Y$ 的分布来自 @prop:chf-polya。按 $1/T$ 缩放后，它有如下密度和特征函数：
$$ h_T(y) = \frac{1 - \cos Ty}{\pi T y^2} , \qquad \omega_T(t) = \Big( 1 - \frac{\lvert t \rvert}{T} \Big)_+ . $$ {#eq:lind-smoothing-kernel}

::: proposition prop:lind-smoothing (平滑不等式)
设 $F$ 和 $G$ 是分布函数，其特征函数分别为 $\varphi$ 和 $\gamma$，且一阶绝对矩有限。假设 $G$ 有密度，且密度不超过 $m$。则对每个 $T > 0$，
$$ \sup_x \lvert F(x) - G(x) \rvert \le \frac{1}{\pi} \int_{-T}^{T} \frac{\lvert \varphi(t) - \gamma(t) \rvert}{\lvert t \rvert} \, dt + \frac{24 m}{\pi T} . $$ {#eq:lind-smoothing}
:::

::: proof
设 $\Delta = F - G$、$\eta = \sup_x \lvert \Delta(x) \rvert$、$\eta_T = \frac{1}{2\pi} \int_{-T}^{T} \lvert \varphi(t) - \gamma(t) \rvert / \lvert t \rvert \, dt$。则 @eq:lind-smoothing 给出 $\eta \le 2 \eta_T + 24m/(\pi T)$。可设 $\eta_T < \infty$。事实上，由 $\lvert e^{iu} - 1 \rvert \le \lvert u \rvert$ 得 $\lvert \varphi(t) - 1 \rvert \le \lvert t \rvert \int \lvert x \rvert \, dF(x)$，对 $\gamma$ 也同样成立，因此被积函数有界。

第一步：设$X \sim F$、$X' \sim G$和$Y$具有密度$h_T$，与$X$及$X'$独立。由@prop:chf-sum，$X + Y$和$X' + Y$具有特征函数$\varphi \omega_T$和$\gamma \omega_T$。它们在$[-T, T]$之外为零，因此由@prop:chf-density，两种分布具有连续密度$f_T$和$g_T$，其中
$$ f_T(x) - g_T(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} (\varphi(t) - \gamma(t)) \omega_T(t) \, dt . $$
设 $\Delta_T(x) = \mathbb{P}(X + Y \le x) - \mathbb{P}(X' + Y \le x)$。由富比尼定理（@thm:fub-fubini），$\Delta_T(x) = \int \Delta(x - y) h_T(y) \, dy$。设
$$ R(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \, \frac{(\varphi(t) - \gamma(t)) \omega_T(t)}{-it} \, dt . $$
函数$u(t) = (\varphi(t) - \gamma(t)) \omega_T(t)/(-it)$有界，并在$[-T, T]$之外为零。由@thm:mct-parameter-derivative知，$R' = f_T - g_T = \Delta_T'$。由黎曼-勒贝格引理（@exr:ftc-riemann-lebesgue）可知，$R(x) \to 0$当$x \to \pm \infty$趋于无穷时，且$\Delta_T(x) \to 0$也成立，因为它等于两个分布函数之差。所以$R - \Delta_T$是一个趋近于$0$的常数，且$\Delta_T = R$成立。因此，$\lvert \Delta_T(x) \rvert \le \eta_T$对所有$x$成立。

第二步。设 $0 < \varepsilon < \eta$。先假设存在 $x_0$ 使 $\Delta(x_0) \ge \eta - \varepsilon$。对 $s \ge 0$，$F(x_0 + s) \ge F(x_0)$ 且 $G(x_0 + s) \le G(x_0) + ms$，所以 $\Delta(x_0 + s) \ge \eta - \varepsilon - ms$。设 $h = \eta/(2m)$、$x_1 = x_0 + h$。对 $\lvert y \rvert \le h$，点 $x_1 - y = x_0 + (h - y)$ 满足 $0 \le h - y \le 2h$，所以
$$ \Delta(x_1 - y) \ge \eta - \varepsilon - m(h - y) = \frac{\eta}{2} - \varepsilon + my . $$
对 $\lvert y \rvert > h$，有 $\Delta(x_1 - y) \ge -\eta$。密度 $h_T$ 是偶函数，所以 $my$ 这一项在 $\lvert y \rvert \le h$ 上的积分为 $0$。记 $q = \mathbb{P}(\lvert Y \rvert > h)$，则
$$ \eta_T \ge \Delta_T(x_1) \ge \Big( \frac{\eta}{2} - \varepsilon \Big)(1 - q) - \eta q \ge \frac{\eta}{2} - \varepsilon - \frac{3 \eta}{2} q . $$
由于 $1 - \cos Ty \le 2$，所以 $q \le 2 \int_h^\infty \frac{2}{\pi T y^2} \, dy = \frac{4}{\pi T h}$、$\frac{3\eta}{2} q \le \frac{6 \eta}{\pi T h} = \frac{12 m}{\pi T}$。令 $\varepsilon \to 0$，得 $\eta \le 2 \eta_T + 24m/(\pi T)$。若改为 $\Delta(x_0) \le -\eta + \varepsilon$，同样的步骤用 $s \le 0$、$x_1 = x_0 - h$ 并反转不等号，也得到同样的界。
:::

## 定理

::: theorem thm:lind-berry-esseen (Berry-Esseen 定理)
设 $X_1, X_2, \ldots$ 独立同分布，均值为 $\mu$，方差为 $\sigma^2 > 0$，且 $\rho = \mathbb{E} \lvert X_1 - \mu \rvert^3 < \infty$。设 $F_n$ 为 $(X_1 + \cdots + X_n - n \mu)/(\sigma \sqrt{n})$ 的分布函数。则对每个 $n \ge 1$，
$$ \sup_x \lvert F_n(x) - \Phi(x) \rvert \le \frac{3 \rho}{\sigma^3 \sqrt{n}} . $$
:::

::: proof
把 $X_k$ 换成 $(X_k - \mu)/\sigma$。则 $\mu = 0$、$\sigma = 1$、$\rho$ 变为 $\rho/\sigma^3$，并且由 @prop:berry-esseen 之后的注记，$\rho \ge 1$。对 $n \le 9$，该界至少为 $3/\sqrt{9} = 1$，而两个分布函数之间的距离至多为 $1$。所以设 $n \ge 10$。

设 $\varphi$ 为 $X_1$ 的特征函数。则由 @prop:chf-sum 及 @prop:chf-basic 的第4部分，$F_n$ 的特征函数为 $\varphi(t/\sqrt{n})^n$。在 $G = \Phi$、$m = 1/\sqrt{2\pi}$、$T = 4\sqrt{n}/(3\rho)$ 下应用 @prop:lind-smoothing。第二项是
$$ \frac{24 m}{\pi T} = \frac{18}{\pi \sqrt{2\pi}} \cdot \frac{\rho}{\sqrt{n}} = 2.2858 \, \frac{\rho}{\sqrt{n}} . $$
对第一项，固定 $t$，使 $\lvert t \rvert \le T$，并令 $s = t/\sqrt{n}$，则 $\rho \lvert s \rvert \le 4/3$。由 @thm:chf-moments 的第3部分，取 $n = 2$，得
$$ \Big\lvert \varphi(s) - 1 + \frac{s^2}{2} \Big\rvert \le \frac{\rho \lvert s \rvert^3}{6} \le \frac{4}{3} \cdot \frac{s^2}{6} = \frac{2 s^2}{9} . $$
由于 $\rho \ge 1$，也有 $\lvert s \rvert \le 4/3$，所以 $1 - s^2/2 \ge 0$，进而 $\lvert \varphi(s) \rvert \le 1 - s^2/2 + 2s^2/9 = 1 - 5s^2/18 \le e^{-5s^2/18}$。设 $a = \varphi(s)$、$b = e^{-s^2/2}$、$c = e^{-5s^2/18}$。则 $\lvert a \rvert \le c$ 且 $b \le c$。对 $a/c$ 和 $b/c$ 应用 @lem:chf-power-gap 得
$$ \lvert a^n - b^n \rvert = c^n \Big\lvert \Big( \frac{a}{c} \Big)^n - \Big( \frac{b}{c} \Big)^n \Big\rvert \le n c^{n-1} \lvert a - b \rvert . $$
由于对 $x \ge 0$ 有 $\lvert e^{-x} - 1 + x \rvert \le x^2/2$，所以 $\lvert a - b \rvert \le \rho \lvert s \rvert^3/6 + s^4/8$。对 $n \ge 10$，有 $c^{n-1} = e^{-5(n-1)t^2/(18n)} \le e^{-t^2/4}$。因此
$$ \lvert \varphi(t/\sqrt{n})^n - e^{-t^2/2} \rvert \le e^{-t^2/4} \Big( \frac{\rho \lvert t \rvert^3}{6\sqrt{n}} + \frac{t^4}{8n} \Big) . $$
除以 $\lvert t \rvert$ 并在 $\mathbb{R}$ 上积分，利用 $\int t^2 e^{-t^2/4} \, dt = 4\sqrt{\pi}$ 和 $\int \lvert t \rvert^3 e^{-t^2/4} \, dt = 16$：
$$ \frac{1}{\pi} \int_{-T}^{T} \frac{\lvert \varphi(t/\sqrt{n})^n - e^{-t^2/2} \rvert}{\lvert t \rvert} \, dt \le \frac{2}{3\sqrt{\pi}} \cdot \frac{\rho}{\sqrt{n}} + \frac{2}{\pi n} . $$
由于$\rho \ge 1$和$n \ge 10$，得$\frac{2}{\pi n} \le \frac{2}{\pi \sqrt{10}} \cdot \frac{\rho}{\sqrt{n}}$。三个常数是$0.3761$、$0.2013$和$2.2858$，它们的和是$2.8632 < 3$。
:::

常数 $3$ 并非最优。Esseen 的首次证明给出 $7.59$[@esseen1942]。经过大量工作，Shevtsova 把它降到 $0.4748$[@shevtsova2011]，P1 引用了她的结果。不存在对所有分布都成立且小于 $0.4097$ 的常数。

同样的方法也适用于分布不同的独立项。这时$\rho/(\sigma^3 \sqrt{n})$要换成@def:lind-lyapunov的利普诺夫比值$\rho_n = \sum_k \mathbb{E} \lvert X_{n,k} \rvert^3$，取$\delta = 1$。费勒按这种形式证明了上界$6 \rho_n$[@feller1971]。对@ex:lind-cycles-clt中的循环，比值$d_n/\rho_n$在$n = 10, 10^2, \ldots, 10^5$依次为$0.3254$、$0.3007$、$0.2873$、$0.2773$和$0.2756$。所以正态近似对循环个数的误差约为$0.28 \rho_n$，而$\rho_n$在$n = 10^5$时为$0.29$。@fig:lind-opening同时展示了这两点。

::: check chk:lind-berry-esseen
1. 对于公平硬币，$\rho/\sigma^3 = 1$。$n$必须多大，才能使@thm:lind-berry-esseen的界限最多为$0.01$？以及使$0.4748 \rho/(\sigma^3 \sqrt{n})$的界限成立？
2. 在证明@prop:lind-smoothing时，为什么不能取$Y = 0$？
3. 参数为$n = 100$和$p = 0.1$的二项分布满足$d_n = 0.08316$。把它与@thm:lind-berry-esseen和@prop:berry-esseen给出的上界作比较。
:::
