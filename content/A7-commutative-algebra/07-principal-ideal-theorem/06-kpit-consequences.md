---
title: 推论
---

## 唯一分解定理的检验方法

在唯一分解整环中，非零素理想$\mathfrak{p}$包含不可约元素$p$，且$(p)$是$\mathfrak{p}$内的素理想。若$\mathfrak{p}$的高度为$1$，则$(p) = \mathfrak{p}$。主理想定理给出了诺特整环中的逆命题。

::: proposition prop:kpit-ufd (用高度为1的素理想刻画唯一分解)
一个诺特整环$A$是唯一分解整环，当且仅当其中每个高度为$1$的素理想在$A$中都是主理想。
:::

::: lean prop:kpit-ufd
:::

证明是@exr:kpit-ufd。逆命题方面，诺特整环中每个非零非单位元都是不可约元素的乘积，如练习所示。设$a$是不可约元素，$\mathfrak{p}$是$(a)$上的极小素理想。则$\mathfrak{p}$的高度为$1$，由@prop:kpit-principal-prime可得，故$\mathfrak{p} = (p)$。现在$p$整除$a$，且$a$不可约，所以$(a) = (p)$是素理想。根据 A4，@prop:ufd-prime-criterion完成证明。

::: example ex:kpit-cone-not-ufd (锥环不是唯一分解整环)
设$A = k[x, y, z, w]/(xw - yz)$是@ex:kpit-quadric-cone，且$\mathfrak{m} = (x, y, z, w)$。$A$的素理想$\mathfrak{p} = (x, y)$高度为$1$。它不是主理想。关系$xw - yz$的次数为$2$，所以$A$中次数为$1$的齐次多项式构成以$x, y, z, w$为基的空间。其中属于$\mathfrak{p}$的齐次多项式构成由$x$和$y$张成的平面，而$\mathfrak{m}\mathfrak{p}$没有次数低于$2$的非零元素。因此$\mathfrak{p}/\mathfrak{m}\mathfrak{p}$在$k$上的维数至少为$2$，所以$\mathfrak{p}$需要两个生成元。由对称性，$(x, z)$也不是主理想。由@prop:kpit-ufd可知，$A$不是唯一分解整环。事实上$x \cdot w = y \cdot z$。
:::

## 多项式环的维数

对环$A$的素理想$\mathfrak{p}$，系数在$\mathfrak{p}$中的多项式构成理想$\mathfrak{p}[x] = \mathfrak{p} A[x]$，它是素理想，因为$A[x]/\mathfrak{p}[x] \cong (A/\mathfrak{p})[x]$是整环。它收缩到$A$上等于$\mathfrak{p}$。

::: theorem thm:kpit-polynomial (多项式环的维数)
对于诺特环$A$，$\dim A[x] = \dim A + 1$。
:::

::: proof
*下界。*$A$中的素理想链$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r$给出链
$$ \mathfrak{p}_0[x] \subsetneq \dots \subsetneq \mathfrak{p}_r[x] \subsetneq \mathfrak{p}_r[x] + (x) $$
在$A[x]$中。最后一个理想是素理想，因为商环是$A/\mathfrak{p}_r$。所以$\dim A[x] \ge \dim A + 1$。这部分对任意环都成立。

*上界。* 设$\mathfrak{Q}$为$A[x]$中的素数，且$\mathfrak{p} = \mathfrak{Q} \cap A$。我们证明$\operatorname{ht}(\mathfrak{Q}) \le \operatorname{ht}(\mathfrak{p}) + 1$，这给出了上界。设$S = A \setminus \mathfrak{p}$。则$S^{-1}(A[x]) = A_{\mathfrak{p}}[x]$，且$\mathfrak{Q}$不与$S$相交。由@thm:lclz-prime-correspondence，在$S$处局部化后，素数仍保留在$\mathfrak{Q}$内且保留在$\mathfrak{p}$内，因此也保持了两个高度。所以我们可以假设$A$是局部环，其极大理想为$\mathfrak{p}$。则$k = A/\mathfrak{p}$是一个域，且$d = \operatorname{ht}(\mathfrak{p})$由@cor:kpit-local-finite可知是有限的。

由@thm:kpit-converse第2部分可知，存在$a_1, \dots, a_d$，使得$\mathfrak{p}$是唯一包含$J = (a_1, \dots, a_d)$的素理想。设$\mathfrak{q}$为$A[x]$中的一个素理想，且$J A[x] \subseteq \mathfrak{q} \subseteq \mathfrak{Q}$。则$J \subseteq \mathfrak{q} \cap A \subseteq \mathfrak{p}$，因此$\mathfrak{q} \cap A = \mathfrak{p}$且$\mathfrak{q} \supseteq \mathfrak{p}[x]$。

若$\mathfrak{Q} = \mathfrak{p}[x]$，则$\mathfrak{Q}$在$J A[x]$上是极小的。环$A[x]$由A4和@thm:noeth-hilbert-basis可知是诺特环，故$\operatorname{ht}(\mathfrak{Q}) \le d$由@thm:kpit-height得证。否则$\mathfrak{Q}/\mathfrak{p}[x]$是$A[x]/\mathfrak{p}[x] \cong k[x]$的一个非零素理想。它由某个$f \in \mathfrak{Q}$的剩余类生成，故$\mathfrak{Q} = \mathfrak{p}[x] + (f)$。上述包含$f$的素理想$\mathfrak{q}$也包含$\mathfrak{p}[x] + (f) = \mathfrak{Q}$。因此$\mathfrak{Q}$在$(a_1, \dots, a_d, f)$上是极小的，且$\operatorname{ht}(\mathfrak{Q}) \le d + 1$由@thm:kpit-height得证。
:::

::: lean thm:kpit-polynomial
:::

由归纳法可知，$\dim A[x_1, \dots, x_n] = \dim A + n$。对于域的情形，这又回到了@cor:nlst-polynomial-dimension第1部分的第一个结论，现在不再涉及超越次数。对于$A = \mathbb{Z}$，它得出$\dim \mathbb{Z}[x_1, \dots, x_n] = n + 1$，这推广了@prop:prsp-dim-zx。

::: check chk:kpit-consequences
1. 使用@prop:kpit-ufd证明主理想整环是唯一分解整环。
2. 利用证明中的下界，找出$\mathbb{Z}[x, y]$中长度为$3$的链。
:::
