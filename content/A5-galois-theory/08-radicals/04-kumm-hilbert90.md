---
title: 希尔伯特定理90
---

在@sec:kumm-cyclic中，预解式$\beta$满足$\sigma(\beta) = \zeta^{-1}\beta$，所以$\zeta = \beta/\sigma(\beta)$。希尔伯特定理90说明一个元素何时能写成$\gamma/\sigma(\gamma)$：当且仅当它的范数为1。它在任意特征下都成立。在特征为0时，它给出了@thm:kumm-cyclic的另一种证明，也给出了勾股数的公式。在特征$p$时，它给出了次数为$p$的循环扩张，库默尔方法得不到这些扩张。

## 范数作为共轭的乘积

第一章将范数$N_{L/K}(\beta)$定义为乘以$\beta$（@def:fext-norm-trace）的行列式。对于伽罗瓦扩张，它是共轭的乘积。

::: proposition prop:kumm-norm-product (由共轭得到的范数和迹)
设$L/K$为一个伽罗瓦扩张，其群为$G$，且设$\beta \in L$。则
$$ N_{L/K}(\beta) = \prod_{\tau \in G} \tau(\beta), \qquad \operatorname{Tr}_{L/K}(\beta) = \sum_{\tau \in G} \tau(\beta) . $$
:::

::: proof
设$E = K(\beta)$，设$m$为$\beta$在$K$上的最小多项式，次数为$e$，且设$s = [L : E]$。由于$L/K$是正规且可分的，$m$在$L$中有$e$个互异的根$\beta_1, \dots, \beta_e$。由于$m = (x - \beta_1)\cdots(x - \beta_e)$，由@prop:fext-norm-multiplicative的第4部分得$N_{E/K}(\beta) = \beta_1 \cdots \beta_e$和$\operatorname{Tr}_{E/K}(\beta) = \beta_1 + \dots + \beta_e$。

设$\gamma_1, \dots, \gamma_s$是$L$在$E$上的一组基，$\epsilon_1, \dots, \epsilon_e$是$E$在$K$上的一组基。乘积$\epsilon_i\gamma_j$构成$L$在$K$上的一组基，且$\beta\epsilon_i\gamma_j = (\beta\epsilon_i)\gamma_j$。所以在这组基下，乘以$\beta$在$L$上的矩阵是分块对角矩阵，由$s$个乘以$\beta$在$E$上的矩阵组成。故$N_{L/K}(\beta) = N_{E/K}(\beta)^s$与$\operatorname{Tr}_{L/K}(\beta) = s\operatorname{Tr}_{E/K}(\beta)$。

另一方面，每个$\tau(\beta)$都是$m$的根$\beta_j$。由@thm:ftgt-galois-equiv，$L$是可分多项式$f$的分裂域。由于$m$在$L$中分裂，$L$也是$fm$的各个不同不可约因式的乘积的分裂域。所以由@prop:ftgt-transitive，$m$的根构成$G$的一个轨道。对每个$j$，满足$\tau(\beta) = \beta_j$的$\tau$构成$\operatorname{Gal}(L/E)$的一个陪集；由@prop:ftgt-galois-over-intermediate，这个陪集有$s$个元素。所以每个$\beta_j$在$\tau(\beta)$中出现$s$次，于是对$G$的乘积和和分别是$(\beta_1 \cdots \beta_e)^s$和$s(\beta_1 + \dots + \beta_e)$。
:::

::: lean prop:kumm-norm-product
:::

特别地，对$\sigma \in G$，有$N_{L/K}(\sigma(\gamma)) = N_{L/K}(\gamma)$，因为$\tau \mapsto \tau\sigma$置换$G$。所以每个商$\gamma/\sigma(\gamma)$的范数都是 1。

## 定理

::: theorem thm:kumm-hilbert90 (希尔伯特定理90)
设$L/K$为一个伽罗瓦扩张，特征任意，其群是阶为$n$的循环群，由$\sigma$生成。设$\beta \in L$。

1. $N_{L/K}(\beta) = 1$ 当且仅当 $\beta = \gamma/\sigma(\gamma)$ 对某个 $\gamma \in L^\times$ 成立。
2. $\operatorname{Tr}_{L/K}(\beta) = 0$ 当且仅当 $\beta = \gamma - \sigma(\gamma)$ 对某个 $\gamma \in L$ 成立。
:::

::: proof
1. 其中一个方向已在上面证明。假设 $N_{L/K}(\beta) = 1$。令 $c_0 = 1$，并对 $1 \leq k \leq n$ 令 $c_k = \beta\sigma(\beta)\cdots\sigma^{k-1}(\beta)$。则由 @prop:kumm-norm-product得 $c_n = N_{L/K}(\beta) = 1$，并且 $\beta\sigma(c_k) = c_{k+1}$。根据戴德金定理（@thm:ftgt-dedekind），映射
$$ \theta \mapsto c_0\theta + c_1\sigma(\theta) + \dots + c_{n-1}\sigma^{n-1}(\theta) $$
这个映射在$L^\times$上不恒为0，因为$c_0 = 1$。取$\gamma \neq 0$为它的一个值。则
$$ \beta\sigma(\gamma) = \sum_{k=0}^{n-1} \beta\sigma(c_k)\sigma^{k+1}(\theta) = \sum_{k=0}^{n-1} c_{k+1}\sigma^{k+1}(\theta) = \gamma , $$
因为最后一项是 $c_n\sigma^n(\theta) = \theta = c_0\theta$。所以 $\beta = \gamma/\sigma(\gamma)$。
2. 若$\beta = \gamma - \sigma(\gamma)$，则由@prop:kumm-norm-product得$\operatorname{Tr}_{L/K}(\beta) = 0$。假设$\operatorname{Tr}_{L/K}(\beta) = 0$。由戴德金定理，存在$\theta$满足$t = \operatorname{Tr}_{L/K}(\theta) \neq 0$。令$S_0 = 0$和$S_k = \beta + \sigma(\beta) + \dots + \sigma^{k-1}(\beta)$，于是$S_n = 0$且$\sigma(S_k) = S_{k+1} - \beta$。设$D = \sum_{k=0}^{n-1} S_k\sigma^k(\theta)$。则
$$ \sigma(D) = \sum_{k=0}^{n-1} (S_{k+1} - \beta)\sigma^{k+1}(\theta) = D - \beta t , $$
利用$S_0 = S_n = 0$和$\sum_{k=1}^{n} \sigma^k(\theta) = t$。所以$\gamma = D/t$有$\gamma - \sigma(\gamma) = \beta$。
:::

::: lean thm:kumm-hilbert90
:::

希尔伯特在他的数域报告中，把第一部分作为条目90证明 [@hilbert1897]，这个编号便沿用了下来。第二部分是**希尔伯特定理90**的加法形式。在特征为0时，第二部分更容易，用$\operatorname{Tr}(1) = n \neq 0$和$\theta = 1$就够了。

该定理再次给出@thm:kumm-cyclic。若$\zeta \in K$是本原$n$次单位根，则$N_{L/K}(\zeta) = \zeta^n = 1$，因为每个$\tau$都固定$\zeta$。所以对某个$\gamma$有$\zeta = \gamma/\sigma(\gamma)$，于是$\sigma(\gamma) = \zeta^{-1}\gamma$。这个$\gamma$在@thm:kumm-cyclic的证明中起着预解式$\beta$的作用。

## 圆上的有理点

在$\mathbb{Q}(i)/\mathbb{Q}$中，该群由复共轭$\sigma$和$N(x + yi) = (x + yi)(x - yi) = x^2 + y^2$生成。因此，范数为1的元素是单位圆上的有理点$(x, y)$，希尔伯特定理90找到了所有这些点（@fig:kumm-hilbert90）。

::: proposition prop:kumm-pythagorean (圆的有理点)
满足$x, y \in \mathbb{Q}$和$x^2 + y^2 = 1$的每个点$(x, y)$都具有以下形式
$$ x = \frac{m^2 - n^2}{m^2 + n^2}, \qquad y = \frac{2mn}{m^2 + n^2} $$
其中$m, n$是互素的整数。所以每个满足$a^2 + b^2 = c^2$的正整数三元组，都与某个这样的$m, n$所对应的$(m^2 - n^2, 2mn, m^2 + n^2)$成比例。
:::

::: proof
元素$\beta = x + yi$的范数为1，所以由@thm:kumm-hilbert90得$\beta = \gamma/\sigma(\gamma)$。把$\gamma$乘以非零有理数，不会改变$\gamma/\sigma(\gamma)$。所以可以取$\gamma = m + ni$，其中$m, n$是互素的整数。于是
$$ \beta = \frac{m + ni}{m - ni} = \frac{(m + ni)^2}{m^2 + n^2} = \frac{m^2 - n^2 + 2mni}{m^2 + n^2} . $$
对于这个三元组，将此方法应用于点 $(a/c, b/c)$。
:::

::: lean prop:kumm-pythagorean
:::

对于$(m, n) = (2, 1)$，该点是$(3/5, 4/5)$，三元组为$(3, 4, 5)$。对于$(3, 2)$，它是$(5, 12, 13)$。点$(-1, 0)$来自$(m, n) = (0, 1)$。

::: figure fig:kumm-hilbert90 {fig=a5-kumm-hilbert90 width=0.75}
单位圆上的有理点$\gamma/\bar\gamma$，由满足$1 \leq n < m \leq 6$和$\gcd(m, n) = 1$的高斯整数$\gamma = m + ni$得到。每个点都是$\gamma/\lvert\gamma\rvert$的平方，所以它的角是$\gamma$的角的两倍。图中标出了点$(3/5, 4/5)$和$(5/13, 12/13)$。
:::

## 阿廷-施雷尔扩张

在特征$p$下，库默尔方法对次数$p$的情形失效。不存在原始$p$次单位根，因为$x^p - 1 = (x - 1)^p$。例如$\mathbb{F}_4$是$\mathbb{F}_2$上次数为2的循环扩张，但它不是$\mathbb{F}_2(\sqrt a)$，因为$0$和$1$都是它们自身的平方根。加法形式的定理适用。

::: proposition prop:kumm-artin-schreier (阿廷-施雷尔扩张) {lean="none: Mathlib has no Artin-Schreier theory"}
设$K$是一个特征为$p > 0$的域。

1. 若$L/K$是伽罗瓦且循环的，次数为$p$，则$L = K(\beta)$带$\beta^p - \beta \in K$。
2. 设 $a \in K$。则 $x^p - x - a$ 要么所有根都在 $K$ 中，要么在 $K$ 上不可约。第二种情况下，它的分裂域 $K(\beta)$ 在 $K$ 上是伽罗瓦且循环的，次数为 $p$，生成元为 $\beta \mapsto \beta + 1$。
:::

::: proof
1. 令$\sigma$生成该群。元素$-1$的迹为$-p = 0$，所以由@thm:kumm-hilbert90，存在$\beta$满足$\beta - \sigma(\beta) = -1$，即$\sigma(\beta) = \beta + 1$。再由弗罗贝尼乌斯映射得$\sigma(\beta^p - \beta) = (\beta + 1)^p - \beta - 1 = \beta^p - \beta$，所以$\beta^p - \beta \in K$。元素$\sigma^j(\beta) = \beta + j$（其中$0 \leq j < p$）互不相同，所以只有单位元固定$\beta$，由基本定理得$L = K(\beta)$。
2. 若$\beta$是根，则对每一个$j \in \mathbb{F}_p$，$\beta + j$也是根，因为$(\beta + j)^p - (\beta + j) = \beta^p - \beta$。这些是$p$个不同的根，因此它们就是全部的根。设$g$为一个首一、次数为$d$的因式，且具有$0 < d < p$。它的根是某些$\beta + j$，因此$x^{d-1}$项的系数是$-(d\beta + c)$，其中$c \in \mathbb{F}_p$为某个值。由于$d$在$K$中可逆，故$\beta \in K$，于是所有根都位于$K$中。若不存在这样的因式，则$x^p - x - a$是不可约的，且$K(\beta)$包含所有$p$个根。因此$K(\beta)$是某个可分多项式的分裂域，是伽罗瓦扩张，其阶为$p$。由@thm:splf-extension可知存在一个自同构满足$\beta \mapsto \beta + 1$，且其阶为$p$。
:::

满足$\beta^p - \beta \in K$和$\beta \notin K$的扩张$K(\beta)/K$称为 **Artin-Schreier 扩张**。在$\mathbb{F}_2$上，取$a = 1$：多项式$x^2 + x + 1$在$\mathbb{F}_2$中没有根，所以不可约，它的分裂域是$\mathbb{F}_4$。生成元$\beta \mapsto \beta + 1$是弗罗贝尼乌斯自同构，因为$\beta^2 = \beta + 1$。

::: check chk:kumm-hilbert90
1. 计算 $N(3 + 2\sqrt 2)$ 对 $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$，并利用 $3 + 2\sqrt 2 = \gamma/\sigma(\gamma)$ 求出 $\gamma$。
2. 哪一对$(m, n)$对应三元组$(7, 24, 25)$？
3. $x^3 - x - 1$在$\mathbb{F}_3$上是否不可约？@prop:kumm-artin-schreier对此有何说明？
:::
