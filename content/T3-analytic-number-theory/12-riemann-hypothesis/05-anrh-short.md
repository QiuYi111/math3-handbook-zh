---
title: 短区间内的素数
---

一个区间在$x$之后多长时，才能计数其中的素数？带有误差项$O(x e^{-c\sqrt{\log x}})$的素数定理需要长度约为$x$（@cor:anpt-short-intervals）。在黎曼假设下，略大于$\sqrt x$的长度就足够了：由@thm:anxf-rh-error可知，若$\frac{h}{\sqrt x \log^2 x} \to \infty$，则有$\psi(x + h) - \psi(x) \sim h$。

1930年，霍希塞尔发现可以证明一个小于1的$x$的幂 [@hoheisel1930]。在线附近可能有零点，但数量很少，且没有一个接近$\sigma = 1$。

::: theorem thm:anrh-hoheisel (霍赫塞尔)
设$c$为利特伍德区域@eq:anex-littlewood中的常数，设$\theta < 1$为一个数，使其
$$ \theta > 1 - \frac{c}{6 + 4c} . $$ {#eq:anrh-hoheisel-exponent}
如$x \to \infty$所示，对$x^\theta \le h \le x$一致成立，
$$ \psi(x + h) - \psi(x) \sim h , \qquad \pi(x + h) - \pi(x) \sim \frac{h}{\log x} . $$ {#eq:anrh-hoheisel}
:::

::: proof
*第一步：显式公式。* 选择 $a$与 $1 - \theta < a < \frac{c}{6 + 4c}$，并令 $T = x^a$。注意 $a < \frac14$。公式 @eq:anxf-short适用于 $x + h$和 $x$。
$$ \psi(x + h) - \psi(x) = h - \sum_{|\gamma_\rho| \le T} \frac{(x + h)^\rho - x^\rho}{\rho} + O\Big( \frac{x \log^2 x}{T} \Big) . $$
误差是$O(x^{1 - a} \log^2 x) = o(h)$，因为$1 - a < \theta$。每个和中的商是$\int_x^{x+h} u^{\rho - 1} \, du$，所以其绝对值至多为$h x^{\beta_\rho - 1}$。还需证明$\sum_{|\gamma_\rho| \le T} x^{\beta_\rho - 1} \to 0$。

*第二步：零点的密度。* 具有$\beta_\rho \le \frac12$的零点贡献$O(T \log T \cdot x^{-1/2}) = o(1)$。对于其余的零点写成$x^{\beta - 1} = x^{-1/2} + \log x \int_{1/2}^\beta x^{u - 1} \, du$。由@eq:anex-littlewood可知，所有$\beta_\rho$均小于$1 - \eta$，且具有$\eta = c \, \frac{\log\log T}{\log T}$。因此
$$ \sum_{|\gamma_\rho| \le T, \ \beta_\rho > 1/2} x^{\beta_\rho - 1} \le 2 N(\tfrac12, T) \, x^{-1/2} + 2 \log x \int_{1/2}^{1 - \eta} N(u, T) \, x^{u - 1} \, du . $$
第一项是 $o(1)$。在积分中使用 @thm:anrh-density与 $4u(1 - u) \le 4(1 - u)$：得到 $N(u, T) \, x^{u - 1} = O( x^{-(1 - 4a)(1 - u)} \log^6 T )$。

*第3步：无零区域。* 因此第二项是
$$ O\Big( \frac{\log^6 T}{1 - 4a} \, x^{-(1 - 4a)\eta} \Big) = O_a\big( (\log T)^{6 - (1 - 4a) c/a} \big) , $$ {#eq:anrh-hoheisel-balance}
因为 $x^{\eta} = T^{\eta/a} = (\log T)^{c/a}$。指数为负：$6a + 4ac < c$是我们选择的 $a$。这证明了 @eq:anrh-hoheisel 的第一部分。

*第4步：从 $\psi$ 到 $\pi$。* 带有 $p^k$ 和 $k \ge 2$ 的素数幂贡献了 $O(\sqrt x) = o(h)$ 到 $\psi(x + h) - \psi(x)$。对于区间 $\log p = \log x + O(1)$ 内的素数，除以 $\log x$ 得到第二部分。
:::

兰兰区域中的因子$\log\log T$在此是必要的：当取$\eta = \frac{c}{\log T}$时，$x$在@eq:anrh-hoheisel-balance中的幂仅是一个常数。我们的证明未给出$c$的具体数值，但每一个可接受的$c$都通过@eq:anrh-hoheisel-exponent产生一个$\theta$。霍赫西尔曾有$\theta > 1 - \frac{1}{33\,000}$。

::: corollary cor:anrh-three-quarters (指数 3/4)
假设维诺格拉多夫和科罗博夫的无零区域@eq:anzr-vinogradov-korobov成立（本卷未予证明）。则对每个固定的$\theta$，当$\frac34 < \theta < 1$成立时，@eq:anrh-hoheisel成立。特别地，对相邻素数$p_n < p_{n+1}$，有$p_{n+1} - p_n = O_\theta(p_n^\theta)$。
:::

::: proof
选择$a$和$1 - \theta < a < \frac14$。步骤1和2不变。现在$\eta \ge c' (\log T)^{-2/3} (\log\log T)^{-1/3}$对某常数$c' > 0$成立，因此$x^{-(1 - 4a)\eta}$至多为$\exp(-c'' (\log T)^{1/3} (\log\log T)^{-1/3})$，其中$c'' > 0$。这比$\frac{1}{\log T}$的任一幂都小。对于间隔，取$x = p_n$和$h = p_n^\theta$：当$n$足够大时，该区间内有一个素数。
:::

由卡尔森指数$A = 4$可知，数$\frac34$是$1 - \frac1A$。在同一区域内，界$N(\sigma, T) = O(T^{A(1 - \sigma)} \log^B T)$给出每个$\theta > 1 - \frac1A$（@exr:anrh-density-exponent）。密度猜想将给出$\theta > \frac12$，黎曼猜想也一样。

| 年份 | $\theta$大于 | 来源 | $h = \lfloor x^\theta \rfloor$ | 质数 | 商 |
| --- | --- | --- | --- | --- | --- |
| 1936 | $\frac34$ | 兰兰 [@tchudakoff1936] | 1 000 000 | 54 208 | 0.9985 |
| 1937 | $\frac58$ | 英厄姆 [@ingham1937] | 100 000 | 5 411 | 0.9967 |
| 1972 | $\frac{7}{12}$ | 赫胥黎 [@huxley1972] | 46 415 | 2 531 | 1.0045 |
| 2026 | $\frac{17}{30}$ | 格斯和梅纳德 [@guthmaynard2026] | 34 145 | 1 854 | 1.0002 |
| | $\frac12$ | 由黎曼猜想 | 10 000 | 551 | 1.0150 |

最后三列是$x = 10^8$和$h$在指数本身处的数据：$(x, x + h]$中的素数个数，以及它与$\frac{\log x}{h}$的乘积。@fig:anrh-short显示了这些指数。

::: figure fig:anrh-short {fig=t3-anrh-short width=0.9}
表中的指数$\theta$及其年份。$\frac12$处的虚线表示黎曼猜想给出的结果。
:::

如果我们只要求一个素数，筛法能提供帮助。巴克、哈曼和平茨于2001年证明，对所有足够大的$x$，区间$[x - x^{0.525}, x]$内都有素数[@bakerharmanpintz2001]。

::: check chk:anrh-short
1. 证明在哪里用到了无零区域？为什么密度估计不够？
2. 由$A = \frac{12}{5}$和$A = \frac{30}{13}$分别得到哪个$\theta$？
3. 假设$c = \frac1{10}$在@eq:anex-littlewood中成立。那么@thm:anrh-hoheisel给出哪个$\theta$？
:::
