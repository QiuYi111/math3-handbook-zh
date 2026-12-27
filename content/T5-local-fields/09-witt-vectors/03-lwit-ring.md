---
title: 环 W(A)
---

现在$A$是任意环。在$A$中，对$p$没有条件限制。

::: definition def:lwit-witt-vector (Witt 向量)
$A$上的 **Witt 向量**是由$A$中元素组成的序列$x = (x_0, x_1, x_2, \ldots)$，这些元素称为它的*分量*。$A$上所有 Witt 向量组成的集合是$W(A)$。对$x, y \in W(A)$，我们定义
$$ x + y = (S_n(x, y))_{n \geq 0} , \qquad xy = (P_n(x, y))_{n \geq 0} , \qquad -x = (I_n(x))_{n \geq 0} , $$ {#eq:lwit-operations}
其中$S_n(x, y)$是$S_n$在$X_i = x_i$和$Y_i = y_i$时的值，类似地，$P_n$和$I_n$也一样。我们定义$0 = (0, 0, 0, \ldots)$和$1 = (1, 0, 0, \ldots)$。

元素$w_n(x) = w_n(x_0, \dots, x_n) \in A$是$x$的第$n$个**幽灵分量**。满足$w(x) = (w_0(x), w_1(x), \ldots)$的映射$w: W(A) \to A^{\mathbb{N}}$称为*幽灵映射*。
:::

::: lean def:lwit-witt-vector
:::

这些多项式是为了让下式成立而构造的
$$ w_n(x + y) = w_n(x) + w_n(y) , \qquad w_n(xy) = w_n(x)w_n(y) , \qquad w_n(-x) = -w_n(x) $$ {#eq:lwit-ghost-rules}
对所有$x, y \in W(A)$和所有$n$都成立。还有$w_n(0) = 0$和$w_n(1) = 1$。在$A^{\mathbb{N}}$中，我们逐位分别做加法和乘法。因此，和可以用两种方式算出，@fig:lwit-ghost对$A = \mathbb{Z}$展示了这两种方式。

::: figure fig:lwit-ghost {fig=t5-lwit-ghost width=0.95}
在$W(\mathbb{Z})$中加法的两种方式（$p = 2$）。左：依次是$x = (1, 1, 0)$、$y = (1, 0, 1)$和$x + y = (2, 0, -2)$的前三个分量。右：依次是幽灵分量$(1, 3, 3)$、$(1, 1, 5)$和$(2, 4, 8)$。箭头表示幽灵映射。右边是逐位分别求和，左边则用$S_0, S_1, S_2$求和。
:::

环同态$h: A \to B$给出映射$W(h): W(A) \to W(B)$，即$(x_0, x_1, \ldots) \mapsto (h(x_0), h(x_1), \ldots)$。它保持和、积与负元，因为多项式$S_n$、$P_n$、$I_n$的系数都是整数。这里用到了@thm:lwit-integral。

::: theorem thm:lwit-ring (Witt 向量构成一个环)
1. 对每个环$A$，集合$W(A)$在运算@eq:lwit-operations下构成一个交换环，零元是$0$，单位元是$1$。映射$w_n: W(A) \to A$都是环同态。
2. 对于每个环同态 $h: A \to B$，映射 $W(h)$ 是一个环同态。我们有 $W(\operatorname{id}) = \operatorname{id}$ 和 $W(h \circ g) = W(h) \circ W(g)$。
3. 如果$p$不是$A$中的零因子，则幽灵映射$w: W(A) \to A^{\mathbb{N}}$是单射的。
:::

::: proof
计划是先在幽灵映射是单射的情形下证明环的公理，然后将这些公理推广到每一个具有$W(h)$的环。

*第 3 部分。* 设$w(x) = w(y)$，并假设对$i < n$有$x_i = y_i$。那么由$w_n(x) = w_n(y)$得$p^nx_n = p^ny_n$，所以$x_n = y_n$。由归纳法得$x = y$。

*第 1 部分，若$p$在$A$中不是零因子。* 由@eq:lwit-ghost-rules，单射$w$保持三种运算，即$0$和$1$。环的公理在$A^{\mathbb{N}}$中成立。例如$w((x + y)z) = w(xz + yz)$，因此$(x + y)z = xz + yz$。其他公理同理可得。

*第 1 部分，一般情形。* 每条环的公理至多涉及三个元素$x, y, z \in W(A)$。设$R = \mathbb{Z}[X_i, Y_i, Z_i : i \geq 0]$，并设$h: R \to A$是满足$h(X_i) = x_i$、$h(Y_i) = y_i$、$h(Z_i) = z_i$的同态。那么$W(h)$把$W(R)$中的向量$(X_i)$、$(Y_i)$、$(Z_i)$映为$x, y, z$。$W(R)$中该公理成立，因为$p$在$R$中不是零因子。映射$W(h)$保持运算，所以该公理对$x, y, z$成立。由@eq:lwit-ghost-rules，映射$w_n$都是同态。

*第 2 部分。* 我们在定理之前已经看到，$W(h)$保持运算。关于复合的两条规则由$W(h)$的定义得出。
:::

::: lean thm:lwit-ring
:::

第 2 部分说明$W$是一个*函子*：它是一种环的规则，对每个同态也给出一个值，并保持复合。这不只是形式上的说明。它是证明的工具，接下来的三节都会用到。如果 Witt 向量之间的一个恒等式（其分量由通用多项式给出）对$\mathbb{Z}$上的多项式环成立，那么它对所有环都成立。在多项式环上，我们可以用幽灵分量来计算。

::: remark rem:lwit-one-structure (没有选择)
假设每个集合$W(A)$都还有一种环结构，使得所有$w_n$和所有$W(h)$都是同态。若取如证明中的$R$，则$w$是单射，因此这两种结构在$W(R)$上一致。借助$W(h)$，它们在每个$W(A)$上都一致。所以运算@eq:lwit-operations由幽灵分量唯一确定。
:::

::: pitfall pit:lwit-ghost (在特征为 p 时，幽灵分量看得很少)
若$pA = 0$，则$w_n(x) = x_0^{p^n}$。所有幽灵分量只依赖于$x_0$，幽灵映射远不是单射。所以$W(\mathbb{F}_p)$中的等式不能只靠幽灵分量来检验。我们必须先把它提升到一个$p$不是零因子的环中，就像上面的证明那样。
:::

## 有限长度的向量

下标小于$n$的$x + y$和$xy$的分量，仅依赖于下标小于$n$的$x$和$y$的分量。因此，我们可以将所有向量在同一位置截断。

::: definition def:lwit-truncated (截断 Witt 向量)
$A$上的长度为$n \geq 1$的**截断 Witt 向量**是$A^n$中的元素$(x_0, \dots, x_{n - 1})$。用$S_i, P_i, I_i$（$i < n$）给出的运算，它们构成环$W_n(A)$。
:::

::: lean def:lwit-truncated
:::

遗忘分量$x_n, x_{n + 1}, \ldots$的映射$W(A) \to W_n(A)$是满射环同态，这也证明了$W_n(A)$中的环公理。我们有$W_1(A) = A$。一个 Witt 向量等同于一组彼此相容的截断向量序列，所以$W(A)$是环$W_n(A)$的逆极限。

::: example ex:lwit-w2-f4 (一个有16个元素的环)
设$p = 2$和$\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$，且$\omega^2 = \omega + 1$。环$W_2(\mathbb{F}_4)$的元素是$(a, b)$，运算如下
$$ (a, b) + (a', b') = (a + a', \, b + b' + aa') , \qquad (a, b)(a', b') = (aa', \, a^2b' + a'^2b) . $$ {#eq:lwit-w2}
第一条规则就是来自@ex:lwit-s-one的$S_1$。第二条：$w_1(x)w_1(y) = (X_0^2 + 2X_1)(Y_0^2 + 2Y_1)$等于$X_0^2Y_0^2 + 2P_1$，所以$P_1 \equiv X_0^2Y_1 + X_1Y_0^2$模$2$。

我们有$2(a, b) = (a, b) + (a, b) = (0, a^2)$和$4(a, b) = (0, 0)$。所以$W_2(\mathbb{F}_4)$不是$\mathbb{Z}/16$。这是哪个环？设$\theta = (\omega, 0)$。那么
$$ \theta^2 + \theta = (\omega^2, 0) + (\omega, 0) = (1, \omega^3) = (1, 1) , \qquad \theta^2 + \theta + 1 = (1, 1) + (1, 0) = (0, 0) . $$
所以有同态$(\mathbb{Z}/4)[x]/(x^2 + x + 1) \to W_2(\mathbb{F}_4)$，满足$x \mapsto \theta$。设$r + s\theta = 0$，其中$r, s \in \mathbb{Z}/4$。第一分量给出$\mathbb{F}_4$中的$r + s\omega = 0$，所以$r = 2r'$且$s = 2s'$。于是$2(r' + s'\theta) = (0, (r' + s'\omega)^2)$等于$0$，因此$r'$和$s'$都是偶数，且$r = s = 0$。该映射是单射，且两个环都有$16$个元素。因此$W_2(\mathbb{F}_4) \cong (\mathbb{Z}/4)[x]/(x^2 + x + 1)$。
:::

::: check chk:lwit-ring
1. 对$p = 2$，计算$W_2(\mathbb{F}_4)$和$W_2(\mathbb{Z})$中的$(1, 1) + (1, 1)$和$(1, 1) \cdot (1, 1)$。
2. 为什么对$1 = (1, 0, 0, \ldots)$有$w_n(1) = 1$？$\mathbb{Z}$上哪个向量的幽灵分量是$(0, p, p, p, \ldots)$？
3. 设$A = 0$为零环。$W(A)$是什么？
:::
