---
title: 希尔伯特基定理
---

## 首项式的理想

设$R$为一个环，$I$是$R[x]$的一个理想。非零多项式$f = a_d x^d + \dots + a_0$属于$a_d \neq 0$，其次数为$d$，首项系数为$a_d$。对每个$d \geq 0$，令
$$ L_d(I) = \{ 0 \} \cup \{ \text{leading coefficients of the polynomials in } I \text{ of degree } d \} . $$

::: lemma lem:noeth-leading (首项式的理想)
每一个$L_d(I)$都是$R$的理想，且$L_0(I) \subseteq L_1(I) \subseteq L_2(I) \subseteq \cdots$。
:::

::: proof
设$a, b \in L_d(I)$，$r \in R$。若$a$和$b$都不为$0$，则选取次数为$d$的$f, g \in I$，使其首项系数分别为$a$和$b$。多项式$f - g$属于$I$，且其中$x^d$的系数为$a - b$。若$a - b \neq 0$，则$f - g$的次数为$d$，首项系数为$a - b$，所以$a - b \in L_d(I)$。若$a - b = 0$，则也有$a - b \in L_d(I)$。当$a = 0$或$b = 0$时，情况相同，只需把$f$或$g$换成$0$。同理，$rf \in I$中$x^d$的系数为$ra$，所以$ra \in L_d(I)$。因此$L_d(I)$是一个理想。若$f \in I$的次数为$d$，首项系数为$a$，则$xf \in I$的次数为$d + 1$，且首项系数不变。所以$L_d(I) \subseteq L_{d+1}(I)$。
:::

::: lean lem:noeth-leading
:::

::: example ex:noeth-leading (整数中的首项系数)
令$I = (4, 2x + 2, x^2 + 3)$代入$\mathbb{Z}[x]$。我们得到第一个理想$L_d(I)$。同态$\mathbb{Z}[x] \to \mathbb{Z}/4$带有$x \mapsto 1$，消去三个生成元，因此也消去$I$。常数$c$在$I$中因此模$4$有$c \equiv 0$，且$L_0(I) = (4)$。多项式$2x + 2$给出$2 \in L_1(I)$。若$x + c$在$I$中，其在$\mathbb{F}_2[x]$中的像$x + c$将位于$I$的像内，而该像是$(x^2 + 1) = ((x + 1)^2)$，即$\mathbb{F}_2[x]$的理想。次数为$1$的多项式不是$(x + 1)^2$的倍数。所以$L_1(I) = (2)$。最后，$x^2 + 3$给出$1 \in L_2(I)$，且$L_d(I) = (1)$对$d \geq 2$成立。这条链是
$$ (4) \subsetneq (2) \subsetneq (1) = (1) = \cdots , $$
如@fig:noeth-leading所示。
:::

::: figure fig:noeth-leading {fig=a4-noeth-leading width=0.85}
首项系数的理想$L_d(I)$，对应$\mathbb{Z}[x]$中属于$I = (4, 2x + 2, x^2 + 3)$的多项式。第$d$行标出的是从$-8$到$8$之间属于$L_d(I)$的整数，它的右侧是$I$中次数为$d$、且正首项系数最小的多项式。这条链从$(4)$增长到$(2)$，再到$(1)$，之后一直保持在$(1)$。
:::

## 定理

下一个定理是**希尔伯特基定理**。它说明链条件从$R$传递到$R[x]$。

::: theorem thm:noeth-hilbert-basis (希尔伯特基定理)
如果$R$是诺特环，则$R[x]$是诺特环。
:::

::: proof
设$I$是$R[x]$的一个理想。我们证明$I$是有限生成的。由@lem:noeth-leading可知，理想$L_d = L_d(I)$在$R$中构成一个递增链。该链最终会终止，因为$R$是诺特环：存在一个$N$，使得对所有$d \geq N$都有$L_d = L_N$。每个$L_0, \dots, L_N$都是有限生成的。对每个$d \leq N$，选取多项式$f_{d,1}, \dots, f_{d,k_d}$∈$I$，其次数为$d$，且首项系数生成$L_d$。令$J$为所有$f_{d,j}$生成的理想，这些是有限个多项式。则$J \subseteq I$。

我们证明每个$f \in I$都在$J$中，为此对$f$的次数作归纳。若$f = 0$，则$f \in J$。设$f \neq 0$的次数为$e$，首项系数为$a$，并假设$I$中每个次数小于$e$的多项式都在$J$中。令$d = \min(e, N)$。于是$a \in L_e = L_d$，因此$a = r_1 c_1 + \dots + r_k c_k$，其中$r_j \in R$，$c_j$是$f_{d,j}$的首项系数，且$k = k_d$。该多项式
$$ g = f - x^{e - d} (r_1 f_{d,1} + \dots + r_k f_{d,k}) $$
在于 $I$。被减去的多项式次数至多为 $e$，其 $x^e$ 项的系数是 $r_1 c_1 + \dots + r_k c_k = a$。因此项 $a x^e$ 被抵消，且 $g$ 是 $0$ 或次数小于 $e$。由归纳假设可知 $g \in J$。所以 $f = g + x^{e - d}(\dots)$ 属于 $J$。因此 $I = J$ 是有限生成的。
:::

::: lean thm:noeth-hilbert-basis
:::

在@ex:noeth-leading中，我们可以取$N = 2$，证明给出了生成元$4$、$2x + 2$和$x^2 + 3$。证明比命题本身揭示得更多。如果$R$中的每一个理想至多有$s$个生成元，则这并不限制$R[x]$中理想的生成元个数：我们得到$k_0 + \dots + k_N$个生成元，而$N$依赖于$I$。

这个证明不是构造性的。它没有说明如何从$I$的给定无限描述中求出$N$或多项式$f_{d,j}$。在域上，格罗布纳基和布赫贝格算法使其成为可构造的。计算工作台处理这些内容，而@sec:noeth-dickson迈出第一步。

## 多变量的多项式

::: corollary cor:noeth-polynomials (多项式环是诺特环)
若$R$是诺特环，则$R[x_1, \dots, x_n]$也是诺特环。特别地，当$F$是域时，$F[x_1, \dots, x_n]$和$\mathbb{Z}[x_1, \dots, x_n]$都是诺特环，它们的商环也都是诺特环。
:::

::: proof
环$R[x_1, \dots, x_n]$是$R[x_1, \dots, x_{n-1}][x_n]$，即$n - 1$个变量的多项式环上的一元多项式环。使用@thm:noeth-hilbert-basis，并对$n$作归纳。域和$\mathbb{Z}$由@prop:noeth-pid可知是诺特环，商环由@prop:noeth-quotient可知也是诺特环。
:::

::: lean cor:noeth-polynomials
:::

在诺特环$R$上添加有限多个元素得到的环属于这一类。设$S$是一个环，且有同态$R \to S$，并设$s_1, \dots, s_n \in S$满足：$S$的每个元素都是$s_1, \dots, s_n$的多项式，其系数在$R$的像中。我们称$S$是$R$上的*有限生成代数*。将$x_i$映到$s_i$的同态$R[x_1, \dots, x_n] \to S$是满射，所以$S$是$R[x_1, \dots, x_n]$的商环，因而$S$是诺特环。

::: example ex:noeth-algebras (有限生成代数)
1. $\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$和$\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$是诺特环。
2. $\mathbb{Z}[\tfrac12]$由$\mathbb{Z}$上的$\tfrac12$和$\mathbb{Z}[\tfrac12] \cong \mathbb{Z}[x]/(2x - 1)$生成，它是诺特环，尽管它不是有限生成的$\mathbb{Z}$-模。
3. 曲线$y^2 = x^3$上的多项式函数环$\mathbb{C}[x, y]/(y^2 - x^3)$是诺特环。
4. $\mathbb{Q}$不是$\mathbb{Z}$上的有限生成代数：有限多个分数的分母中仅包含有限多个素数，由它们构成的多项式中不会出现其他素数。但$\mathbb{Q}$是一个域，因此是诺特环。该推论给出了一个充分条件，而非必要条件。
:::

希尔伯特于1890年证明了该定理，适用于形式，即若干变量的齐次多项式@hilbert1890。他的目标是不变量理论，正如本章末尾的注释所述。

::: check chk:noeth-hilbert
1. 设$I = (2x, x^2)$在$\mathbb{Z}[x]$中，求$L_0(I)$、$L_1(I)$和$L_2(I)$。
2. 为什么$\mathbb{Z}[x, y]/(x^2 - y^3, xy - 1)$是一个诺特环？
3. 在证明@thm:noeth-hilbert-basis时，为什么需要为每个$d \leq N$提供$L_d$的生成元，而不只是为$d = N$提供呢？
:::
