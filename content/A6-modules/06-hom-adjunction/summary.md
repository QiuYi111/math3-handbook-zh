---
title: 本章小结
---

- $\operatorname{Hom}_R(M, N)$是阿贝尔群；当$R$可交换时，它是模。$\operatorname{Hom}_R(R/I, N) \cong N[I]$；在为主理想整环时，对非零的$a$和$b$，有$\operatorname{Hom}(R/(a), R/(b)) \cong R/(\gcd(a, b))$（@prop:hadj-cyclic-hom）。从直和出发的映射与到直积的映射都是映射族；有限直和之间的映射是矩阵（@prop:hadj-sums-products）。因此，对有限阿贝尔群，$\operatorname{Hom}(A, B)$的阶是若干最大公因数的乘积（@alg:hadj-hom-groups）。
- $\operatorname{Hom}_R(M, -)$和$\operatorname{Hom}_R(-, N)$是左精确但不精确（@thm:hadj-left-exact）。$P$是投射的当且仅当$\operatorname{Hom}_R(P, -)$是精确的（@thm:hadj-projective）。
- 对偶模$M^* = \operatorname{Hom}_R(M, R)$会遗失挠性：$(\mathbb{Z}/n)^* = 0$和$\mathbb{Q}^* = 0$。映射$M \to M^{**}$是自然的，当$M$有限生成且投射时为同构（@prop:hadj-double-dual）。对于这样的$M$，有$M^* \otimes N \cong \operatorname{Hom}(M, N)$（@thm:hadj-dual-tensor）。
- 张量–Hom 伴随性：对$M$上的$(S, R)$-双模，有$\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$。该同构由$f \mapsto (n \mapsto f(- \otimes n))$给出，并且与映射相容（@thm:hadj-adjunction）。
- 对于$R \to S$，每一个$R$-线性映射$M \to N$到一个$S$-模恰好可以唯一地延拓为一个$S$-线性映射$S \otimes_R M \to N$（@thm:hadj-scalars）。对于群而言，这即是诱导模$k[G] \otimes_{k[H]} V$的弗罗贝尼乌斯互易性，其维数为$[G : H] \dim V$（@def:hadj-induced-module，@prop:hadj-frobenius-reciprocity）。
- 具有$X$和$XA = BX$的矩阵构成一个在不变因子（@thm:hadj-commuting-dimension）上的维数为$\sum_{i, j} \deg \gcd(d_i, e_j)$的空间。矩阵$A$的交换子空间的维数至少为$n$，当且仅当$A$有一个不变因子（@exr:hadj-frobenius1910）时取等，而当最小多项式互素时，$XA - BX = C$始终有且仅有一个解。
- 仅凭伴随性，就能证明张量积是右正合的，并保持直和（@prop:hadj-left-adjoint）。
