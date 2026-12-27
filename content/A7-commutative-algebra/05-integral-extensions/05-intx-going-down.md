---
title: 向下定理
---

往上从一个素数$\mathfrak{q}$开始，过渡到更大的素数，经过商环$B/\mathfrak{q}$。往下则转向更小的素数，商环无助于此过程。它还需要更多假设：@exr:intx-going-down-fails给出了一个域扩张的整闭基环失效的例子，因为基环不是整闭的。下面的证明在整闭基环上成立。它利用了元素在域上的共轭，通过A5的最小多项式。

## 对理想的整性

第一步加强@thm:intx-integral-criteria。$\mathfrak{p}B$中的元素是整的，而且它的方程可取为所有低次项系数都在$\mathfrak{p}$中。

::: lemma lem:intx-ideal-integral (扩张理想的元素)
设$A \subseteq B$为整扩张，$I$为$A$的理想，且$y \in IB$。则
$$ y^n + a_1 y^{n-1} + \dots + a_n = 0 $$ {#eq:intx-ideal-equation}
对某个$n \ge 1$和某些$a_1, \dots, a_n \in I$成立。
:::

::: proof
用$c_l \in I$和$b_l \in B$写出$y = c_1 b_1 + \dots + c_m b_m$。由@prop:intx-tower的第2部分，$M = A[b_1, \dots, b_m]$是有限$A$-模，且$yM \subseteq IM$。把@lem:intx-determinant-trick用于乘$y$，得到$a_1, \dots, a_n \in I$，其中$(y^n + a_1 y^{n-1} + \dots + a_n) M = 0$。由于$1 \in M$，这就是@eq:intx-ideal-equation。
:::

::: lean lem:intx-ideal-integral
:::

::: lemma lem:intx-minpoly-ideal (素理想上的最小多项式)
设$A$是整闭整环，其分式域为$K$，设$\mathfrak{p}$是$A$的素理想，设$L$是包含$K$的域。若$y \in L$满足@eq:intx-ideal-equation，其中所有$a_i \in \mathfrak{p}$，则它在$K$上的最小多项式为
$$ m_y = x^r + u_1 x^{r-1} + \dots + u_r \quad \text{with } u_1, \dots, u_r \in \mathfrak{p} . $$
:::

::: proof
由@lem:intx-minpoly知，$m_y$属于$A[x]$。设$y_1, \dots, y_r$是它在$L$上某个分裂域中的根，即$y$在$K$上的共轭。由于$m_y$整除@eq:intx-ideal-equation的多项式，每个$y_j$都满足@eq:intx-ideal-equation。由@prop:intx-tower的第2部分，$C = A[y_1, \dots, y_r]$是有限$A$-模。每个$y_j^n = -(a_1 y_j^{n-1} + \dots + a_n)$属于$\mathfrak{p}C$，所以$y_j$属于$\mathfrak{p}C$的根理想。每个$u_i$差一个符号是$y_j$的整系数多项式，且没有常数项。所以$u_i$也属于根理想，从而$c = u_i^t \in \mathfrak{p}C$，其中$t$。由@lem:intx-ideal-integral用于$A \subseteq C$，得$c^N = -(e_1 c^{N-1} + \dots + e_N)$，其中$e_j \in \mathfrak{p}$。由于$c \in A$，右边属于$\mathfrak{p}$。所以$c^N \in \mathfrak{p}$，又因$\mathfrak{p}$是素理想，得$u_i \in \mathfrak{p}$。
:::

::: lean lem:intx-minpoly-ideal
:::

## 定理

::: theorem thm:intx-going-down (向下定理)
设$A \subseteq B$是整环的整扩张，且$A$是整闭的。设$\mathfrak{p}' \subseteq \mathfrak{p}$是$A$的素理想，$\mathfrak{q}$是$B$中位于$\mathfrak{p}$上的素理想。则存在$B$的素理想$\mathfrak{q}' \subseteq \mathfrak{q}$，位于$\mathfrak{p}'$上。
:::

::: proof
设$K$和$L$分别是$A$和$B$的分式域，所以$K \subseteq L$。集合
$$ U = \{ as : a \in A \setminus \mathfrak{p}', \ s \in B \setminus \mathfrak{q} \} $$
是$B$中的乘集，且不包含$0$。

先证$\mathfrak{p}'B \cap U$是空集。假设$y = as \in \mathfrak{p}'B$，其中$a \notin \mathfrak{p}'$且$s \notin \mathfrak{q}$。由@lem:intx-ideal-integral和@lem:intx-minpoly-ideal，$m_y = x^r + u_1 x^{r-1} + \dots + u_r$，其中所有$u_i \in \mathfrak{p}'$。现在$s = y/a$，其中$a \in K$非零，所以
$$ m_s(x) = a^{-r} m_y(ax) = x^r + v_1 x^{r-1} + \dots + v_r , \qquad v_i = u_i/a^i . $$
这个首一多项式在$K$上不可约，因为$m_y$不可约，所以它是$s$的最小多项式。元素$s \in B$在$A$上是整的，所以由@lem:intx-minpoly得$v_i \in A$。于是$a^i v_i = u_i \in \mathfrak{p}'$和$a \notin \mathfrak{p}'$推出$v_i \in \mathfrak{p}'$。所以$s^r = -(v_1 s^{r-1} + \dots + v_r)$属于$\mathfrak{p}'B \subseteq \mathfrak{p}B \subseteq \mathfrak{q}$，从而$s \in \mathfrak{q}$，矛盾。

所以$U^{-1}(\mathfrak{p}'B)$是$U^{-1}B$的真理想，并包含于某个极大理想$\mathfrak{n}$。由@thm:lclz-prime-correspondence，$\mathfrak{n}$在$B$中的原像$\mathfrak{q}'$是素理想，它包含$\mathfrak{p}'B$且不含$U$。由于$\mathfrak{q}'$不含$B \setminus \mathfrak{q}$，得$\mathfrak{q}' \subseteq \mathfrak{q}$。由于它不含$A \setminus \mathfrak{p}'$，得$\mathfrak{q}' \cap A \subseteq \mathfrak{p}'$。又$\mathfrak{p}' \subseteq \mathfrak{p}'B \cap A \subseteq \mathfrak{q}' \cap A$。所以$\mathfrak{q}' \cap A = \mathfrak{p}'$。
:::

::: lean thm:intx-going-down
:::

和向上定理一样，这个定理可以提升整条链，只是现在是从上往下（@fig:intx-going-down）。在$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$中，底环$\mathbb{Z}[x]$是唯一分解整环，所以由@prop:intx-ufd-normal它是整闭的。从$(x, 5)$上的$(x, 2 + i)$出发，沿$(5) \subset (x, 5)$向下走。$(2 + i)$和$(2 - i)$都位于$(5)$上，因为$\mathbb{Z}[i][x]/(2 \pm i) \cong \mathbb{F}_5[x]$。只有$(2 + i)$在$(x, 2 + i)$内部，因为$2 - i$在$\mathbb{Z}[i]$中不是$2 + i$的倍数。所以定理必须在$\mathfrak{p}'$上的素理想中挑选，证明借助的是集合$U$。

::: figure fig:intx-going-down {fig=a7-intx-going-down width=0.8}
$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$中的向下定理。链$(0) \subset (5) \subset (x, 5)$从上方的素理想$(x, 2 + i)$开始向下提升。素理想$(2 - i)$也位于$(5)$上，但它不在$(x, 2 + i)$内部，所以被划去。
:::

## 向下定理何时失效

如果底环不是整闭的，$B$的一个素理想可能位于$\mathfrak{p}$上，而它下面没有位于$\mathfrak{p}'$上的素理想。标准例子是把平面中的两条直线粘在一起。设$B = k[x, y]$，设$A$是满足$f(0, y) = f(1, y)$的$f \in B$构成的环。则$x$是$T^2 - T - (x^2 - x)$的根，且$x^2 - x \in A$，所以$B = A[x]$在$A$上是整的。它的谱是把直线$x = 0$与直线$x = 1$粘合后的平面（@fig:intx-counterexample）。原点和点$(1, 0)$在$\operatorname{Spec} A$中变成同一个点。直线$x + y = 1$经过$(1, 0)$，但不经过原点。在粘合点上方，它只在$(1, 0)$处有一个分支。所以从$(x - 1, y)$到这条直线的素理想，向下定理成立；从$(x, y)$出发则不成立。@exr:intx-going-down-fails证明了这一点。

::: figure fig:intx-counterexample {fig=a7-intx-counterexample width=0.7}
$A \subseteq k[x, y]$中的向下定理不成立，其中$A$把直线$x = 0$与直线$x = 1$粘在一起。原点$\mathfrak{q} = (x, y)$和点$(1, 0)$位于$A$的同一个素理想上。直线$x + y = 1$给出$A$的一个更小的素理想。其上唯一能位于$k[x, y]$中的素理想是$(x + y - 1)$，对应的直线经过$(1, 0)$，但不经过原点。
:::

底环$A$不是整闭的：$x = (x^3 - x^2)/(x^2 - x)$在其分式域中，而且是整的，但$x \notin A$。

环$B$也必须是整环。设$A = k[x]$，$B = k[x, y]/(xy, y^2 - y) \cong k[x] \times k$。素理想$(x, y - 1)$位于$(x)$上，且不包含任何其他素理想，所以它下面没有位于$(0)$上的素理想。

@fig:intx-map汇总了本节和前二节的结果。有限代数是整的，整扩张具有覆盖定理、向上定理和不可比定理。向下定理还需要更多条件。

::: figure fig:intx-map {fig=a7-intx-map width=0.9}
本章目前的结论。有限代数是整的，有限生成的整代数是有限的。整扩张具有覆盖定理、向上定理和不可比定理，所以保持维数。向下定理还需要底环整闭，并且上面的环是整环。
:::

::: check chk:intx-going-down
1. 找出$\mathbb{Z}[i][x]$中位于$(5)$上、并且在$(x - 2, 2 - i)$内的素理想。
2. 在证明中，为什么$U$不包含$0$？
3. $\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-3}]$满足@thm:intx-going-down吗？直接对它检验向下定理。
:::
