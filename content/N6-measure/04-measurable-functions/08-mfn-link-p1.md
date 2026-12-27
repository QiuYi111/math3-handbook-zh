---
title: 链接：随机变量及其分布律
---

P1 用随机变量、它们的分布律和它们的分布函数建立了概率概念。本节用本章的语言重新阐述这三个概念。后面的章节不依赖本节。

## 测度语言中的随机变量 {#sec:mfn-probability link=P1}

### 随机变量是可测函数

随机变量（@def:random-variable）是概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的可测映射$X : \Omega \to \mathbb{R}$，这里的可测是指@def:mfn-measurable的意义，其中$\mathcal{F}$定义在$\Omega$上，而$\mathbb{R}$上取博雷尔集。P1证明了半直线已经足够，@prop:rv-halflines。这就是用集合$\{X \le x\}$代替集合$\{f > t\}$后的@prop:mfn-test-sets。

本章的定理就给出了P1的工作规则。若$X$和$Y$是随机变量，则对每个博雷尔函数$g$，$X + Y$、$XY$、$\max(X, Y)$和$g(X)$也是随机变量，这由@thm:mfn-operations和@prop:mfn-composition可得。若$X_1, X_2, \dots$是随机变量，则$\sup_n X_n$和$\limsup_n X_n$是取值于$\overline{\mathbb{R}}$（@thm:mfn-limits）的随机变量。序列收敛的点集是一个事件（@exr:mfn-convergence-set），因此几乎处处收敛定义（@def:almost-sure-convergence）中的概率是有意义的。

### 定律是像测度

$X$的定律是$\mu_X(B) = \mathbb{P}(X \in B)$（@def:distribution）。由于$\{X \in B\} = X^{-1}(B)$，
$$ \mu_X = X_*\mathbb{P} , $$
它是$\mathbb{P}$在$X$下的像。由@prop:mfn-image-measure知，它是$\mathbb{R}$的博雷尔集上的概率测度。由同一命题，对博雷尔函数$g$，$g(X)$的分布律是
$$ \mu_{g(X)} = (g \circ X)_*\mathbb{P} = g_*\mu_X . $$
所以，$g(X)$的分布律只依赖于$g$和$X$的分布律，而不依赖于空间$\Omega$。例如，设$U$在$[0, 1]$上均匀分布，即$\mu_U = m$在$[0, 1]$上。则$U^2$的分布律是$m$在$x \mapsto x^2$下的像。这就是@fig:mfn-image中的测度$\nu$，它在$(0, 1]$上具有密度$\frac{1}{2\sqrt{y}}$（@def:density）。

$X$的分布函数是$F_X(x) = \mu_X((-\infty, x])$（@def:distribution-function）。因此，它是测度$\mu_X$的分布函数，按照第三章的意义。@sec:mfn-image的分布函数$\lambda_X$是$|X|$的尾部：
$$ \lambda_X(t) = \mathbb{P}(|X| > t) = 1 - F_{|X|}(t) . $$
P1中的逆变换（@thm:inverse-transform）就是@sec:mfn-image中的陈述$G_*m = \mu_F$：分位数函数$G$把$(0, 1)$上的均匀分布变为分布函数为$F$的分布。

### 几乎必然收敛近似于一致收敛

一个概率空间具有有限测度，因此可应用艾戈罗夫定理。若$X_n \to X$几乎必然成立，则对每个$\varepsilon > 0$，存在一个事件$A$，其测度为$\mathbb{P}(A) > 1 - \varepsilon$，且在该事件上$X_n \to X$一致收敛。于是对每个$\delta > 0$，存在一个$N$，其测度为$|X_n - X| < \delta$，在$A$上对所有$n \ge N$都满足$\mathbb{P}(|X_n - X| \ge \delta) \le \varepsilon$，故在$n \ge N$上成立。这再次证明了几乎必然收敛意味着概率收敛（@prop:as-implies-probability）。打字机序列@ex:lln-typewriter在任何点都不收敛，因此艾戈罗夫定理对其无作用。

::: check chk:mfn-link-p1
1. 设$U$在$[0, 1]$上均匀分布，并设$X = 2U$。把$X$的分布律写成像测度，并求$\mu_X([0, 1])$。
2. 设$X$以概率$\frac12$取值$1$和$-1$。求$X^2$的分布律。
:::
