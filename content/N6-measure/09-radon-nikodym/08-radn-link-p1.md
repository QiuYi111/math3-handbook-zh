---
title: 链接：密度与条件期望
---

P1 用黎曼积分定义密度，并且只证明了广义条件期望的唯一性。本节说明这两者都是测度的导数，并证明了 P1 留下的存在性问题。这里的$X$是概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量，而不是测度空间中的集合。

## 概率论中的导数 {#sec:radn-probability link=P1}

### 密度是导数

设$X$是概率空间$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量，其分布为$\mu_X(B) = \mathbb{P}(X \in B)$（@def:distribution）。若$f$是$X$在@def:density意义下的密度，则由@thm:lint-riemann和@thm:lint-improper，$\mu_X$与$f \cdot m$是有限测度，且在每个半直线$(-\infty, x]$上取值相等。由@cor:salg-line知二者相等。所以
$$ f = \frac{d\mu_X}{dm} . $$
这引出一般定义：$X$有密度，当且仅当$\mu_X \ll m$；此时密度是$\frac{d\mu_X}{dm}$的任意一个版本。由@thm:radn-radon-nikodym可知它存在。由@prop:lint-translation和@prop:radn-chain-rule，对每个博雷尔函数$h \ge 0$，有$\mathbb{E}[h(X)] = \int h \, d\mu_X = \int h f \, dm$。

::: example ex:radn-square-uniform (一个均匀数的平方)
设$U$在$[0, 1]$上服从均匀分布，$X = U^2$。对$0 \le t \le 1$，$F_X(t) = \mathbb{P}(U \le \sqrt t) = \sqrt t = \int_0^t \frac{ds}{2 \sqrt s}$。所以$\frac{d\mu_X}{dm}(t) = \frac{1}{2 \sqrt t}$在$(0, 1]$上成立，其余处为$0$。该密度在$0$附近无界，但仍然可积，且@fig:radn-density把它表示为比值$\mu_X(I) / m(I)$的极限。
:::

::: figure fig:radn-density {fig=n6-radn-density width=0.95}
$U$在$[0, 1]$上服从均匀分布时$X = U^2$的分布。左图：分布函数$F_X(t) = \sqrt t$。右图：密度$\frac{1}{2 \sqrt t}$，并以长度$2^{-4}$的二进区间上的比值$\mu_X(I) / m(I)$作为阶梯。第一级阶梯的高度为$4$，密度在$0$附近无界。
:::

分布不一定有密度。离散分布由可数集承载，康托测度则是一个既无点质量又无密度的分布。由@prop:radn-line-decomposition，每个分布都是绝对连续部分、奇异连续部分和原子部分之和。

### 给定随机变量的条件期望

现在我们证明@thm:conditional-expectation-exists的存在性部分。设$X$为随机变量，$Y$可积。对博雷尔集$B \subseteq \mathbb{R}$，令
$$ \nu(B) = \mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] . $$
映射$\lambda(E) = \mathbb{E}[Y \mathbf{1}_E]$是$\mathcal{F}$（@ex:radn-signed-kinds）上的有符号测度$Y \cdot \mathbb{P}$，且$\nu(B) = \lambda(\{X \in B\})$。在$X$下的原像保持不交并，因此$\nu$是$\mathcal{B}(\mathbb{R})$上的有符号测度。若$\mu_X(B) = 0$，则$Y \mathbf{1}_{\{X \in B\}} = 0$几乎必然成立，故$\nu(B) = 0$。因此$\nu \ll \mu_X$，且$\mu_X$有限。由@thm:radn-radon-nikodym可得博雷尔函数$g$，关于$\mu_X$可积，且满足$\nu(B) = \int_B g \, d\mu_X$。由@prop:lint-translation取$T = X$，$Z = g(X)$可积，且
$$ \int_B g \, d\mu_X = \int (g \mathbf{1}_B) \circ X \, d\mathbb{P} = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}] . $$
所以 $\mathbb{E}[Y \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \mathbf{1}_{\{X \in B\}}]$ 对每个博雷尔 $B$ 成立，且 $Z$ 是 $Y$ 关于 $X$ 的条件期望（@def:ce-general）。

集合$\{X \in B\}$构成由$X$生成的σ-代数$\sigma(X) \subseteq \mathcal{F}$。所以$Z$对$\mathcal{G} = \sigma(X)$也满足@eq:radn-conditional，且$\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid \sigma(X)]$几乎必然成立。上述证明还说明更多：条件期望是$X$的博雷尔函数，即$\frac{d\nu}{d\mu_X}$在$X$处取的导数值。P1 中塔式法则@thm:tower-rule的第一个公式$\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$是@prop:radn-tower在$\mathcal{G} = \sigma(X)$和$\mathcal{H} = \{\emptyset, \Omega\}$时的特例。

::: check chk:radn-link-p1
1. 设$X$在$\{0, 1\}$上服从均匀分布，$Y = 2X + 1$。求$B = \{1\}$时的$\nu(B)$，以及$0$和$1$两点处的$g = \frac{d\nu}{d\mu_X}$。
2. 设$U$在$(0, 1)$上服从均匀分布，$X = -\ln U$。求$\frac{d\mu_X}{dm}$。
3. 一个服从分布$\frac12 \delta_0 + \frac12 \mu_c$的随机变量具有密度吗？
:::
