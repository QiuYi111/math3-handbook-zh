---
title: 离散赋值环
---

当值群是$\mathbb{Z}$时，赋值环中的每个非零元素都是一个单位乘以某个元素的幂。本节说明：每当一个维数为$1$的诺特局部整环是整闭的，就会出现这样的环。

::: definition def:dede-dvr (离散赋值环)
**离散赋值环**，或称**DVR**，是域$K$上的一个离散赋值$v$的赋值环$V = \{\alpha \in K : v(\alpha) \ge 0\}$。
:::

::: lean def:dede-dvr
:::

::: definition def:dede-uniformizer (一致化元)
设$V$是离散赋值环，离散赋值是$v$。$V$的一个**一致化元**，也称为**一致化参数**，是满足$v(\pi) = 1$的元素$\pi \in V$。
:::

::: lean def:dede-uniformizer
:::

由@prop:dede-value-group的第3部分，环$V$决定$v$，因为有序群$\mathbb{Z}$的唯一自同构是恒等映射。域不是离散赋值环。值群是$\mathbb{Z}$而不是$0$，所以$v$取值$-1$。因此$V \ne K$，而$K$是$V$的分式域。

设$\pi$为一致化元，$\alpha \in K^\times$满足$v(\alpha) = n$。则$v(\alpha\pi^{-n}) = 0$，所以
$$ \alpha = u\pi^n \quad\text{with } u \in V^\times \text{ and } n = v(\alpha) , $$ {#eq:dede-unit-power}
并且$n$和$u$由$\alpha$决定。特别地，$(\pi)$是极大理想，而一致化元正是极大理想的生成元。

设$I$是$V$中的一个非零理想，设$n$为其非零元素的最小值。由@eq:dede-unit-power知$I$包含$\pi^n$，且$I$中的每一个元素都是$\pi^n$的倍数。因此$I = (\pi^n)$。故离散赋值环是主理想整环。它是诺特环，其素理想为$0$和$(\pi)$，其维数为$1$。

::: example ex:dede-dvrs (三个离散赋值环)
- $\mathbb{Z}_{(p)}$是$v_p$在$\mathbb{Q}$上的离散赋值环，一致化元为$p$。
- $k[x]_{(x)}$是$k(x)$上$0$处阶数的离散赋值环，一致化元为$x$。对$c \in k$，环$k[x]_{(x - c)}$是$c$处阶数的离散赋值环。
- $k[[x]]$是离散赋值环，一致化元是$x$。非零级数可以写成$x^nu$，其中$u(0) \ne 0$，且$u$是单位（@exr:dede-power-series）。
:::

所以离散赋值环的理想构成一个链，如@fig:dede-dvr对$k[[x]]$所示。主要定理需要这一点：对于只给出极大理想的一个生成元、而没有给出赋值的环。

::: lemma lem:dede-powers (一个主极大理想)
设$A$是一个诺特局部整环，其极大理想为$\mathfrak{m} = (\pi)$，且$\pi \ne 0$。则每一个非零$a \in A$均可表示为$u\pi^n$，其中$u$是单位，$n \ge 0$是整数，二者均由$a$唯一确定。$A$的非零理想均为形如$(\pi^n) = \mathfrak{m}^n$的理想，且满足$n \ge 0$，它们互不相同。
:::

::: proof
首先我们证明$a \ne 0$并不属于每一个$\mathfrak{m}^n$。假设$a = \pi^nb_n$对所有$n \ge 0$成立，且$b_n \in A$。那么$\pi^nb_n = \pi^{n+1}b_{n+1}$，因此$b_n = \pi b_{n+1}$。上升链$(b_0) \subseteq (b_1) \subseteq \cdots$终止，所以存在某个$n$和$c \in A$，使得$b_{n+1} = cb_n$成立。于是得到$b_{n+1} = c\pi b_{n+1}$。由于$b_{n+1} \ne 0$，可得$1 = c\pi$，这与事实矛盾。

现在设$n$为具有$a \in \mathfrak{m}^n$的最大整数，并写出$a = u\pi^n$。则$u \notin \mathfrak{m}$，所以$u$是单位。若$u\pi^n = w\pi^m$与$w$为单位且$m \ge n$，则$\pi^{m-n}$是单位，因此$m = n$和$w = u$。

至于一个离散赋值环（DVR），非零理想是$(\pi^n)$，其中$n$是其非零元素的最小指数。这些理想各不相同，因为$\pi^n \in (\pi^m)$仅当$n \ge m$时成立。
:::

::: lean lem:dede-powers
:::

::: figure fig:dede-dvr {fig=a7-dede-dvr width=0.8}
$k[[x]]$的理想。它们构成一条链：$(1) \supset (x) \supset (x^2) \supset (x^3) \supset \cdots \supset 0$，且相邻两个幂的商在$k$上的维数都是$1$。这个环有两个素理想：极大理想$(x)$和$0$，后者在图上的表示是给该点画一个圈。
:::

## 主定理

::: theorem thm:dede-dvr (一个离散赋值环的刻画)
设$A$为一个维数为$1$的诺特局部整环，其极大理想为$\mathfrak{m}$。下列条件等价。

1. $A$是一个离散赋值环。
2. $A$是整闭的。
3. $\mathfrak{m}$是一个主理想。
4. $A$的每个非零理想都是形如$\mathfrak{m}^n$的幂，其中$n \ge 0$。
:::

::: proof
由于$\dim A = 1$且$\mathfrak{m} \ne 0$，唯一的素理想是$0$和$\mathfrak{m}$。设$K$为分式域。

*1 推出 2.* 一个赋值环是整闭的，由 @prop:dede-valuation-local可知。

*2 推出 *3。思路是找$\beta \in K$，使$\beta\mathfrak{m} = A$。取非零的$a \in \mathfrak{m}$。包含$a$的唯一素理想是$\mathfrak{m}$，所以$\operatorname{rad}((a)) = \mathfrak{m}$，且$\mathfrak{m}^n \subseteq (a)$对某个$n \ge 1$成立（@prop:nart-radical-power）。取$n$尽量小。那么存在$b \in \mathfrak{m}^{n-1}$，使$b \notin (a)$。令$\beta = b/a$。则$\beta \notin A$，且$\beta\mathfrak{m} \subseteq A$，因为$b\mathfrak{m} \subseteq \mathfrak{m}^n \subseteq (a)$。

所以$\beta\mathfrak{m}$是$A$的理想。假设$\beta\mathfrak{m} \subseteq \mathfrak{m}$。则$\mathfrak{m}$是$A[\beta]$上的模。它在$A$上有限生成，因为$A$是诺特环。它是忠实的，因为它是域$K$的非零子集。由@thm:intx-integral-criteria，$\beta$在$A$上整，所以$\beta \in A$，矛盾。故$\beta\mathfrak{m} = A$。所以$\beta \neq 0$且$\mathfrak{m} = \beta^{-1}A$，它由$\beta^{-1} \in \mathfrak{m}$生成。

*3 推出 4。这是 @lem:dede-powers。

*4 推出 1。若$\mathfrak{m} = \mathfrak{m}^2$，则由中山引理（A6，@thm:jrad-nakayama）得$\mathfrak{m} = 0$，这不成立。取$\pi \in \mathfrak{m}$，使$\pi \notin \mathfrak{m}^2$。由 4，$(\pi) = \mathfrak{m}^n$对某个$n$成立。由于$\pi$不是单位，$n \ge 1$，而$n \ge 2$被$\pi$的选取排除。所以$\mathfrak{m} = (\pi)$，从而@lem:dede-powers适用。对$A$中非零的$a = u\pi^n$，令$v(a) = n$。则$v(ab) = v(a) + v(b)$，且由$a, b \in (\pi^n)$得$a + b \in (\pi^n)$。所以$v(a/b) = v(a) - v(b)$定义明确，且是$K$上的赋值，并满足$v(\pi) = 1$。$K$中满足$u \in A^\times$且$n \in \mathbb{Z}$的元素$u\pi^n$属于$A$，当且仅当$n \ge 0$。事实上，若$n < 0$且$u\pi^n \in A$，则$\pi^{-1} = u^{-1}\pi^{-n-1} \cdot u\pi^n \in A$，这不成立，因为$\pi$不是单位。所以$A$是$v$的环。
:::

::: lean thm:dede-dvr
:::

从 3 到 1 的步骤只用到了$\mathfrak{m}$是主理想且非零。因此，不是域的诺特赋值环$V$是 DVR：它的极大理想有限生成，所以由@prop:dede-valuation-local知它是主理想。

::: example ex:dede-cusp (这些假设是必要的)
- 尖点。设 $R = k[x^2, x^3]$，$\mathfrak{n} = (x^2, x^3)$ 和 $A = R_{\mathfrak{n}}$。这是维数为 $1$的诺特局部整环，因为 $R \subset k[x]$是整数扩张。它不是离散赋值环：$x = x^3/x^2$是$A$上的整数扩张且不在$A$中。若 $x = f/s$满足 $f, s \in R$ 和 $s(0) \ne 0$，则 $f = sx$在 $x$处有非零系数，而$R$中的任何元素均无此系数。极大理想需要两个生成元，因为 $\mathfrak{n}/\mathfrak{n}^2$在 $k$上以 $x^2, x^3$为基。
- 维数$2$。环$k[x, y]_{(x, y)}$是诺特、局部且整闭的，且不是 DVR。
- 非诺特。由@ex:dede-lex得到的赋值环有主极大理想$(y)$，且它不是 DVR。
:::

::: check chk:dede-dvr
1. $\mathbb{Z}_{(3)}$中哪些元素是素元：$3$、$6$、$18$、$3/2$、$12/5$？
2. 在$k[[x]]$中，求$n$，使$(x^2 + x^5, x^3) = (x^n)$。
3. 为什么$0$不是离散赋值环中极大理想的幂？
:::
