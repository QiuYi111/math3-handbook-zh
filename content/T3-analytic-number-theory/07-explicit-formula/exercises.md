---
title: 练习
---

::: exercise exr:anxf-kernel-one {level=1}
设 $b > 0$ 和 $T > 0$。精确计算 $\frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{ds}{s}$，并证明当 $T \to \infty$ 趋于无穷时，它趋近于 $\frac12$。查验表 7.2 中 $b = 1$、$T = 5$ 的值。
:::

::: exercise exr:anxf-residues {level=1}
计算$-\frac{\zeta'}{\zeta}(s) \frac{x^s}{s}$在$s = 0$处及在平凡零点处的留数。对于$x = 2$，将前三个平凡零点处的留数之和与所有留数之和进行比较。
:::

::: exercise exr:anxf-amplitudes {level=1}
4到10号零点的高度分别为$30.4249$、$32.9351$、$37.5862$、$40.9187$、$43.3271$、$48.0052$和$49.7738$。求每条波的振幅除以$\sqrt x$，以及周期（单位为$\log x$）。
:::

::: exercise exr:anxf-unbounded {level=1}
证明 $N(T + 1) - N(T)$ 无界。
:::

::: exercise exr:anxf-perron-mobius {level=2}
把@thm:anxf-perron应用于$M(x) = \sum_{n \le x} \mu(n)$，取$b = 1 + \frac{1}{\log x}$。证明当$x \ge 2$和$T \ge 2$时，误差为$O\big( \frac{x \log x}{T} + 1 \big)$。
:::

::: exercise exr:anxf-log-mean {level=2}
证明对$x > 1$，如果$x$是素数幂，则取最后一项的一半，
$$ \sum_{n \le x} \frac{\Lambda(n)}{n} = \log x - \gamma - \lim_{T \to \infty} \sum_{|\gamma_\rho| \le T} \frac{x^{\rho - 1}}{\rho - 1} + \sum_{k = 1}^\infty \frac{x^{-2k - 1}}{2k + 1} . $$
:::

::: exercise exr:anxf-psi-integral {level=2}
证明对于 $x > 1$
$$ \int_1^x \psi(t) \, dt = \frac{x^2}{2} - \sum_\rho \frac{x^{\rho + 1}}{\rho(\rho + 1)} - x \log 2\pi + \frac{\zeta'}{\zeta}(-1) - \sum_{k = 1}^\infty \frac{x^{1 - 2k}}{2k(2k - 1)} , $$
其中对零点的求和绝对收敛。
:::

::: exercise exr:anxf-square-sum {level=2}
设 $a = 2 + \gamma - \log 4\pi$，其中 $\gamma$为欧拉常数。

1. 证明$2 \sum_\rho \operatorname{Re} \frac1\rho = a$，并在黎曼猜想成立的前提下证明$\sum_\rho \frac{1}{|\rho|^2} = a = 0.0461914\ldots$。求和遍历实轴上方和下方的零点。
2. 假设所有具有 $|\gamma_\rho| \le T$ 的零都有 $\beta_\rho = \frac12$。证明
$$ \sum_{|\gamma_\rho| > T} \frac{1}{\gamma_\rho^2} \le \Big( 1 + \frac{1}{T^2} \Big) \Big( a - \sum_{|\gamma_\rho| \le T} \frac{1}{|\rho|^2} \Big) . $$
3. 前$649$组零点对相加得到高度不超过$T = 1000$的$0.0442601$。第2部分的界是多少？
:::

::: exercise exr:anxf-mobius-error {level=2}
证明@thm:anxf-prime-number-error中关于$M(x)$的部分。从@exr:anxf-perron-mobius开始，把积分移到$\sigma = 1 - \frac{c}{2 \log(T + 2)}$。
:::

::: exercise exr:anxf-jump {level=2}
当$T \to \infty$时，设$f(x)$为$\sum_{|\gamma_\rho| \le T} \frac{x^\rho}{\rho}$的极限。描述$f$在素数幂$p^k$附近的行为：求左右两边的极限以及$p^k$处的值。为什么在那里收敛不一致？
:::

::: exercise exr:anxf-landau-sum {level=2}
固定$x > 1$，当$x$不是整数时，令$\Lambda(x) = 0$。证明
$$ \sum_{0 < \gamma_\rho \le T} x^\rho = - \frac{T}{2\pi} \Lambda(x) + O_x(\log^2 T) \qquad (T \ge 2) . $$
沿具有$-1 \le \sigma \le 2$和$1 \le t \le T_1$的矩形积分$\frac{\zeta'}{\zeta}(s) \, x^s$。
:::

::: exercise exr:anxf-half-plane {level=3}
设$\Theta$为所有$\beta_\rho$的最小上界。

1. 设 $\frac12 \le \theta < 1$ 和 $\psi(x) = x + O(x^\theta)$。证明 $\Theta \le \theta$。
2. 证明 $\psi(x) = x + O(x^\Theta \log^2 x)$。
3. 部分1中，若对$\Theta$一无所知，哪些$\theta$是可能的？
:::

::: exercise exr:anxf-region-from-error {level=3}
假设 $\psi(x) = x + O(x e^{-c \sqrt{\log x}})$ 对于某个 $c > 0$ 成立。

1. 以$\sqrt{\log X} = \frac2c \log(|t| + 2)$为分界点，把$-\frac{\zeta'}{\zeta}(s)$的级数在$X$处分开。证明对$1 < \sigma \le 2$和$|t| \ge 2$，$\frac{\zeta'}{\zeta}(s) = O(\log^2 |t|)$成立。
2. 由@prop:anxf-local-sum推出对所有零点都有$\beta_\rho \le 1 - \frac{c'}{\log^2 |\gamma_\rho|}$，其中$c' > 0$。
3. 将此区域与导致误差项的区域进行比较。
:::

::: exercise exr:anxf-short-gaps {level=3}
存在常数$C$，使得当$T \ge 0$时，每个区间$[T, T + C]$都包含一个零点的高度。
:::

::: exercise exr:anxf-mean-square {level=3}
假设黎曼猜想成立。设$m_\rho$为零点$\rho$的阶。证明
$$ \lim_{X \to \infty} \frac{1}{\log X} \int_2^X \Big( \frac{\psi(x) - x}{\sqrt x} \Big)^2 \, \frac{dx}{x} = \sum_\rho \frac{m_\rho^2}{|\rho|^2} , $$
其中最后一个和取遍所有不同的零点。令$x = e^u$，使用带$T = X^2$的@eq:anxf-truncated，再展开平方。
:::

::: exercise exr:anxf-von-mangoldt {level=4 source=vonmangoldt1895}
阅读冯·曼戈尔特1895年的论文，其中首次证明了$\psi(x)$的公式。

1. 他从哈达玛那里采纳了哪些关于零点的事实，又证明了哪些？
2. 他如何证明零点上的求和收敛？与@lem:anxf-good-heights及佩龙公式比较。
3. 他是如何从这个公式推导出黎曼公式来计算素数个数的？
:::

::: exercise exr:anxf-compute {level=2 compute=true}
对$x = 2.1, 2.2, \dots, 1000$，用前$300$组零点对计算$\psi_0(x)$。找出最大误差。然后对与每个素数幂的距离都至少为$\frac12$的$x$，找出最大误差。与$\frac xT$比较，其中$T = 541.8$。
:::

::: exercise exr:anxf-lean {level=2 lean=true}
Mathlib 中有定理说明紧集只包含有限多个ζ函数的零点，`IsCompact.inter_riemannZetaZeros_finite`。在 Lean 中推出：对每个实数$T$，满足$0 \le \sigma \le 1$和$|t| \le T$的零点只有有限多个，所以$N(T)$是有限数。
:::

## 谈谈它

- 向朋友解释：像$14.13$、$21.02$和$25.01$这样的一列数，怎么就能知道质数。
- “黎曼猜想说，质数的分布尽可能规则。”本章的哪个定理使这句话变得精确？
- 项目：用前$50$个波形发出声音，以$\log x$为时间。在素数幂处你听到什么？
