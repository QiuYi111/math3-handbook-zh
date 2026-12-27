---
title: 有理函数域的位
---

由@thm:labs-rational-places可知，$F = \mathbb{F}_q(t)$的位是首一不可约多项式$P$以及位$\infty$。对于次数为$d$的$P$，剩余域$A/(P)$有$q^d$个元素，并且$F_P \cong \mathbb{F}_{q^d}((X))$中$P$取代$X$（@ex:lcdv-completion-function-field）。在$\infty$处，剩余域是$\mathbb{F}_q$，$\frac1t$是一致化元。我们称$d$为位$P$的*次数*，且$\infty$的次数为$1$。

所有位都是同一种。代换$t \mapsto \frac1t$是$F$的自同构，它把$\infty$与位$t$互换。所以$\infty$之所以特殊，只是因为我们选了环$A$。而在$\mathbb{Q}$中没有自同构能把实位与素数互换。

现在我们考察$q$为奇数时的二次扩张。每个这样的扩张都形如$F(\sqrt g)$，其中$g \in A$是无平方因子的多项式，因为我们可以把$g$乘以平方。我们想知道每个位上的情况。对于$\mathbb{Q}(\sqrt m)$，在素数$2$处有一个特殊情况。在这里没有这种情况。

::: proposition prop:lpos-quadratic (二次扩张中的位) {lean="none: Mathlib has no places of a quadratic extension of a rational function field"}
设$q$为奇数，设$g \in A$是无平方因子的，次数为$n \geq 1$，首项系数为$c$。设$L = F(\sqrt g)$。

1. 若$P \mid g$，则$P$在$L$中有唯一一个位位于其上方。它是分歧的，且$e = 2$。
2. 若$P \nmid g$，且$g$是模$P$的平方，则$P$上方有两个位，都满足$e = f = 1$。
3. 若$P \nmid g$，且$g$不是模$P$的平方，则$P$上方有一个位，满足$e = 1$且$f = 2$。
4. 若$n$为奇数，则$\infty$分歧。若$n$为偶数，则当$c$是$\mathbb{F}_q$中的平方时，$\infty$上方有两个位；否则有一个位，满足$f = 2$。
:::

::: proof
设$v$是$F$的一个地方。由@thm:lext-tensor可知，$L$在$v$上的地方属于$x^2 - g$在$F_v$上的不可约因式的分解。若$g$是$F_v$中的平方元，则存在两个具有$L_w = F_v$的地方。否则存在一个具有$L_w = F_v(\sqrt g)$的度数为$2$的地方。

设$\pi$是$F_v$的一致化元。我们写成$g = \pi^ru$，其中$u$是单位。相差一个平方，$g$是$u$或$\pi u$。若$r$为奇数，则$\sqrt g$的赋值为$\frac r2$，所以$e = 2$。若$r$为偶数，则$g$是$F_v$中的平方当且仅当$u$是平方。剩余特征为奇数，因此由亨泽尔引理，$u$是平方当且仅当它在剩余域中的类是平方。若不是平方，则$F_v(\sqrt u)$是非分歧的，次数为$2$（@prop:lunr-quadratic）。

对于$v = P$，若$P \mid g$，则$r = 1$，因为$g$无平方因子；否则$r = 0$，其中$u = g$。对于$v = \infty$，令$\pi = \frac1t$。则$r = -n$，且$u = gt^{-n}$的类为$c$。
:::

::: example ex:lpos-two-cubics ($\mathbb{F}_3$上的两个三次多项式)
设$q = 3$，取$g_1 = t^3 - t$和$g_2 = t^3 - t + 1$。对每个$c \in \mathbb{F}_3$，都有$c^3 = c$。所以三个$c$都满足$g_1(c) = 0$和$g_2(c) = 1$。

多项式$g_1$被$t$、$t + 1$和$t + 2$整除。$F(\sqrt{g_1})$中这三个位分歧，$\infty$也分歧。在$F(\sqrt{g_2})$中同样这三个位分裂，因为$1$是平方，而$\infty$分歧。

对于次数为$2$的位，我们在有九个元素的域中计算。模$P = t^2 + 1$有$t^2 = -1$，所以$g_1 \equiv -2t = t$。$t$的类在$8$阶循环群中的阶为$4$。所以它是平方，$P$在$F(\sqrt{g_1})$中分裂。进一步$g_2 \equiv t + 1$，且
$$ (t + 1)^2 = 2t , \qquad (t + 1)^4 = 4t^2 = -1 . $$
所以$t + 1$不是平方，$P$在$F(\sqrt{g_2})$中惰性。其余两个次数为$2$的多项式给出相同的结果。在@fig:lpos-splitting中这两个域并列。
:::

::: figure fig:lpos-splitting {fig=t5-lpos-splitting width=0.95}
$\mathbb{F}_3(t)$中次数为$1$和$2$的位，在由$\sqrt{t^3 - t}$和$\sqrt{t^3 - t + 1}$得到的扩张中。分歧的位上方用一个粗线标出这个位；分裂的位上方有两个；惰性的位上方有一个，用空心圆圈标出。在第一个域中，次数为$1$的位不分裂，而次数为$2$的位分裂。在第二个域中情况相反，但$\infty$除外。
:::

该命题没有讨论$g = c$为常数的情形。若$c$在$\mathbb{F}_q$中不是平方，则$F(\sqrt c) = \mathbb{F}_{q^2}(t)$。由证明可知，此时所有位都不分歧。

::: pitfall pit:lpos-unramified (处处非分歧)
域$\mathbb{Q}$没有次数为$n > 1$且所有素数都非分歧的扩张。这是闵可夫斯基的一个定理。对于$F$这不成立：$\mathbb{F}_{q^n}(t)$是一个次数为$n$且没有分歧位的扩张。我们称它为常数扩张，而$\mathbb{Q}$没有类似的东西。所以数域中用到闵可夫斯基定理的定理推广到函数域时，需要新的假设。
:::

::: check chk:lpos-places
1. 在由$\sqrt{t^3 + t}$得到的扩张中，$\mathbb{F}_5(t)$的哪些位分歧？
2. 设$q$为奇数。求$\mathbb{F}_q(t)$的所有二次扩张，使得只有$t$和$\infty$分歧。
3. 证明为什么需要$q$为奇数？找出用到它的两个步骤。
:::
