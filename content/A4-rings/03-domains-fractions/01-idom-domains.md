---
title: 整环
---

在$\mathbb{Z}$中，若$3a = 3b$则$a = b$：我们可以约去因子$3$。在$\mathbb{Z}/6$中则不行，因为$3 \cdot 1 = 3 \cdot 3 = 3 \cdot 5 = 3$。原因在于零因子：$3 \cdot 2 = 0$在$\mathbb{Z}/6$中。本节命名那些满足消去性质的环。

## 整环

::: definition def:idom-domain (整环)
一个**整环**是具有$1 \neq 0$的可交换环$R$，且没有零因子。因此，对所有$R$中的$a$和$b$，如果$ab = 0$，则$a = 0$或$b = 0$。
:::

::: lean def:idom-domain
:::

我们常简称为“整环”，正如第二章所做的那样。条件$1 \neq 0$排除了零环，就像数字$1$不是素数一样。等价地，由@thm:rquo-prime-maximal可知，交换环$R$是整环当且仅当它的理想$(0)$是素理想。

::: example ex:idom-domains (整环与非整环的环)
1. 环$\mathbb{Z}$是整环：两个非零整数的乘积非零。
2. 每一个域$F$都是一个整环。如果$ab = 0$和$a \neq 0$，则$b = a^{-1}ab = a^{-1}0 = 0$。
3. 整环的子环是整环。子环中的零因子也是较大环中的零因子。因此，域的每个子环都是整环，例如$\mathbb{C}$中的$\mathbb{Z}[i]$和$\mathbb{R}$中的$\mathbb{Z}[\sqrt 2]$。
4. 环$\mathbb{Z}/6$不是整环，因为$2 \cdot 3 = 0$。环$\mathbb{Z} \times \mathbb{Z}$不是整环，因为$(1, 0)(0, 1) = (0, 0)$。
5. 连续函数环$C[0, 1]$不是整环。设$f$在$[0, \tfrac12]$上为$0$，$g$在$[\tfrac12, 1]$上为$0$，且$f(1) = g(0) = 1$，二者都是分段线性的。则$fg = 0$。
6. 矩阵环$M_2(\mathbb{R})$不是整环。它不可交换，且有零因子，例如$E_{12}E_{12} = 0$。
:::

多项式环构成一大类整环。设$R$为一个整环，$f = a_m x^m + \dots + a_0$和$g = b_n x^n + \dots + b_0$是$R[x]$中的两个非零多项式，且$a_m \neq 0$与$b_n \neq 0$。多项式$fg$的最高次项是$a_m b_n x^{m + n}$，且$a_m b_n \neq 0$。因此$fg \neq 0$，且
$$ \deg(fg) = \deg f + \deg g . $$
所以当$R$是整环时，$R[x]$是整环。特别地，对于域$F$，$\mathbb{Z}[x]$和$F[x]$都是整环。在含有零因子的环上，次数法则失效：在$(\mathbb{Z}/4)[x]$中，$(2x + 1)^2 = 4x^2 + 4x + 1 = 1$。

## 消去律

::: proposition prop:idom-cancellation (消去律)
设$R$为具有$1 \neq 0$的交换环。则$R$是整环当且仅当$R$中成立消去律：对所有满足$c \neq 0$的$a$、$b$和$c$属于$R$，若$ac = bc$，则$a = b$。
:::

::: proof
设$R$为整环，且设$ac = bc$满足$c \neq 0$。则$(a - b)c = 0$，所以$a - b = 0$，且$a = b$。反之，设消去律成立，且设$ab = 0$满足$a \neq 0$。则$ba = 0 \cdot a$，消去$a$即得$b = 0$。
:::

::: lean prop:idom-cancellation
:::

换句话说，$R$是整环当且仅当从$R$到$R$的映射$x \mapsto cx$对每个$c \neq 0$都是单射。@fig:idom-cancellation展示了$c = 3$在$\mathbb{Z}/6$和$\mathbb{Z}/7$中时的这个映射。

::: figure fig:idom-cancellation {fig=a4-idom-cancellation width=0.85}
映射$x \mapsto 3x$，从上行到下行。左：在$\mathbb{Z}/6$中，该映射是三对一。来自$1$、$3$和$5$的箭头都指向$3$，因此因子$3$不能约去，下方有四个元素没有箭头。右：在$\mathbb{Z}/7$中，该映射是一个置换。
:::

::: proposition prop:idom-zn-domain (当 Z/n 是一个整环时)
设$n \geq 2$。环$\mathbb{Z}/n$是整环当且仅当$n$是素数。
:::

::: proof
若$n = ab$且$1 < a, b < n$，则$a \neq 0$和$b \neq 0$在$\mathbb{Z}/n$中非零，但$ab = 0$。所以$\mathbb{Z}/n$不是整环。设$n = p$为素数，且设$ab = 0$在$\mathbb{Z}/p$中。则$p$整除整数$ab$，所以由欧几里得引理（@thm:euclid-lemma），$p$整除$a$或$b$。所以$a = 0$或$b = 0$在$\mathbb{Z}/p$中。
:::

::: lean prop:idom-zn-domain
:::

第二章证明了更多：$\mathbb{Z}/p$是域（@cor:rquo-zn-field）。下一个定理解释了为什么必然如此。有限整环中容不下没有逆元的元素。

::: theorem thm:idom-finite-domain-field (有限整环是域)
每一个有限整环都是一个域。
:::

::: proof
设$R$为有限整环，且$a \neq 0$在$R$中。由@prop:idom-cancellation可知，从$R$到$R$的映射$x \mapsto ax$是单射。有限集到自身的单射是满射。所以存在$x$使$ax = 1$，又因$R$可交换，$xa = 1$也成立。所以每个非零元素都是单位，$R$是域。
:::

::: lean thm:idom-finite-domain-field
:::

这是第一章的@exr:rng-finite-domain。该证明并未求出逆元：它只表明逆元存在。在$\mathbb{Z}/7$中，@fig:idom-cancellation的映射$x \mapsto 3x$在$x = 5$处命中$1$，所以$3^{-1} = 5$。需要“有限”这个词：$\mathbb{Z}$和$F[x]$是无限整环，不是域。

::: example ex:idom-finite-domains (有限整环)
1. 域的每个有限子环都是域。例如，域中满足$\alpha^2 = \alpha + 1$的集合$\{0, 1, \alpha, 1 + \alpha\}$，其中$1 + 1 = 0$；它在加法和乘法下封闭，所以是一个四元域，即@ex:rquo-f4中的域$\mathbb{F}_4$。
2. 设$P$是有限交换环$R$的素理想。由@thm:rquo-prime-maximal可知，$R/P$是有限整环，所以它是域，且$P$是极大理想。因此，在有限交换环中，素理想和极大理想是同一批理想。
3. 环$\mathbb{Z}[i]/(3)$有$9$个元素。第二章将其与域$\mathbb{F}_9$（@ex:rquo-f9）等同。@thm:idom-finite-domain-field给出了另一个证明它是一个域，一旦我们知道它没有零因子。
:::

## 多项式的根

在整环中，多项式的根不多于其次数。在其他环中，根可以更多：在$\mathbb{Z}/8$中，多项式$x^2 - 1$有四个根$1, 3, 5, 7$，因为$3^2 = 9$、$5^2 = 25$和$7^2 = 49$模$8$都等于$1$。

::: proposition prop:idom-roots (整环中的根)
设$R$为一个整环，并设$f \in R[x]$是一个次数为$n$的非零多项式。那么$f$在$R$中至多有$n$个根。
:::

::: proof
首先，对于$r$中的每一个$R$，在$R[x]$中存在一个$q$，满足$f(x) = (x - r)q(x) + f(r)$。确实，$f(x) - f(r)$是若干项$a_k(x^k - r^k)$与$x^k - r^k = (x - r)(x^{k-1} + x^{k-2}r + \dots + r^{k-1})$的和。我们通过关于$n$的归纳法来证明这一结论。当$n = 0$时，$f$是一个非零常数，没有根。设$n \geq 1$，并设$r$为一个根。则$f = (x - r)q$成立，且由次数法则得$\deg q = n - 1$。若$s \neq r$是另一个根，则$(s - r)q(s) = 0$成立，且$s - r \neq 0$，因此$q(s) = 0$成立。由归纳法可知，$q$至多有$n - 1$个根，所以$f$至多有$n$个根。
:::

::: lean prop:idom-roots
:::

@sec:idom-frobenius利用这一点来找出弗罗贝尼乌斯映射固定的元素。

::: check chk:idom-domains
1. 下列环中哪些是整环：$\mathbb{Z}/9$、$\mathbb{Z}/11$、$\mathbb{Z}[x]/(x^2)$和$\mathbb{Q} \times \mathbb{Q}$？
2. 在$\mathbb{Z}/12$中找出满足$ac = bc$且$a \neq b$的$a$、$b$和$c \neq 0$。
3. 用映射$x \mapsto 4x$求$4$在$\mathbb{Z}/11$中的逆元。
4. 求 $x^2 + x$ 在 $\mathbb{Z}/6$ 中的根。为何这不与 @prop:idom-roots 相矛盾？
:::
