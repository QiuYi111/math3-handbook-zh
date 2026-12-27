---
title: 全局维数
---

## 环的一个数

环需要的分解有多长？由@prop:exto-dimension，“对所有$M$有$\operatorname{pd} M \leq n$”和“对所有$N$有$\operatorname{id} N \leq n$”这两个条件都表示$\operatorname{Ext}_R^{n+1}$对所有模对都为$0$。所以下一定义中的两个上确界相等。

::: definition def:exto-global-dimension (全局维数) {lean="none: Mathlib has no the global dimension of a ring"}
环 $R \neq 0$ 的**全局维数**是
$$ \operatorname{gl.dim} R = \sup_M \operatorname{pd} M = \sup_N \operatorname{id} N \in \{0, 1, 2, \dots, \infty\} , $$ {#eq:exto-global-dimension}
其中$M$和$N$遍历左$R$-模。
:::

本节全程使用左模。

::: example ex:exto-global (小的取值)
1. $\operatorname{gl.dim} R = 0$ 当且仅当所有模都是投射模，即当 $R$ 是半单的（@thm:ssm-ring-modules）。
2. 一个不是域的主理想整环，其全局维数为$1$。由@cor:exto-pid，它至多为$1$。取不是单位元的$a \neq 0$，模$R/(a)$有挠，因此不是投射模。
3. 由@ex:exto-tor-z4得$\operatorname{gl.dim} \mathbb{Z}/4 = \infty$，由@ex:exto-algebras得$\operatorname{gl.dim} k[x]/(x^2) = \infty$。
:::

Auslander 证明了循环模已经足够。

::: theorem thm:exto-cyclic-test (Auslander 判别法) {lean="none: the statement uses the global dimension of a ring, which Mathlib does not have"}
$\operatorname{gl.dim} R = \sup_I \operatorname{pd}(R/I)$，其中$I$遍历$R$的左理想。
:::

::: proof
右边至多等于左边。设右边为$n < \infty$，设$N$是一个模。取正合列
$$ 0 \to N \to I^0 \to \cdots \to I^{n-1} \to C \to 0 $$
其中$I^j$是单射，并且当$n = 0$时$C = N$。维数平移给出：对每个左理想$I$，有$\operatorname{Ext}_R^1(R/I, C) \cong \operatorname{Ext}_R^{n+1}(R/I, N) = 0$。由@eq:exto-ext-long-first，限制$\operatorname{Hom}_R(R, C) \to \operatorname{Hom}_R(I, C)$是满射。所以由 Baer 判别法（@thm:injf-baer），$C$是单射，且$\operatorname{id} N \leq n$。
:::

## 多项式环

::: theorem thm:exto-polynomial-ring (多项式环的全局维数) {lean="none: the statement uses the global dimension of a ring, which Mathlib does not have"}
设$R \neq 0$为一个环。则$\operatorname{gl.dim} R[x] = \operatorname{gl.dim} R + 1$，其中$\infty + 1 = \infty$。
:::

::: proof
*一个简短的分解。* 对于$R$-模$L$，$R[x] \otimes_R L$中的元素是形如$\sum_j x^j \otimes m_j$的和。环$R[x]$作为右$R$-模是自由的。所以$L$在$R$上的投射分解给出$R[x] \otimes_R L$在$R[x]$上的投射分解，并且由@thm:chcx-adjunction
$$ \operatorname{Ext}_{R[x]}^i(R[x] \otimes_R L, X) \cong \operatorname{Ext}_R^i(L, X) $$ {#eq:exto-induced}
对每个$R[x]$-模$X$成立。现在设$M$是$R[x]$-模。序列
$$ 0 \to R[x] \otimes_R M \xrightarrow{\ \varphi\ } R[x] \otimes_R M \to M \to 0, \qquad \varphi(f \otimes m) = fx \otimes m - f \otimes xm , $$ {#eq:exto-characteristic}
右端为$f \otimes m \mapsto fm$时，该序列正合。确实，由$m_{-1} = 0$有$\varphi(\sum_j x^j \otimes m_j) = \sum_j x^j \otimes (m_{j-1} - xm_j)$。如果此式为$0$，且$m_r$是最后一个不为$0$的项，那么$x^{r+1}$的系数$m_r$为$0$，矛盾。所以$\varphi$是单射。模去$\varphi$的像，有$x^j \otimes m \equiv 1 \otimes x^jm$。所以元素$\sum_j x^j \otimes m_j$同余于$1 \otimes \sum_j x^jm_j$，当且仅当$\sum_j x^jm_j = 0$时它在像中。

至多 $n + 1$。设 $\operatorname{gl.dim} R = n$。由 @eq:exto-induced 得：对 $i > n$，有 $\operatorname{Ext}_{R[x]}^i(R[x] \otimes_R M, X) = 0$。由 @eq:exto-characteristic 得长正合序列，从而对所有 $M$ 和 $X$，有 $\operatorname{Ext}_{R[x]}^{n+2}(M, X) = 0$。

至少$n + 1$。设$L$和$X$是$R$-模，且$\operatorname{Ext}_R^n(L, X) \neq 0$。设$x$在两者上按$0$作用。对于$M = L$，映射$\varphi$是乘以$x$的映射。元素$x$是$R[x]$的中心元，因此$\varphi$在$\operatorname{Ext}_{R[x]}^i(R[x] \otimes_R L, X)$上的作用，与在$X$上乘以$x$的作用相同；后者是$0$。因此这个长正合序列分解为若干短正合序列。
$$ 0 \to \operatorname{Ext}_R^{i}(L, X) \to \operatorname{Ext}_{R[x]}^{i+1}(L, X) \to \operatorname{Ext}_R^{i+1}(L, X) \to 0 . $$
对于$i = n$我们得到$\operatorname{Ext}_{R[x]}^{n+1}(L, X) \neq 0$。如果$\operatorname{gl.dim} R = n$是有限的，这样的$L$和$X$存在。如果它是$\infty$，则对任意大的$n$都存在。
:::

所以对域$k$，$\operatorname{gl.dim} k[x_1, \dots, x_n] = n$；并且$\operatorname{gl.dim} \mathbb{Z}[x_1, \dots, x_n] = n + 1$。

::: proposition prop:exto-morita (Morita 不变性) {lean="none: the statement uses Morita equivalence of rings, which Mathlib does not have"}
具有等价模范畴的环，其整体维数相同。特别地，对$r \geq 1$，$\operatorname{gl.dim} M_r(R) = \operatorname{gl.dim} R$。
:::

::: proof
范畴的等价保持正合序列和投射对象（@thm:mrt-keeps）。因此它也保持投射分解及其长度。环$R$和$M_r(R)$通过@thm:mrt-matrix等价。
:::

::: check chk:exto-global
1. 求$\mathbb{Z}[x]$、$\mathbb{Q} \times \mathbb{Q}$和$M_3(\mathbb{Z})$的全局维数。
2. 给出一个$k[x, y]$上的模，其投射维数为$1$。
3. 为什么$\operatorname{gl.dim} k[x]/(x^2) = \infty$不与$\operatorname{gl.dim} k[x] = 1$矛盾？
:::
