---
title: 代数闭包的存在性与唯一性
---

像$\mathbb{F}_p$或$\mathbb{F}_p(t)$这样的域，不在任何已知的代数闭域中，所以我们得自己构造一个。本节构造这样的域，并证明它在同构意义下唯一。

## 代数闭包

::: definition def:aclo-closure (代数闭包)
设$K$是一个域。$K$的**代数闭包**是这样一个扩张$L/K$：$L$在$K$上代数，且$L$是代数闭域。我们把$K$的一个代数闭包记为$\overline{K}$。
:::

::: lean def:aclo-closure
:::

由@prop:aclo-qbar-closed知，$\overline{\mathbb{Q}}$是$\mathbb{Q}$的代数闭包。因为$[\mathbb{C} : \mathbb{R}] = 2$，所以域$\mathbb{C}$是$\mathbb{R}$的代数闭包；但它不是$\mathbb{Q}$的代数闭包，因为$\pi$在$\mathbb{Q}$上不是代数的。

## 阿廷构造

一个根域只能给出一个多项式的根（@cor:rquo-root-exists）。为了一次得到每个多项式的根，阿廷为每个多项式取一个变量。

::: theorem thm:aclo-existence (每个域都有代数闭包)
设$K$是一个域。则$K$有一个代数闭包。
:::

::: proof
**步骤 1：为每个多项式取一个根。** 设$S$是$K[x]$中所有次数至少为 1 的首一多项式组成的集合。设$R = K[x_f : f \in S]$是多项式环，对每个$f \in S$都有变量$x_f$。设$I$是$R$中由元素$f(x_f)$生成的理想。

我们断言$I \neq R$。假设$1 \in I$。那么
$$ 1 = g_1 f_1(x_{f_1}) + \dots + g_n f_n(x_{f_n}) $$
对某些$f_1, \dots, f_n \in S$和$g_1, \dots, g_n \in R$成立。$g_i$只涉及有限多个变量。由@thm:splf-existence知，存在有限扩张$F/K$，使每个$f_i$在其中都有根$\alpha_i$。把$\alpha_i$代入$x_{f_i}$，其他变量都代入 0。这是一个环同态$R \to F$。它把每个$f_i(x_{f_i})$映为$f_i(\alpha_i) = 0$，所以右边变为 0，左边变为 1。这不可能，所以$I \neq R$。

由@prop:rquo-maximal-exists，$I$包含在$R$的一个极大理想$\mathfrak{m}$中。设$E_1 = R/\mathfrak{m}$。它是一个域；映射$K \to E_1$是单射，因为域同态都是单射。所以$E_1$是$K$的扩张。对每个$f \in S$，$x_f$的类$\bar x_f$满足$f(\bar x_f) = 0$，因为$f(x_f) \in \mathfrak{m}$。所以每个$f \in S$在$E_1$中有根。域$E_1$由$\bar x_f$中的元素在$K$上生成。这些元素都是代数的，所以由@thm:fext-algebraic-subfield知，$E_1$在$K$上代数。

**步骤 2：重复。** 对$E_1$用步骤 1 得到$E_2$，再对$E_2$用步骤 1 得到$E_3$，依此类推。这得到一个链$K \subseteq E_1 \subseteq E_2 \subseteq \cdots$，其中$E_n$上每个次数至少为 1 的多项式在$E_{n+1}$中都有根。令$E$为该链的并。它是一个域，因为任意两个元素都同属于某个$E_n$。

**步骤 3：$E$是代数闭包。** 每个$E_{n+1}$在$E_n$上代数，所以由@thm:fext-algebraic-tower和归纳法，每个$E_n$在$K$上代数。因此$E$在$K$上代数。设$f \in E[x]$的次数至少为 1。它的系数只有有限个，都在某个$E_n$中，所以$f$在$E_{n+1} \subseteq E$中有根。因此$E$是代数闭域。
:::

::: lean thm:aclo-existence
:::

@fig:aclo-artin说明了当$K = \mathbb{Q}$时步骤 1 的情形。

::: figure fig:aclo-artin {fig=a5-aclo-artin width=0.95}
$K = \mathbb{Q}$时的阿廷构造。左图：环$R$对每个首一多项式$f$（如$x^2 - 2$、$x^2 + 1$和$x^3 - x - 1$）都有一个变量$x_f$。理想$I$由元素$f(x_f)$生成。右图：在域$E_1 = R/\mathfrak{m}$中，类$\bar x_f$是$f$的根，所以每个有理多项式在$E_1$中都有根。
:::

极大理想$\mathfrak{m}$由佐恩引理给出，所以这个证明并没有具体描述$\overline{K}$。可以证明$E_1$已经代数闭，但证明更长。

::: pitfall pit:aclo-one-polynomial (一次只取一个多项式的根是不够的)
逐个取多项式的分裂域，对可数域可行，因为可数域的多项式可以排成序列（@exr:aclo-countable-construction）。对像$\mathbb{Q}(t_r : r \in \mathbb{R})$这样的域，多项式不能排成序列，以$\mathbb{N}$为指标的分裂域链永远无法包含全部多项式。环$R$能一次性处理所有多项式。
:::

## 扩展嵌入

唯一性来自一个关于嵌入的定理。第 2 章把一个同构从$K$延拓到$K(\alpha)$（@thm:splf-extension）。只要目标域是代数闭域，佐恩引理就能把它延拓到任意代数扩张。

::: theorem thm:aclo-uniqueness (嵌入的扩展与唯一性)
设$L/K$为一个代数扩张，设$C$为一个代数闭域，设$\sigma \colon K \to C$为一个域同态。

1. 存在同态$\tau \colon L \to C$，使所有$c \in K$都满足$\tau(c) = \sigma(c)$。
2. 如果此外$L$是代数闭域，且$C$在$\sigma(K)$上代数，那么每个这样的$\tau$都是同构。

特别地，如果$L$和$L'$是$K$的两个代数闭包，那么存在同构$L \to L'$，它在$K$上是恒等映射。
:::

::: proof
1. 设$P$是数对$(M, \rho)$的集合，其中$K \subseteq M \subseteq L$是中间域，$\rho \colon M \to C$是延拓$\sigma$的同态。$P$上的序定义为：当$M \subseteq M'$且$\rho'$延拓$\rho$时，$(M, \rho) \leq (M', \rho')$。集合$P$非空，因为它包含$(K, \sigma)$。链$(M_i, \rho_i)$有上界：$M_i$的并$M$是一个域，对它定义$\rho(a) = \rho_i(a)$（$a \in M_i$），这是良定义的同态。由佐恩引理（@thm:fld-zorn），$P$有极大元$(M, \rho)$。

假设 $M \neq L$，且设 $\alpha \in L \setminus M$。它关于 $M$是代数的，其最小多项式为 $m$。将 $\rho$应用于 $m$的系数（如第二章所述），得到的多项式 $m^\rho$在 $C$中有一个根 $\beta$，因为 $C$是代数闭域。由 @thm:splf-extension，$\rho$可扩展为一个同态 $M(\alpha) \to C$，且满足 $\alpha \mapsto \beta$。这与 $(M, \rho)$的最大性矛盾。因此 $M = L$，且 $\tau = \rho$。

2. $\tau(L)$ 是一个同构于 $L$ 的域，因此是代数闭域。设 $c \in C$。它在 $\sigma(K) \subseteq \tau(L)$ 上代数，所以由 @thm:aclo-closed-equiv，它在 $\tau(L)$ 上的最小多项式次数为 1。因此 $c \in \tau(L)$，且 $\tau$ 是满射。域同态都是单射，所以 $\tau$ 是同构。

对于最后一个命题，取 $C = L'$，令 $\sigma$ 为包含映射 $K \to L'$。域 $L'$ 在 $K$ 上代数，因此第 2 部分适用。
:::

::: lean thm:aclo-uniqueness
:::

定理中的同构并不唯一。对于 $K = \mathbb{R}$ 和 $L = L' = \mathbb{C}$，恒等映射和复共轭都是 $\mathbb{R}$ 上的同构。而 $\overline{\mathbb{Q}}$ 在 $\mathbb{Q}$ 上（@exr:aclo-galois-qbar）有不可数多个自同构。因此，$\overline{K}$ 所命名的代数闭包，只在相差一个我们不固定的同构的意义下唯一。

由第 1 部分，每个 $K$ 的代数扩张都在固定 $K$ 的条件下嵌入 $\overline{K}$。所以我们可以把它们都看成同一个域的子域。

## 有限域的代数闭包

对于 $K = \mathbb{F}_p$，它的代数闭包可以由其有限子域来描述，主要工具是 @thm:ffld-subfields。

::: proposition prop:aclo-fpbar ($\mathbb{F}_p$的代数闭包)
设$\Omega$是$\mathbb{F}_p$的代数闭包。

1. 对每个 $m \geq 1$，$\Omega$ 恰有一个含 $p^m$ 个元素的子域，即多项式 $x^{p^m} - x$ 的根的集合。称它为 $\mathbb{F}_{p^m}$。
2. $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$当且仅当$m \mid n$。
3. $\Omega$是链$\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$的并集。
:::

::: proof
1. 多项式 $x^{p^m} - x$ 在 $\Omega$ 上一分为完全，其导数为 $-1$，因此它有 $p^m$ 个互异的根。由 @thm:ffld-existence，这些根构成一个域。任一含 $p^m$ 个元素的子域 $F$ 都满足 $a^{p^m} = a$，对所有 $a \in F$ 成立，因为 $F^\times$ 的阶为 $p^m - 1$。所以 $F$ 包含于这组根中，而两个集合大小相同。
2. 由 @thm:ffld-subfields，对 $\mathbb{F}_{p^n}$ 适用，因为两个域都包含在 $\Omega$ 中，并且每个域都是其大小的唯一子域。
3. 由第2部分可知，这些域构成一个链，因为$n! \mid (n + 1)!$。设$\alpha \in \Omega$。它在$\mathbb{F}_p$上是代数的，次数为$m$，因此$\mathbb{F}_p(\alpha)$有$p^m$个元素，且等于$\mathbb{F}_{p^m}$（由第1部分）。由于$m \mid m!$，第2部分给出$\alpha \in \mathbb{F}_{p^{m!}}$。
:::

::: lean prop:aclo-fpbar
:::

@fig:aclo-fpbar 展示了第 3 部分的链，以及 $m \mid 12$ 时的子域 $\mathbb{F}_{p^m}$。

::: figure fig:aclo-fpbar {fig=a5-aclo-fpbar width=0.95}
左图：域 $\mathbb{F}_{p^{n!}}$ 构成的链 $\mathbb{F}_p \subset \mathbb{F}_{p^2} \subset \mathbb{F}_{p^6} \subset \mathbb{F}_{p^{24}} \subset \mathbb{F}_{p^{120}}$，其并为 $\overline{\mathbb{F}}_p$。右图：当 $m \mid 12$ 时的子域 $\mathbb{F}_{p^m}$，按整除关系排序。其中每个子域都包含在 $\mathbb{F}_{p^{24}}$ 中，因而也在这个链中。
:::

这个命题也用来计数元素。元素 $\Omega$ 在 $\mathbb{F}_2$ 上的次数恰好为 6，当且仅当它属于 $\mathbb{F}_{64}$，但不属于任何真子域 $\mathbb{F}_8$、$\mathbb{F}_4$、$\mathbb{F}_2$。因为 $\mathbb{F}_8 \cap \mathbb{F}_4 = \mathbb{F}_2$，这样的元素有 $64 - 8 - 4 + 2 = 54$ 个。每个在 $\mathbb{F}_2$ 上不可约的六次多项式有 6 个这样的根，所以有 $54/6 = 9$ 个不可约六次多项式。

域 $\Omega$ 是可数的，因为它是可数多个有限集的并（@prop:card-countable-union）。它的非零元素都是单位根，因为每个非零 $a \in \mathbb{F}_{p^m}$ 都满足 $a^{p^m - 1} = 1$。

## 通向无限伽罗瓦理论

第 12 章研究代数闭包的自同构。对于 $\Omega = \overline{\mathbb{F}}_p$，弗罗贝尼乌斯映射 $\operatorname{Fr}(a) = a^p$ 是 $\Omega$ 上固定 $\mathbb{F}_p$ 的自同构，它限制在每个 $\mathbb{F}_{p^n}$ 上生成 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$（@thm:ffld-galois-cyclic）。但 $\operatorname{Fr}$ 的各次幂并不给出 $\Omega$ 的全部自同构，第 12 章会说明这一点。

::: check chk:aclo-closure
1. $\mathbb{C}$是$\mathbb{Q}(i)$的代数闭包吗？$\overline{\mathbb{Q}}$是吗？
2. 在阿廷对 $K = \mathbb{F}_2$ 的构造中，写出次数为 1 和 2 的首一多项式的变量名。哪些类 $\bar x_f$ 属于 $\mathbb{F}_2$？
3. 找出最小的$n$，使得$\mathbb{F}_{p^{n!}}$包含$\mathbb{F}_{p^{5}}$、$\mathbb{F}_{p^8}$和$\mathbb{F}_{p^9}$。
:::
