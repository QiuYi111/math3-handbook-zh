---
title: 卡尔利茨模
---

域$\mathbb{Q}(\zeta_p)$有一个我们完全了解的群。它是$(\mathbb{Z}/p)^\times$，且$b$通过$\zeta \mapsto \zeta^b$作用。其背后是环$\mathbb{Z}$对群$\bar{\mathbb{Q}}^\times$的作用，其中$n$通过$x \mapsto x^n$作用。阶为$p$的单位根是被$p$映为$1$的元素。在特征$p$时，这种作用帮不了我们，因为$x^p = 1$只有解$1$。环$A$能否以类似方式作用？

Carlitz于1935年发现了这样的作用。群现在是$\bar F$的加法群，即$F = \mathbb{F}_q(t)$的代数闭包。常数通过乘法作用，还需说明$t$的作用。

## 多项式

我们设$C_t(x) = tx + x^q$。对于$A$中的$a = a_0 + a_1t + \dots + a_nt^n$，令
$$ C_a(x) = a_0x + a_1C_t(x) + a_2C_t(C_t(x)) + \dots + a_n\underbrace{C_t(\cdots C_t}_{n}(x)\cdots) . $$ {#eq:lpos-carlitz-definition}

::: lemma lem:lpos-carlitz ($C_a$的规则) {lean="none: Mathlib has no Carlitz module"}
设 $a, b \in A$ 和 $c \in \mathbb{F}_q$。

1. $C_{a + b} = C_a + C_b$，$C_{ab}(x) = C_a(C_b(x))$和$C_c(x) = cx$。
2. 设$a$的次数为$n \geq 1$，首项系数为$a_n$。则$C_a(x) = ax + g_1x^q + \dots + g_{n - 1}x^{q^{n - 1}} + a_nx^{q^n}$，其中$g_1, \dots, g_{n - 1} \in A$。
3. 设$P$是次数为$d$的首一不可约多项式。则$C_P(x) \equiv x^{q^d} \pmod P$。
:::

::: proof
*第一部分.* 映射$x \mapsto x^q$在$\bar F$上是可加的，且对$c \in \mathbb{F}_q$有$(cx)^q = cx^q$。所以$C_t$是$\mathbb{F}_q$上的线性映射。$\bar F$上关于$\mathbb{F}_q$的线性映射以复合为乘法构成一个环，且常数与$C_t$可交换。所以我们可以把$\mathbb{F}_q$上多项式中的$t$换成$C_t$。这给出一个环同态，且$a$的像是$C_a$。域$\bar F$是无限的。所以相等的映射对应于相同的多项式。

*第二部分.* 对于$a = t^n$我们对$n$进行归纳。如果$C_{t^n}(x)$具有第二部分的形式，那么$C_{t^{n + 1}}(x) = t\,C_{t^n}(x) + C_{t^n}(x)^q$也具有这种形式。$x$的系数是$t \cdot t^n$，最后一项是$(x^{q^n})^q$。一般情况是这类项的和。

*第3部分。* 设$k = A/(P)$为有$q^d$个元素的域，并设$\bar C_a(x) \in k[x]$为$C_a(x)$模$P$的剩余类。第1部分的规则对$\bar C_a$也成立。设$W$是$\bar C_P(x)$在$k$的代数闭包中的零点集。由第1部分，它是$A$上的一个模，其作用为$a \cdot x = \bar C_a(x)$，因为$\bar C_P(\bar C_a(x)) = \bar C_a(\bar C_P(x)) = 0$。元素$P$的作用是乘以$0$。所以$W$是$A/(P)$上的向量空间，其元素个数为$1$，或者至少为$q^d$。

由第2部分可知，$\bar C_P(x)$中$x$的系数是$P$的剩余类，因此它是$0$。其余所有指数都能被$q$整除。所以$\bar C_P(x)$的导数是$0$，且每个零点都是重零点。次数为$q^d$。因此$W$的元素少于$q^d$个，且$W = \{0\}$。多项式$\bar C_P(x)$是首一的，唯一的零点是$0$，所以它等于$x^{q^d}$。
:::

带有$A$的作用$a \cdot x = C_a(x)$的域$\bar F$称为**Carlitz 模**。第3部分是$(x - 1)^p \equiv x^p - 1 \pmod p$的类比。它表明，$P$在模$P$下的作用与映射$x \mapsto x^{\lvert P \rvert}$相同。

::: example ex:lpos-carlitz (当$q = 2$时的多项式)
设$q = 2$和$P = t^2 + t + 1$。则$C_t(x) = tx + x^2$和
$$ C_{t^2}(x) = t(tx + x^2) + (tx + x^2)^2 = t^2x + (t^2 + t)x^2 + x^4 . $$
所以$C_P(x) = C_{t^2}(x) + C_t(x) + x = Px + Px^2 + x^4$。两个内项系数都能被$P$整除，正如第3部分所述。除$0$以外的零点都是下面方程的根
$$ x^3 + Px + P = 0 . $$ {#eq:lpos-carlitz-cubic}
如果$\lambda$是其中之一，那么$C_t(\lambda) = t\lambda + \lambda^2$和$C_{t + 1}(\lambda) = (t + 1)\lambda + \lambda^2$是另外两个。它们的和是$0$，因为$1 + t + (t + 1) = 0$。在@fig:lpos-carlitz中我们看到四个零和运算过程。
:::

::: figure fig:lpos-carlitz {fig=t5-lpos-carlitz width=0.85}
当$q = 2$且$P = t^2 + t + 1$时，$C_P(x)$的零点。元素$t$固定$0$，并使其余三个点循环移动。这些点构成一条基域为$A/(P)$（含四个元素）的直线。
:::

## 零点所在的域

::: theorem thm:lpos-carlitz (Carlitz 的推广) {lean="none: Mathlib has no Carlitz module"}
设$P$是次数为$d$的首一不可约多项式，设$\Lambda_P \subseteq \bar F$是$C_P(x)$的零点集。

1. $\Lambda_P$是定义在域$A/(P)$上的一个维度为$1$的向量空间。
2. 设$\lambda \in \Lambda_P$，且$\lambda \neq 0$。则$F(\lambda)$包含$\Lambda_P$，且是$F$的次数为$q^d - 1$的伽罗瓦扩张。对每个$b \in (A/P)^\times$，恰有一个自同构$\sigma_b$满足
$$ \sigma_b(\lambda) = C_b(\lambda) , $$ {#eq:lpos-carlitz-group}
且$b \mapsto \sigma_b$是同构$(A/P)^\times \to \operatorname{Gal}(F(\lambda)/F)$。
3. 位$P$在$F(\lambda)$中完全分歧。其余的首一不可约多项式$Q$都是非分歧的。
:::

::: proof
*第1部分。* $C_P(x)$的导数是常数$P \neq 0$。所以$C_P(x)$有$q^d$个不同的零点。与引理的证明一样，它们构成$A/(P)$上的向量空间。这个域有$q^d$个元素，所以维数为$1$。

*第二部分.* 由第一部分可知，$\Lambda_P$的元素是$C_b(\lambda)$中的$b \in A$。它们位于$F(\lambda)$中。因此该域是某个可分多项式的分裂域，且关于$F$是伽罗瓦域。由引理
$$ \frac{C_P(x)}x = P + g_1x^{q - 1} + \dots + g_{d - 1}x^{q^{d - 1} - 1} + x^{q^d - 1} \qquad \text{with } P \mid g_i . $$ {#eq:lpos-carlitz-eisenstein}
这是$F_P$上的艾森斯坦多项式。由@thm:lunr-eisenstein，它在$F_P$上不可约，从而在$F$上也不可约，次数为$q^d - 1$。

设$\sigma$是一个自同构。则$\sigma(\lambda) \in \Lambda_P$不是$0$，所以$\sigma(\lambda) = C_b(\lambda)$，其中恰有一个$b \in (A/P)^\times$。若$\tau(\lambda) = C_{b'}(\lambda)$，则
$$ \tau(\sigma(\lambda)) = \tau(C_b(\lambda)) = C_b(\tau(\lambda)) = C_{bb'}(\lambda) , $$
因为$C_b(x)$的系数在$F$中。所以$\sigma \mapsto b$是同态。它是单射，因为$\sigma(\lambda)$决定了$\sigma$。两个群都有$q^d - 1$个元素。因此它是同构，且$b \mapsto \sigma_b$是逆映射。

*第3部分。* 我们看到，$F_P(\lambda)/F_P$是完全分歧的，次数为$q^d - 1$。所以$P$上只有一个位，且$e = q^d - 1$。设$Q \neq P$。模$Q$，$C_P(x)$的导数是$P$的剩余类，而它不等于$0$。所以$C_P(x)$模$Q$在$A/(Q)$的有限扩张$\ell$中有$q^d$个不同的零点。设$L$是$F_Q$的非分歧扩张，其剩余域为$\ell$（@thm:lunr-unramified）。由 Hensel 引理，这些零点每一个都提升为$C_P(x)$在$L$中的一个零点。因此$L$包含$q^d$个零点，而且这就是全部零点。故$F(\lambda)$在$Q$上的完备化（在同构意义下）都包含在$L$中，并且都是非分歧的。
:::

这个定理及其证明与分圆域的情形很接近。下面把两者并排列出。

| 性质 | 域$\mathbb{Q}(\zeta_p)$ | 域$F(\Lambda_P)$ |
| --- | --- | --- |
| 作用 | $n$ 把$x$送到$x^n$ | $a$ 把$x$送到$C_a(x)$ |
| 艾森斯坦多项式 | $\frac{(x + 1)^p - 1}x$ | $\frac{C_P(x)}x$ |
| 群 | $(\mathbb{Z}/p)^\times$，阶$p - 1$ | $(A/P)^\times$，阶$\lvert P \rvert - 1$ |
| 在另一个素数处的 Frobenius | $\zeta \mapsto \zeta^\ell$ | $\lambda \mapsto C_Q(\lambda)$（@exr:lpos-frobenius） |
| 无穷处 | 群$\{\pm1\}$ | 群$\mathbb{F}_q^\times$（当$P = t$时为@exr:lpos-carlitz-infinity） |
| 二次子域 | $\mathbb{Q}(\sqrt{\pm p})$ | 当$q$为奇数时的$F(\sqrt{\pm P})$（@exr:lpos-reciprocity-again） |

在最后一行，左边的符号是$(-1)^{\frac{p - 1}2}$，右边的符号是$(-1)^{\deg P}$。

$\mathbb{Q}$的每个阿贝尔扩张都包含在某个单位根生成的域中。这就是 Kronecker-Weber 定理。Carlitz 域足够用来刻画$F$上的所有阿贝尔扩张吗？在其中，$\infty$是温和分歧的，剩余次数为$1$（这一点我们不证明）。所以答案是否定的：$\mathbb{F}_{q^n}(t)$处处非分歧，而由$y^p - y = t$得到的扩张在$\infty$处是猛烈分歧的。Hayes 在 1974 年证明：所有$C_a(x)$的零点域、常数，以及把$\frac1t$代替$t$作同样构造所得的域，合在一起给出所有阿贝尔扩张 [@hayes1974]。书 [@rosen2002，第12章] 详细讨论了零点域。

::: check chk:lpos-carlitz
1. 设 $q = 3$。计算 $C_{t^2 + 1}(x)$，并验证 @lem:lpos-carlitz的第3部分。
2. 设$P = t - c$，其中$c \in \mathbb{F}_q$。求$\Lambda_P$和$F(\Lambda_P)$。这是 A5 中的哪一类扩张？
3. 把@eq:lpos-carlitz-cubic的三个根$\lambda$、$t\lambda + \lambda^2$和$(t + 1)\lambda + \lambda^2$相乘，并证明乘积为$P$。
:::
