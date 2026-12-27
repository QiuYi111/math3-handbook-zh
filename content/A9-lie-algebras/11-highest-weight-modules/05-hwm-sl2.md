---
title: sl₂ 的 Verma 模
---

对于$\mathfrak{g} = \mathfrak{sl}_2$，有$H = \mathbb{C}h$，权重$\lambda$由数$\lambda(h)$确定。本节中，我们用$\lambda$表示这个数。正根是$\alpha = 2$，且$\mathfrak{n}^+ = \mathbb{C}e$，$\mathfrak{n}^- = \mathbb{C}f$。只有一个正根，所以对每个整数$i \geq 0$，$p(i\alpha) = 1$。$M(\lambda)$的权重是$\lambda, \lambda - 2, \lambda - 4, \dots$，重数都是$1$。

## 所有子模

::: proposition prop:hwm-sl2-verma ($\mathfrak{sl}_2$的 Verma 模块) {lean="none: Mathlib has no Verma modules"}
设$\lambda \in \mathbb{C}$。对$i \geq 0$和$v_{-1} = 0$，令$v_i = f^iv_\lambda/i!$。

1. 向量$v_0, v_1, v_2, \dots$是$M(\lambda)$的一个基，且
$$ hv_i = (\lambda - 2i)v_i, \qquad fv_i = (i + 1)v_{i+1}, \qquad ev_i = (\lambda - i + 1)v_{i-1} . $$ {#eq:hwm-sl2-action}
2. 如果$\lambda$不是整数$\geq 0$，则$M(\lambda)$不可约，且$L(\lambda) = M(\lambda)$。
3. 设$\lambda = m$为整数$\geq 0$。$v_{m+1}, v_{m+2}, \dots$张成的空间$N$是一个同构于$M(-m - 2)$的子模。商模$M(m)/N = L(m)$同构于$V(m)$。$M(m)$的子模是$0$、$N$和$M(m)$。
:::

::: proof
1. 由@prop:hwm-verma-free可知，向量$f^iv_\lambda$构成一组基，$v_i$也构成一组基。向量$v_0 = v_\lambda$是本原向量，权重为$\lambda$。因此，这些公式是@thm:sltw-classification中@eq:sltw-action的公式。

2. 根据第1部分，$M(\lambda)$是@prop:sltw-infinite的模，对这些$\lambda$而言它是不可约的。

3. 在$ev_i$的公式中，因子$m - i + 1$对$i = m + 1$恰好是$0$。因此$ev_{m+1} = 0$，且$v_{m+1}$具有权重$m - 2(m + 1) = -m - 2$。由@prop:hwm-verma-universal可知存在一个同态。
$$ \varphi : M(-m - 2) \to M(m), \qquad v_{-m-2} \mapsto v_{m+1} . $$
它将$f^iv_{-m-2}$映射到$f^iv_{m+1}$，这是$v_{m+1+i}$的一个非零倍数。因此，$\varphi$将基向量映射到不同基向量的非零倍数。它是单射的，其像集是$N$。

商模$M(m)/N$的维数为$m + 1$。它的基由$v_0, \dots, v_m$的类组成，$v_0$的类是权重为$m$的本原类。由@thm:sltw-classification知，该商模不可约，且同构于$V(m)$。因此$N$是极大子模；由@thm:hwm-structure知，它包含每个满足$W \neq M(m)$的子模 W。数$-m - 2$为负，所以由第2部分知$N \cong M(-m - 2)$不可约。因此，$W$是$0$或$N$。
:::

该子模$N$由$v_{m+1}$生成，而它是$M(m)$的一个最高权向量，但不生成该子模。@fig:hwm-verma-sl2展示了情形$m = 3$.

::: figure fig:hwm-verma-sl2 {fig=a9-hwm-verma-sl2 width=0.95}
$M(3)$ 是 $\mathfrak{sl}_2$ 的 Verma 模，其权重位于基向量下方。算子 $e$ 将 $v_4$ 映射到 $0$，因此没有箭头从阴影部分指向左侧。阴影部分是子模 $M(-3 - 2) = M(-5)$，商模为 $V(3)$。
:::

::: example ex:hwm-sl2-zero (权 0)
模$M(0)$有子模$N \cong M(-2)$，且$M(0)/N$是平凡模$V(0)$。这是@ex:ssla-infinite的模。子模$N$没有补模，因为该命题列出了所有子模。因此，Weyl 定理对$M(0)$不成立。
:::

## 具有相同标量的权重

算子$c = ef + fe + \tfrac12h^2$与作用可交换（@prop:sltw-c-scalar给出它在$V(m)$上的值）。在$M(\lambda)$上，它把$v_0$送到$(h + 2fe + \tfrac12h^2)v_0 = \tfrac12\lambda(\lambda + 2)v_0$。因此，它在整个$M(\lambda)$上都等于这个数。数值$\tfrac12\lambda(\lambda + 2)$与$\tfrac12\mu(\mu + 2)$相等，当且仅当$(\lambda - \mu)(\lambda + \mu + 2) = 0$。所以，非零同态$M(\mu) \to M(\lambda)$只可能在$\mu = \lambda$或$\mu = -\lambda - 2$时存在。映射$\lambda \mapsto -\lambda - 2$是直线关于点$-1$的反射。

## 较大代数的一个单根

从$v_0$到$v_{m+1}$的这一步，在$\mathfrak{g}$的 Verma 模内部也同样成立。

::: lemma lem:hwm-simple-step (由单根得到的最高权向量) {lean="none: needs Verma modules and the triangular decomposition, which Mathlib does not have"}
设$V$是$\mathfrak{g}$-模，它有最高权向量$v$，权重为$\lambda$。设$\alpha$是单根，其三元组为$e_\alpha, h_\alpha, f_\alpha$，满足@eq:rtsp-triple。假设$m = \lambda(h_\alpha)$是整数$\geq 0$。则$f_\alpha^{m+1}v$是$0$，或是权重为$\lambda - (m + 1)\alpha$的最高权向量。在$M(\lambda)$中，向量$f_\alpha^{m+1}v_\lambda$不是$0$。
:::

::: proof
设$w = f_\alpha^{m+1}v$。它的权重是$\lambda - (m + 1)\alpha$。由@eq:sltw-commutation，$e_\alpha w = (m + 1)f_\alpha^m(h_\alpha - m)v + f_\alpha^{m+1}e_\alpha v = 0$。

设$\beta \neq \alpha$是另一个正根，且$x \in L_\beta$。由于$\beta$不是$\alpha$的倍数（@thm:rtsp-dim-one），它在除$\alpha$外某个单根处的系数为正。向量$xw$在模$U(\mathfrak{g})v$中，权重为$\mu = \lambda - (m + 1)\alpha + \beta$。这个权重不满足$\leq \lambda$，因为$\lambda - \mu$在那个单根处的系数为负。由@thm:hwm-structure，$xw = 0$。因此$\mathfrak{n}^+w = 0$。

在$M(\lambda)$中选择$f_\alpha$作为$y_j$之一。则$f_\alpha^{m+1}v_\lambda$是@prop:hwm-verma-free基中的一个向量。
:::

所以，如果对某个单根$\alpha$，$\lambda(h_\alpha)$是整数$\geq 0$，则$M(\lambda)$不可约。

::: check chk:hwm-sl2
1. 对于哪些$\lambda$，$M(\lambda)$是$\mathfrak{sl}_2$的一个更大 Verma 模的子模？
2. 对每个$\lambda$，求$e$在$M(\lambda)$上核的维数。
3. 设 $\mathfrak{g} = \mathfrak{sl}_3$ 和 $\lambda = 2\varepsilon_1$。求 $M(\lambda)$ 在 @lem:hwm-simple-step 作用下的两个最高权向量及其权值。
:::
