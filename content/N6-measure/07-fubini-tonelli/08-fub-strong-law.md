---
title: 链接：强大数定律
---

P1 陈述了强大数定律（@thm:strong-law），但只在四阶矩有界的情况下证明了它。现在我们有了完整证明的工具。@fig:fub-strong-law说明了该定律对@thm:fub-binary-digits的数字意味着什么：对几乎每个$x$，前$n$位数字中 1 的比例趋于$\frac12$。

::: figure fig:fub-strong-law {fig=n6-fub-strong-law width=0.95}
三个随机数$x$的二进制数字的滑动平均$(d_1 + \cdots + d_n)/n$，其中$n$从$1$到$4000$按对数尺度变化。它们稳定在$\frac12$。虚线为$\frac12 \pm \frac{1}{\sqrt n}$，即均值的两个标准差。
:::

## Etemadi 的证明 {#sec:fub-strong-law-proof link=P1}

### 定理

Etemadi 找到了一个只需两两独立性就能成立的证明@etemadi1981。它用到截断、沿稀疏序列的 Chebyshev 不等式、Borel–Cantelli 引理，以及一个关于单调和的技巧。

::: theorem thm:fub-strong-law (强大数定律)
设$X_1, X_2, \dots$为具有同一分布的两两独立随机变量，且$\mathbb{E}[|X_1|] < \infty$，并令$\mu = \mathbb{E}[X_1]$。则几乎必然有$\frac1n (X_1 + \cdots + X_n) \to \mu$。
:::

独立变量是两两独立的，因此这证明了@thm:strong-law。

### 证明

::: proof
步骤0：我们可以取$X_i \ge 0$。变量$X_i^+$再次成对独立，且具有相同的分布，$X_i^-$也是如此。如果该定理对两者都成立，那么它也对$X_i = X_i^+ - X_i^-$成立。

步骤1：截断。令$Y_i = X_i \mathbf{1}_{\{X_i \le i\}}$，并令$T_n = Y_1 + \cdots + Y_n$。对$t \in (i - 1, i]$，有$\mathbb{P}(X_1 > i) \le \mathbb{P}(X_1 > t)$，故由@prop:fub-tail-formula，
$$ \sum_{i \ge 1} \mathbb{P}(X_i \ne Y_i) = \sum_{i \ge 1} \mathbb{P}(X_1 > i) \le \int_0^\infty \mathbb{P}(X_1 > t) \, dt = \mathbb{E}[X_1] < \infty . $$
由@prop:mct-borel-cantelli，对充分大的所有$i$，几乎必然有$X_i = Y_i$。因此只需证明几乎必然有$T_n / n \to \mu$。

步骤2：均值。$\mathbb{E}[Y_i] = \mathbb{E}[X_1 \mathbf{1}_{\{X_1 \le i\}}]$单调增至$\mu$，这是由@thm:mct-monotone得到的。因此均值$\mathbb{E}[T_n] / n$也趋于$\mu$。

步骤3：稀疏序列。固定$\alpha > 1$，令$k_n = \lfloor \alpha^n \rfloor$。$Y_i$两两独立，因此它们的协方差为零（@thm:expectation-product-independent），而由@thm:variance-of-sum得$\operatorname{Var}(T_k) = \sum_{i \le k} \operatorname{Var}(Y_i) \le \sum_{i \le k} \mathbb{E}[Y_i^2]$。令$\varepsilon > 0$。由切比雪夫不等式（@thm:chebyshev-inequality），并对非负项$\ge 0$按托内利定理交换求和次序，
$$ \sum_{n \ge 1} \mathbb{P}\big(|T_{k_n} - \mathbb{E}[T_{k_n}]| > \varepsilon k_n\big) \le \frac{1}{\varepsilon^2} \sum_{n \ge 1} \frac{1}{k_n^2} \sum_{i \le k_n} \mathbb{E}[Y_i^2] = \frac{1}{\varepsilon^2} \sum_{i \ge 1} \mathbb{E}[Y_i^2] \sum_{n : k_n \ge i} \frac{1}{k_n^2} . $$
由于$\alpha^n \ge k_n \ge \frac{\alpha^n}{2}$，其中的内层和至多为$\sum_{n : \alpha^n \ge i} 4 \alpha^{-2n} \le \frac{c}{i^2}$，其中$c = \frac{4}{1 - \alpha^{-2}}$。接着，由托内利定理交换求和与期望的次序，得到
$$ \sum_{i \ge 1} \frac{\mathbb{E}[Y_i^2]}{i^2} = \mathbb{E}\Big[ X_1^2 \sum_{i \ge \max(X_1, 1)} \frac{1}{i^2} \Big] \le \mathbb{E}\Big[ X_1^2 \cdot \frac{2}{\max(X_1, 1)} \Big] \le 2 \, \mathbb{E}[X_1] < \infty , $$
其中我们使用了$\sum_{i \ge j} \frac{1}{i^2} \le \frac{2}{j}$与$j$中的最小整数$\ge \max(X_1, 1)$。因此概率级数收敛，且由@prop:mct-borel-cantelli可知，几乎必然地$|T_{k_n} - \mathbb{E}[T_{k_n}]| \le \varepsilon k_n$对所有足够大的$n$成立。取$\varepsilon = \frac1r$代入$r = 1, 2, \dots$：可列个零测集的并仍是零测集。结合步骤2，得$T_{k_n} / k_n \to \mu$几乎必然成立。

第4步：在数列的相邻项之间。由于$Y_i \ge 0$，$T_m$随$m$增大。对于$k_n \le m \le k_{n+1}$，
$$ \frac{T_{k_n}}{k_{n+1}} \le \frac{T_m}{m} \le \frac{T_{k_{n+1}}}{k_n} . $$
由于$n \to \infty$，有$\frac{k_{n+1}}{k_n} \to \alpha$，故几乎必然有$\frac{\mu}{\alpha} \le \liminf_m \frac{T_m}{m} \le \limsup_m \frac{T_m}{m} \le \alpha \mu$。对$r = 1, 2, \dots$取$\alpha = 1 + \frac1r$。则几乎必然有$T_m / m \to \mu$。
:::

### 正规数

对于$x \in [0, 1)$的数字，该定理说明，对几乎每个$x$，有$\frac1n (d_1(x) + \cdots + d_n(x)) \to \frac12$。博雷尔于1909年证明了这一点[@borel1909]。Go测试对$2^{20}$个随机数字组成的单个序列进行检验，其均值与$\frac12$之差在$0.005$以内。对数字块以及任意进制做同样的论证，可知几乎每个数都是正规数：在$b$进制中，每个长度为$j$的数字块以频率$b^{-j}$出现（@exr:fub-normal）。

::: check chk:fub-strong-law
1. 在第一步中，为何可以将$\mathbb{P}(X_i > i)$替换为$\mathbb{P}(X_1 > i)$？
2. 对$\alpha = 1.5$，求$k_1, \dots, k_5$。为什么序列$k_n$被称为稀疏的？
3. 第0步之后，证明在哪里用到了$X_i \ge 0$？
:::
