---
title: 代数闭域
---

在$\mathbb{C}$上，每个多项式都有根，这是代数基本定理。本节为这个性质命名，给出它的四种等价形式，并证明代数数也具有这个性质。

## 四个等价条件

::: definition def:aclo-closed (代数闭域)
一个域$F$是**代数闭域**，当且仅当其中每一个次数至少为1的多项式在$F[x]$中都有根在$F$中。
:::

::: lean def:aclo-closed
:::

::: theorem thm:aclo-closed-equiv (代数闭性的四种形式)
对于一个域 $F$，下列条件等价。

1. 每个系数在$F[x]$中、次数至少为 1 的多项式都在$F$中有根。
2. 每个系数在$F[x]$中、次数至少为 1 的多项式，都是$F[x]$中若干一次因式的乘积乘以一个常数。
3. $F[x]$中的不可约多项式恰好是次数为1的多项式。
4. 如果$E/F$是代数扩张，则$E = F$。
:::

::: proof
(1) 推出 (2)。对$f$的次数$n$作归纳。当$n = 1$时，多项式$f$是一次式。当$n \geq 2$时，由 (1) 知$f$有根$a \in F$，所以$f = (x - a)g$，其中$\deg g = n - 1$。由归纳假设，$g$是若干一次因式的乘积，因此$f$也是。

（2）蕴含（3）。一次多项式是不可约的。次数至少为2的多项式是常数乘以至少两个一次因式的积，因此它不是不可约的。

(3) 推出 (4)。设$\alpha \in E$，并设$m$是它在$F$上的最小多项式。则$m$不可约，由 (3) 知$m$的次数为 1。所以$m = x - \alpha$且$\alpha \in F$。

(4) 推出 (1)。设$f$的次数至少为 1，$p$是$f$的一个不可约因子。由@thm:rquo-adjoin-root知，$E = F[x]/(p)$是一个域，且是$F$的有限扩张，次数为$\deg p$。有限扩张是代数扩张（@thm:fext-finite-algebraic），所以由 (4) 得$E = F$，$\deg p = 1$。在$F$中，$p$的根是$f$的根。
:::

::: lean thm:aclo-closed-equiv
:::

条件（2）说明每一个多项式在$F$（@def:splf-splits）上分解。条件（4）说明$F$的每一个有限扩张的度数都是1。

::: example ex:aclo-closed-examples (哪些域是代数闭域)
1. $\mathbb{C}$是代数闭合的。这是代数基本定理（@thm:fta-fundamental），在第6章作为@thm:ftgt-fta证明。
2. $\mathbb{R}$不是，因为$x^2 + 1$没有实根。由条件 (4)，这等价于说：$\mathbb{C}$是$\mathbb{R}$的真代数扩张。
3. $\mathbb{Q}$不是，因为$x^2 - 2$没有有理根。
4. $\mathbb{F}_p$并非如此。每一个$a \in \mathbb{F}_p$都有$a^p = a$，因此$x^p - x + 1$在$\mathbb{F}_p$的每一个元素上取值为1。对于$p = 3$而言，它是$x^3 - x + 1$，在$0, 1, 2$上取值为$1, 1, 1$。
:::

例题的第4部分推广到每一个有限域 $K$（@exr:ffld-closure）：多项式 $1 + \prod_{a \in K}(x - a)$在每个元素处取值为1。因此，代数闭域是无限的。

## 代数数

代数数域$\overline{\mathbb{Q}}$是所有在$\mathbb{Q}$上代数的复数构成的集合（@ex:fext-algebraic-numbers）。它比$\mathbb{C}$小得多，但仍然代数闭，其证明对任意代数闭域都成立。

::: proposition prop:aclo-qbar-closed (一个代数闭域的代数元素)
设$L/K$是扩张，其中$L$是代数闭域。设$K'$是$L$中在$K$上代数的元素组成的集合。那么$K'$是一个域，而且是代数闭域。特别地，$\overline{\mathbb{Q}}$是代数闭域。
:::

::: proof
由@thm:fext-algebraic-subfield知，$K'$是$L/K$的中间域。设$f \in K'[x]$的次数至少为 1。因为$L$是代数闭域，所以$f$有根$\alpha \in L$。因为$f(\alpha) = 0$，所以$\alpha$在$K'$上代数，并且$K'$的每个元素都在$K$上代数。所以由@thm:fext-algebraic-tower知，$\alpha$在$K$上代数，且$\alpha \in K'$。最后一句中取$K = \mathbb{Q}$和$L = \mathbb{C}$。
:::

::: lean prop:aclo-qbar-closed
:::

该证明没有说明怎样为根找到整系数多项式。对于$x^2 - \sqrt 2$的根$\sqrt[4]{2}$，它是$x^4 - 2$；一般来说，把$f$乘以它在$\mathbb{Q}$上的共轭，如第 1 章所述。

::: pitfall pit:aclo-real-algebraic (实代数数并不足够)
实代数数的集合$\overline{\mathbb{Q}} \cap \mathbb{R}$是一个域，但不是代数闭域：$x^2 + 1$在其中没有根。@prop:aclo-qbar-closed需要一个代数闭域$L$，而$\mathbb{R}$不是。
:::

代数数并非全部为$\mathbb{C}$。@sec:aclo-countable表明$e$和$\pi$位于$\overline{\mathbb{Q}}$之外，从某种意义上说，几乎每一个复数都如此。

::: check chk:aclo-closed
1. 在$\mathbb{F}_2$上找一个次数为 2、在$\mathbb{F}_2$中无根的多项式；再在$\mathbb{F}_5$上找一个次数为 4、在$\mathbb{F}_5$中无根的多项式。
2. 使用@thm:aclo-closed-equiv中的条件（3）证明$\mathbb{C}[x]$中唯一的不可约多项式是线性多项式，并给出$\mathbb{R}[x]$中一个不可约的二次多项式。
3. 数$\alpha = \sqrt{1 + \sqrt[3]{2}}$是$x^2 - (1 + \sqrt[3]{2})$的一个根。求一个非零有理系数多项式，使$\alpha$是它的根。
:::
