---
title: Hensel 环
---

本章中完备性只用在一个地方：让序列收敛。这些结果本身只涉及根和因式。哪些环不完备也满足这些结果？

::: definition def:lhen-henselian (Hensel 环)
设$A$是交换局部环，极大理想为$\mathfrak{m}$，剩余域为$k$。若对每个首一多项式$f \in A[x]$，$\bar f$在$k$中的每个单根都是$f$在$A$中某个根约化后的结果，则称它为**亨泽尔环**。域$K$上的非阿基米德绝对值是亨泽尔的，如果它的赋值环$\mathcal{O}_K$是亨泽尔环。
:::

::: lean def:lhen-henselian
:::

在每个局部环中，提升的根是唯一的。若$b$和$b + h$都是根，$h \in \mathfrak{m}$，且$f'(b)$是单位，则$0 = f(b + h) = h(f'(b) + gh)$且$g \in A$，第二个因子是单位。

由A7的@prop:acmp-hensel可知，每个完备局部环都是 hensel 环。完备域的赋值环也是 hensel 环（由@prop:lhen-newton可知），对稠密值群也成立。环$\mathbb{Z}_{(p)}$不是 hensel 环。多项式$x^2 + x + p$模$p$有单根$0$和$-1$。它没有有理根，因为其判别式$1 - 4p$为负。

::: theorem thm:lhen-henselian (Hensel 性质的各种形式) {lean="none: Mathlib has henselian local rings with the form for simple roots, but not the other forms of the theorem"}
设$K$是一个带有非阿基米德绝对值及赋值环$\mathcal{O}$的域。下列条件等价。

1. $\mathcal{O}$是 hensel 环。
2. 设$f \in \mathcal{O}[x]$为首一多项式，设$\bar f = g_1h_1$，其中首一多项式$g_1, h_1 \in k[x]$互素。则存在首一多项式$g, h \in \mathcal{O}[x]$，满足$f = gh$、$\bar g = g_1$和$\bar h = h_1$。
3. 设$f \in \mathcal{O}[x]$和$a \in \mathcal{O}$满足$\lvert f(a) \rvert < \lvert f'(a) \rvert^2$。则$f$有一个根$\xi \in \mathcal{O}$，且满足$\lvert \xi - a \rvert < \lvert f'(a) \rvert$。
:::

::: proof
*思路。* 由（2）和（3）立即得到（1）。对（1）$\Rightarrow$（3），我们作变量代换。对（1）$\Rightarrow$（2），我们在完备化上分解，并证明因子的系数在$K$中。为此，我们从$f$构造模$\mathfrak{m}$有单根的多项式。

*(2)$\Rightarrow$(1)。* 若$\alpha$是$\bar f$的单根，则$\bar f = (x - \alpha)h_1$，且两个因子互素。因式$g$在$x - \alpha$上的次数为$1$，由此得到该根。

*(3)$\Rightarrow$(1)。* 若$a$表示单根，则$\lvert f(a) \rvert < 1 = \lvert f'(a) \rvert^2$。

*(1)$\Rightarrow$(3)。* 令$\delta = f'(a)$，且$f(a) = c\delta^2$，其中$\lvert c \rvert < 1$。若$c = 0$，取$\xi = a$。否则把$f(a + \delta y)$按$y$的幂展开。$y^i$的系数在$\delta^i\mathcal{O}$中，所以
$$ f(a + \delta y) = \delta^2\Bigl( c + y + \sum_{i = 2}^{n} e_iy^i \Bigr) , \qquad e_i \in \mathcal{O} , \quad n \geq 2 . $$
我们令$y = c/w$，用$w^n/c$乘括号，得到首一多项式
$$ G(w) = w^n + w^{n - 1} + \sum_{i = 2}^{n} e_ic^{i - 1}w^{n - i} \in \mathcal{O}[w] . $$ {#eq:lhen-reversed}
它的约化是$w^{n - 1}(w + 1)$，有单根$-1$。由（1）它有一个根$w \equiv -1$，且$w$是单位。所以$\xi = a + \delta c/w$是$f$的根，且$\lvert \xi - a \rvert = \lvert \delta c \rvert < \lvert \delta \rvert$。

*(1)$\Rightarrow$(2)。* 若绝对值是平凡的，则$\mathcal{O} = k$，无需证明。设它非平凡。则$\mathfrak{m}$是无限的。设$\hat K$为完备化，赋值环为$\hat{\mathcal{O}}$。由@prop:lcmp-invariants，它的剩余类域同样是$k$。由@thm:lhen-factorization存在首一多项式$g, h \in \hat{\mathcal{O}}[x]$，满足$f = gh$、$\bar g = g_1$和$\bar h = h_1$。我们证明$g \in K[x]$。

设$d = \deg f$，$m = \deg g$，并设$\alpha_1, \dots, \alpha_d$是$f$在$\hat K$的代数闭包中的根。对$w \in \mathcal{O}[x]$，令
$$ F_w(T) = \prod_{S} \Bigl( T - \prod_{i \in S} w(\alpha_i) \Bigr) , $$ {#eq:lhen-resolvent}
其中$S$遍历$\{1, \dots, d\}$的包含$m$个元素的子集。$F_w$的系数在$\alpha_i$中对称。因此，它们是$f$和$w$的系数以及$F_w \in \mathcal{O}[T]$的整数系数多项式。用$\bar f$的根所得到的相同公式给出约化$\bar F_w$。

多项式$g_1$与$h_1$互素。因此存在多项式$u \in \mathcal{O}[x]$，满足$\bar u \equiv 1$（模$g_1$），且$\bar u \equiv 0$（模$h_1$）。对于$c \in \mathfrak{m}$，令$w = u \cdot (1 + cx)$。那么$\bar w = \bar u$在$g_1$的$m$个根处取值$1$，在$h_1$的$d - m$个根处取值$0$。若$S$由$g_1$的根组成，则关于$S$的乘积为$1$；否则，关于所有其他$S$，该乘积为$0$。所以
$$ \bar F_w(T) = (T - 1)\,T^{N - 1} , \qquad N = \binom dm . $$
由(1)可知，存在$F_w$的根$\theta \in \mathcal{O}$，且$\theta \equiv 1$。在$\hat{\mathcal{O}}$中，我们知道$F_w$还有另一个根，其约化为$1$，即$g$所有根的乘积，而其值为$\operatorname{Res}(g, w)$。单根只能提升出一种方式，所以
$$ \rho(c) := \operatorname{Res}(g, w) = \operatorname{Res}(g, u)\prod_{g(\alpha) = 0}(1 + c\alpha) \in \mathcal{O} . $$ {#eq:lhen-rho}

对于$c = 0$，这说明$\rho(0) = \operatorname{Res}(g, u)$在$\mathcal{O}$中，并且是一个单位。所以
$$ \frac{\rho(c)}{\rho(0)} = 1 + s_1c + s_2c^2 + \dots + s_mc^m \in \mathcal{O} \qquad \text{for every } c \in \mathfrak{m} , $$
其中$s_i$是$g$的根的初等对称函数。我们取$m + 1$个互不相同的元素$c \in \mathfrak{m}$。关于系数$1, s_1, \dots, s_m$的范德蒙德方程组的所有项都在$K$中，因此所有$s_i$都属于$K$。它们至多相差一个符号是$g$的系数，所以$g \in K[x]$。由除法得$h \in K[x]$。这些系数属于$\hat{\mathcal{O}} \cap K = \mathcal{O}$。
:::

因此，本章后续由单未知量牛顿条件推出的每个结论都适用于亨泽尔绝对值：有限剩余域情形的@prop:lhen-roots-of-unity，@prop:lhen-powers，以及@prop:lhen-smooth的第1部分。

## 一个不完备的亨泽尔环

::: proposition prop:lhen-algebraic (代数$p$进整数) {lean="none: the proof is long and is left to a later pass"}
设$A$是$\mathbb{Z}_p$中所有在$\mathbb{Q}$上代数的元素所成的集合。那么$A$是一个亨泽尔离散赋值环，极大理想为$pA$，剩余域为$\mathbb{F}_p$，并且$A$不完备。
:::

::: proof
$\mathbb{Q}_p$中在$\mathbb{Q}$上代数的元素构成一个域$K_0$，而$A = K_0 \cap \mathbb{Z}_p$是该域关于限制绝对值的赋值环。值群是$\mathbb{Q}_p$的值群，因为$p \in K_0$。剩余域是$\mathbb{F}_p$，因为$\mathbb{Z} \subseteq A$。

设首一多项式$f \in A[x]$模$p$有单根。由@thm:padl-hensel知，它提升为一个根$\xi \in \mathbb{Z}_p$。元素$\xi$在$K_0$上代数，而$K_0$在$\mathbb{Q}$上代数，所以$\xi$在$\mathbb{Q}$上代数，且属于$A$。因此$A$是亨泽尔环。

代数元素只有可数多个，而$\mathbb{Z}_p$不可数。所以$A \neq \mathbb{Z}_p$。集合$A$包含$\mathbb{Z}$，它在$\mathbb{Z}_p$中稠密。若一个完备子集包含$\mathbb{Z}$，它就既是闭集又等于$\mathbb{Z}_p$，因此$A$不完备。
:::

@fig:lhen-henselian比较了三个环在$p = 7$情形下的情况。环$\mathbb{Z}_{(7)}$包含$3x - 1$的根，而只有$A$和$\mathbb{Z}_7$包含$x^2 - 2$的根。数$\sum_n 7^{n!}$属于$\mathbb{Z}_7$。它不是代数数，理由与刘维尔的论证相同（@exr:lhen-liouville）。因此$A$不包含它。

::: figure fig:lhen-henselian {fig=t5-lhen-henselian width=0.95}
三个剩余域都是$\mathbb{F}_7$的环：在$7$处对$\mathbb{Z}$作局部化得到的环，由$\mathbb{Z}_7$中代数元素构成的环$A$，以及$\mathbb{Z}_7$。每一行写出一个多项式，它有一个根属于该环，但不属于三个环中更小的环。两列分别说明该环是否为亨泽尔环、是否为完备环。
:::

位于$\mathbb{Z}_{(p)}$和$\mathbb{Z}_p$之间的每个亨泽尔环都包含$A$。这是定理[@nagata1962]，我们不需要用到它。环$A$称为$\mathbb{Z}_{(p)}$的亨泽尔化。代数几何使用亨泽尔化，是因为它的元素都是代数元，所以来自有限扩张；而完备化失去了这一性质。

::: pitfall pit:lhen-monic-needed (整数根与所有根)
@thm:lhen-henselian的陈述(2)针对首一多项式，而@thm:lhen-factorization针对所有满足$\bar f \neq 0$的$f$。不要把(1)理解为对每个根的断言。多项式$(x - 1)(x^2 - 5)$在$\mathbb{Z}_5$上的约化为$(x - 1)x^2$。单根$1$可以提升，但重根$0$不是$\mathbb{Z}_5$中任何根的约化。
:::

::: check chk:lhen-henselian
1. 域是亨泽尔环吗？
2. 证明：取多项式$x^2 - c$，$\mathbb{Z}_{(2)}$不满足@thm:lhen-henselian的第(3)条。
3. 由@prop:lhen-algebraic给出的、兰兰的环$A$（其中$p = 7$）是否包含$2$、$3$和$15$的平方根？
:::
