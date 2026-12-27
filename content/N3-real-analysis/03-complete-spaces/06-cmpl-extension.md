---
title: 将映射延拓到完备化
---

定义在稠密集上的函数，往往能唯一地自然延拓到整个空间。有理数上的函数$q \mapsto 2^q$由根式和幂运算定义，它在接近$\sqrt 2$的有理数处的取值提示出$2^{\sqrt 2}$的值。本节说明这种延拓在什么条件下存在且唯一；这个条件就是一致连续。

度量空间之间的映射$f \colon A \to Y$是[一致连续]{.idx}的，当且仅当对每个$\varepsilon > 0$，存在$\delta > 0$，使得对所有满足$d(a, a') < \delta$的$a, a' \in A$，都有$d_Y(f(a), f(a')) < \varepsilon$。对实值函数而言，这就是@def:uniformly-continuous，第5章将一般地研究这类映射。每个等距嵌入都是一致连续的，取$\delta = \varepsilon$即可。这里我们需要它们的一个性质：一致连续映射把柯西序列映为柯西序列。事实上，若$(a_n)$是柯西序列，$\delta$属于$\varepsilon$，则当$m$和$n$足够大时$d(a_m, a_n) < \delta$成立，因此$d_Y(f(a_m), f(a_n)) < \varepsilon$。

::: theorem thm:cmpl-extension (一致连续映射的延拓)
设$A$是度量空间$X$中的稠密子集，$Y$是完备度量空间，$f \colon A \to Y$一致连续。则存在唯一的一致连续映射$g \colon X \to Y$，使得对每个$a \in A$都有$g(a) = f(a)$。对每个$x \in X$和每个满足$a_n \to x$的序列$a_n \in A$，
$$ g(x) = \lim_{n \to \infty} f(a_n) . $$
:::

::: proof
设$x \in X$。由于$A$稠密，由@thm:mtop-closure-limits可得序列$a_n \in A$，满足$a_n \to x$。由@prop:cmpl-cauchy-bounded，这个序列是柯西序列，从而$(f(a_n))$是$Y$中的柯西序列；又因$Y$完备，所以它有极限。该极限与所取的序列无关。若还有$b_n \to x$且$b_n \in A$，则交错序列$a_1, b_1, a_2, b_2, \dots$收敛于$x$。因此它在$f$下的像收敛，而它的两个子列$(f(a_n))$和$(f(b_n))$有相同的极限。我们把这个极限定义为$g(x)$。当$x \in A$时，常数序列给出$g(x) = f(x)$。

映射$g$是一致连续的。设$\varepsilon > 0$，并设$\delta$属于$\varepsilon$，取$f$。设$d(x, x') < \delta$，在$A$中选取$a_n \to x$和$a'_n \to x'$。则$d(a_n, a'_n) \to d(x, x') < \delta$，所以当$n$足够大时$d(a_n, a'_n) < \delta$成立，进而$d_Y(f(a_n), f(a'_n)) < \varepsilon$。取极限得$d_Y(g(x), g(x')) \le \varepsilon$。因此当$g$时，$\delta$属于$2\varepsilon$。

为证唯一性，设$h \colon X \to Y$是一致连续的，且在$A$上满足$h = f$。若$a_n \to x$且$a_n \in A$，则当$n$足够大时，由$d(a_n, x) < \delta$得$d_Y(h(a_n), h(x)) < \varepsilon$，所以$h(a_n) \to h(x)$。但$h(a_n) = f(a_n) \to g(x)$。因此$h(x) = g(x)$。
:::

::: lean thm:cmpl-extension
:::

唯一性的证明只用到$h$保持序列极限。因此，即使在第五章的连续映射中，延拓也是唯一的。若没有一致连续性，定理就不成立，下例即说明这一点。

::: example ex:cmpl-no-extension (没有延拓的连续映射)
1. 在$A = \mathbb{Q}$上，它是$\mathbb{R}$的稠密子集，令$f(q) = 0$为$q < \sqrt 2$时的值，$f(q) = 1$为$q > \sqrt 2$时的值。每个有理数都有一个以它为中心的区间，在该区间上$f$为常数，因此$f$保持$\mathbb{Q}$中序列的极限。但$\sqrt 2$从下方和从上方逼近所得的序列，在$f$下的极限分别为$0$和$1$，所以没有任何延拓能在$\sqrt 2$处保持极限。
2. 在$A = (0, 1]$上，它是$[0, 1]$的稠密子集，函数$f(x) = 1/x$是连续的；它不能延拓为定义在$[0, 1]$上、取实值且保持极限的函数，因为$f(1/n) = n$没有极限。
:::

## 2的幂

延拓定理定义实数指数的幂。对有理数 $q = k/m$，其中 $m \ge 1$，令 $2^q$ 为 $2^k$ 的正的 $m$ 次方根（@thm:reals-nth-root）。它不依赖于 $q$ 写成分数的方式，并且 $q < r$ 的运算规则 $2^{q + r} = 2^q 2^r$ 和 $2^q < 2^r$ 对有理指数成立。

::: example ex:cmpl-power-extension (把 $2^q$ 推广到实数指数)
在 $[0, 1]$ 的稠密子集 $A = \mathbb{Q} \cap [0, 1]$ 上，映射 $q \mapsto 2^q$ 是一致连续的。首先，$2^{1/n} \le 1 + \tfrac1n$，因为由二项式定理 $(1 + \tfrac1n)^n \ge 1 + n \cdot \tfrac1n = 2$。现在设 $p < q$ 是 $[0, 1]$ 中有理数，且 $q - p < \tfrac1n$。那么
$$ 0 < 2^q - 2^p = 2^p (2^{q - p} - 1) < 2 \big(2^{1/n} - 1\big) \le \tfrac2n . $$
因此 $\delta = \tfrac1n$ 属于 $\varepsilon = \tfrac2n$。由 @thm:cmpl-extension，在 $[0, 1]$ 上恰好有一个一致连续函数，它在有理点处与 $2^q$ 相等，如 @fig:cmpl-extension 所示。它在 $x$ 处的值是对任意有理数 $a_n \to x$，$2^{a_n}$ 的极限。
:::

::: figure fig:cmpl-extension {fig=n3-cmpl-extension width=0.45}
$2^q$ 在 $[0, 1]$ 的有理数 $q$ 处的值（分母不超过 $12$），用点表示。这些点位于同一条曲线上，即延拓 $2^x$ 的图象，它填满了这些点之间的空隙。
:::

同样的论证在每个有界区间上都成立，并对每个实数 $x$ 给出 $2^x$。N1 改用 $2^x = \exp(x \ln 2)$ 来定义（@def:real-power）。函数 $\exp(x \ln 2)$ 在有理点处与 $2^q$ 一致，并且在 $[0, 1]$ 上一致连续，因此由定理的唯一性部分可知，两种定义一致。

## 完备化的唯一性

现在我们来证明 @thm:cmpl-completion-exists 的第 2 部分。设 $(Y, j)$ 是 $X$ 的一个完备化。映射 $f = j \circ \iota^{-1}$ 定义在 $\widehat{X}$ 的稠密子集 $\iota(X)$ 上，取值于完备空间 $Y$。它是等距嵌入，因此是一致连续的。由 @thm:cmpl-extension，它可以延拓为映射 $\varphi \colon \widehat{X} \to Y$，满足 $\varphi \circ \iota = j$，并且 $\varphi$ 是唯一的。映射 $\varphi$ 是等距嵌入：对 $\xi, \eta \in \widehat{X}$，选取 $\iota(x_n) \to \xi$ 和 $\iota(y_n) \to \eta$。于是
$$ d_Y(\varphi(\xi), \varphi(\eta)) = \lim d_Y(j(x_n), j(y_n)) = \lim d(x_n, y_n) = \lim \widehat{d}(\iota(x_n), \iota(y_n)) = \widehat{d}(\xi, \eta) . $$
它的像 $\varphi(\widehat{X})$ 与 $\widehat{X}$ 全等，因此是完备的，并且在 $Y$ 中由 @thm:cmpl-closed-subspace 关闭。它包含稠密集 $j(X)$，所以也包含 $j(X)$ 的闭包，即 $Y$。因此 $\varphi$ 是满射，且是等距映射。

::: check chk:cmpl-extension
1. 函数 $f(q) = q^2$ 在 $\mathbb{Q}$ 上能否延拓为 $\mathbb{R}$ 上的一致连续函数？它在 $\mathbb{Q} \cap [0, 1]$ 上能否延拓？
2. 证明 $f(x) = \sin(1/x)$ 在 $(0, 1]$ 上不能连续延拓到 $[0, 1]$。
3. 设 $f \colon A \to Y$ 是 $X$ 的稠密子集 $A$ 到完备空间 $Y$ 的等距嵌入。证明它的延拓 $g$ 是 $X$ 的等距嵌入。
:::
