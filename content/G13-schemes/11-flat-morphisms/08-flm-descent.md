---
title: 下降
---

## 单环粘合

让$f_1, \dots, f_r$生成环$A$的单位理想。环$A$上的一个模可以由环$A_{f_i}$上的模$N_i$拼接得到，因为层可以拼接。数据是环$A_{f_if_j}$上的同构，条件在环$A_{f_if_jf_l}$上给出。我们把所有这些放进一个环：令$B = \prod_i A_{f_i}$，$N = \prod_i N_i$。映射$A \to B$是忠实平坦的，因为$\coprod_i D(f_i) \to \operatorname{Spec} A$平坦且满射（@thm:flt-faithful）。又
$$ B \otimes_A B = \prod_{i, j} A_{f_if_j}, \qquad B \otimes_A B \otimes_A B = \prod_{i, j, l} A_{f_if_jf_l} . $$
我们能否对每一个忠实平坦映射$A \to B$做同样的事？例如对$\mathbb{R} \to \mathbb{C}$呢？这里$\operatorname{Spec} \mathbb{R}$是一个点，在扎里斯基拓扑中没有需要粘合的部分。

本节中$A \to B$是环同态，所有张量积均在$A$上进行。我们用$B^{\otimes n}$表示$B \otimes \dots \otimes B$的$n$个因子的张量积。

## 阿米特尔复形

设$M$是一个$A$-模。对$0 \le i \le n$，令$e_i : M \otimes B^{\otimes n} \to M \otimes B^{\otimes (n + 1)}$为把$1$插在$B$的前$i$个因子之后的映射：
$$ e_i(m \otimes b_1 \otimes \dots \otimes b_n) = m \otimes b_1 \otimes \dots \otimes b_i \otimes 1 \otimes b_{i + 1} \otimes \dots \otimes b_n . $$
设$d = \sum_{i = 0}^{n} (-1)^ie_i$。当$i < j$时，有$e_je_i = e_ie_{j - 1}$，所以$d \circ d$中的项成对抵消，从而$d \circ d = 0$。序列
$$ 0 \to M \xrightarrow{d} M \otimes B \xrightarrow{d} M \otimes B \otimes B \xrightarrow{d} \cdots $$ {#eq:flm-amitsur}
称为$M$关于$A \to B$的**Amitsur 复形**。它的前两个映射是$m \mapsto m \otimes 1$和$m \otimes b \mapsto m \otimes 1 \otimes b - m \otimes b \otimes 1$。

::: theorem thm:flm-amitsur (阿米图尔复形是精确的) {lean="none: Mathlib has no Amitsur complex"}
设$A \to B$忠实平坦，$M$是一个$A$-模。那么序列@eq:flm-amitsur是正合的。
:::

::: proof
*第一种情形：存在$A$-代数同态$\sigma : B \to A$。* 对$n \ge 0$，定义
$$ h : M \otimes B^{\otimes (n + 1)} \to M \otimes B^{\otimes n}, \qquad h(m \otimes b_1 \otimes \dots \otimes b_{n + 1}) = \sigma(b_1)m \otimes b_2 \otimes \dots \otimes b_{n + 1} . $$
那么$he_0 = \operatorname{id}$，并且当$i \ge 1$时$he_i = e_{i - 1}h$。在$M$上，这给出$hd = \operatorname{id}$。在$M \otimes B^{\otimes n}$上，当$n \ge 1$时，它给出
$$ hd = \operatorname{id} + \sum_{i = 1}^{n} (-1)^ie_{i - 1}h = \operatorname{id} - dh . $$
若$dx = 0$，则$x = d(hx)$。所以该序列是正合的。

*一般情形。* 一个$A$-模序列如果在$\otimes_A B$后是正合的，它就是正合的，因为$B$忠实平坦（@prop:flt-faithful-module）。记$A' = B$，$B' = B \otimes_A A'$，$M' = M \otimes_A A'$。$M$的 Amitsur 复形与$A'$作张量积后，是$M'$关于$A' \to B'$的 Amitsur 复形，$a' \mapsto 1 \otimes a'$。这个映射有截面$B' \to A'$，$b \otimes a' \mapsto ba'$。所以第一种情形适用。
:::

特别地，$m \mapsto m \otimes 1$是单射的。元素$x \in M \otimes B$来自$M$当且仅当它在$M \otimes B \otimes B$中的两个像相等。对于$B = \prod_i A_{f_i}$，这正是$\widetilde{M}$的层条件。

## 下降数据

一个$B$-模什么时候来自$A$？设$N$是一个$B$-模。那么$B \otimes B$上的两个模$N \otimes B$和$B \otimes N$是$N$沿$\operatorname{Spec} B \times_{\operatorname{Spec} A} \operatorname{Spec} B$的两个投影的拉回。如果$N = M \otimes B$，那么两者都是$M$的拉回，所以它们以自然的方式同构。

::: definition def:flm-descent-datum (下降数据) {lean="none: the definition is left to a later pass, with the results that use it"}
设$N$是一个$B$-模，$\varphi : N \otimes B \to B \otimes N$是一个$B \otimes B$-模同构。它给出三个$B \otimes B \otimes B$-模同构
$$ \varphi_{12} = \varphi \otimes \operatorname{id} : N \otimes B \otimes B \to B \otimes N \otimes B, \qquad \varphi_{23} = \operatorname{id} \otimes \varphi : B \otimes N \otimes B \to B \otimes B \otimes N $$
以及$\varphi_{13} : N \otimes B \otimes B \to B \otimes B \otimes N$，其中$\varphi$作用在两侧的因子上：若$\varphi(n \otimes c) = \sum_i b_i \otimes n_i$，则$\varphi_{13}(n \otimes b \otimes c) = \sum_i b_i \otimes b \otimes n_i$。若
$$ \varphi_{13} = \varphi_{23} \circ \varphi_{12} , $$ {#eq:flm-cocycle}
则$\varphi$是$N$上的**下降数据**。一个$B$-线性映射$g : N \to N'$与下降数据$\varphi$和$\varphi'$*相容*，如果$\varphi' \circ (g \otimes \operatorname{id}) = (\operatorname{id} \otimes g) \circ \varphi$。
:::

条件@eq:flm-cocycle是拼接的余循环条件（@fig:flm-descent）。对一个$A$-模$M$，模$M \otimes B$带有*标准下降数据*
$$ \varphi_M\bigl((m \otimes b) \otimes b'\bigr) = b \otimes (m \otimes b') . $$ {#eq:flm-canonical}
@eq:flm-cocycle的两边都将$(m \otimes b) \otimes b' \otimes b''$映射到$b \otimes b' \otimes (m \otimes b'')$。

::: figure fig:flm-descent {fig=g13-flm-descent width=0.95}
$A \to B$的下降。下方：环，以及插入$1$的映射。上方：一个$B$上的模$N$；它到$B \otimes B$的两个拉回，连同同构$\varphi$；以及它到$B \otimes B \otimes B$的三个拉回。三角形必须交换。那么$N$来自一个$A$上的模$M$。
:::

::: theorem thm:flm-descent (模的忠实平坦下降) {lean="none: the proof needs the exactness of the Amitsur complex, which this library has not stated yet"}
设$A \to B$忠实平坦。

1. 对$A$-模$M$和$M'$，映射$f \mapsto f \otimes \operatorname{id}$是从$\operatorname{Hom}_A(M, M')$到与标准下降数据相容的$B$-线性映射$M \otimes B \to M' \otimes B$的双射。
2. 设$\varphi$是$B$-模$N$上的下降数据，且
$$ M = \{ n \in N : \varphi(n \otimes 1) = 1 \otimes n \} . $$ {#eq:flm-descended}
那么$M$是$N$的一个$A$-子模，并且$\lambda : M \otimes B \to N$，$m \otimes b \mapsto bm$，是一个与$\varphi_M$和$\varphi$相容的同构。
:::

::: proof
*第一部分.* 因为$M' \to M' \otimes B$是单射的，所以$f$由$f \otimes \operatorname{id}$决定。设$g$是相容的，且满足$m \in M$和$g(m \otimes 1) = \sum_i m_i \otimes b_i$。元素$(m \otimes 1) \otimes 1$的条件是$\sum_i b_i \otimes (m_i \otimes 1) = \sum_i 1 \otimes (m_i \otimes b_i)$在$B \otimes (M' \otimes B)$中成立。因此$\sum_i m_i \otimes b_i \otimes 1 = \sum_i m_i \otimes 1 \otimes b_i$。由@thm:flm-amitsur可知，存在唯一的$f(m) \in M'$满足$g(m \otimes 1) = f(m) \otimes 1$。映射$f$是$A$-线性的，因为$g$是线性的。$B$-线性映射$g$和$f \otimes \operatorname{id}$在所有$m \otimes 1$上一致，因此它们相等。

*第二部分。* 映射$\delta : N \to B \otimes N$，$\delta(n) = 1 \otimes n - \varphi(n \otimes 1)$，是$A$-线性的，其核为$M$。考虑带有以下行的图
$$ 0 \to M \otimes B \to N \otimes B \xrightarrow{\delta \otimes \operatorname{id}} B \otimes N \otimes B , $$
$$ 0 \to N \xrightarrow{\iota} B \otimes N \xrightarrow{\partial} B \otimes B \otimes N , $$
其中$\iota(n) = 1 \otimes n$，$\partial(b \otimes n) = 1 \otimes b \otimes n - b \otimes 1 \otimes n$。第一行是正合的，因为$B$在$A$上是平坦的。第二行是$A$-模$N$的 Amitsur 复形的开头，只是因子的顺序和符号不同。所以它也是正合的。从第一行到第二行的竖直映射是$\lambda$，$\varphi$和$\varphi_{23}$。

左方块交换：$\varphi(m \otimes b) = (1 \otimes b)\varphi(m \otimes 1) = 1 \otimes bm = \iota(\lambda(m \otimes b))$。对于右方块，设$\varphi(n \otimes c) = \sum_i b_i \otimes n_i$。那么
$$ \varphi_{23}(1 \otimes n \otimes c) = \sum_i 1 \otimes b_i \otimes n_i, \qquad \varphi_{23}\bigl(\varphi(n \otimes 1) \otimes c\bigr) = \varphi_{23}\varphi_{12}(n \otimes 1 \otimes c) = \sum_i b_i \otimes 1 \otimes n_i , $$
其中最后一个等式是余循环条件。差值为$\partial(\varphi(n \otimes c))$。所以右方块交换。

映射$\varphi$和$\varphi_{23}$是双射。因此$\varphi$将$\delta \otimes \operatorname{id}$的核双射地映到$\partial$的核。由左方格可知$\lambda$是双射。最后
$$ \varphi\bigl(\lambda(m \otimes b) \otimes b'\bigr) = (b \otimes b')\varphi(m \otimes 1) = b \otimes b'm = (\operatorname{id} \otimes \lambda)\bigl(\varphi_M((m \otimes b) \otimes b')\bigr) , $$
所以$\lambda$与降维数据相容。
:::

这就是**忠实平坦下降**：$A$上的模与带有下降数据的$B$上的模是同一回事。余循环条件是必要的，$B = A$的情形说明了这一点。那里$\varphi$是$N$的一个自同构，而@eq:flm-cocycle给出$\varphi = \varphi^2$，所以$\varphi = \operatorname{id}$。取$\varphi = -\operatorname{id}$作用在$N = \mathbb{Z}$上，我们得到$M = 0$，而$\lambda$不是同构。

## 概形的下降

若$N$是$B$-代数，且$\varphi$是环同构，则$M$是$N$的子环，且$\lambda$是$B$-代数同构。所以，带有下降数据的$\operatorname{Spec} B$上的仿射概形恰好来自一个$\operatorname{Spec} A$上的仿射概形。同样，拟凝聚层沿每个忠实平坦且拟紧的态射下降。我们陈述这一点而不证明[@grothendieck1971，Exposé VIII，Théorème 1.1]。对一般概形，下降数据未必来自基上的概形；见[@gortzwedhorn2010，第 14 章]。

性质也会下降。如果一个态射在忠实平坦基变换后具有某个好的性质，那么它通常在该基变换之前也有这个性质。关于“同构”和“有限”，见@exr:flm-isomorphism和@exr:flm-finite。

::: check chk:flm-descent
1. 设$x \in L$，其中$L/K$是域扩张，并假设$L \otimes_K L$中$x \otimes 1 = 1 \otimes x$。证明$x \in K$。
2. 映射$\mathbb{Z} \to \mathbb{Q}$是平坦的。对哪些模$M$，$M \to M \otimes \mathbb{Q}$不是单射？@thm:flm-amitsur的证明在哪里失效？
3. 设 $B = A \times A$。什么是 $B$-模？什么是它上的下降数据？
4. 设$\varphi$是$N$上的下降数据，设$\psi : N \to N$是$B \otimes B \to B$下的拉回。证明$\psi = \operatorname{id}$。
:::
