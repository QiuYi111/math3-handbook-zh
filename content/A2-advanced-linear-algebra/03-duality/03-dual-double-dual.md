---
title: 双重对偶
---

对偶空间$V^{*}$是一个向量空间，所以它自己也有一个对偶空间，即$V^{**} = (V^{*})^{*}$，称为$V$的**二重对偶**。它的元素是作用在函数上的函数。这听起来很遥远，但$V$中的每个向量都能直接给出一个这样的元素，而在有限维时，这些就是全部元素。

## 在向量处的取值

一个向量$v$可以输入到每一个函数中。规则“将$v$输入$\varphi$”是$\varphi$的函数。

::: definition def:dual-evaluation-map (取值映射)
对$V$中的每个$v$，设$\operatorname{ev}_v \colon V^{*} \to F$为映射$\operatorname{ev}_v(\varphi) = \varphi(v)$。这个映射
$$ E \colon V \to V^{**}, \qquad E(v) = \operatorname{ev}_v $$
是$V$的取值映射。
:::

::: lean def:dual-evaluation-map
:::

每个$\operatorname{ev}_v$关于$\varphi$都是线性的，因为$V^{*}$的运算由$(\varphi + \psi)(v) = \varphi(v) + \psi(v)$和$(c\varphi)(v) = c\,\varphi(v)$定义。所以$\operatorname{ev}_v$属于$V^{**}$。映射$E$关于$v$是线性的，因为每个$\varphi$都是线性的：$\operatorname{ev}_{u + v}(\varphi) = \varphi(u) + \varphi(v)$，数乘的情况也一样。

::: proposition prop:dual-evaluation-injective (取值映射是单射)
对任意维数的向量空间$V$，取值映射$E \colon V \to V^{**}$都是单射。等价地说，对每个$v \neq 0$，都存在一个函数$\varphi$，满足$\varphi(v) \neq 0$。
:::

::: proof
这两个说法意思相同，因为$E(v) = 0$对所有$\varphi$成立就意味着$\varphi(v) = 0$。设$v \neq 0$。集合$\{v\}$线性无关，所以由@thm:fld-basis-exists，它可以扩充成$V$的一个基。由@thm:fld-free-on-basis可知，存在一个函数，它在$v$上取值为1，在基的其他向量上取值为0。
:::

::: lean prop:dual-evaluation-injective
:::

在无限维时，证明通过基的存在性用到佐恩引理。对于$V = F[x]$不需要选择公理：非零多项式有非零系数，读出这个系数的函数就能完成任务。

::: theorem thm:dual-double-dual (二重对偶)
如果$V$是有限维的，那么取值映射$E \colon V \to V^{**}$是同构。
:::

::: proof
两次应用@thm:dual-basis，得$\dim V^{**} = \dim V^{*} = \dim V$。由@prop:dual-evaluation-injective知$E$是单射，所以它的核是0。由秩-零度定理，它的像的维数是$\dim V$，所以$E$是满射。
:::

::: lean thm:dual-double-dual
:::

## 不需要基

这个定理说明的不止是$V \cong V^{**}$。任意两个维数相同的有限维空间都同构，由$b_i \mapsto \varphi_i$也可得$V \cong V^{*}$。关键在于$E$不依赖基就有定义，而映射$V \to V^{*}$则依赖基。@fig:dual-double-dual展示了这三个空间和三个映射。

::: figure fig:dual-double-dual {fig=a2-dual-double-dual width=0.8}
空间$V$、它的对偶空间$V^{*}$和二重对偶空间$V^{**}$。底部的映射$v \mapsto \operatorname{ev}_v$不需要选择基。虚线映射$V \to V^{*}$和$V^{*} \to V^{**}$把基送到对偶基，它们需要基，而且基改变时它们也会改变。
:::

::: example ex:dual-iso-depends (从 V 到其对偶空间的映射依赖于基)
在$\mathbb{R}^2$中，标准基把$e_1$送到函数$x$。现在取@ex:dual-skew的基$b_1 = (2, 1)$、$b_2 = (1, 1)$，其对偶基为$\varphi_1 = x - y$、$\varphi_2 = -x + 2y$。映射$b_i \mapsto \varphi_i$把$e_1 = b_1 - b_2$送到$\varphi_1 - \varphi_2 = 2x - 3y$。对同一个向量$e_1$，两个基给出两个不同的函数。
:::

有了$E$就不会发生这种情况。取$V$的任意基$b_1, \dots, b_n$，它的对偶基$\varphi_1, \dots, \varphi_n$，再取这个对偶基的对偶基，即$V^{**}$的基。取值映射满足$E(b_i)(\varphi_j) = \varphi_j(b_i) = \delta_{ij}$，所以它把$b_i$送到$V^{**}$的这组基中的第$i$个向量。在这些坐标下，对任意基，它的矩阵都是$I$。数学家把像$E$这样的映射称为自然的：它与所有同构都可交换，这个概念由范畴论精确表述。

因此，在有限维时，我们把$v$与$\operatorname{ev}_v$等同，并写作$V^{**} = V$。那么向量就是作用在函数上的函数：$v(\varphi) = \varphi(v)$。两个空间$V$和$V^{*}$地位相同，关于$V$和$V^{*}$的每个命题都有一个互换角色的对应命题。后面的小节会经常用到这一点。

## 无限维

::: proposition prop:dual-double-dual-infinite (在无限维时取值映射不是满射)
如果$V$是无限维的，那么取值映射$E \colon V \to V^{**}$不是满射。
:::

::: proof
设$(b_i)_{i \in I}$是$V$的基，其中$I$是无限集，令$\varphi_i$为坐标函数。设$\sigma$为所有坐标之和，即$\sigma(v) = \sum_i \varphi_i(v)$。每个$v$只有有限多个非零坐标，所以这个和是有限的，$\sigma$是一个函数。它不在$\varphi_i$张成的$U$中。$\varphi_i$的有限线性组合，在$b_j$上且$j$超出某个有限集时取值为0，而$\sigma(b_j) = 1$。

所以向量组$(\varphi_i)_{i \in I}$连同$\sigma$在$V^{*}$中线性无关。由@thm:fld-basis-exists，把它扩充为$V^{*}$的基。由@thm:fld-free-on-basis可知，存在$V^{**}$中的$\theta$，使得对所有的$i$有$\theta(\varphi_i) = 0$，并且$\theta(\sigma) = 1$。假设$\theta = \operatorname{ev}_v$，则对所有的$i$有$\varphi_i(v) = 0$，所以$v$的所有坐标都是0，即$v = 0$。但$\operatorname{ev}_0(\sigma) = 0 \neq 1$。所以$\theta$不在$E$的像中。
:::

::: lean prop:dual-double-dual-infinite
:::

对于$V = F[x]$，函数$\sigma$是@ex:dual-polys-not-basis的$\operatorname{ev}_1$。证明中的元素$\theta$在$V^{**}$中写不出来：它来自佐恩引理。这在纯代数中无限维空间的对偶里是常见的。分析学使用较小的对偶，即赋范空间上的连续函数。对许多分析空间，这个对偶的二重对偶又等于原空间，但那是关于另一个对偶的另一个定理。

::: check chk:dual-double-dual
1. 在$V = \mathbb{R}^2$中，向量$v = (1, 2)$给出$V^{**}$中的$\operatorname{ev}_v$。求$\operatorname{ev}_v(\varphi)$对于$\varphi(x, y) = 3x - y$的值。
2. 为什么@thm:dual-double-dual的证明对$V = F[x]$不成立？
3. 是否$\operatorname{ev}_v + \operatorname{ev}_w = \operatorname{ev}_{v + w}$？这是$E$的什么性质？
:::
