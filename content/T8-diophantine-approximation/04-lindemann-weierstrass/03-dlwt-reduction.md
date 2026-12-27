---
title: 化为整数与完整的共轭集合
---

假设$e^{\sqrt2} + e^{\sqrt3} = 0$。由于$\sqrt2$和$-\sqrt2$有相同的代数性质，我们希望也能使用关系式$e^{-\sqrt2} + e^{\sqrt3} = 0$。但这是不允许的。把$\sqrt2$映到$-\sqrt2$的数域自同构不连续，也不保持$e^x$。不过我们可以像第 4.1 节那样，把关系式乘以共轭和。其中一个因子的值为零，这就够了。

## 约化后的关系式

::: definition def:dlwt-complete (完整形式和)
形式$C$称为*完整的*，如果它的系数都是有理整数，指数都是代数数，并且互为共轭的指数有相同的系数。最后一个条件是说：若$\alpha$是$C$的指数，$\alpha'$是$\alpha$在$\mathbb{Q}$上的共轭，则$\alpha'$也是$C$的指数，且系数相同。
:::

例如，$5 - 2[2\sqrt2] - 2[-2\sqrt2]$是完整的，$[\sqrt2] - [-\sqrt2]$不是。指数$0$是允许的。它是自身唯一的共轭，所以它的系数可以是任意整数。

::: proposition prop:dlwt-reduction (化为完整的形式和) {lean="none: a step of the proof on paper"}
设$A \neq 0$是形式和，系数和指数都是代数数，并且$\operatorname{ev}(A) = 0$。那么存在完整形式和$C = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n]$，它满足$\operatorname{ev}(C) = 0$，有$n \geq 2$个互不相同的指数，且各系数是满足$\beta_i \neq 0$的整数。
:::

证明中乘两次：先对系数的共轭乘，再对指数的共轭乘。每次相乘后检查三件事：形式和不为零，值为零，系数是有理数。

::: proof
*系数的乘积。* 设$K \subset \mathbb{C}$是$\mathbb{Q}$上的伽罗瓦扩张，且包含$A$的所有系数。这样的域存在：把系数及其所有共轭都添进去。设$G$是它的伽罗瓦群。对$\sigma \in G$，以及系数都在$K$中的形式和$E$，令$E^\sigma$表示这样的形式和：对它的系数作用$\sigma$，指数不变。由于$\sigma$是$K$的自同构，有$(EE')^\sigma = E^\sigma E'^\sigma$。令
$$ B_0 = \prod_{\sigma \in G}A^\sigma . $$

- $B_0 \neq 0$。每个$A^\sigma$都不为零，因为当$\beta \neq 0$时，$\sigma(\beta) \neq 0$。现在应用@lem:dlwt-no-zero-divisors。
- $\operatorname{ev}(B_0) = 0$。由@eq:dlwt-value，$B_0$的值是各因子的值的乘积。当$\sigma = \operatorname{id}$时，那个因子是$A$，它的值为零。
- $B_0$的系数是有理数。对于$\tau \in G$，我们有$B_0^\tau = \prod_\sigma A^{\tau\sigma} = B_0$，因为$\tau\sigma$在$G$上运行当且仅当$\sigma$运行。所以$B_0$的每个系数都被$G$固定，并且由@thm:ftgt-galois-equiv知它是有理数。

设$B$为$B_0$乘以其各系数的公分母。则$B \neq 0$的系数为整数，且其值为零。

*指数的乘积。* 设$L \subset \mathbb{C}$是$\mathbb{Q}$上的伽罗瓦扩张数域，且包含$B$的指数。设$H$为其伽罗瓦群。对于$\rho \in H$和指数在$L$中的形式和$E$，令$E_\rho$为把每个指数$\alpha$换成$\rho(\alpha)$而系数不变的形式和。由于$\rho$是单射，不同指数仍互不相同。由$\rho(\alpha + \alpha') = \rho(\alpha) + \rho(\alpha')$得$(EE')_\rho = E_\rho E'_\rho$。令
$$ C = \prod_{\rho \in H}B_\rho . $$

- $C \neq 0$，因为每个$B_\rho$的非零系数都与$B$的相同，且没有零因子。
- $\operatorname{ev}(C) = 0$，因为关于$\rho = \operatorname{id}$的因子是$B$。
- $C$的系数都是整数，因为所有因式的系数都是整数。

*$C$是完整的。* 对$\tau \in H$，有$C_\tau = \prod_\rho B_{\tau\rho} = C$。$\tau(\alpha)$在$C_\tau$中的系数等于$\alpha$在$C$中的系数。所以$\alpha$和$\tau(\alpha)$在$C$中的系数相同。由@prop:ftgt-orbit-minpoly，$\alpha$在$\mathbb{Q}$上的共轭是满足$\tau \in H$的$\tau(\alpha)$。因此共轭指数有相等的系数。

*至少有两项。* $C$有一项，因为$C \neq 0$。若$C = \beta[\alpha]$且$\beta \neq 0$，则其值为$\beta e^\alpha \neq 0$。所以$n \geq 2$。
:::

已知为零的只有关于$\sigma = \operatorname{id}$和$\rho = \operatorname{id}$的因式。对其他因式的值不加判断。第一个乘积可能改变指数：指数变成原有指数之和。因此，域$L$在第一个乘积之后选取。@fig:dlwt-reduction展示了一个形式和的两个乘积。

::: figure fig:dlwt-reduction {fig=t8-dlwt-reduction width=0.95}
$A = 1 - \sqrt2[\sqrt2]$的两个乘积。第一个使系数变为有理数，第二个使指数集变得完整。
:::

::: example ex:dlwt-both-products (同一个和的两个乘积)
设$A = 1 - \sqrt2[\sqrt2]$。系数属于$K = \mathbb{Q}(\sqrt2)$，共有两个自同构。第一个乘积是$B = (1 - \sqrt2[\sqrt2])(1 + \sqrt2[\sqrt2]) = 1 - 2[2\sqrt2]$。此时指数$0$和$2\sqrt2$属于$L = \mathbb{Q}(\sqrt2)$。第二个乘积是$C = (1 - 2[2\sqrt2])(1 - 2[-2\sqrt2]) = 5 - 2[2\sqrt2] - 2[-2\sqrt2]$。共轭$2\sqrt2$和$-2\sqrt2$有相同的系数$-2$。$A$、$B$和$C$的值分别是$-4.8170\ldots$、$-32.8376\ldots$和$-28.9558\ldots$，它们都不为零。若$\operatorname{ev}(A)$为零，则这三个值也都会为零。
:::

::: example ex:dlwt-four-sums (四个共轭和)
设$A = [\sqrt2] + [\sqrt3]$。系数为整数，所以$B = A$。域$L = \mathbb{Q}(\sqrt2, \sqrt3)$有四个自同构，由两个根的符号决定。四个因式及其值为
$$ \begin{aligned} [\sqrt2] + [\sqrt3]&: \quad 9.7654\ldots, & [\sqrt2] + [-\sqrt3]&: \quad 4.2901\ldots, \\ [-\sqrt2] + [\sqrt3]&: \quad 5.8953\ldots, & [-\sqrt2] + [-\sqrt3]&: \quad 0.4200\ldots \end{aligned} $$
它们的乘积是
$$ C = 4 + [2\sqrt2] + [-2\sqrt2] + [2\sqrt3] + [-2\sqrt3] + 2\sum[\pm\sqrt2 \pm \sqrt3] , $$
其中求和有四项，对应符号的每一种选择。指数共有$n = 9$个，分为四组共轭：$\{0\}$，即两组各两个数、一组四个数。各系数之和为$4 + 4 + 8 = 16 = 2^4$。其值为$103.7448\ldots$，即四个值的乘积。
:::

约化是显式的，但新的关系可能很长。如果$A$有$r$项，而两个群分别有$g$和$h$个元素，那么$C$最多有$r^{gh}$项。证明中只需有限性。

::: pitfall pit:dlwt-conjugate-value (共轭和不是一个共轭数。)
人们容易说$e^{-\sqrt2}$是$e^{\sqrt2}$的共轭。但$e^{\sqrt2}$是超越数，我们下面会证明，所以它没有最小多项式。本节中的共轭是指形式和中的指数与系数之间的共轭。映射$\operatorname{ev}$只在代数运算完成后才作用。
:::

::: check chk:dlwt-reduction
1. 从$A = 2 - [\sqrt5]$找出一个完整的形式和。$n$是什么？系数是什么？
2. 下列哪些是完整的：$3[\frac12] + [i] + [-i]$、$\ [\sqrt[3]{2}]$、$\ 1 + \sqrt2[1]$？
3. 证明中何时使用了$\operatorname{ev}$是乘性的？
:::
