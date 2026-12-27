---
title: 练习
---

::: exercise exr:lpos-reduce {level=1}
求$t^{-4} + t^{-2} + t$在$\mathbb{F}_2((t))$上的约化形式。然后求$y^2 + y = t^{-4} + t^{-2} + t$在这个域中的所有解。
:::

::: exercise exr:lpos-splitting {level=1}
在由$\sqrt{t^2 + 2}$确定的扩张中，$\mathbb{F}_5(t)$的次数为$1$的位置中哪些分裂，哪些惰性，哪些分歧？据此计算$L(u, t^2 + 2)$。
:::

::: exercise exr:lpos-symbol {level=1}
用两种方法在$\mathbb{F}_3$上计算$\left(\frac{t^2 + 1}{t^2 + t + 2}\right)$：用@cor:lpos-jacobi，以及在有 9 个元素的域中计算。
:::

::: exercise exr:lpos-ct2 {level=1}
对每个$q$计算$C_{t^2}(x)$和$C_{t^3}(x)$。对$q = 2$，求$C_{t^3 + t + 1}(x)$，并验证内层系数能被$t^3 + t + 1$整除。
:::

::: exercise exr:lpos-count {level=2}
设 $K = \mathbb{F}_2((t))$ 和 $m \geq 1$。

1. $K$在$\bar K$中次数为$2$的可分扩张中，有多少是无分歧的，或分歧跳至多为$m$？
2. 其中有多少个的分歧跳恰好为$m$？
3. 验证$n = 2$的塞尔质量公式（@thm:lunr-mass）。这里的和有无穷多项。
:::

::: exercise exr:lpos-two-types {level=2}
设 $K = \mathbb{F}_p((t))$，设$\Pi$是$x^p - t$的根，$y$是$x^p - x - t^{-1}$的根。证明 $K(\Pi)$和$K(y)$都是次数为$p$的完全分歧扩张。对每个扩张，求它在$K$上的自同构个数、迹的像，以及一个幂级数，使$t$是该一致化元的函数。这两个域同构吗？它们在$K$上同构吗？
:::

::: exercise exr:lpos-minus-one {level=2}
对于局部域 $K$，设 $s$ 为表示 $-1$ 所需的 $K$ 中平方数的最少个数。求以下情形中的 $s$。

1. $K$具有特征$2$。
2. $K$的剩余域有$q$个元素，且$q$是奇数。
3. $K = \mathbb{Q}_2$。提示：模$8$是否有$x^2 + y^2 + z^2 + w^2$的原始零点？
4. $K = \mathbb{Q}_2(\zeta_3)$.
:::

::: exercise exr:lpos-l-small {level=2}
设$q$为奇数，$g \in \mathbb{F}_q[t]$是无平方因子的，首项系数为$c$。对所有次数为$1$的$g$和所有次数为$2$的$g$，计算$L(u, g)$。如果$g$的次数是$2$，$y^2 = g(x)$在$\mathbb{F}_q^2$中有多少个解？
:::

::: exercise exr:lpos-carlitz-infinity {level=2}
设 $P = t$，且$\lambda \neq 0$在$\Lambda_P$中。把$F(\lambda)$写成由一个根生成的扩张。证明它在$t$和$\infty$处完全分歧，且在$\infty$处的分歧是驯分歧。$\mathbb{Q}$的实位处，$\mathbb{Q}(\zeta_p)$得到的是哪个群？
:::

::: exercise exr:lpos-warning {level=2}
1. 设$N(x_1, \dots, x_d)$为$x_1\omega_1 + \dots + x_d\omega_d$相对于$\mathbb{F}_{q^d}$在$\mathbb{F}_q$上的基$\omega_1, \dots, \omega_d$的范数。证明$N$是次数为$d$的形式，在$\mathbb{F}_q^d$中仅有平凡零点。
2. 设 $c \in \mathbb{F}_q^\times$。$N(x) - c$在$\mathbb{F}_q^d$中有多少个零？这个数能被$p$整除吗？
3. 给定次数$d_1, \dots, d_m$，求在$d_1 + \dots + d_m$个变量下的形式，其仅有平凡公共零点。
:::

::: exercise exr:lpos-frobenius {level=3}
设$P$和$Q$是不同的首一不可约多项式，$M = F(\Lambda_P)$是$M$在$Q$上对应于$w$的一个位，其剩余域为$\ell$。

1. 证明$\Lambda_P$中的不同元素在$\ell$中有不同的类。
2. 存在一个 $\varphi$ 对 $M/F$ 的自同构，它将 $w$ 映射到自身，并在 $\ell$ 上给出 $x \mapsto x^{\lvert Q \rvert}$。证明 $\varphi = \sigma_Q$，即 $\varphi(\lambda) = C_Q(\lambda)$。
3. 证明$w$的剩余次数$f$等于$Q$在$(A/P)^\times$中的阶。对于哪些$Q$，$Q$上所有位的$f = 1$都成立？
:::

::: exercise exr:lpos-reciprocity-again {level=3}
设$q$为奇数，设$P$和$Q$为不同的首一不可约多项式，分别为$d = \deg P$和$0 \neq \lambda \in \Lambda_P$。设$w$为$C_b(\lambda)$对所有满足$\deg b < d$的首一$b \in A$的乘积。

1. 证明 $w^{q - 1} = (-1)^dP$。因此 $M = F(\Lambda_P)$包含 $P^* = (-1)^dP$的一个平方根。
2. 证明：对每个不被$P$整除的$b \in A$，都有$\sigma_b(\sqrt{P^*}) = \left(\frac bP\right)\sqrt{P^*}$。提示：偶数阶循环群到$\{\pm1\}$的同态只有一个。
3. 使用@exr:lpos-frobenius证明$\left(\frac QP\right) = \left(\frac{P^*}Q\right)$，并推导出@thm:lpos-reciprocity。
:::

::: exercise exr:lpos-power-classes {level=3}
设 $K = \mathbb{F}_q((t))$。

1. 证明群$K^\times/K^{\times p}$是无限的。提示：考虑满足$p \nmid m$的$1 + t^m$。
2. 设$L$和$M$是$K$的循环扩张，次数为$p$，其断裂点分别为$m \geq 1$和$n \geq 1$。证明$N_{L/K}(L^\times) \neq N_{M/K}(M^\times)$。
3. 推得在$K^\times$中存在无穷多个指数为$p$的子群，且它们都是正规子群。$\mathbb{Q}_p^\times$中有多少个指数为$p$的子群？
:::

::: exercise exr:lpos-global-lang {level=3}
1. 证明$F = \mathbb{F}_q(t)$是一个$C_2$域。提示：取次数不超过$N$的多项式，如同@thm:lpos-lang的证明一样。当$N$充分大时，该形式有一个精确的非平凡零点。
2. 由第1部分推导出@thm:lpos-lang，利用系数的近似以及@prop:lhen-compactness。
3. 给出$\mathbb{F}_3(t)$上关于四个变量、次数为$2$且仅有平凡零点的形式。
:::

::: exercise exr:lpos-nine {level=3}
1. 设$L$是$\mathbb{Q}_p$的$3$次无分歧扩张，$\mathcal{O}_L$的基为$1, \theta, \theta^2$。设$N(x_1, x_2, x_3)$为$x_1 + x_2\theta + x_3\theta^2$的范数。由$N$构造一个九元三次型，在$\mathbb{Q}_p$中仅有平凡零点。
2. 计算 $N$，其中 $p = 2$ 和 $x^3 + x + 1$ 的一个根 $\theta$。
3. 将第1部分推广到任意局部域上，得到次数为$d$、$d^2$个变量的形式。
:::

::: exercise exr:lpos-weil-cubic {level=4 source=rosen2002}
设$q$为奇数，设$g \in \mathbb{F}_q[t]$是次数为$3$的首一无平方因子多项式。我们将$L(u, g) = 1 + a_1u + a_2u^2 = (1 - \alpha u)(1 - \beta u)$写成$\alpha, \beta \in \mathbb{C}$。

1. 证明 $a_1$ 是 $\chi(g(x))$ 在 $x \in \mathbb{F}_q$ 上的和。
2. 设$e : \mathbb{F}_q \to \mathbb{C}^\times$是加法群的一个非平凡同态。对于$b \in A$，设$c_2(b)$为$b$模$g$的余式中$t^2$的系数。考虑$\left(\frac bg\right)e(c_2(b))$对所有模$g$的类$b$的和$G$。证明$\lvert G \rvert = q^{3/2}$，且$\lvert G \rvert = \sqrt q\,\lvert a_2 \rvert$。因此$\lvert \alpha\beta \rvert = q$。
3. 设 $k \geq 1$。证明 $g$作为$\mathbb{F}_{q^k}$上的多项式，其L函数为 $(1 - \alpha^ku)(1 - \beta^ku)$。
4. 假设存在一个常数$C$，使得对每个$k \geq 1$，集合$\mathbb{F}_{q^k}$中满足$y^2 = g(x)$的数对$(x, y)$的个数与$q^k$的差至多为$Cq^{k/2}$。证明$\lvert \alpha \rvert = \lvert \beta \rvert = \sqrt q$，且可取$C = 2$。
:::

::: exercise exr:lpos-compute-l {level=2 compute=true}
1. 计算所有次数为$3$、首一且无平方因子的$g$在$\mathbb{F}_7$上的$L(u, g)$。每个$a_1$出现的频率是多少？韦伊界是否被达到？
2. 对$5$次方除以$\mathbb{F}_3$次方进行运算。哪些关系成立于系数$a_1, a_2, a_3, a_4$之间？这些关系对零点意味着什么？
:::

::: exercise exr:lpos-lean {level=2 lean=true}
在Lean中证明：在超过$d$个变量、次数为$d \geq 1$的型式，若定义在有限域上，则存在非平凡零点。Mathlib中包含Chevalley和Warning定理，其表述为`char_dvd_card_solutions`。
:::

::: lean exr:lpos-lean
:::

## 讨论一下

1. *哪一列是模型？* 许多定理最初是针对数论提出的，后来才推广到多项式；也有一些是相反的情况。例如，互反律、黎曼猜想和阿廷猜想。最初的证明出现在哪一列？另一列又从其中学到了什么？
2. *计数作为证明。* 兰格定理的证明通过计数未知量和方程来进行。你在本课程中之前在哪里见过这样的证明？它能说明什么，又无法说明什么？
3. *一个错误的素数。* Artin 的猜想对$d = 4$和$p = 2$不成立，而对几乎所有的$p$成立。那么这个猜想是错的，还是几乎正确？你今天会如何表述它？
4. *讲一讲。* 用五分钟向一个只会模$4$和模$16$余数的人解释：为什么 Terjanian 的形式没有非平凡零点。
5. 一个小型项目。编写一个程序，判断一个在四个变量上、系数较小的二次型在$\mathbb{F}_3[t]$中是否具有小次数的非平凡零点。随机生成一些二次型，并绘制允许不同次数时，存在零点的二次型所占比例的变化情况。
