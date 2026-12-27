---
title: 复合
---

## 一个同构

设$F\colon \mathcal{A} \to \mathcal{B}$和$G\colon \mathcal{B} \to \mathcal{C}$是加法函子。群$R^iG(R^jF(A))$不能确定$R^n(GF)(A)$，第十章需要谱序列。对导出范畴上的函子，有一个同构。我们陈述$\mathsf{K}^+$上的情形。同样的证明对$\mathsf{K}(R)$和左导出也成立。

::: theorem thm:tdrf-composite (复合函子的导函子) {lean="none: Mathlib has the comparison morphism for a composite of derived functors, but not the condition on adapted classes that makes it an isomorphism"}
设$\mathcal{L}$是$F$在$\mathsf{K}^+(\mathcal{A})$上的适配类，$\mathcal{M}$是$G$在$\mathsf{K}^+(\mathcal{B})$上的适配类，并假设对所有$L \in \mathcal{L}$都有$F(L) \in \mathcal{M}$。则$\mathcal{L}$是$GF$的适配类，并且存在一个典范同构。
$$ \zeta\colon \mathbf{R}(GF) \to \mathbf{R}G \circ \mathbf{R}F . $$ {#eq:tdrf-composite}
:::

::: proof
设$L \in \mathcal{L}$是无环的。则$F(L)$在$\mathsf{D}(\mathcal{B})$中是$0$，所以它是无环的。它在$\mathcal{M}$中，所以$G(F(L)) = 0$在$\mathsf{D}(\mathcal{C})$中。这就是$GF$的条件2，而条件1与函子无关。所以$\mathbf{R}(GF)$存在。

两个变换$\eta$给出自然的复合$GF(A) \to \mathbf{R}G(F(A)) \to \mathbf{R}G(\mathbf{R}F(A))$。由泛性质，它恰好对唯一的$\zeta$等于$\zeta_A\eta_A$。对$L \in \mathcal{L}$，第一个映射是同构，因为$F(L) \in \mathcal{M}$；第二个也是同构，因为$L \in \mathcal{L}$。另外，对$GF$，$\eta_L$是同构。所以$\zeta_L$是同构，并且$\mathsf{D}^+(\mathcal{A})$的每个对象都同构于某个$L$。
:::

设$F$和$G$左正合，并设$\mathcal{A}$和$\mathcal{B}$有足够多的内射对象。由@prop:tdrf-classes，若$F$把内射对象映为$G$-无环对象，则假设成立。这是@thm:grss-grothendieck的条件。该条件不能省略（@fig:tdrf-composite）。

::: example ex:tdrf-no-composite (一个不满足条件的复合)
设$F = G = \operatorname{Hom}(\mathbb{Z}/2, -)$作用于阿贝尔群。若群$V$满足$2V = 0$，则$F(V) = V$，所以$GF = F$且$\mathbf{R}(GF) = \mathbf{R}F$。群$\mathbb{Q}/\mathbb{Z}$是内射的，所以$\mathbf{R}(GF)(\mathbb{Q}/\mathbb{Z}) = \mathbf{R}F(\mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$。但$\mathbf{R}G(\mathbb{Z}/2)$的上同调为$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$和$\operatorname{Ext}^1(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$。内射群$\mathbb{Q}/\mathbb{Z}$映到$\mathbb{Z}/2$，而它不是$G$-无环的。
:::

::: figure fig:tdrf-composite {fig=a10-tdrf-composite width=0.95}
关于复合的假设。类$\mathcal{L}$必须落入$\mathcal{M}$，这样一个关于$A$的分解可以同时用于两个函子。下面：$\mathbb{Q}/\mathbb{Z}$落在外部，位于$\mathbb{Z}/2$，所以需要第二个分解。
:::

## 它背后的谱序列

$B = \mathbf{R}F(A)$的截断给出一个谱序列，其$2$页和极限与 Grothendieck 的相同（@fig:tdrf-truncation）。

::: theorem thm:tdrf-spectral (截断的谱序列) {lean="none: the statement uses the spectral sequence of the truncations of a complex, which Mathlib does not have"}
设$G\colon \mathcal{B} \to \mathcal{C}$左正合，设$\mathcal{B}$有足够多的内射对象，设$B$是$\mathcal{B}$中的一个复形，且对$i < 0$有$H^i(B) = 0$。存在一个自然收敛的第一象限谱序列
$$ E_2^{a,b} = R^aG(H^b(B)) \Rightarrow H^{a+b}(\mathbf{R}G(B)) . $$ {#eq:tdrf-spectral}
对于$\mathcal{A}$中的$A$，有$B = \mathbf{R}F(A)$，在@thm:grss-grothendieck的假设下，它等于$R^aG(R^bF(A)) \Rightarrow R^{a+b}(GF)(A)$。
:::

::: proof
映射$B \to \tau^{\geq 0}B$是拟同构。所以我们可以把$B$换成$\tau^{\geq 0}B$，它是下有界的，于是$\mathbf{R}G(B)$有定义。记$p \in \mathbb{Z}$为$T = \mathbf{R}G$和$B_p = \tau^{\leq -p}B$。由@prop:chcx-truncation，商$B_p/B_{p+1}$与$H^{-p}(B)[p]$拟同构。所以有一个三角形
$$ B_{p+1} \to B_p \to H^{-p}(B)[p] \to B_{p+1}[1] , $$ {#eq:tdrf-truncation-triangle}
在$B$中是自然的。把
$$ D^{p,q} = H^{p+q}(T(B_p)), \qquad E^{p,q} = H^{p+q}\bigl(T(H^{-p}(B)[p])\bigr) = R^{2p+q}G(H^{-p}(B)) . $$
*偶对。* $T$的长正合上同调序列作用于@eq:tdrf-truncation-triangle，构成一个正合偶对，其中$i$的双次数为$(-1, 1)$，$j$的双次数为$(0, 0)$，$k$的双次数为$(1, 0)$。@thm:spsq-derived-couple的证明在阿贝尔范畴$\mathcal{C}$中成立，用第一章的覆盖代替元素。所以这个偶对给出页$E_r$（$r \geq 1$），其中$d_r$的双次数为$(r, 1-r)$。

*指标。* 令$E_{r+1}^{a,b} = E_r^{p,q}$，其中$p = -b$且$q = a + 2b$。则$a = 2p + q$且$a + b = p + q$，所以偶对的第$1$页在第$2$页上变为$R^aG(H^b(B))$。微分$d_r$把$b = -p$改变$-r$，把$a = 2p + q$改变$r + 1$。这就是第$r + 1$页的规则@eq:spsq-bidegree。

*收敛性。* 设$n = p + q$。对$p > 0$，我们在$\mathsf{D}(\mathcal{B})$中有$B_p = 0$。$B_p \to B$的第三个对象是$\tau^{\geq 1-p}B$，它在次数$\geq 1 - p$上有内射分解。所以对$p \leq -n$，$D^{p,n-p} \to H^n(T(B))$是同构。设$\Phi^p$是$D^{p,n-p}$在$H^n(T(B))$中的像。这是一个有限过滤，其中$\Phi^{-n} = H^n(T(B))$且$\Phi^1 = 0$。当$r$很大时，@eq:spsq-explicit的分子是$\ker k = \operatorname{im} j$，分母是$j(\ker(D^{p,q} \to H^n(T(B))))$。由于$\ker j = iD^{p+1,q-1}$，商是$\Phi^p/\Phi^{p+1}$。

对于$B = \mathbf{R}F(A)$，极限是$H^n(\mathbf{R}G(\mathbf{R}F(A))) \cong R^n(GF)(A)$，由@thm:tdrf-composite得出。
:::

::: figure fig:tdrf-truncation {fig=a10-tdrf-truncation width=0.9}
复形$B$由它的上同调对象通过截断$B_p$构造出来。函子$\mathbf{R}G$把每个块$H^b(B)[-b]$映为$2$页的第$b$行，块之间的三角形给出微分。
:::

谱序列一次一页地看到这些块及它们之间的三角形。复形$\mathbf{R}G(B)$包含全部信息。

::: check chk:tdrf-composites
1. 设$G$正合。@thm:tdrf-composite说明了什么？
2. 假设 $H^b(B) = 0$ 对于 $b \neq 0, 1$ 成立。@eq:tdrf-spectral 的哪些微分可以不同于 $0$？由此得到的长正合序列是什么？
3. 对$G = \operatorname{Hom}(\mathbb{Z}/2, -)$和$B = \mathbf{R}G(\mathbb{Q}/\mathbb{Z})$，写出@eq:tdrf-spectral的两边。
:::
