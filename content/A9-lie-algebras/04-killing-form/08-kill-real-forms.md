---
title: 实形式
---

在$\mathbb{C}$上，给定维数的非退化对称形式在适当的基下看起来都相同。在$\mathbb{R}$上，它有符号差，而对 Killing 形式来说，这个符号差是李代数的不变量。

## 符号差是不变量

::: proposition prop:kill-iso (同构保持 Killing 形式)
设$\varphi \colon L \to L'$是域$k$上李代数的同构。则对所有$x, y \in L$都有$\kappa_{L'}(\varphi(x), \varphi(y)) = \kappa_L(x, y)$。若$k = \mathbb{R}$，则$\kappa_L$和$\kappa_{L'}$有相同的符号差。
:::

::: proof
对$z \in L'$，有$[\varphi(x), z] = \varphi([x, \varphi^{-1}(z)])$。所以$\operatorname{ad} \varphi(x) = \varphi \operatorname{ad} x\, \varphi^{-1}$，并且
$$ \operatorname{tr}(\operatorname{ad} \varphi(x) \operatorname{ad} \varphi(y)) = \operatorname{tr}(\varphi \operatorname{ad} x \operatorname{ad} y\, \varphi^{-1}) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) . $$
设$k = \mathbb{R}$。若子空间$U$⊆$L$满足对所有满足$x \neq 0$的$\kappa_L(x, x) > 0$，则它在$\varphi(U)$中的像具有同样的性质，而$\varphi^{-1}$给出反向的对应。对$< 0$也有同样的结论。由 Sylvester 定律（@thm:form-sylvester），符号差是这种子空间的最大维数构成的对。
:::

::: lean prop:kill-iso
:::

我们把符号差写成数对（正平方项的个数，负平方项的个数），如 A2（@def:form-signature）中那样。对$\mathfrak{sl}_2(\mathbb{R})$，向量$h$、$e + f$和$e - f$在$\kappa$下两两正交，对应的值为$8$、$8$和$-8$。对$\mathfrak{so}_3$，我们有$\kappa(u, u) = -2|u|^2$。所以符号差分别是$(2, 1)$和$(0, 3)$（@fig:kill-signature）。

::: figure fig:kill-signature {fig=a9-kill-signature width=0.95}
这些曲面是$\kappa(x, x) = -1$的集合。左图（a）：在$\mathfrak{so}_3$中取坐标$u_1, u_2, u_3$，它是$2(u_1^2 + u_2^2 + u_3^2) = 1$，即以原点为中心、半径为$1/\sqrt2$的球面。右图（b）：在$\mathfrak{sl}_2(\mathbb{R})$中，用$x = ph + q(e + f) + r(e - f)$表示，它是$8(r^2 - p^2 - q^2) = 1$，即围绕$r$轴的双叶双曲面。
:::

实李代数$L$的复化是 A2（@def:tp-complexification）中的复向量空间$L_{\mathbb{C}}$，其括号运算是原括号运算的复双线性延拓。

::: corollary cor:kill-real-forms (两个有同一个复化的实代数) {lean="none: needs real forms and complexification of Lie algebras, which Mathlib does not have"}
实李代数$\mathfrak{sl}_2(\mathbb{R})$和$\mathfrak{so}_3$不同构，但它们的复化都同构于$\mathfrak{sl}_2(\mathbb{C})$。
:::

::: proof
符号差$(2, 1)$和$(0, 3)$不同，所以由@prop:kill-iso，这些代数不同构。$\mathfrak{sl}_2(\mathbb{R})$的基$e$、$h$、$f$是它的复化的复基，其括号关系如$\mathfrak{sl}_2(\mathbb{C})$。对$\mathfrak{so}_3$，同构见下一个例子。
:::

::: example ex:kill-same-complexification ($\mathfrak{so}_3$的复化)
设$e_1, e_2, e_3$是$\mathfrak{so}_3$的基，满足$[e_1, e_2] = e_3$、$[e_2, e_3] = e_1$、$[e_3, e_1] = e_2$。在复化中令$h' = 2ie_3$、$e' = e_1 + ie_2$和$f' = -e_1 + ie_2$。它们构成一个复基，并且
$$ \begin{aligned} [h', e'] &= 2i[e_3, e_1] - 2[e_3, e_2] = 2ie_2 + 2e_1 = 2e', \\ [h', f'] &= -2i[e_3, e_1] - 2[e_3, e_2] = -2ie_2 + 2e_1 = -2f', \\ [e', f'] &= i[e_1, e_2] - i[e_2, e_1] = 2ie_3 = h' . \end{aligned} $$
所以$e \mapsto e'$、$h \mapsto h'$、$f \mapsto f'$是一个从$\mathfrak{sl}_2(\mathbb{C})$出发的同构。Killing 形式也一致：$\kappa(h', h') = (2i)^2 \cdot (-2) = 8$。因子$i$把负平方变成正平方。
:::

## 计算签名

A2（@alg:form-inertia）中的对称消元法只用有理数运算就能求出符号差。

::: algorithm alg:kill-signature (对称形式的符号差)
输入：在基$x_1, \dots, x_d$下、关于$\mathbb{Q}$的对称矩阵所表示的一个形式。输出：在一个正交基中，正、负和零对角元素的个数。

1. 寻找一个基向量$x_p$，使$(x_p, x_p) \neq 0$成立。若不存在，就找$i < j$使$(x_i, x_j) \neq 0$成立，把$x_i$换成$x_i + x_j$，并令$p = i$。此时$(x_i, x_i)$是原来的$(x_i, x_j)$的两倍。若没有这样的对，则剩余向量上的形式为$0$。此时把它们都计为零并停止。
2. 记下$(x_p, x_p)$的符号。
3. 把其余的每个$x_i$换成与$x_p$正交的$x_i - \frac{(x_i, x_p)}{(x_p, x_p)} x_p$，并去掉$x_p$。对剩下的向量转到步骤 1。
:::

由@thm:form-sylvester，这些计数与选择无关。该程序只保留形式的矩阵`a`。

```go file=examples/A9/killing/killing.go region=signature
for len(a) > 0 {
    p := pivot(a) // the first p with a[p][p] != 0, or -1
    if p < 0 {
        i, j := entry(a) // the first i < j with a[i][j] != 0, or -1, -1
        if i < 0 {
            break // the form that is left is 0
        }
        addVector(a, i, j) // x_i becomes x_i + x_j, and a[i][i] becomes 2 a[i][j]
        p = i
    }
    if a[p][p].Sign() > 0 {
        plus++
    } else {
        minus++
    }
    a = split(a, p) // the form on the orthogonal space of x_p
}
return plus, minus, len(a)
```

Go 程序包给出下表。最后一行把复代数$\mathfrak{sl}_2(\mathbb{C})$看作$6$维实代数，其基为$e, h, f, ie, ih, if$。

| 实李代数 | 维数 | $\kappa$的符号差 |
| --- | --- | --- |
| $\mathfrak{so}_3$ | $3$ | $(0, 3)$ |
| $\mathfrak{sl}_2(\mathbb{R})$ | $3$ | $(2, 1)$ |
| $\mathfrak{so}_4$ | $6$ | $(0, 6)$ |
| $\mathfrak{sl}_3(\mathbb{R})$ | $8$ | $(5, 3)$ |
| $\mathfrak{so}_5$ | $10$ | $(0, 10)$ |
| $\mathbb{R}$上的$\mathfrak{sl}_2(\mathbb{C})$ | $6$ | $(3, 3)$ |

## 负定的 Killing 形式

对$n \ge 3$，$\mathfrak{so}_n$上关于$\mathbb{R}$的形式$\kappa(x, x) = (n - 2)\operatorname{tr}(x^2) = -(n - 2)\sum_{i,j} x_{ij}^2$是负定的。设$L$是任一 Killing 形式负定的实李代数。则$L$是半单的，或$0$，并且$-\kappa$是$L$上的内积。由@eq:kill-skew，在$-\kappa$的一组标准正交基下，每个$\operatorname{ad} x$都是斜对称矩阵。所以$\operatorname{ad} x$在$\mathbb{C}$上可对角化，且特征值为纯虚数（@cor:spec-real-normal-form）。对$x \neq 0$，它不是幂零的，因为$\operatorname{tr}((\operatorname{ad} x)^2) = \kappa(x, x) < 0$。在$\mathfrak{sl}_2(\mathbb{R})$中，映射$\operatorname{ad} e$是幂零的。

若$L_{\mathbb{C}} \cong M$，则称实李代数$L$是复李代数$M$的实形式。所以$\mathfrak{sl}_2(\mathbb{C})$有实形式$\mathfrak{sl}_2(\mathbb{R})$和$\mathfrak{so}_3$。Cartan 对所有单复李代数的实形式进行了分类。本书不用他的分类。从第 5 章起，我们在$\mathbb{C}$上讨论。

::: check chk:kill-real-forms
1. 求$\kappa$在$\mathfrak{so}_3 \times \mathfrak{sl}_2(\mathbb{R})$上的符号差。
2. $\mathbb{R}$上的$\mathfrak{sl}_2(\mathbb{C})$是否同构于$\mathfrak{so}_4$？是否同构于$\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$？
3. 实代数$\mathfrak{b}_2$关于@ex:kill-b2的矩阵。算法@alg:kill-signature返回什么符号差？
:::
