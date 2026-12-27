---
title: 条件期望
---

把$[0, 1]$分成四个小格$[0, 0.2)$、$[0.2, 0.5)$、$[0.5, 0.7)$和$[0.7, 1]$，令$\mathcal{G}$为这些小格的并集构成的σ-代数。函数$\mathcal{G}$-可测，当且仅当它在每个小格上取常值。把每个小格$C$上的$f(x) = 1 + \sin 2\pi x + x$换成它的平均值$\frac{1}{m(C)} \int_C f \, dm$，如@fig:radn-conditional所示。新函数$g$是$\mathcal{G}$-可测的，并且对每个$G \in \mathcal{G}$都有$\int_G g \, dm = \int_G f \, dm$。它保留了$\mathcal{G}$能“看到的”$f$的信息。

::: figure fig:radn-conditional {fig=n6-radn-conditional width=0.95}
定义在$[0, 1]$上的函数$f(x) = 1 + \sin 2\pi x + x$，以及它在四个小格$[0, 0.2)$、$[0.2, 0.5)$、$[0.5, 0.7)$和$[0.7, 1]$上的平均值。平均值约为$1.650$、$2.044$、$1.050$和$1.156$。在每个小格上，$f$与它的平均值之间，高出和低下的面积相等。
:::

一般的σ-代数$\mathcal{G}$没有小格，但平均值的性质仍然适用。设$(X, \mathcal{A}, \mu)$是测度空间，$\mathcal{G} \subseteq \mathcal{A}$是σ-代数，且$\mu$在$\mathcal{G}$上是σ-有限的：即$X = \bigcup_n X_n$，其中$X_n \in \mathcal{G}$，且$\mu(X_n) < \infty$。

::: definition def:radn-conditional (条件期望)
设$f$关于$\mu$可积。给定$\mathcal{G}$，$f$的条件期望是一个$\mathcal{G}$-可测函数$g$，它关于$\mu$可积，并满足
$$ \int_G g \, d\mu = \int_G f \, d\mu \qquad (G \in \mathcal{G}) . $$ {#eq:radn-conditional}
记作$g = \mathbb{E}[f \mid \mathcal{G}]$。
:::

函数$\mathbb{E}[f \mid \mathcal{G}]$是**给定σ-代数后的条件期望**，这里给定的σ-代数是$\mathcal{G}$。若$\mathcal{G}$由一个可数划分生成，划分的小格为$Q_i$，且$0 < \mu(Q_i) < \infty$，则
$$ \mathbb{E}[f \mid \mathcal{G}] = \sum_i \Big( \frac{1}{\mu(Q_i)} \int_{Q_i} f \, d\mu \Big) \mathbf{1}_{Q_i} . $$
拉东-尼科迪姆定理一般情况下给出了它。

::: theorem thm:radn-conditional-exists (条件期望的存在性)
设$\mu$在σ-代数$\mathcal{G} \subseteq \mathcal{A}$上是σ-有限的，$f$关于$\mu$可积。则$f$关于$\mathcal{G}$的条件期望存在，且任意两个这样的条件期望都在$\mu$几乎处处相等。
:::

::: proof
设$\mu_{\mathcal{G}}$是$\mu$在$\mathcal{G}$上的限制。对$G \in \mathcal{G}$，令$\nu(G) = \int_G f \, d\mu$。这是$\mathcal{G}$（@ex:radn-signed-kinds）上的有符号测度，且$\nu \ll \mu_{\mathcal{G}}$。由@thm:radn-radon-nikodym在$(X, \mathcal{G}, \mu_{\mathcal{G}})$上可知，存在一个$\mathcal{G}$可测的$g$，关于$\mu_{\mathcal{G}}$可积，且满足$\nu(G) = \int_G g \, d\mu_{\mathcal{G}}$。对$\mathcal{G}$可测函数，关于$\mu_{\mathcal{G}}$和关于$\mu$的积分相等。这对简单函数显然成立，对其他函数则由@thm:mct-monotone推出。因此$g$满足@eq:radn-conditional。

如果$g$和$g'$都满足它，那么$G = \{g > g'\}$属于$\mathcal{G}$，且$\int_G (g - g') \, d\mu = 0$。由@prop:lint-zero-ae可知$\mu(G) = 0$。同理$\mu\{g' > g\} = 0$。
:::

同样的论证结合$G = \{g < 0\}$可得：当$f \ge 0$时，$\mathbb{E}[f \mid \mathcal{G}] \ge 0$几乎处处成立。$\mathcal{G}$上的条件是必需的。当$\mathcal{G} = \{\emptyset, \mathbb{R}\}$且$\mu = m$时，一个$\mathcal{G}$可测的$g$必定是常数，且只有当它为$0$时才可积。因此，对每个满足$\int f \, dm \ne 0$的$f$，@eq:radn-conditional都不成立。

::: proposition prop:radn-tower (塔式法则)
设$\mathcal{H} \subseteq \mathcal{G} \subseteq \mathcal{A}$为σ-代数，且$\mu$在$\mathcal{H}$上σ-有限，并设$f$可积。则$\mathbb{E}\big[ \mathbb{E}[f \mid \mathcal{G}] \bigm| \mathcal{H} \big] = \mathbb{E}[f \mid \mathcal{H}]$几乎处处成立。如果$f$是$\mathcal{G}$可测的，那么$\mathbb{E}[f \mid \mathcal{G}] = f$几乎处处成立。
:::

::: proof
由集合$X_n$（$\mathcal{H}$）包含于$\mathcal{G}$可知，$\mu$在$\mathcal{G}$上也σ-有限。对$H \in \mathcal{H}$，也有$H \in \mathcal{G}$，因此$\int_H \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int_H f \, d\mu = \int_H \mathbb{E}[f \mid \mathcal{H}] \, d\mu$。于是$\mathbb{E}[f \mid \mathcal{H}]$对函数$\mathbb{E}[f \mid \mathcal{G}]$满足@eq:radn-conditional，由@thm:radn-conditional-exists中唯一性即得第一个结论。如果$f$是$\mathcal{G}$可测的，那么$f$本身就满足@eq:radn-conditional。
:::

::: check chk:radn-conditional
1. 求$f(x) = x^2$在带勒贝格测度的$[0, 1]$上、由$[0, \frac12)$和$[\frac12, 1]$生成的$\mathcal{G}$条件下的$\mathbb{E}[f \mid \mathcal{G}]$。
2. $\mathbb{E}[f \mid \mathcal{A}]$是什么？当$\mu$是概率时，$\mathbb{E}[f \mid \{\emptyset, X\}]$是什么？
3. 证明 $\int \mathbb{E}[f \mid \mathcal{G}] \, d\mu = \int f \, d\mu$。
:::
