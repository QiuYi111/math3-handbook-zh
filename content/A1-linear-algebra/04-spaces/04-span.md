---
title: 生成空间
---

第一章定义$\mathbb{R}^n$中向量的张成（span），即它们所有线性组合组成的集合（@def:span），并证明它对加法和数乘封闭（@prop:span-closed）。线性组合只用到加法和数乘，所以同样的定义在任意向量空间中都能用。

::: definition def:span-subspace (向量空间中的张成)
设$\mathbf{w}_1, \dots, \mathbf{w}_k$为向量空间$V$中的向量。它们的线性组合是形如$c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$的向量，其中$c_1, \dots, c_k$为实数。它们的张成是所有这些线性组合构成的集合：
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = \{\, c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
以$k = 0$表示时，空列表的张成是$\{\mathbf{0}\}$。
:::

空列表的约定与其他情况一致：没有项的和是$\mathbf{0}$。如果$\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = S$，就说这些向量张成$S$，或者说这些向量张成了$S$。

::: theorem thm:span-smallest (张成是最小的子空间)
设$\mathbf{w}_1, \dots, \mathbf{w}_k$是向量空间$V$中的向量。则$\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$是$V$的一个子空间，且包含每一个$\mathbf{w}_i$。每个包含每一个$\mathbf{w}_i$的$V$的子空间，都包含整个张成空间。
:::

::: proof
记这个张成为$W$。它包含$\mathbf{0} = 0\mathbf{w}_1 + \dots + 0\mathbf{w}_k$，也包含$\mathbf{w}_i$，其中$c_i = 1$，其余$c_j = 0$。两个组合的和仍是组合，
$$ (c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) + (d_1\mathbf{w}_1 + \dots + d_k\mathbf{w}_k) = (c_1 + d_1)\mathbf{w}_1 + \dots + (c_k + d_k)\mathbf{w}_k , $$
根据规则1、2和8，以及根据规则6和7可得$a(c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) = (ac_1)\mathbf{w}_1 + \dots + (ac_k)\mathbf{w}_k$。所以由@thm:subspace-test可知，$W$是子空间。如果子空间$S$包含每一个$\mathbf{w}_i$，那么由于@sec:subspaces所证明的，它也包含这些向量的每一个线性组合，所以$W \subseteq S$。
:::

所以，一个列表的张成是包含这个列表的最小子空间：它本身是子空间，又包含在每一个包含这个列表的子空间里。要描述一个子空间，常常只需说出几个能张成它的向量。

一个列表可能包含比其张成空间所需的向量更多。如果$\mathbf{w}$是$\mathbf{w}_1, \dots, \mathbf{w}_k$的线性组合，则
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k, \mathbf{w}) = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k). $$ {#eq:span-extra}
右边的张成包含在左边的张成里，因为我们可以给$\mathbf{w}$赋权重0。反过来，右边的张成是一个子空间，它包含每个$\mathbf{w}_i$和$\mathbf{w}$，所以由@thm:span-smallest可知，它也包含左边的张成。@fig:span-smallest展示了$\mathbb{R}^3$中两个向量及其和的情况。

::: figure fig:span-smallest {fig=a1-span-smallest width=0.75}
$\mathbf{v}_1$与$\mathbf{v}_2$在$\mathbb{R}^3$中的张成是经过原点且包含两者的一个平面。和$\mathbf{w} = \mathbf{v}_1 + \mathbf{v}_2$位于该平面内，因此将$\mathbf{w}$加入列表不会使张成的范围变大。
:::

第五章以系统的方式从一个向量列表中移除多余的向量，而@eq:span-extra正是其能够做到的原因。

## 多项式的张成空间

::: example ex:span-p2 (张成全部二次多项式的两个列表)
多项式$1$、$x$和$x^2$张成$\mathcal{P}_2$，因为$\mathcal{P}_2$中的每一个$p$都是$a_0 \cdot 1 + a_1 x + a_2 x^2$。多项式$1$、$1 + x$和$1 + x + x^2$也张成$\mathcal{P}_2$。确实，$x^2 = (1 + x + x^2) - (1 + x)$和$x = (1 + x) - 1$都在它们的张成中，$1$也在其中。张成是一个子空间，包含$1$、$x$和$x^2$，因此由@thm:span-smallest可知，它包含所有$\mathcal{P}_2$。例如，
$$ 3 - 2x + 5x^2 = 5(1 + x + x^2) - 7(1 + x) + 5 \cdot 1 . $$
:::

要判断一个多项式是否在张成中，比较系数即可。这把问题化为线性方程组，用消元法求解。

::: example ex:span-not (不在张成中的多项式)
$1 + x^2$在$1 + x$和$x + x^2$的张成中吗？线性组合是
$$ a(1 + x) + b(x + x^2) = a + (a + b)x + bx^2 . $$
当$a = 1$、$a + b = 0$且$b = 1$时，它等于$1 + x^2$。第一和第三个方程给出$a + b = 2$，第二个方程则要求$0$。方程组无解，所以$1 + x^2$不在张成中。该张成是多项式$a_0 + a_1x + a_2x^2$中满足$a_1 = a_0 + a_2$的那些$\mathcal{P}_2$构成的平面。
:::

任何有限列表都不能张成整个$\mathcal{P}$。设$p_1, \dots, p_k$为多项式，设$n$是其中次数最高的次数。它们的每个线性组合次数至多为$n$，所以$x^{n+1}$不在它们的张成中。相反，$\mathcal{P}_n$可由$n + 1$个多项式$1, x, \dots, x^n$张成，$\mathbb{R}^n$可由$n$个向量$\mathbf{e}_1, \dots, \mathbf{e}_n$张成。第五章按这一差异对向量空间分类。

本书的 Lean 库把有限列表`w`的张成定义为线性组合`∑ i, c i • w i`组成的集合，与正文一致。它证明这个集合就是这些向量的 Mathlib `Submodule.span`，并证明@thm:span-smallest的两个部分。

::: lean thm:span-smallest
:::

::: check chk:span
1. $(1, 2, 3)$在$\mathbb{R}^3$中由$(1, 0, 1)$和$(0, 1, 1)$的张成里吗？
2. $1 + x$和$1 - x$能张成$\mathcal{P}_1$吗？把$x$写成它们的线性组合。
3. 矩阵$\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$、$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$和$\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$张成$\mathbb{R}^{2 \times 2}$的哪个子空间？
:::
