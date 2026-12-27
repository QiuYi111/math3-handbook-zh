---
title: 同伦
---

## 同伦

在$\mathbb{Q}$上，导数对形式有逆运算：积分。设$s(x^n\,dx) = x^{n+1}/(n+1)$。则$ds = 1$在$\mathbb{Q}[x]\,dx$上成立，且$sd(g) = g - g(0)$在$\mathbb{Q}[x]$上成立。这两个公式是所有次数的一个方程，该方程证明只有常数得以保留。

::: definition def:chcx-homotopy (同伦)
设$f, g\colon A \to B$为加法范畴中复形的态射。从$g$到$f$的复形态射之间的**同伦**是对于所有$i \in \mathbb{Z}$的一族态射$s^i\colon A^i \to B^{i-1}$，满足
$$ f^i - g^i = d_B^{i-1} s^i + s^{i+1} d_A^i $$ {#eq:chcx-homotopy}
对每一个$i$。若存在，则$f$与$g$是同伦的。
:::

::: lean def:chcx-homotopy
:::

简而言之，$f - g = ds + sd$。$s^i$不必与$d$交换。它们是@fig:chcx-homotopy中的对角箭头。

::: figure fig:chcx-homotopy {fig=a10-chcx-homotopy width=0.95}
同伦。差值$f^i - g^i$是两条从$A^i$到$B^i$经对角线箭头的路径之和：先$s^i$再$d$，或先$d$再$s^{i+1}$。
:::

::: proposition prop:chcx-homotopy-cohomology (同伦态射在上同调中一致。)
设$\mathcal{A}$是阿贝尔群，且$f, g\colon A \to B$同伦。则对任意$i$，有$H^i(f) = H^i(g)$。
:::

::: lean prop:chcx-homotopy-cohomology
:::

原因是$sd$是关于一个余循环的$0$，而$ds$以边界项结束。@exr:chcx-homotopy-cohomology要求证明。

::: proposition prop:chcx-homotopy-ideal (同伦与复合)
$\operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B)$上的同伦是等价关系。若$f, g\colon A \to B$通过$s$同伦，则对复形的任意态射$e\colon A' \to A$和$h\colon B \to B'$，$hfe$与$hge$通过$hse$同伦。与$0$同伦的态射构成一个子群。
:::

::: proof
若$f - g = ds + sd$且$g - g' = ds' + s'd$，则$g - f = d(-s) + (-s)d$且$f - g' = d(s + s') + (s + s')d$。同样有$f - f = d0 + 0d$。由于$h$和$e$与$d$可交换，故$h(ds + sd)e = d(hse) + (hse)d$。态射$ds + sd$在差运算下封闭。
:::

::: lean prop:chcx-homotopy-ideal
:::

## 同伦范畴

::: definition def:chcx-homotopy-category (同伦范畴)
**复形同伦范畴** $\mathsf{K}(\mathcal{A})$ 的对象是 $\mathcal{A}$ 中的复形，$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B)$ 是群 $\operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B)$ 模去与 $0$ 同伦的态射所得的商群。如果复形态射在 $\mathsf{K}(\mathcal{A})$ 中是同构，就称它是一个*同伦等价*。如果 $1_C$ 与 $0$ 同伦，就称复形 $C$ 是一个**可缩复形**。
:::

::: lean def:chcx-homotopy-category
:::

由@prop:chcx-homotopy-ideal可知复合是良定义的，且$\mathsf{K}(\mathcal{A})$是以$\mathsf{Ch}(\mathcal{A})$的余积作为双积的加法范畴。因此，若存在$g\colon B \to A$使得$gf$与$fg$都同伦于恒等映射，则$f\colon A \to B$是同伦等价。一个复形是可收缩的，当且仅当它在$\mathsf{K}(\mathcal{A})$中同构于$0$。由@prop:chcx-homotopy-cohomology可知上同调是$\mathsf{K}(\mathcal{A})$上的函子。对$\mathsf{Ch}^+$、$\mathsf{Ch}^-$和$\mathsf{Ch}^b$，分别得到满子范畴$\mathsf{K}^+(\mathcal{A})$、$\mathsf{K}^-(\mathcal{A})$和$\mathsf{K}^b(\mathcal{A})$。

::: example ex:chcx-contractions (两个等价关系和一个二阶类)
1. 设$C$为$\mathbb{Q}$上的导数，设$\mathbb{Q}$为只在次数$0$处有一个项的复形。设$i\colon \mathbb{Q} \to C$为常数的包含映射，$q\colon C \to \mathbb{Q}$为在$0$处的取值映射。则$qi = 1$且$1 - iq = ds + sd$，其中$s$是上面的积分。因此$C$与$\mathbb{Q}$在$\mathsf{K}$中同构。
2. 设$C$为三角形（@eq:exsq-triangle），令$g\colon C \to C$把每个顶点映到$v_0$，把边和面都映到$0$。在其它的基元素上，令$s(v_1) = e_{01}$、$s(v_2) = e_{02}$、$s(e_{12}) = f$，且令$s = 0$。那么$1 - g = ds + sd$。例如，在$e_{12}$上，右边是$d(f) + s(v_2 - v_1) = (e_{12} - e_{02} + e_{01}) + e_{02} - e_{01} = e_{12}$。这个同伦把三角形沿它的边拉向顶点$v_0$。
3. 设$C$为$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，位于次数$0$和$1$。态射$C \to C$是一对整数$(a, b)$，满足$2a = 2b$，所以它由一个整数$a$决定。同伦是一个整数$s\colon C^1 \to C^0$，且在两个次数下都有$ds + sd = 2s$。所以$\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(C, C) = \mathbb{Z}/2$。
:::

加法函子$F\colon \mathcal{A} \to \mathcal{B}$作用于复形时逐项进行。它把@eq:chcx-homotopy变为关于$F(s)$的同一个等式。

::: proposition prop:chcx-additive-homotopy (加法函子保持同伦)
设$F\colon \mathcal{A} \to \mathcal{B}$为加法函子。若$f$和$g$通过$s$同伦，则$F(f)$和$F(g)$通过$F(s)$同伦。因此$F$诱导一个函子$\mathsf{K}(\mathcal{A}) \to \mathsf{K}(\mathcal{B})$。它保持同伦等价和可收缩复形。
:::

::: proof
加法函子保持和与复合，所以$F(f) - F(g) = dF(s) + F(s)d$。
:::

::: lean prop:chcx-additive-homotopy
:::

这回答了@sec:chcx-opening的第一个问题。若同调相等的理由是存在同伦，则每个加法函子作用后该相等关系仍成立。例如，把该三角形与任意阿贝尔群$M$作张量积，得到复形，其次数$0$处的同调为$M$，其余次数处为$0$。

::: check chk:chcx-homotopy
1. 在@ex:chcx-contractions的第 2 部分中，在$v_1$和面$f$上检验$1 - g = ds + sd$。
2. 设$C$为$\mathbb{Z} \xrightarrow{n} \mathbb{Z}$。当$n = 1$时和当$n = 0$时，$\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(C, C)$分别是什么？
3. 阿贝尔范畴中的可收缩复形是无环的吗？
:::
