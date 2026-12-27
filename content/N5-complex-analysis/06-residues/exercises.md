---
title: 练习
---

::: exercise exr:res-compute-residues {level=1}
1. 求$\frac{z}{z^2 + 3z + 2}$在它的两个极点处的留数。
2. 求$\frac{e^z}{(z - 1)^2}$在$1$处的留数。
3. 求$\frac{1}{z \sin z}$在$0$处的留数。
4. 求$\frac{z^2 + 1}{z^3}$在$\infty$处的留数。
:::

::: exercise exr:res-trig-a {level=1}
设 $a > 1$。

1. 证明 $\int_0^{2\pi} \frac{d\theta}{a + \cos \theta} = \frac{2\pi}{\sqrt{a^2 - 1}}$。
2. 说明为什么函数 $F$ 依据 @prop:res-trigonometric 得到的极点中，恰好有一个在单位圆盘内。
3. 对$a$求导以得到$\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2}$。
:::

::: exercise exr:res-rational-integrals {level=1}
使用 @prop:res-rational。

1. 证明 $\int_{-\infty}^{\infty} \frac{dx}{(1 + x^2)^2} = \frac{\pi}{2}$。
2. 证明 $\int_{-\infty}^{\infty} \frac{x^2 \, dx}{1 + x^4} = \frac{\pi}{\sqrt2}$。
3. 证明 $\int_0^{\infty} \frac{dx}{1 + x^6} = \frac{\pi}{3}$。
:::

::: exercise exr:res-principal-values {level=1}
1. 证明 $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x^3 \, dx}{1 + x^4} = 0$，且该广义积分发散。
2. 计算 $\operatorname{PV} \int_{-1}^{2} \frac{dx}{x}$。
3. 计算 $\operatorname{PV} \int_{0}^{3} \frac{dx}{x - 1}$。
:::

::: exercise exr:res-x-sin-x {level=2}
1. 证明 $\int_{-\infty}^{\infty} \frac{x \sin x}{x^2 + 1} \, dx = \frac{\pi}{e}$。
2. 说明为什么在这里 @prop:res-arc-estimate 的弧估计不够用，而 Jordan 引理够用。
3. 计算 $\int_{-\infty}^{\infty} \frac{\cos x}{x^2 + 4} \, dx$。
:::

::: exercise exr:res-cube-root {level=2}
1. 将$\int_0^\infty \frac{x^{1/3}}{1 + x^2} \, dx$通过代换$t = x^2$化为@prop:res-keyhole，并证明其值为$\frac{\pi}{\sqrt3}$。
2. 用钥匙孔围道和函数 $\frac{z^{1/3}}{1 + z^2}$（其分支取 @eq:res-two-edges 对应的分支）来计算同一个积分。
:::

::: exercise exr:res-sum-n2-plus-1 {level=2}
1. 证明 $\sum_{n=1}^{\infty} \frac{1}{n^2 + 1} = \frac{\pi \coth \pi - 1}{2} \approx 1.0767$。
2. 在 @eq:res-sum-b 中令 $b \to 0$，去掉项 $n = 0$，还原 @prop:res-basel。
3. 使用@thm:res-series-sum证明$\sum_{n=1}^{\infty} \frac{1}{4n^2 - 1} = \frac12$，并用部分分式验证其值。
:::

::: exercise exr:res-rational-sum-zero {level=2}
设 $P$ 是次数为 $n \ge 2$ 的多项式，首项系数为 $c$，单零点为 $z_1, \dots, z_n$。

1. 证明 $\sum_{k=1}^{n} \frac{1}{P'(z_k)} = 0$，并引用 @thm:res-sphere-sum。
2. 证明 $\sum_{k=1}^{n} \frac{z_k^{n-1}}{P'(z_k)} = \frac{1}{c}$。
3. 对 $P(z) = z^2 - 1$ 和 $P(z) = z^3 - 1$ 分别验证两个恒等式。
:::

::: exercise exr:res-sector-cubic {level=2}
1. 沿由边 $[0, R]$ 和 $[0, R e^{2\pi i/3}]$ 构成的扇形区域对 $\frac{1}{1 + z^3}$ 积分，并证明弧段积分趋于 $0$。
2. 由此推出 $\int_0^\infty \frac{dx}{1 + x^3} = \frac{2\pi}{3\sqrt3}$。
3. 求$\int_{-\infty}^{\infty} \frac{dx}{1 + |x|^3}$的值。
:::

::: exercise exr:res-prove-residue-theorem {level=3}
本题给出 @thm:res-residue-theorem 的第二种证明，其中用到小圆。沿用其中的记号。

1. 选择$r > 0$使得闭圆盘$\bar D(a_j, r)$位于$U$内，不与$\Gamma^*$相交，也不互相相交。令$\Gamma_0 = \Gamma - \sum_j n(\Gamma, a_j) \, C(a_j, r)$。证明对每个$w \notin U \setminus S$，有$n(\Gamma_0, w) = 0$。
2. 将 @thm:cint-general 应用于 $f$，区域取 $U \setminus S$，闭链取 $\Gamma_0$。
3. 由@eq:res-residue-integral推导出@eq:res-residue-theorem。
:::

::: exercise exr:res-prove-jordan {level=3}
1. 由正弦函数在$[0, \frac{\pi}{2}]$上的凹性证明@eq:res-sine-chord。
2. 证明：对 $R > 0$，有 $\int_0^\pi e^{-R \sin \theta} \, d\theta < \frac{\pi}{R}$。
3. 陈述并证明 $a < 0$ 情形下 @thm:res-jordan-lemma 的形式，其中取 $C(0, R)$ 的下半部分。
:::

::: exercise exr:res-prove-keyhole {level=3}
设 $0 < a < 1$，设 $R$ 是有理函数，在 $[0, \infty)$ 上无极点，且当 $|z|$ 很大时满足 $|R(z)| \le K/|z|$。

1. 证明如下：
$$ \int_0^\infty x^{a-1} R(x) \, dx = \frac{2\pi i}{1 - e^{2\pi i a}} \sum_{b} \operatorname{Res}\big( z^{a-1} R(z), b \big) , $$
其中 $b$ 遍历 $R$ 的极点，$z^{a-1}$ 是 @eq:res-two-edges 的分支。
2. 解释 @fig:res-keyhole 中的极限 $\delta \to 0$：为什么沿两条边的积分收敛？
3. 将第1部分应用于$R(z) = \frac{1}{(1 + z)^2}$，并证明其值为$\frac{(1 - a)\pi}{\sin \pi a}$。
:::

::: exercise exr:res-zeta-four {level=3}
1. 由 $\sin$ 和 $\cos$ 的级数推出 @eq:res-cot-series。
2. 求$\frac{\pi \cot \pi z}{z^4}$在$0$处的留数。
3. 推导出 $\sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90}$。
:::

::: exercise exr:res-small-arc {level=3}
1. 设 $f$ 在 $c$ 处有单极点，留数为 $b$，且对 $\theta_0 \le t \le \theta_0 + \alpha$ 有 $A_\varepsilon(t) = c + \varepsilon e^{it}$。证明当 $\varepsilon \to 0$ 时，$\int_{A_\varepsilon} f \, dz \to i \alpha b$。
2. 设 $P/Q$ 满足 $\deg Q \ge \deg P + 2$，且 $Q$ 的实零点都是单零点。证明：
$$ \operatorname{PV} \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) + \pi i \sum_{a \in \mathbb{R}} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$
其中在每个实零点处取主值。
3. 证明 $\operatorname{PV} \int_{-\infty}^{\infty} \frac{dx}{(x - 1)(x^2 + 1)} = -\frac{\pi}{2}$，并利用部分分式验证其值。
:::

::: exercise exr:res-gamma-reflection {level=4 source=steinshakarchi2003}
设 $0 < a < 1$，设 $\Gamma$为伽马函数。

1. 将$\Gamma(a) \Gamma(1 - a)$表示为在$(0, \infty)^2$上的二重积分，并在内层积分中代入$s = tx$。
2. 证明 $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$，并由 @prop:res-keyhole推导出 $\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$。
3. 推导$\Gamma(\frac12) = \sqrt\pi$，并与@thm:gaussian-integral比较。
:::

::: exercise exr:res-mitrinovic {level=4 source=mitrinovic1984}
本题沿用 [@mitrinovic1984] 中的两种方法。

1. 证明在 @sec:res-sums 的方框 $C_N$ 上有 $|\frac{1}{\sin \pi z}| \le 1$。如 @thm:res-series-sum 中那样，证明对 $f$，当整数处没有极点时，$\sum_{n \in \mathbb{Z}} (-1)^n f(n) = -\sum_j \operatorname{Res}\big( \frac{\pi f(z)}{\sin \pi z}, a_j \big)$ 成立。
2. 推导出 $\sum_{n \in \mathbb{Z}} \frac{(-1)^n}{n^2 + 1} = \frac{\pi}{\sinh \pi}$。
3. 沿钥匙孔围道积分 $\frac{(\log z)^2}{(z + 1)(z + 2)}$，其中 $0 < \arg z < 2\pi$。证明 $\int_0^\infty \frac{dx}{(x + 1)(x + 2)} = \ln 2$ 和 $\int_0^\infty \frac{\ln x \, dx}{(x + 1)(x + 2)} = \frac{(\ln 2)^2}{2}$。
:::

::: exercise exr:res-quadrature-compute {level=2 compute=true}
使用 @alg:res-numeric 中的程序。

1. 取 $\rho = \frac12$ 和 $N = 4, 8, 16, 32$，计算 $\frac{1}{1 + z^4}$ 在 $e^{i\pi/4}$ 处的留数，并记录误差。
2. 用辛普森法则计算$\int_{-L}^{L} \frac{\cos x}{1 + x^2} \, dx$，积分区间为$L = 10, 100, 1000$，并与$\frac{\pi}{e}$比较。解释误差大小来自$\int_L^\infty \frac{\cos x}{x^2} \, dx$。
3. 用级数的部分和检验 $b = \frac12, 1, 2$ 时的 @eq:res-sum-b，并估计部分和的误差。
:::

::: exercise exr:res-lean {level=2 lean=true}
Mathlib 将 @prop:res-basel 表述为 `hasSum_zeta_two : HasSum (fun n : ℕ => 1 / (n : ℝ) ^ 2) (π ^ 2 / 6)`。

1. 为什么项$n = 0$不会改变这个语句中的和？
2. 使用引理证明 `∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6`。
3. 证明将$n$替换为$n + 1$、且求和从$1$开始的形式。
:::

::: lean exr:res-lean
:::
