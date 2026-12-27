---
title: 素理想与极大理想
---

从本节到章节末尾，所有环都是可交换的。我们来探讨商环的性质。两个最重要的答案是：一个没有零因子的商环，以及一个域的商环。在这两种情况下，理想的一个性质决定了答案。

交换环$R$是域当且仅当$1 \neq 0$在$R$和$ab = 0$下推出$a = 0$或$b = 0$。因此，域是具有$1 \neq 0$且无零因子的交换环。域$\mathbb{Z}$、$\mathbb{Z}[i]$和$F[x]$是数域$F$上的域，且每个域都是域：若$ab = 0$和$a \neq 0$，则$b = a^{-1}ab = 0$。第三章详细研究域。

## 两种理想

::: definition def:rquo-prime-ideal (素理想)
一个交换环$R$的理想$P$是**素理想**，如果$P \neq R$，且$ab \in P$蕴含$a \in P$或$b \in P$，对所有$a$、$b$在$R$成立。
:::

::: lean def:rquo-prime-ideal
:::

::: definition def:rquo-maximal-ideal (最大理想)
交换环$R$的一个理想$M$称为**极大理想**，如果$M \neq R$，并且满足$M \subseteq J \subseteq R$的理想$J$只有$J = M$和$J = R$。
:::

::: lean def:rquo-maximal-ideal
:::

::: theorem thm:rquo-prime-maximal (素理想与极大理想通过它们的商来定义。)
设$I$是交换环$R$的一个理想。

1. $I$是素理想，当且仅当$R/I$是整环。
2. $I$是极大的当且仅当$R/I$是一个域。
:::

::: proof
1. 在$R/I$中，$\bar 1 \neq \bar 0$当且仅当$1 \notin I$，即当且仅当$I \neq R$。一个类$\bar a$为零当且仅当$a \in I$，且$\bar a \bar b = \overline{ab}$。因此，“$\bar a \bar b = \bar 0$蕴含$\bar a = \bar 0$或$\bar b = \bar 0$”这一条件等价于“$ab \in I$蕴含$a \in I$或$b \in I$”。
2. 由@thm:rquo-correspondence可知，理想$R/I$与包含$I$的理想$R$相合。理想$I$本身与零理想相合，而$R$与$R/I$的所有理想相合。因此，$I$是极大的当且仅当$R/I \neq \{\bar 0\}$和$R/I$除了$\{\bar 0\}$和$R/I$外没有其他理想。由@thm:rng-field-ideals可知，这恰好当且仅当$R/I$是一个域。
:::

::: lean thm:rquo-prime-maximal
:::

@exr:rquo-prime-maximal-proof要求不用对应定理，改用元素重新证明第2部分。

::: proposition prop:rquo-maximal-is-prime (极大理想是素理想)
在交换环中，每一个极大理想都是素理想。
:::

::: proof
如果$M$是极大的，那么$R/M$是一个域，因此是一个整环，且$M$由@thm:rquo-prime-maximal可知是素理想的。
:::

::: lean prop:rquo-maximal-is-prime
:::

::: corollary cor:rquo-zn-field (模 n 的整数何时构成域)
设 $n \geq 2$。环 $\mathbb{Z}/n$是域当且仅当它是整环，当且仅当 $n$是素理想。
:::

::: proof
对于$n$素数，$n\mathbb{Z}$是极大的，因此$\mathbb{Z}/n$是一个域。对于$n = ab$带有$1 < a, b < n$，类$\bar a$和$\bar b$不为零但$\bar a \bar b = \bar 0$，所以$\mathbb{Z}/n$不是整环。
:::

::: lean cor:rquo-zn-field
:::

## 整数的素理想

$\mathbb{Z}$的理想是形如$n\mathbb{Z}$的集合，且满足$n \geq 0$。理想$\{0\}$是素理想的，因为$\mathbb{Z}/\{0\} \cong \mathbb{Z}$是整环，但它不是极大理想，因为$\{0\} \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$。理想$\mathbb{Z}$既不是素理想也不是极大理想。对于$n \geq 2$，理想$n\mathbb{Z}$是素理想当且仅当它是极大理想，当且仅当$n$是素理想。因此，$\mathbb{Z}$的素理想是$(0)$以及理想$(p)$，极大理想是理想$(p)$（@fig:rquo-spec-z）。

::: figure fig:rquo-spec-z {fig=a4-rquo-spec-z width=0.9}
$\mathbb{Z}$的素理想。理想$(0)$位于最上方，极大理想$(2), (3), (5), \dots, (19)$位于最底层。从$(0)$到每个$(p)$都有一条连线，因为$(0) \subseteq (p)$。没有连线连接两个理想$(p)$和$(q)$。
:::

## 素理想但不是极大理想

在$\mathbb{Z}$中，唯一不是极大理想的素理想是$(0)$。在更大的环中，这样的理想更多。

::: example ex:rquo-zx-chain ($\mathbb{Z}[x]$中的素理想链)
在$0$处取值，将$\mathbb{Z}[x]$映射到$\mathbb{Z}$，其核为$(x)$：一个常数项为$0$的多项式是$x$倍的多项式。因此$\mathbb{Z}[x]/(x) \cong \mathbb{Z}$。这是个整环但不是域，所以$(x)$是素理想但不是极大理想。

接下来，设 $\varphi : \mathbb{Z}[x] \to \mathbb{F}_2$为$\varphi(f) = \overline{f(0)}$，在$0$处求值后模 2 约化。它是满射的，其核是所有常数项为偶数的$f$的集合。每个这样的$f$都是$f(0) + xg$与$f(0) = 2k$的乘积，因此属于理想$(2, x)$。反之，$2$和$x$属于核。所以$\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$，且$(2, x)$是极大理想的。

环$\mathbb{Z}[x]$是整环，因此$(0)$也是素理想。这给出了三个素理想的链，
$$ (0) \subsetneq (x) \subsetneq (2, x), $$
商数为$\mathbb{Z}[x]$、$\mathbb{Z}$和$\mathbb{F}_2$（@fig:rquo-prime-chain）。@exr:rquo-2x-not-principal表明$(2, x)$不是主理想。
:::

::: figure fig:rquo-prime-chain {fig=a4-rquo-prime-chain width=0.9}
左边： $\mathbb{Z}[x]$ 的素理想链 $(0) \subset (x) \subset (2, x)$。右边：对每个理想作商，依次得到 $\mathbb{Z}[x]$、$\mathbb{Z}$ 和 $\mathbb{F}_2$。只有最后一个商是域，所以只有 $(2, x)$ 是极大理想。
:::

在域$F$上，由@ex:rquo-evaluation可知，$F[x]$的理想$(x - a)$是极大理想；而@sec:rquo-adjoin找出了$F[x]$的全部极大理想。

## 原像

由@prop:rquo-image-preimage可知，理想的像的原像仍是理想。素理想的原像仍是素理想（@exr:rquo-preimage-prime）。极大理想的原像不一定是极大理想：包含映射$\mathbb{Z} \to \mathbb{Q}$把域$\mathbb{Q}$中的极大理想$(0)$拉回为$(0)$，但它在$\mathbb{Z}$中不是极大理想。

::: pitfall pit:rquo-whole-ring (整个环不是素环)
定义要求$P \neq R$且$M \neq R$。如果没有这条要求，零环$R/R$就会被当作整环和域，相关定理也就不成立。这条要求也符合“1不是素数”的约定。同样，$(0)$只有在整环中才是素理想：在$\mathbb{Z}/6$中有$\bar 2 \cdot \bar 3 = \bar 0$，所以$(\bar 0)$不是素理想。
:::

::: check chk:rquo-prime-maximal
1. $\mathbb{Z}$的理想$(4)$、$(7)$、$(0)$中，哪些是素理想？哪些是极大理想？
2. $(x)$是$\mathbb{Q}[x]$中的极大理想吗？它是$\mathbb{Z}[x]$中的极大理想吗？
3. 求$\mathbb{Z}/12$的素理想。
4. $(3, x)$是$\mathbb{Z}[x]$中的极大理想吗？
:::
