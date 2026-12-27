---
title: 马勒的班级
---

分数是次数为$1$的整数多项式的根。马勒根据所有次数的整数多项式的值对实数进行排序。如果$\lvert P(\xi)\rvert$很小且不是$0$，那么$P$的系数必须多大？

整系数多项式$P$的高$H(P)$是其系数的绝对值中的最大者。对于实数$\xi$和$n \geq 1$，令$w_n(\xi) \in [0, \infty]$为满足以下条件的$w \geq 0$的最小上界：
$$ 0 < \lvert P(\xi)\rvert < H(P)^{-w} $$ {#eq:dliu-mahler}
该条件对无穷多个次数不超过$n$的整系数多项式$P$成立；如果不存在这样的$w$，则为$0$。令$w(\xi) = \limsup_{n \to \infty}w_n(\xi)/n$。

::: definition def:dliu-mahler-classes (马勒的班级)
一个实数 $\xi$ 是

- 一个A数如果$w(\xi) = 0$；
- 一个S数如果$0 < w(\xi) < \infty$；
- 一个T数如果$w(\xi) = \infty$和$w_n(\xi) < \infty$对每一个$n$成立；
- 一个U数如果$w_n(\xi) = \infty$对于某个$n$成立。
:::

一个实数恰好属于一个类，因为$w_n(\xi) = \infty$对所有$n' \geq n$给出$w_{n'}(\xi) = \infty$。A数是实代数数[@ooto2019]。刘维尔数属于最后一类。

::: proposition prop:dliu-u-numbers (一次的) {lean="none: Mathlib has no classes of Mahler"}
设$\xi$为无理数。则$w_1(\xi) = \mu(\xi) - 1$成立。特别地，每一个刘维尔数都是U数。
:::

::: proof
设 $P = qx - p$，且满足 $q \geq 1$ 和 $\lvert P(\xi)\rvert < 1$。则有 $\lvert P(\xi)\rvert = q\lvert\xi - p/q\rvert$，以及 $q \leq H(P) \leq (\lvert\xi\rvert + 1)q$。因此，至多相差一个常数因子，$H(P)$ 是 $q$。这个常数不影响指数，因为 $H(P)$ 在两个问题中都是无界的。

若$\nu < \mu(\xi)$和$\nu > 1$，则存在无穷多个$p/q$（最简形式）满足$q\lvert\xi - p/q\rvert < q^{-(\nu-1)}$。因此$w_1(\xi) \geq \mu(\xi) - 1$。

反过来，设$w > 0$，且有无穷多个$P$，其次数至多为$1$，满足@eq:dliu-mahler。常数不满足此式，因为它们的绝对值至少为$1$。以$-P$代替$P$时，可取$q \geq 1$。将$P = kP_0$写成$k \geq 1$与互素的$P_0$系数之形式。则$P_0$也满足@eq:dliu-mahler。若仅有有限个$P_0$出现，则其中一个会伴随无穷多个$k$。但对所有这些$k$，$\lvert P_0(\xi)\rvert < k^{-1-w}H(P_0)^{-w}$不成立，因为$P_0(\xi) \neq 0$。因此存在无穷多个最简分数，且$\mu(\xi) \geq w + 1$。

对于一个李欧维数$\mu(\xi) = \infty$由@prop:dliu-measure-exponent，因此$w_1(\xi) = \infty$。
:::

哪一类是典型的一类？由@thm:dliu-residual-null几乎没有任何数是刘维尔数。更进一步的事实是。

::: theorem thm:dliu-almost-s (几乎每一个数都是S数，已说明。) {lean="none: not in Mathlib"}
几乎每一个实数，从勒贝格测度的意义上说，都是S数。
:::

::: theorem thm:dliu-e-s (波普肯指出) {lean="none: not in Mathlib"}
数 $e$ 是一个 S 数。
:::

两者均见于@ooto2019的引言部分，并附有出处。第一个属于马勒的理论@mahler1932，第二个来自波普肯的工作@popken1929。该类是稳定的：若两个超越实数是同一个多项式方程$P(x, y) = 0$的根，且该多项式具有整数系数$P \neq 0$，则这两个数属于同一类@ooto2019。由于$L$是U数，而$e$是S数，因此$e$与刘维尔常数之间不存在这样的多项式方程。首个T数由施密特发现，时间比马勒定义之后超过三十年。

::: remark rem:dliu-transcendence-measure (超越性度量)
设$\xi$为超越数。$\xi$的**超越性测度**是下界$\lvert P(\xi)\rvert \geq \Phi(n, H)$，由函数$\Phi > 0$给出，该函数对所有次数不超过$n$、高度不超过$H$的整系数多项式$P \neq 0$成立。对于$n = 1$，它包含一个无理性的测度。不等式@eq:dliu-eta给出了$\xi = e$的此类函数：将有限个$P$分别除以$x$的幂，如前所述选择素数@eq:dliu-eta，并取最小下界。马勒也给出了$\pi$的逼近的显式界限[@mahler1953]。
:::

::: check chk:dliu-classes
1. 设$\xi$是一个次数为$2$的实代数数。它属于哪一类？$w_1(\xi)$是什么？
2. $\pi$是一个U数，因为存在一个次数为$1$的多项式吗？使用@cor:dliu-pi-measure。
3. $L + e$能否是代数数？
:::
