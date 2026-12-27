---
title: 博苏克-乌拉姆定理
---

每时每刻，地球上总有两个相对的点，它们的温度和气压相同。这是博苏克定理（关于从$S^n$到$\mathbb{R}^n$的映射）中$n = 2$的情形。它的证明用到了第10.5节中的事实：$\alpha^n \ne 0$在$H^n(\mathbb{R}P^n; \mathbb{Z}/2)$中。

如果映射$g \colon S^n \to S^m$对所有$x$都满足$g(-x) = -g(x)$，就称它是奇的，也就是说，它与对径映射可交换。

::: theorem thm:cup-borsuk-ulam (Borsuk-Ulam 定理) {lean="none: Mathlib has no Borsuk-Ulam theorem"}
设$n \ge 1$。

1. 不存在奇的映射$S^n \to S^{n-1}$。
2. 对每个映射$f \colon S^n \to \mathbb{R}^n$，都存在点$x$，满足$f(x) = f(-x)$。
:::

**博苏克-乌拉姆定理**这个名字指第2部分，它由第1部分推出。在@fig:cup-borsuk-ulam中，这个映射是球面上的温度和气压组成的对。

::: figure fig:cup-borsuk-ulam {fig=g5-cup-borsuk-ulam width=0.9}
映射$f \colon S^2 \to \mathbb{R}^2$和一对对径点$x$与$-x$，满足$f(x) = f(-x)$。球面上的两条曲线分别是$f(x) - f(-x)$的第一个坐标为零和第二个坐标为零的点集。这两条曲线都在$x \mapsto -x$下对称，并且交于这样的一对点。
:::

## 射影空间的诱导映射

对于$k \ge 1$，设$\pi \colon S^k \to \mathbb{R}P^k$为商映射，是次数为$2$的覆叠。设$\alpha_k$生成$H^1(\mathbb{R}P^k; \mathbb{Z}/2) \cong \mathbb{Z}/2$。由@prop:coh-h1-hom知，它是非零同态$\pi_1(\mathbb{R}P^k) \to \mathbb{Z}/2$。由@prop:covr-injective和@prop:covr-sheets可知，其在$S^k$上的提升为闭合的环路构成一个指数为$2$的子群。在这个子群上为$0$，在其余部分为$1$的函数是一个非零同态，且是唯一的。所以
$$ \alpha_k (\ell) = \begin{cases} 0 & \text{if the lift of } \ell \text{ to } S^k \text{ is a closed loop,} \\ 1 & \text{if it runs from a point to its antipode.} \end{cases} $$ {#eq:cup-alpha-loop}

::: lemma lem:cup-odd-map (奇映射保持次数为1的类) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$g \colon S^n \to S^m$是奇的，且$n, m \ge 1$。则$g$诱导映射$\bar{g} \colon \mathbb{R}P^n \to \mathbb{R}P^m$，满足$\bar{g} \pi = \pi g$，且$\bar{g}^* \alpha_m = \alpha_n$。
:::

::: proof
映射$\pi g$在$x$和$-x$处取值相同，因此它通过商映射$\mathbb{R}P^n$分解。设$\omega$是$S^n$中从$x$到$-x$的一条路径。它的像$\pi \omega$是满足$\alpha_n(\pi \omega) = 1$的环路。环路$\bar{g} \pi \omega = \pi g \omega$的提升是$g \omega$，它从$g(x)$走到$g(-x) = -g(x)$。所以$\bar{g}^* \alpha_m$在$\pi \omega$上取值为$1$，由@eq:cup-alpha-loop可知它等于$\alpha_n$。
:::

::: proof (@thm:cup-borsuk-ulam的证明)
*第一部分.* 对于$n = 1$，奇映射$S^1 \to S^0 = \{ \pm 1 \}$取到所有值，但$S^1$是连通的。设$n \ge 2$，且设$g \colon S^n \to S^{n-1}$为奇函数。由@lem:cup-odd-map得$\bar{g}^* \alpha_{n-1} = \alpha_n$。然后
$$ \alpha_n^{\, n} = \bar{g}^* (\alpha_{n-1}^{\, n}) = 0 , $$
因为$\alpha_{n-1}^{\, n}$在$H^n(\mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$中。这与@thm:cup-projective矛盾。

*第二部分.* 假设$f(x) \ne f(-x)$对所有$x$成立。则
$$ g(x) = \frac{f(x) - f(-x)}{| f(x) - f(-x) |} $$
是一个映射$S^n \to S^{n-1}$，且$g(-x) = -g(x)$。这与第1部分矛盾。
:::

对$n = 1$，第2部分由对$f(x) - f(-x)$应用中值定理得到；对$n = 2$，它来自@thm:fgrp-borsuk-ulam-two。由第2部分，$\mathbb{R}^n$的任何子集都不与$S^n$同胚。

## 火腿三明治定理

设$A \subseteq \mathbb{R}^n$是有界勒贝格可测集。若仿射超平面$L$将$A$平分，即以$L$为边界的两个闭半空间与$A$的交集体积相等。

::: corollary cor:cup-ham-sandwich (火腿三明治定理) {lean="none: the proof needs the Borsuk-Ulam theorem, which Mathlib does not have"}
设$A_1, \ldots, A_n$是$\mathbb{R}^n$中的有界可测集。则存在一个仿射超平面，将每个$A_i$平分。
:::

::: proof
对$u = (u_0, u') \in S^n \subseteq \mathbb{R} \times \mathbb{R}^n$，设$S_u = \{ x \in \mathbb{R}^n : u' \cdot x \le u_0 \}$，再设
$$ f(u) = \big( \operatorname{vol}(A_1 \cap S_u), \ldots, \operatorname{vol}(A_n \cap S_u) \big) \in \mathbb{R}^n . $$
映射$f$是连续的（@exr:cup-ham-sandwich）。由@thm:cup-borsuk-ulam，存在$u$满足$f(u) = f(-u)$。若$u' \ne 0$，则$S_u$和$S_{-u} = \{ u' \cdot x \ge u_0 \}$是超平面$u' \cdot x = u_0$的两个闭半空间。超平面的体积为$0$，因此每个$A_i$与每个半空间相交的部分都占它体积的一半。若$u' = 0$，则$u = (\pm 1, 0)$，并且$S_u$、$S_{-u}$中一个是$\mathbb{R}^n$，另一个是空集。于是$f(u) = f(-u)$迫使每个$\operatorname{vol}(A_i) = 0$，而每个超平面都将所有$A_i$平分。
:::

对$n = 3$，这些集合是两片面包和一片火腿，一刀就能把三样东西都平分（@fig:cup-ham-sandwich）。对$n = 2$，一个平面区域里的两块区域可以被同一条直线平分。

::: figure fig:cup-ham-sandwich {fig=g5-cup-ham-sandwich width=0.85}
空间中三个实体被一个平面各自切成体积相等的两部分。这个平面来自点$u \in S^3$，满足$f(u) = f(-u)$。
:::

::: check chk:cup-borsuk-ulam
1. 求所有点$x \in S^1$，使得$f(x) = f(-x)$，其中$f(x, y) = x^2 + y$。
2. 给出一个奇的映射$S^{n-1} \to S^n$。为什么它不违背@thm:cup-borsuk-ulam？
3. 是否存在一个映射 $f \colon S^2 \to \mathbb{R}^3$，对所有 $x$都有 $f(x) \ne f(-x)$？
:::
