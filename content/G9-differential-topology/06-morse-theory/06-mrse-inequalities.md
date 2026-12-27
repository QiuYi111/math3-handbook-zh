---
title: 计数
---

每个临界点对应一个胞腔，而线性代数把复形的胞腔与它的同调联系起来。其结果是一串不等式，比较临界点的个数$c_\lambda$与贝蒂数。

## 这些不等式

固定一个域$F$。本节中$b_k = \dim_F H_k(M; F)$是$M$在域$F$上的第$k$个贝蒂数，这里的同调取@sec:coh-coefficients中的。当$F = \mathbb{Q}$时，它就是通常的贝蒂数。

::: theorem thm:mrse-inequalities (莫尔斯不等式) {lean="none: Mathlib has no Morse functions"}
设$M$和$f$如@thm:mrse-cw所述，例如是闭流形$M$上的一个莫尔斯函数，并设$c_k$是它的指标为$k$的临界点的个数。那么对每个域$F$和每个$k \geq 0$，
$$ c_k \geq b_k , $$ {#eq:mrse-weak}
$$ c_k - c_{k-1} + c_{k-2} - \dots \pm c_0 \ \geq \ b_k - b_{k-1} + b_{k-2} - \dots \pm b_0 , $$ {#eq:mrse-strong}
$$ \chi(M) = \sum_\lambda (-1)^\lambda c_\lambda . $$ {#eq:mrse-euler}
此外，存在整数$r_k \geq 0$满足
$$ \sum_k c_k t^k - \sum_k b_k t^k = (1 + t) \sum_k r_k t^k . $$ {#eq:mrse-polynomial}
:::

这些都是**莫尔斯不等式**，弱形式的不等式 @eq:mrse-weak 和强形式的不等式 @eq:mrse-strong。

::: proof
设$K$为@thm:mrse-cw中的有限CW复形，设$C_k$是它以$F$为系数的胞腔链群。于是$\dim C_k = c_k$，并且由@thm:cell-cellular-singular和@thm:coh-uct-homology可知，复形$C$的同调是$H_k(K; F) \cong H_k(M; F)$。设$r_k$是$\partial_{k+1} \colon C_{k+1} \to C_k$的秩，其中$r_{-1} = 0$。$\partial_k$的核的维数是$c_k - r_{k-1}$，所以
$$ b_k = c_k - r_{k-1} - r_k . $$
这就得到@eq:mrse-weak。两边乘以$t^k$，再把这些等式全部相加，就得到@eq:mrse-polynomial。在$c_i - b_i = r_i + r_{i-1}$对$i \leq k$的交错和中，除$r_k$之外所有项都抵消，因此@eq:mrse-strong两边的差是$r_k \geq 0$。当$t = -1$时，@eq:mrse-polynomial说明$\sum (-1)^k c_k = \sum (-1)^k b_k$。左边是由$K$的胞腔计算出的欧拉示性数，根据@thm:cell-euler-invariance它等于$\chi(M)$。
:::

对于闭流形，@eq:mrse-euler也可由第4章推出。设$\xi$为梯度型向量场。它在每个临界点处为零，且在该点处为$(-\mathbf{x}, \mathbf{y})$，行列式为$(-1)^\lambda$。根据@lem:oint-index-diffeo，这就是该零点的指标，而@thm:oint-poincare-hopf把这些指标加起来得到$\chi(M)$。

强不等式与关于$\chi$的公式合在一起，比弱不等式给出的信息更多。在$S^3$上的莫尔斯函数能否具有数值$2, 0, 0, 2$？弱不等式成立，交错和也是$\chi(S^3) = 0$。但对$k = 1$，强不等式要求$0 - 2 \geq 0 - 1$，而这并不成立。原因可以看出来：连通流形上的两个极小值点需要一个指标为$1$的临界点来连接它们各自所在的谷。

::: example ex:mrse-dent (一个有凹痕的球体)
$S^2$上的一个莫尔斯函数，若有一个极小值、两个极大值和一个鞍点，则它的数值为$1, 1, 2$。与贝蒂数之差是$(1 + t + 2t^2) - (1 + t^2) = (1 + t)\, t$。因此$r_1 = 1$：其中一个极大值点的胞腔边界碰到了鞍点的胞腔，这两个胞腔不必同时保留。第7章将说明如何去掉这样一对胞腔。
:::

这些不等式可以正反两个方向使用。临界点少的函数给出同调的上界。已知的同调则给出所有莫尔斯函数临界点个数的下界：对每个域，至少有$\sum_k b_k$个临界点。环面上至少有四个。

## 完美函数

::: definition def:mrse-perfect (完美莫尔斯函数) {lean="none: Mathlib has no Morse functions"}
如同@thm:mrse-cw所示的莫尔斯函数，若在域$F$上满足$c_k = \dim_F H_k(M; F)$对所有$k$成立，则称为**完美莫尔斯函数**。
:::

由上面的证明可知，这意味着系数取自$F$时，所有边界映射都是$0$。有一种情形不需要计算。

::: corollary cor:mrse-lacunary (间隙原理) {lean="none: Mathlib has no Morse functions"}
设$M$和$f$如@thm:mrse-cw所述，并假设没有两个临界点的指标恰好相差$1$。则对每个$k$，$H_k(M; \mathbb{Z})$的秩为$c_k$，并且$f$在每个域上都是完美的。
:::

::: proof
在$K$的胞腔链复形中，系数取在$\mathbb{Z}$上或在$F$上时，每个映射$\partial_k$的源是$0$或目标是$0$。因此所有映射都是$0$，同调就是该复形本身。
:::

例如，所有指标都可以是偶数，就像下一节的射影空间那样。环面在每个域上都有完美函数，其数值为$1, 2, 1$，但在那里，推论什么也没有说明。

并非每个闭流形都有完美函数。在有理同调群为$S^3$的$3$维流形上，若一个函数在$\mathbb{Q}$上是完美的，则它有两个临界点，由@thm:mrse-reeb可知，该流形将同胚于$S^3$。流形$\mathbb{R}P^3$具有这种有理同调群，因为当$0 \leq k \leq 3$时，$H_k(\mathbb{R}P^3)$为$\mathbb{Z}$、$\mathbb{Z}/2$、$0$、$\mathbb{Z}$。但它的基本群不是平凡的。

## 计数流线

数值$r_k$取决于边界映射，而@thm:mrse-cw并没有说明它们是什么。这些数值可以从流中求出。我们只陈述这一结果，不给证明。

设$M$是闭的，把下降盘和上升盘沿流尽可能远地延伸。如果每个延伸后的下降盘都与每个延伸后的上升盘横截，就称这样的类梯度场为*莫尔斯-斯梅尔场*。任意类梯度场作微小改动，都能得到这样的场。如果$p$的指标比$q$的指标大一，那么从$q$到$p$的流线只有有限多条。设$n(p, q) \in \mathbb{Z}/2$是这些流线的条数模$2$。设$C_k$是以指标为$k$的临界点全体为基的$\mathbb{Z}/2$上的向量空间。则
$$ \partial p = \sum_{q} n(p, q) \, q , \qquad p \text{ of index } k, \ q \text{ of index } k - 1 , $$ {#eq:mrse-flow-complex}
定义一个链复形，其同调是$H_k(M; \mathbb{Z}/2)$[@nicolaescu2011]。给下降盘定向后，每条流线得到一个符号，带符号的计数给出$H_k(M; \mathbb{Z})$。

第7.5节证明了这一结果的一种形式。那里把圆盘加厚，流线的条数变成两个球面在一个水平面上的相交数。

::: check chk:mrse-inequalities
1. 闭$4$维流形上的莫尔斯函数具有数值$1, 0, 3, 0, 1$。求所有$k$对应的$H_k(M; \mathbb{Z})$，并求$\chi(M)$。
2. 环面上的莫尔斯函数能恰好有三个临界点吗？能恰好有五个吗？
3. 一个$n$维闭连通流形，若$n \geq 2$，则它具有一个有两个极小值点的莫尔斯函数。指标为$1$的临界点最少有多少个？
4. 一个闭流形上的莫尔斯函数没有索引为$k$的临界点。这说明了什么关于$H_k(M; F)$的情况？
:::
