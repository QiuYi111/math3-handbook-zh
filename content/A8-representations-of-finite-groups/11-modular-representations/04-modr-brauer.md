---
title: Brauer 特征
---

在特征$p$下，$k[G]$-模的迹是不好的不变量。例如，$1$在$k^p$上的迹为$0$。Brauer 把特征值提升到$\mathbb{C}$，在那里相加。

## 提升单位根

设$|G| = n = p^am$且$p \nmid m$，并设$\zeta = e^{2\pi i/n}$。设$P$为$\mathbb{Q}$上次数最小的首一多项式，满足$P(\zeta) = 0$。由@prop:bpq-rational知它具有整数系数。设$f$为$P$模$p$的一个首一不可约因式，并设$F = \mathbb{F}_p[x]/(f)$。本章其余部分固定这一选择。

$\mathbb{Z}[\zeta]$的每个元素都是某个$h \in \mathbb{Z}[x]$的$h(\zeta)$。令$\theta(h(\zeta)) = \bar h(\bar x)$，其中$\bar h$是$h$模$p$，而$\bar x$是$x$在$F$中的类。这是良定义的。如果$h(\zeta) = 0$，则$P$整除$h$，且因$P$是首一的，商属于$\mathbb{Z}[x]$。所以$f$整除$\bar h$。于是$\theta: \mathbb{Z}[\zeta] \to F$是满射环同态。设$\mathfrak{p}$为其核，并设$R$为满足$a, b \in \mathbb{Z}[\zeta]$和$b \notin \mathfrak{p}$的$a/b$组成的集合。则$\theta(a/b) = \theta(a)/\theta(b)$把$\theta$延拓到$R$。

设$\mu_m$为复数$m$次单位根群。则$\theta$在$\mu_m$上是单射。事实上，$\prod_{j=1}^{m-1}(1 - \zeta_m^j) = m$是$(x^m - 1)/(x - 1)$在$1$处的值，其中$\zeta_m = \zeta^{p^a}$。由于$\theta(m) \ne 0$，没有因式$1 - \zeta_m^j$在$\mathfrak{p}$中，所以对$0 < j < m$有$\theta(\zeta_m^i) \ne \theta(\zeta_m^{i+j})$。所以$F$有$m$个不同的$x^m - 1$的根，即像$\theta(\mu_m)$。设$\iota$为$\theta: \mu_m \to \theta(\mu_m)$的逆。

这里$p$不必整除$|G|$。对于$|G| = 7$，$\Phi_7 \equiv (x^3 + x + 1)(x^3 + x^2 + 1)$模$2$，与@prop:irrt-cyclotomic-mod-q一致，因为$2$模$7$的阶为$3$。取$f = x^3 + x + 1$得$F = \mathbb{F}_8$，而$\iota$把$\bar x^j$映到$\zeta^j$（@fig:modr-lift）。

::: figure fig:modr-lift {fig=a8-modr-lift width=0.9}
$x^7 - 1$在$\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$中的七个根写成位向量，通过$\bar x^j \mapsto \zeta^j$与圆上的七次单位根对应。
:::

## Brauer 特征

设$k$是一个包含$F$的域。设$V$是$k[G]$-模，且$g$在$p$上正则。$g$的阶整除$m$，所以$\rho(g)$是$x^m - 1$的一个根。这个多项式在$F$中有$m$个不同的根。因此$\rho(g)$是可对角化的，其特征值为$\lambda_1, \dots, \lambda_d$，位于$\theta(\mu_m)$中。

::: definition def:modr-brauer-character (Brauer 特征)
$V$的 **Brauer 特征** 是定义在$G$的$p$-正则元素上的函数$\varphi_V(g) = \iota(\lambda_1) + \dots + \iota(\lambda_d)$。
:::

::: lean def:modr-brauer-character
:::

它是类函数，且$\varphi_V(1) = \dim V$。子模$U$给出一个基，使$\rho(g)$呈块三角，所以$\varphi_V = \varphi_U + \varphi_{V/U}$。因此$\varphi_V$是各合成因子的 Brauer 特征之和。$F$的子域上的模，例如$\mathbb{F}_p$，先将其标量扩张到$F$。

对于$G = C_7 = \langle g \rangle$和$p = 2$，模块$F$，其中$g$充当$\bar x$，给出$\varphi(g^j) = \zeta^j$。相同的空间$F$在$\mathbb{F}_2$上是一个维度为$3$的简单$\mathbb{F}_2[G]$-模。在$F$上，$g$的特征值为$\bar x$、$\bar x^2$和$\bar x^4$，因此$\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$。该模定义在$\mathbb{F}_2$上，其布拉特征不是实数。

## 模 p 约化

一个表示$\rho: G \to \mathrm{GL}_d(\mathbb{C})$可以用矩阵给出，这些矩阵的元素在$R$中。这基于两个我们不加证明的事实[@serre1977，第二部分和第三部分]。第一，$\rho$等价于$\mathbb{Q}(\zeta)$上的一个表示。第二，$\mathbb{Q}(\zeta)$-空间有一个基，这个基的$R$-生成是$G$-不变的。

::: definition def:modr-reduction (模 p 约化)
设$\rho$的矩阵在$\mathrm{GL}_d(R)$中。那么$\bar\rho = \theta \circ \rho: G \to \mathrm{GL}_d(F)$是表示$\rho$的**模 p 约化**。它的模是$F^d$，或者对$k \supseteq F$来说，是$k^d$。
:::

::: lean def:modr-reduction
:::

::: proposition prop:modr-reduction-character (约化的 Brauer 特征) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
对每一个$p$-正则$g$，$\varphi_{\bar\rho}(g) = \chi_\rho(g)$。
:::

::: proof
$\rho(g)$的特征多项式是$c(x) = \prod_i(x - \varepsilon_i)$，其中$\varepsilon_i \in \mu_m$。它的系数在$R$中。对它们应用$\theta$。因为$\theta$是环同态，结果就是$\bar\rho(g)$的特征多项式，即$\prod_i(x - \theta(\varepsilon_i))$。所以$\bar\rho(g)$的特征值是$\theta(\varepsilon_i)$，并且$\varphi_{\bar\rho}(g) = \sum_i\varepsilon_i = \chi_\rho(g)$。
:::

一个表示有许多$R$-形式，它们的约化不一定同构。当$C_2$、$p = 2$时，平凡模加符号模，以及$\mathbb{Z}^2$的置换模，是$1 + \operatorname{sgn}$的两个$R$-形式。它们的约化分别是$k \oplus k$和$J_2$。它们的组分因子相同。

::: theorem thm:modr-brauer-nesbitt (Brauer 与 Nesbitt) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
设$k \supseteq F$是代数闭的。简单$k[G]$-模的 Brauer 特征在$\mathbb{C}$上线性无关。因此，两个$k[G]$-模有相同的组分因子，当且仅当它们的 Brauer 特征相同。
:::

我们不加证明地使用它。@exr:modr-brauer-nesbitt提示了一个证明。当@prop:modr-reduction-character成立时，$\bar\rho$的组分因子只依赖于$\chi_\rho$。

在$\mathbb{R}$上，不可约特征要用四元数来实现（本卷第 10 章解释了 Schur 指数）。在有限域上，这不会发生。简单$\mathbb{F}_q[G]$-模的自同态环是一个有限除环，所以由@thm:csa-little-wedderburn，它是一个域。所以@thm:artw-artin-wedderburn中$\mathbb{F}_q[G]/J$的每个因子都是某个有限域上的矩阵环。

::: check chk:modr-brauer
1. 设$C_7$的每个元素在$V = \mathbb{F}_2^2$上作为恒等作用。求$\varphi_V(1)$以及$1$在$V$上的迹。
2. 对于$p = 3$和$|G| = 8$，会得到哪个域$F$？
3. 若$p \nmid |G|$，Brauer 特征定义在$G$的哪些元素上？@prop:modr-reduction-character在那里给出什么？
:::
