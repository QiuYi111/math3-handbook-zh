---
title: 伴随关系给出的内容
---

## 用上同调检验精确性

第五章通过生成元和关系，证明了张量积是右正合的，并且保持直和。本节再次从@thm:hadj-adjunction证明这两点。该证明只用到伴随关系、@thm:hadj-left-exact和@prop:hadj-sums-products，因此适用于任何具有相同性质的构造。第一步用映入所有模的映射来检验正合性和同构。

::: proposition prop:hadj-left-adjoint (伴随关系给出的内容)
设$R$和$S$为环，$M$为$(S, R)$-双模。

1. 左$S$-模序列$A \xrightarrow{f} B \xrightarrow{g} C \to 0$称为正合的，如果对每个左$S$-模$P$，序列$0 \to \operatorname{Hom}(C, P) \xrightarrow{g^*} \operatorname{Hom}(B, P) \xrightarrow{f^*} \operatorname{Hom}(A, P)$都正合。
2. 左$S$-模同态$u: X \to Y$是同构，当且仅当对每个左$S$-模$P$，$u^*: \operatorname{Hom}(Y, P) \to \operatorname{Hom}(X, P)$都是单射且满射。
3. 对于每个左 $R$-模的精确序列 $N' \to N \to N'' \to 0$，序列 $M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$ 也是精确的。
4. 对于每个左 $R$-模族 $(N_i)_{i \in I}$，具有分量 $1 \otimes \iota_i$ 的映射 $u: \bigoplus_i (M \otimes_R N_i) \to M \otimes_R \bigoplus_i N_i$ 是一个同构。
:::

::: proof
1. 取$P = C/g(B)$，令$\pi: C \to P$为商映射。则$g^*(\pi) = \pi g = 0$，所以$\pi = 0$，且$g$是满射。取$P = C$。则$gf = f^*(g^*(1_C)) = 0$。取$P = B/f(A)$，令$\pi: B \to P$为商映射。则$f^*(\pi) = \pi f = 0$，所以$\pi = g^*(h) = hg$对某个$h: C \to P$成立。若$g(b) = 0$，则$\pi(b) = h(g(b)) = 0$，故$b \in f(A)$。

2. 取$P = X$。存在$v: Y \to X$，使得$u^*(v) = vu = 1_X$。则$u^*(uv) = uvu = u = u^*(1_Y)$。由于$u^*$对$P = Y$是单射，故$uv = 1_Y$。

3. 设两个映射为$a: N' \to N$和$b: N \to N''$，设$P$是左$S$-模，并令$H = \operatorname{Hom}_S(M, P)$。由@thm:hadj-left-exact，序列$0 \to \operatorname{Hom}_R(N'', H) \to \operatorname{Hom}_R(N, H) \to \operatorname{Hom}_R(N', H)$正合。由$\Phi$给出的同构@thm:hadj-adjunction
$$ 0 \to \operatorname{Hom}_S(M \otimes N'', P) \xrightarrow{(1 \otimes b)^*} \operatorname{Hom}_S(M \otimes N, P) \xrightarrow{(1 \otimes a)^*} \operatorname{Hom}_S(M \otimes N', P) $$
将其映到该序列上。根据该定理的第3部分并令$v = 1_P$，这些同构把$(1 \otimes b)^*$变为$b^*$，把$(1 \otimes a)^*$变为$a^*$。所以这个序列对每个$P$也正合。第1部分给出结论。

4. 设$P$是左$S$-模且$H = \operatorname{Hom}_S(M, P)$。存在双射
$$ \operatorname{Hom}_S\bigl(M \otimes \textstyle\bigoplus_i N_i, P\bigr) \cong \operatorname{Hom}_R\bigl(\textstyle\bigoplus_i N_i, H\bigr) \cong \prod_i \operatorname{Hom}_R(N_i, H) \cong \prod_i \operatorname{Hom}_S(M \otimes N_i, P) \cong \operatorname{Hom}_S\bigl(\textstyle\bigoplus_i (M \otimes N_i), P\bigr) , $$
由@thm:hadj-adjunction和@prop:hadj-sums-products。追踪$f$在这些双射下的像。根据@thm:hadj-adjunction的第3部分，它先变为$(\Phi(f)\iota_i)_i = (\Phi(f(1 \otimes \iota_i)))_i$，再变为$(f(1 \otimes \iota_i))_i$，最后变为$fu$。因此复合映射是$u^*$，第2部分给出结论。
:::

::: lean prop:hadj-left-adjoint
:::

第3和第4部分分别是@thm:tnsm-right-exact和@prop:tnsm-direct-sums的后半部分。前半部分可按同样方式由右模的伴随关系（@exr:hadj-right-adjunction）推出。证明从未用到$M \otimes_R N$的具体构造。因此同样的结论对标量扩张和诱导模也成立：$S \otimes_R -$和$\operatorname{Ind}_H^G$保持上核与直和。

## 另一侧

伴随关系没有给出更多结论。张量运算未必保持单射：$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$与$\mathbb{Z}/2$张量后变为$0$（@sec:tnsm-right-exact）。在伴随关系的另一侧，$\operatorname{Hom}_S(M, -)$保持核（@thm:hadj-left-exact）与积（@prop:hadj-sums-products），但不保持上核，也不保持无限直和（@sec:hadj-hom）。

::: check chk:hadj-functors
1. 设$\varphi: R \to S$是一个环同态。证明$S \otimes_R \bigl(\bigoplus_i N_i\bigr) \cong \bigoplus_i (S \otimes_R N_i)$。
2. 在@prop:hadj-left-adjoint的第二部分中，为什么仅使用$P = X$和$P = Y$就足够了？
3. 使用@prop:hadj-left-adjoint的第3部分，结合$R = S = \mathbb{Z}$和$M = \mathbb{Z}/4$，从精确序列$\mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$中求出$\mathbb{Z}/4 \otimes \mathbb{Z}/6$。
:::
