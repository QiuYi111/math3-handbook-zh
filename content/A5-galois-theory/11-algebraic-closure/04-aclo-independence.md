---
title: 代数独立
---

数$e$是超越数，$e^2$也是超越数。但它们由方程$y = x^2$联系在一起，所以把两者放在一起，并不比单个$e$更“超越”。本节定义“多个互不相关的超越数”的恰当概念。它照搬 A1 中的线性无关性，只是把线性方程换成多项式方程。

## 独立元素

::: definition def:aclo-independent (代数无关元素)
设$L/K$为一个扩张。元素$t_1, \dots, t_n \in L$对$K$是**代数无关**的，当且仅当以$f(t_1, \dots, t_n) = 0$为系数的多项式$f \in K[x_1, \dots, x_n]$只有零多项式$f = 0$。否则它们是代数相关的。集合$S \subseteq L$是代数无关的，当且仅当$S$中任意有限个不同的元素都是代数无关的。
:::

::: lean def:aclo-independent
:::

等价地，同态$K[x_1, \dots, x_n] \to L$是单射。这时$x_i \mapsto t_i$在$K[t_1, \dots, t_n]$上给出一个同构，并且可以扩张为分式域之间的同构。
$$ K(x_1, \dots, x_n) \cong K(t_1, \dots, t_n) . $$
所以，代数无关的元素表现得就像变量。一个元素代数无关，就是指它是超越数，此时同构为@prop:fext-transcendental。

::: example ex:aclo-independent (独立元素与依赖元素)
1. 在$K(x_1, \dots, x_n)$中，变量$x_1, \dots, x_n$在$K$上代数无关，这是由多项式环的定义直接得到的。
2. 在$\mathbb{Q}(x)$中，元素$x$和$x^2$代数相关，因为$f = x_1^2 - x_2$是一个满足$f(x, x^2) = 0$的非零多项式。同样，$e$和$e^2$在$\mathbb{Q}$上代数相关。
3. 设$z = \sqrt{x^2 + y^2}$，其中所涉及的元素位于$\mathbb{Q}(x, y)$的扩张中。则$x$、$y$和$z$代数相关，因为$z^2 - x^2 - y^2 = 0$。但$x$和$z$代数无关，这可由@lem:aclo-adjoin之后的判别法得到。
4. $\mathbb{Q}(x, y)$中的元素$x + y$和$xy$代数无关。它们是$(T - x)(T - y)$的系数，而@exr:aclo-symmetric-independent通过比较超越次数证明了它们的无关性。
5. 在$\mathbb{Q}$上，任何列表只要含有代数数，就代数相关：如果$\alpha$是$m$的根，那么$f = m(x_i)$是一个非零多项式，且在该点取值为零；其中$x_i$是$\alpha$中的变量。所以$\sqrt 2$和$\pi$代数相关。
:::

## 添加一个元素

A1 中的线性代数靠一个事实：往一个向量组的张成空间外添加向量，向量组仍然线性无关。这里也一样，只是把“张成空间”换成“在$K(S)$上代数的元素”。

::: lemma lem:aclo-adjoin (添加一个超越元)
设$S \subseteq L$在$K$上代数无关，且设$t \in L \setminus S$。则$S \cup \{t\}$在$K$上代数无关，当且仅当$t$在$K(S)$上超越。
:::

::: proof
假设$t$是$K(S)$上的代数元，满足$h(t) = 0$，其中$h \in K(S)[x]$是非零元素。将$h$乘以系数的公分母。系数变为$K[S]$中的元素，即有限个$s_1, \dots, s_m \in S$的多项式，且$h$保持非零。由此得到一个非零多项式$f(x_1, \dots, x_m, x)$，其在$f(s_1, \dots, s_m, t) = 0$上成立。因此$S \cup \{t\}$是相关的。

反过来，假设对某个非零的$f$和互不相同的$s_i \in S$，有$f(s_1, \dots, s_m, t) = 0$。将$f = \sum_j g_j(x_1, \dots, x_m)\,x^j$写成若干项之和，每一项形如系数乘以某个$g_j \neq 0$的幂。由于$S$代数无关，所以$g_j(s_1, \dots, s_m) \neq 0$。于是$h = \sum_j g_j(s_1, \dots, s_m)\,x^j$是$K(S)[x]$中的非零多项式，且$h(t) = 0$。所以$t$在$K(S)$上代数。
:::

::: lean lem:aclo-adjoin
:::

这个引理给出了逐个加入元素进行检验的方法。列表$x$、$x^2$在第二步失败，因为$x^2$在$\mathbb{Q}(x)$上代数。列表$x$、$\sqrt{x^2 + y^2}$属于@ex:aclo-independent，能通过检验：$\sqrt{x^2 + y^2}$在$\mathbb{Q}(x)$上超越，否则$y$就会在$\mathbb{Q}(x)$上代数。

## 交换引理

在 A1 中，Steinitz 交换引理（见@thm:exchange之后的讨论）用生成列表中的向量换入一个新向量。它的代数形式是：用$S$中的一个元素换入一个新元素$t$。

::: proposition prop:aclo-exchange (交换引理)
设$S \subseteq L$，设$s \in S$，且设$S' = S \setminus \{s\}$。假设$t \in L$在$K(S)$上代数，在$K(S')$上超越。则$s$在$K(S' \cup \{t\})$上代数。
:::

::: proof
因为$t$在$K(S') (s)$上代数，所以存在系数在$K(S')$中的非零多项式$F(y, x)$，使得$F(s, t) = 0$。将$s$的有理函数分母乘到方程两边，使$F$成为$K(S')$上关于$y$和$x$的多项式。写出
$$ F(y, x) = \sum_i h_i(x)\,y^i , \qquad h_i \in K(S')[x] . $$
如果$F$不含$y$，那么$F = h_0(x)$就成为$K(S')$上的非零多项式，并且$h_0(t) = 0$成立，从而$t$在$K(S')$上代数。所以存在某个$h_i$满足$i \geq 1$且非零。于是$h_i(t) \neq 0$，因为$t$在$K(S')$上超越。所以$F(y, t)$是$K(S' \cup \{t\})$上关于$y$的非零多项式，且它在$y = s$处取值为零。
:::

::: lean prop:aclo-exchange
:::

@fig:aclo-exchange展示了一个可行的交换和一个不可行的交换。

::: figure fig:aclo-exchange {fig=a5-aclo-exchange width=0.95}
$\mathbb{Q}(x, y)$中的交换引理，其中$S = \{x, y\}$和$t = x^2 + y^2$满足条件。元素$t$在$\mathbb{Q}(y)$上是超越的，因此可以把$x$换成$t$：$x$是$X^2 - (t - y^2)$在$\mathbb{Q}(y, t)$上的根，且$\mathbb{Q}(x, y)$在$\mathbb{Q}(t, y)$上是代数的。元素$y$不能换成$x + 1$，因为$x + 1$在$\mathbb{Q}(x)$上是代数的。
:::

这两个结论说明，“在$K(S)$上代数”的表现类似于“在$S$的张成中”。把$L$中在$K(S)$上代数的元素组成的集合记作$\operatorname{cl}(S)$。则以下结论成立。

1. $S \subseteq \operatorname{cl}(S)$，且$S \subseteq T$蕴含$\operatorname{cl}(S) \subseteq \operatorname{cl}(T)$。
2. $\operatorname{cl}(\operatorname{cl}(S)) = \operatorname{cl}(S)$，由@thm:fext-algebraic-tower得出。
3. 若$t \in \operatorname{cl}(S)$，则存在有限的$S_0 \subseteq S$，使得$t \in \operatorname{cl}(S_0)$，因为多项式只有有限个系数。
4. @prop:aclo-exchange的交换性质。

向量空间中的张成也具有相同的四条性质，下一节只用到这些性质，并仿照“向量空间的所有基都有相同的大小”这一事实的证明（@thm:dimension-well-defined）。

::: check chk:aclo-independence
1. 证明$x^2$与$y^3$在$\mathbb{Q}(x, y)$中代数无关，而$x^2$、$y^3$和$xy$不是代数无关的。
2. 用@lem:aclo-adjoin证明$x$、$y$、$x + y$在$\mathbb{Q}(x, y)$中构成一个线性相关的列表，并找出一个在该列表上为零的非零多项式。
3. 在@prop:aclo-exchange中取$L = \mathbb{Q}(x, y)$、$S = \{x, y\}$、$s = y$和$t = xy$。检验假设条件，并找出一个定义在$\mathbb{Q}(x, t)$上的多项式，使其有$y$为根。
:::
