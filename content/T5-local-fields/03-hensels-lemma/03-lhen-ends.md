---
title: 两端的系数
---

一个在中间部分“大”的完备域上的多项式必定可分解。这是@thm:lhen-factorization的直接推论，第五章在此基础上建立绝对值的扩张。

::: corollary cor:lhen-ends (最大系数出现在一端) {lean="none: the proof needs Hensel's lemma for factorizations, which Mathlib does not have"}
设$K$是完备的，设$f(x) = a_nx^n + \dots + a_1x + a_0 \in K[x]$是不可约的，次数为$n \geq 1$。

1. $\lVert f \rVert = \max(\lvert a_0 \rvert, \lvert a_n \rvert)$.
2. 如果$a_n = 1$和$a_0 \in \mathcal{O}$，那么$f(x) \in \mathcal{O}[x]$。
:::

::: proof
1. 将$f(x)$除以绝对值最大的系数，并设$\lVert f \rVert = 1$。假设$\lvert a_0 \rvert < 1$且$\lvert a_n \rvert < 1$。令$r$为满足$\lvert a_r \rvert = 1$的最小下标。则$0 < r < n$，且
$$ \bar f = x^r \cdot (\bar a_nx^{n - r} + \dots + \bar a_{r + 1}x + \bar a_r) , \qquad \bar a_r \neq 0 . $$ {#eq:lhen-ends}
两个因式互素，因为$0$不是第二个因式的根。由@thm:lhen-factorization知，$f(x)$在$K[x]$中有一个次数为$r$的因式。这与不可约性矛盾。
2. 根据第1部分，所有系数满足 $\lvert a_i \rvert \leq \max(\lvert a_0 \rvert, 1) = 1$。
:::

@fig:lhen-ends比较两种情况中系数的大小。

::: figure fig:lhen-ends {fig=t5-lhen-ends width=0.95}
两个多项式在$\mathbb{Q}_3$上的系数阶，小阶画在高处。左图：$x^4 + 3x^3 + 9x^2 + 3x + 3$不可约，且没有系数的阶高于两端中较大者。右图：$3x^4 + 9x^3 + x^2 + 3x + 9$在中间的阶较高，因此可分解。
:::

左边的多项式按艾森斯坦论证不可约。它的约化形式是$x^4$。若它能分解为两个次数较小的首一因子，则根据乘法高斯范数，两个因子都在$\mathbb{Z}_3[x]$中。两者的约化都是$x$的幂，常数项都将被$9$整除。但常数项是$3$。该推论的逆命题不成立：$x^2 - 1$在两端有最大的系数，却可分解。

::: example ex:lhen-middle (一个在中间部分“大”的二次多项式)
设$f(x) = 5x^2 + x + 5$。它在$\mathbb{Q}$上不可约，因为其判别式$-99$为负。在$\mathbb{Q}_5$上，中间系数最大，所以$f(x)$有一个根$\xi \in \mathbb{Q}_5$。两根之积为$1$，和为$-\frac15$。因此一个根的绝对值为$5$，另一个为$\frac15$。事实上，$-99 \equiv 1 \pmod 5$在$\mathbb{Z}_5$中是一个平方。@cor:lhen-ends的第一部分对$\mathbb{Q}$在$5$-进绝对值下不成立，所以该推论需要诸如完备性这样的假设。
:::

一般地，设$f(x) = ax^2 + bx + c$，其中$\lvert b \rvert > \max(\lvert a \rvert, \lvert c \rvert)$，且$ac \neq 0$。该推论表明$f(x)$在$K$上分裂。两个根的绝对值分别为$\lvert c/b \rvert$和$\lvert b/a \rvert$，二者不同。这在特征为$2$的剩余域中也成立，此时用$b^2 - 4ac$的平方根无法看出这一点。第五章的牛顿多边形把这一规则推广到任意次数。

::: pitfall pit:lhen-ends-monic (“整”不只是整的常数项)
第二部分需要一个不可约多项式。多项式$(x - \frac15)(x - 5) = x^2 - \frac{26}{5}x + 1$是首一多项式，常数项为$1$，且它不属于$\mathbb{Z}_5[x]$。
:::

::: check chk:lhen-ends
1. 不使用判别式证明$7x^2 + 3x + 14$在$\mathbb{Q}_7$中有两个不同的根。它们的绝对值是多少？
2. 设$f(x)$在完备域$K$上是首一且不可约的，且有一个系数的绝对值大于$1$。关于$f(0)$你知道什么？
3. $x^3 + \frac13x + 3$在$\mathbb{Q}_3$上是否不可约？
:::
