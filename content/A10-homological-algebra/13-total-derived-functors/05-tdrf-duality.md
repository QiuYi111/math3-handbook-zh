---
title: 对偶与基变换
---

## 完美复流形的对偶

对于一个左 $R$-模的复$X$，令
$$ X^\vee = \mathbf{R}\operatorname{Hom}_R(X, R) . $$ {#eq:tdrf-dual}
这是一个右$R$-模的复流形，带有$(\xi r)(x) = \xi(x)r$。同样，一个右模复流形也有其左模的对偶。对于有限生成的投射模，$P^\vee$是度数为$0$的对偶模。有限维线性代数的规则可推广到完美复流形（@def:dcat-perfect）。

::: theorem thm:tdrf-perfect-dual (完美复流形的对偶) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
设$P$是左$R$-模的典范复流形。

1. $P^\vee$是一个右$R$-模的典范复流形，且在$\mathsf{D}(R)$中存在一个自然同构$P \to P^{\vee\vee}$。
2. 对于$X$在$\mathsf{D}(R)$中的每一个元素，存在一个自然同构
$$ P^\vee \otimes^{\mathbf{L}}_R X \cong \mathbf{R}\operatorname{Hom}_R(P, X) . $$ {#eq:tdrf-evaluation}
:::

::: proof
我们可以将$P$视为一个有界复形，由有限生成的投射模构成。那么$P^\vee = \operatorname{Hom}^\bullet_R(P, R)$中，度数为$n$的项是$\operatorname{Hom}_R(P^{-n}, R)$。这些是有限生成的右投射模，因为$R$映射到$R$，且直和映射到直和。此外，$P$和$P^\vee$都是K-投射的。

第2部分。在$\xi$中代入$P^\vee$，在$x$中代入$X$。
$$ \vartheta(\xi \otimes x)(p) = (-1)^{|x||p|}\xi(p)x . $$ {#eq:tdrf-evaluation-sign}
这是一个态射$P^\vee \otimes_R X \to \operatorname{Hom}^\bullet_R(P, X)$。为了验证它，令$|\xi| = m$和$|x| = j$。在$\vartheta(d(\xi \otimes x))$中，项$\xi(p)\,dx$的符号是$(-1)^m(-1)^{(j+1)m} = (-1)^{jm}$，因为在$|p| = -m$处。这是$d(\vartheta(\xi \otimes x)(p))$中的符号。项$\xi(dp)x$在$\vartheta(d\xi \otimes x)$中的符号是$-(-1)^m(-1)^{j(m+1)}$。在$-(-1)^{m+j}\vartheta(\xi \otimes x)(dp)$中，它的符号是$-(-1)^{m+j}(-1)^{jm}$，两者相同。

每个次数$\vartheta$都是有限直和的映射$\operatorname{Hom}_R(P^i, R) \otimes_R X^j \to \operatorname{Hom}_R(P^i, X^j)$。这样的映射在$P^i = R$时是双射，因此在有限和及其直和项中也是双射。所以$\vartheta$是复形的同构。

*第一部分*。映射$\operatorname{ev}(p)(\xi) = (-1)^{|p||\xi|}\xi(p)$是态射$P \to P^{\vee\vee}$，由相同的计数可得。在每一维上，它（在符号上）是从一个有限生成的投射模到其二重对偶的映射。当$R$成立时，它是同构的，因此对所有这些模都是同构的。
:::

::: example ex:tdrf-dual-cyclic (有限循环群的对偶群)
设$R = \mathbb{Z}$和$P = (\mathbb{Z} \xrightarrow{n} \mathbb{Z})$在度数$-1$和$0$处，构成$\mathbb{Z}/n$的分解。则$P^\vee$在度数$0$和$1$处为$\mathbb{Z} \xrightarrow{-n} \mathbb{Z}$，所以
$$ \mathbf{R}\operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z}) \cong \mathbb{Z}/n[-1] . $$ {#eq:tdrf-dual-cyclic}
对偶模 $\operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z})$ 是 $0$ 且忽略了群结构。对偶复形不会忽略这一结构，而二重对偶又是 $\mathbb{Z}/n$（@fig:tdrf-dual）。
:::

::: figure fig:tdrf-dual {fig=a10-tdrf-dual width=0.9}
对偶性在度 $0$ 处如同一面镜子。复流形 $P$ 的 $\mathbb{Z}/n$ 位于度 $-1$ 和 $0$。其镜像的上同调在度 $1$ 处为 $\mathbb{Z}/n$，第二次反射得到一个与 $P$ 同构的复流形。
:::

@exr:tdrf-duality-groups处理所有上同调群为有限生成的复流形。

## 换环

设$\varphi\colon R \to S$为环同态。一个$S$-模的复形是通过$\varphi$成为$R$-模的复形，且此限制$\mathsf{D}(S) \to \mathsf{D}(R)$是精确的。另一方面我们有$S \otimes^{\mathbf{L}}_R -$。

::: proposition prop:tdrf-base-change (投影公式与基变换) {lean="none: the statement uses the derived tensor product of complexes of modules, which Mathlib does not have"}
1. $S \otimes^{\mathbf{L}}_R -\colon \mathsf{D}(R) \to \mathsf{D}(S)$是限制的左伴随，且将完美复流形映射到完美复流形。
2. **导出范畴中的投影公式**成立：对于 $M$ 在 $\mathsf{D}(S^{\mathrm{op}})$ 中且 $A$ 在 $\mathsf{D}(R)$ 中
$$ M \otimes^{\mathbf{L}}_S (S \otimes^{\mathbf{L}}_R A) \cong M \otimes^{\mathbf{L}}_R A . $$ {#eq:tdrf-projection}
3. 设$R$是可交换的，设$R'$和$S$是可交换的$R$-代数，且设$S' = R' \otimes_R S$。若对所有$i > 0$有$\operatorname{Tor}_i^R(R', S) = 0$，则对所有$N$∈$\mathsf{D}(S)$成立。
$$ R' \otimes^{\mathbf{L}}_R N \cong S' \otimes^{\mathbf{L}}_S N \quad \text{in } \mathsf{D}(R') . $$ {#eq:tdrf-base-change}
:::

@exr:tdrf-base-change要求证明。第一部分是@thm:tdrf-adjunction关于双模$M = S$的。第9章的谱序列@eq:dbcx-change-tor是我们仅知道$S \otimes^{\mathbf{L}}_R A$的上同调时所剩下的@eq:tdrf-projection。

::: example ex:tdrf-base-change (关于 Tor 的条件)
设 $R = \mathbb{Z}$ 和 $R' = S = N = \mathbb{Z}/2$，所以 $S' = \mathbb{Z}/2$。则 $S' \otimes^{\mathbf{L}}_S N = \mathbb{Z}/2$，因为 $S$ 是一个域。但 $R' \otimes^{\mathbf{L}}_R N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2[1]$。此处 $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/2, \mathbb{Z}/2) \neq 0$，且 @eq:tdrf-base-change 不成立。
:::

::: check chk:tdrf-duality
1. 求完美复流形$P$的$(P[1])^\vee$。
2. 设$P$为完备的。证明$\mathbf{R}\operatorname{Hom}_R(P, -)$将复合物的直和映射到各值的直和。
3. 设 $R = \mathbb{Z}/4$。证明 $\mathbb{Z}/2$ 在 $\mathsf{D}(R)$ 中与其二共轭同构。它是一个完美复流形吗？
:::
