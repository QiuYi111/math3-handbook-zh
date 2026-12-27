---
title: Riesz 表示定理
---

由@eq:bv-functional，每个$\alpha \in BV[a, b]$在$C[a, b]$上给出一个有界线性泛函$\Lambda_\alpha(f) = \int_a^b f \, d\alpha$，且$\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$。Frigyes Riesz 于 1909 年证明，没有其他有界线性泛函@riesz1909。本节证明他的定理。线性泛函是从$C[a, b]$到$\mathbb{R}$的线性映射，其有界性按@def:nsp-bounded-operator的意义理解。

## 两个例子

在点$c \in (a, b)$处的取值泛函$\Lambda(f) = f(c)$是线性的，而且$|f(c)| \le \lVert f \rVert_\infty$。阶梯积分器$\alpha = \mathbb{1}_{[c, b]}$只有一个跳跃，大小为$1$，位置在$c$，所以由@prop:bv-step-integrator得$\int_a^b f \, d\alpha = f(c)$。按连续权$g$积分得到的泛函$\Lambda(f) = \int_a^b f g \, dx$，由@prop:bv-smooth-integrator来自积分器$\alpha(t) = \int_a^t g \, dx$。这两种情况下，都能从$\Lambda$得到$\alpha$：$\alpha(t)$就是$\Lambda$在$[a, t]$的指示函数上的值。这个指示函数不连续，所以下面的证明用连续函数从上方逼近它。

## 正泛函

线性泛函$\Lambda$在$C[a, b]$上称为[正泛函]{.idx}，如果对每个$f \ge 0$都有$\Lambda(f) \ge 0$。于是$f \le g$给出$\Lambda(f) \le \Lambda(g)$。由于$-\lVert f \rVert_\infty \le f \le \lVert f \rVert_\infty$，我们得到$|\Lambda(f)| \le \Lambda(1) \lVert f \rVert_\infty$，所以$\Lambda$有界，且$\lVert \Lambda \rVert = \Lambda(1)$。

对于$t \in [a, b]$和$n \ge 1$，设
$$ h_{t, n}(x) = \min\big(1, \max(0, 1 - n (x - t))\big) , \qquad x \in [a, b] . $$ {#eq:bv-riesz-ramp}
这个函数在$[a, t]$上等于$1$，当$x \ge t + 1/n$时等于$0$，两者之间是线性的。它随$t$递减、随$n$递增，并且当$n \to \infty$时收敛到$[a, t]$的指示函数。

::: proposition prop:bv-riesz-positive (正泛函)
设$\Lambda$是$C[a, b]$上的正线性泛函。设$\alpha(a) = 0$，$\alpha(b) = \Lambda(1)$，且
$$ \alpha(t) = \lim_{n \to \infty} \Lambda(h_{t, n}) , \qquad a < t < b . $$
则$\alpha$递增，$V_a^b(\alpha) = \Lambda(1) = \lVert \Lambda \rVert$，且对每个$f \in C[a, b]$有$\Lambda(f) = \int_a^b f \, d\alpha$。
:::

::: proof
这些数$\Lambda(h_{t, n})$随$n$递减，且落在$[0, \Lambda(1)]$内，因此极限存在并位于$[0, \Lambda(1)]$中。对$s < t$，有$h_{s, n} \le h_{t, n}$，因此$\alpha(s) \le \alpha(t)$。由$\alpha(a) = 0$和$\alpha(b) = \Lambda(1)$知，函数$\alpha$在$[a, b]$上递增，且$V_a^b(\alpha) = \alpha(b) - \alpha(a) = \Lambda(1)$。

设$f \in C[a, b]$，并定义$\omega(\delta) = \sup \{ |f(x) - f(y)| : |x - y| \le \delta \}$。由@thm:mcont-heine-cantor，当$\delta \to 0$时$\omega(\delta) \to 0$。取$[a, b]$的一个划分$P = \{x_0, \dots, x_m\}$，使其模为$\delta$，标记为$t_i \in [x_{i-1}, x_i]$。固定$n$并满足$1/n \le \delta$，再令$H_0 = 0$、$H_m = 1$和$H_i = h_{x_i, n}$，其中$0 < i < m$。函数$\varphi_i = H_i - H_{i-1}$（$i = 1, \dots, m$）连续且非负，它们的和为$H_m - H_0 = 1$。当$i > 1$时，$H_i$和$H_{i-1}$都在$[a, x_{i-1}]$上为$1$；当$i < m$时，二者都在$[x_i + 1/n, b]$上为$0$。因此，当$x$在$[x_{i-1}, x_i + 1/n]$之外时，$\varphi_i(x) = 0$，且该区间内每一点都在$t_i$的$2 \delta$范围内。于是$|f(x) - f(t_i)| \le \omega(2 \delta)$，其中$\varphi_i(x) > 0$，且
$$ \Big| f - \sum_{i = 1}^{m} f(t_i) \varphi_i \Big| = \Big| \sum_{i = 1}^{m} \big( f - f(t_i) \big) \varphi_i \Big| \le \omega(2 \delta) \sum_{i = 1}^{m} \varphi_i = \omega(2 \delta) . $$
将正泛函$\Lambda$应用于这个界限两边的两个函数：
$$ \Big| \Lambda(f) - \sum_{i = 1}^{m} f(t_i) \big( \Lambda(H_i) - \Lambda(H_{i-1}) \big) \Big| \le \omega(2 \delta) \Lambda(1) . $$
现在令$n \to \infty$，并固定$P$和标签。则对$0 < i < m$有$\Lambda(H_i) \to \alpha(x_i)$，且$\Lambda(H_0) = 0 = \alpha(a)$和$\Lambda(H_m) = \Lambda(1) = \alpha(b)$。因此$|\Lambda(f) - S(f, \alpha, P, t)| \le \omega(2 \delta) \Lambda(1)$。由@thm:bv-rs-exists，积分$\int_a^b f \, d\alpha$存在，且当$\delta \to 0$时，和式趋于它。上界趋于$0$，所以$\Lambda(f) = \int_a^b f \, d\alpha$。
:::

在$c \in (a, b)$处求值时，该命题给出$\alpha(t) = \lim_n h_{t, n}(c)$，这在$t \ge c$方面是$1$，在$t < c$方面是$0$。这是第一个例子的积分器$\mathbb{1}_{[c, b]}$。

## 一般情形

有界泛函不一定是正的。里斯定理把它分成两个正泛函之差，正如@thm:bv-jordan把一个函数分成这样的差一样。

::: theorem thm:bv-riesz (Riesz 表示定理)
设$\Lambda$是$C[a, b]$上的有界线性泛函。则存在$\alpha \in BV[a, b]$，使得$V_a^b(\alpha) = \lVert \Lambda \rVert$且
$$ \Lambda(f) = \int_a^b f \, d\alpha \qquad \text{for each } f \in C[a, b] . $$ {#eq:bv-riesz}
:::

::: proof
对于$f \ge 0$设$\Lambda^+(f) = \sup \{ \Lambda(g) : g \in C[a, b], \ 0 \le g \le f \}$。选择$g = 0$及界$\Lambda(g) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$得$0 \le \Lambda^+(f) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$，且$\Lambda^+(f) \ge \Lambda(f)$。另外$\Lambda^+(c f) = c \Lambda^+(f)$对$c \ge 0$成立。

我们证明$\Lambda^+(f_1 + f_2) = \Lambda^+(f_1) + \Lambda^+(f_2)$对$f_1, f_2 \ge 0$成立。若$0 \le g_1 \le f_1$且$0 \le g_2 \le f_2$，则$0 \le g_1 + g_2 \le f_1 + f_2$，从而得到不等式$\ge$。为证不等式$\le$，令$0 \le g \le f_1 + f_2$，并设$g_1 = \min(g, f_1)$和$g_2 = g - g_1$。两者都连续，且$0 \le g_1 \le f_1$、$0 \le g_2 \le f_2$。所以$\Lambda(g) = \Lambda(g_1) + \Lambda(g_2) \le \Lambda^+(f_1) + \Lambda^+(f_2)$。

对于一般的$f \in C[a, b]$，选取一个常数$c$满足$f + c \ge 0$，并令$\Lambda^+(f) = \Lambda^+(f + c) - c \Lambda^+(1)$。可加性表明这与$c$无关，且$\Lambda^+$是线性泛函。它为正泛函。$\Lambda^- = \Lambda^+ - \Lambda$也是正泛函，因为$\Lambda^+(f) \ge \Lambda(f)$对$f \ge 0$成立。

由@prop:bv-riesz-positive，存在表示$\Lambda^+$和$\Lambda^-$的递增函数$\alpha^+$和$\alpha^-$。于是$\alpha = \alpha^+ - \alpha^-$满足@eq:bv-riesz，这是由积分对被积函数的线性性得到的。它的总变差不超过$\Lambda^+(1) + \Lambda^-(1) = 2 \Lambda^+(1) - \Lambda(1)$。对$0 \le g \le 1$，有$\lVert 2 g - 1 \rVert_\infty \le 1$，所以
$$ 2 \Lambda^+(1) - \Lambda(1) = \sup_{0 \le g \le 1} \Lambda(2 g - 1) \le \lVert \Lambda \rVert . $$
所以 $V_a^b(\alpha) \le \lVert \Lambda \rVert$。反向不等式是 @prop:bv-rs-bound的第一部分。
:::

$C[a, b]$上的有界线性泛函构成赋范空间，其范数是@def:nsp-operator-norm，即$C[a, b]$的对偶空间。该定理表明，固定$\alpha$中的自由选择后，它与$BV[a, b]$等同，范数由总变差给出。积分看不出给$\alpha$加一个常数，也看不出$\alpha$在内部跳跃点处的取值。@exr:bv-riesz表明，若要求$\alpha(a) = 0$且在$(a, b)$上右连续，则$\alpha$唯一。

::: check chk:bv-riesz
1. 求泛函$\Lambda(f) = f(0) - 2 f(1) + \int_0^2 f \, dx$在$C[0, 2]$上的积分器，并计算$\lVert \Lambda \rVert$。
2. 设 $\Lambda(f) = f(a)$。通过 @prop:bv-riesz-positive计算 $\alpha$。
3. 证明$\Lambda(f) = f'(0)$在$[-1, 1]$上的连续可微函数类上是线性的，但对最大范数而言无界。
:::
