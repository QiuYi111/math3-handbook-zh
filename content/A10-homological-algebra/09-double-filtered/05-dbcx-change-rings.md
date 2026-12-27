---
title: 换环
---

## 两个环

设$f\colon R \to S$是环同态。每一个$S$-模都是$R$-模。我们比较$\operatorname{Tor}^R$和$\operatorname{Tor}^S$。环$S$在两侧都是$R$-模。因此，对于右$R$-模$A$，群$\operatorname{Tor}_q^R(A, S)$是右$S$-模；对于左$R$-模$B$，群$\operatorname{Ext}_R^q(S, B)$是左$S$-模。对于$q = 0$，这些是$A \otimes_R S$和$\operatorname{Hom}_R(S, B)$，且满足$(sh)(t) = h(ts)$。

::: theorem thm:dbcx-change-rings (换环) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$f\colon R \to S$为环同态。有两个**换环谱序列**。（此处指：环在多项式、群环等情形下的比较）

1. 对于一个右 $R$-模 $A$ 和一个左 $S$-模 $B$，
$$ E^2_{p,q} = \operatorname{Tor}_p^S\big(\operatorname{Tor}_q^R(A, S), B\big) \Rightarrow \operatorname{Tor}_{p+q}^R(A, B) . $$ {#eq:dbcx-change-tor}
2. 对于一个左 $S$-模 $A$ 和一个左 $R$-模 $B$，
$$ E_2^{p,q} = \operatorname{Ext}_S^p\big(A, \operatorname{Ext}_R^q(S, B)\big) \Rightarrow \operatorname{Ext}_R^{p+q}(A, B) . $$ {#eq:dbcx-change-ext}
:::

::: proof
*第1部分。* 设$P \to A$是$R$上的投射分解，$Q \to B$是$S$上的投射分解。令
$$ C_{p,q} = P_q \otimes_R Q_p = (P_q \otimes_R S) \otimes_S Q_p , $$
在水平方向取$1 \otimes d_Q$，在垂直方向取$d_P \otimes 1$。在第$p$列，复形$P \otimes_R S$与平坦的$S$-模$Q_p$作张量积。所以同调是$\operatorname{Tor}_q^R(A, S) \otimes_S Q_p$，沿水平方向的同调是$\operatorname{Tor}_p^S(\operatorname{Tor}_q^R(A, S), B)$。这就是第一个序列的$E^2$。

在第$q$行，复形$Q \to B$在$R$上与平坦的$R$-模$P_q$作张量积。所以当$p = 0$时同调是$P_q \otimes_R B$，当$p > 0$时同调是$0$。第二个序列只有一行，且$H_n(\operatorname{Tot}(C)) \cong H_n(P \otimes_R B) = \operatorname{Tor}_n^R(A, B)$。

*第2部分。* 设$P \to A$是$S$上的投射分解，$B \to I$是$R$上的内射分解。令
$$ C^{p,q} = \operatorname{Hom}_R(P_p, I^q) = \operatorname{Hom}_S\big(P_p, \operatorname{Hom}_R(S, I^q)\big) , $$
其中的映射由$d_P$和$d_I$诱导。函子$\operatorname{Hom}_S(P_p, -)$是正合的，所以第$p$列的上同调是$\operatorname{Hom}_S(P_p, \operatorname{Ext}_R^q(S, B))$。这给出@eq:dbcx-change-ext中的$E_2$。函子$\operatorname{Hom}_R(-, I^q)$是正合的，所以第$q$行只在$p = 0$处有上同调$\operatorname{Hom}_R(A, I^q)$。所以极限是$H^n(\operatorname{Hom}_R(A, I)) = \operatorname{Ext}_R^n(A, B)$。
:::

如果$S$作为左$R$-模是平坦的，则仅剩下行$q = 0$，且$\operatorname{Tor}_n^R(A, B) \cong \operatorname{Tor}_n^S(A \otimes_R S, B)$。这涵盖了局部化、多项式环以及子群的群环。如果$S$作为左$R$-模是投射的，则$\operatorname{Ext}_R^n(A, B) \cong \operatorname{Ext}_S^n(A, \operatorname{Hom}_R(S, B))$。

## 一个元素的商环

设$x \in R$是中心元，且不是零因子，且$S = R/xR$。由分解$0 \to R \xrightarrow{x} R \to S \to 0$，
$$ \operatorname{Tor}_0^R(A, S) = A/Ax, \qquad \operatorname{Tor}_1^R(A, S) = \{a \in A : ax = 0\} , $$
且当$q \geq 2$时$\operatorname{Tor}_q^R(A, S) = 0$。若$A$是$S$-模，则这两个群都是$A$。

::: corollary cor:dbcx-quotient (两行) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设$x$是$R$的中心元，且不是零因子，且$S = R/xR$。对$S$-模$A$和$B$，有长正合序列
$$ \cdots \to \operatorname{Tor}_{n-1}^S(A, B) \to \operatorname{Tor}_n^R(A, B) \to \operatorname{Tor}_n^S(A, B) \xrightarrow{d^2} \operatorname{Tor}_{n-2}^S(A, B) \to \operatorname{Tor}_{n-1}^R(A, B) \to \cdots , $$ {#eq:dbcx-quotient-tor}
$$ \cdots \to \operatorname{Ext}_S^n(A, B) \to \operatorname{Ext}_R^n(A, B) \to \operatorname{Ext}_S^{n-1}(A, B) \xrightarrow{d_2} \operatorname{Ext}_S^{n+1}(A, B) \to \operatorname{Ext}_R^{n+1}(A, B) \to \cdots . $$ {#eq:dbcx-quotient-ext}
:::

::: proof
在@eq:dbcx-change-tor中，只有第$q = 0$行和第$q = 1$行非零，且这两行都是$\operatorname{Tor}_p^S(A, B)$。第$(n, 0)$处的每个类都有$d^2$，通往$(n - 2, 1)$，没有其他微分。所以$H_n = \operatorname{Tor}_n^R(A, B)$有子模$\operatorname{coker}(d^2\colon E^2_{n+1,0} \to E^2_{n-1,1})$，其商为$\ker(d^2\colon E^2_{n,0} \to E^2_{n-2,1})$。用同调的记号，这就是@prop:spsq-two-rows，它给出@eq:dbcx-quotient-tor。对$\operatorname{Ext}$，同样的$S$的分解给出$\operatorname{Ext}_R^0(S, B) = B$和$\operatorname{Ext}_R^1(S, B) = B/xB = B$。微分$d_2$从$(n - 1, 1)$到$(n + 1, 0)$。
:::

若对所有$n > m$都有$\operatorname{Tor}_n^R(A, B) = 0$，则$d^2$在$n > m + 1$时是同构。所以群$\operatorname{Tor}_n^S(A, B)$在高次数处按周期$2$重复；即使$S$的全局维数无限，也成立。

::: example ex:dbcx-dual-numbers (对偶数上的域（对偶数环上的域）)
设$R = k[x]$、$f = x^2$和$S = k[x]/(x^2)$，其中$x$的次数为$1$。设$A = B = k$。所有分解都可以分级，于是所有映射都保持内部次数。$0 \to R(-2) \xrightarrow{f} R \to S \to 0$中的第一个映射表明$\operatorname{Tor}_1^R(k, S)$在内部次数$2$处是$k$。所以这一页的第$1$行是第$0$行，其内部次数提高了$2$。

群$\operatorname{Tor}_0^R(k, k)$和$\operatorname{Tor}_1^R(k, k)$在内部次数$0$和$1$处是$k$，其余都是$0$。@eq:dbcx-quotient-tor的末尾是
$$ 0 \to \operatorname{Tor}_2^S(k, k) \xrightarrow{d^2} \operatorname{Tor}_0^S(k, k) \to \operatorname{Tor}_1^R(k, k) \to \operatorname{Tor}_1^S(k, k) \to 0 . $$
第二项在内部次数$2$，第三项在内部次数$1$，所以它们之间的映射是$0$。因此$\operatorname{Tor}_1^S(k, k)$在内部次数$1$上是$k$，而$\operatorname{Tor}_2^S(k, k)$在内部次数$2$上是$k$。对于$n \geq 3$，映射$d^2\colon \operatorname{Tor}_n^S \to \operatorname{Tor}_{n-2}^S$是把内部次数降低$2$的同构。所以$\operatorname{Tor}_n^S(k, k) = k$在内部次数$n$上成立，对所有$n \geq 0$（@fig:dbcx-two-rows）。
:::

::: figure fig:dbcx-two-rows {fig=a10-dbcx-two-rows width=0.95}
$E^2$页用于$k[x] \to k[x]/(x^2)$和$A = B = k$。某位上的数字是该类的内度。所有$d^2$都是同构。位于$(0, 0)$和$(1, 0)$的类保持不变，且它们在$k[x]$上是$\operatorname{Tor}_0$和$\operatorname{Tor}_1$。
:::

::: check chk:dbcx-change-rings
1. 写出$R \to R[t]$的@eq:dbcx-change-tor。它说明了什么？
2. 在@ex:dbcx-dual-numbers中，令$f = x^m$满足$m \geq 2$。$\operatorname{Tor}_2^S(k, k)$与$\operatorname{Tor}_3^S(k, k)$在哪些内部角度？
3. 写出@eq:dbcx-change-ext的五项序列。
:::
