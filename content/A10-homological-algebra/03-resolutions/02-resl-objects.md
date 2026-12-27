---
title: 投射对象与单射对象
---

## 定义

投射模与内射模的定义只用箭头表述（@def:proj-projective，@def:injf-injective），因此我们可以照搬这两个定义。

::: definition def:resl-projective-injective (投射对象与单射对象)
设$\mathcal{A}$为一个阿贝尔范畴。对象$P$是**投射对象**，是指对每个满射$g\colon B \to C$和每个$x\colon P \to C$，都存在一个$y\colon P \to B$，使$gy = x$成立。对象$I$是**内射对象**，是指对每个单射$f\colon A \to B$和每个$x\colon A \to I$，都存在一个$y\colon B \to I$，使$yf = x$成立。
:::

::: lean def:resl-projective-injective
:::

$\mathcal{A}$中的内射对象，就是阿贝尔范畴$\mathcal{A}^{\mathrm{op}}$中的投射对象。因此，每一条关于投射对象的命题都有一个对偶命题。对象$P$是投射对象，当且仅当左正合函子$\operatorname{Hom}(P, -)$正合；$I$是内射对象，当且仅当$\operatorname{Hom}(-, I)$把短正合列映成短正合列（@thm:abc-hom-left-exact）。投射对象的直和仍投射；一个投射对象的直和项也投射。内射对象的积仍内射（@exr:resl-product）。从内射对象出发的单态射$I \to B$会分裂，因为$1_I$可延拓到$B$；到一个投射对象上的满态射也会分裂。

::: definition def:resl-enough (足够多的投射对象，足够多的内射对象)
范畴$\mathcal{A}$有**足够多的投射对象**，是指每个对象$A$都存在来自某个投射对象的满射$P \to A$。它有**足够多的内射对象**，是指每个对象$A$都存在到某个内射对象的单射$A \to I$。
:::

::: lean def:resl-enough
:::

环上的模两者兼有：每个模都是某个自由模的商，而且都能嵌入某个内射模中（@thm:injf-enough-injectives）。在有限阿贝尔群范畴中，只有$0$是投射对象（@exr:resl-finite-groups）；由对偶性$\operatorname{Hom}(-, \mathbb{Q}/\mathbb{Z})$，也只有$0$是内射对象。@sec:resl-enough-injectives找到了一个内射对象足够多、投射对象却太少了的范畴。

## 分解

::: definition def:resl-resolution (阿贝尔范畴中的分解)
设$M$是$\mathcal{A}$的一个对象，把它看作在次数$0$处为$M$的复形。

1. $M$的一个*投射分解*是由投射对象构成的复形$P$，满足当$i > 0$时必有$P^i = 0$，并有一个拟同构$\varepsilon\colon P \to M$。
2. $M$的一个**内射分解**是由内射对象构成的复形$I$，满足当$i < 0$时必有$I^i = 0$，并有一个拟同构$\eta\colon M \to I$。

一个分解的*长度*至多为$n$，是指当$i > n$时，它的项$P^{-i}$或$I^i$都等于$0$。
:::

::: lean def:resl-resolution
:::

我们像A6那样，用$P_n = P^{-n}$表示投射分解的项，用$d_n\colon P_n \to P_{n-1}$表示其映射。态射$\varepsilon$是拟同构，当且仅当序列
$$ \cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} M \to 0 $$ {#eq:resl-projective-row}
是正合的。同样地，内射分解对应的序列$0 \to M \to I^0 \to I^1 \to \cdots$也是正合的。对模而言，这就是A6中的@def:proj-resolution。

如果$\mathcal{A}$有足够多的投射模，那么每一个$M$都有一个投射解析。选择一个满射$\varepsilon\colon P_0 \to M$，再选择一个满射$P_1 \to \ker \varepsilon$，然后是满射$P_2 \to \ker d_1$，依此类推。每个$P_{n+1} \to P_n$的像都是$\ker d_n$，因此这一行是精确的。如果$\mathcal{A}$有足够多的单射模，那么每一个$M$都有一个单射解析，通过对偶步骤：$I^0 \supseteq M$，然后是$I^1 \supseteq I^0/M$，依此类推。

::: example ex:resl-z-injective (整数)
群$\mathbb{Q}$是可除的，所以是内射对象（@thm:injf-pid-divisible），并且$\mathbb{Z} \subseteq \mathbb{Q}$。商群$\mathbb{Q}/\mathbb{Z}$也是可除的，所以它本身就是内射对象。因此，$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$是$\mathbb{Z}$的一个长度为$1$的内射分解。同样地，$0 \to \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z} \xrightarrow{n} \mathbb{Q}/\mathbb{Z} \to 0$是$\mathbb{Z}/n$的一个内射分解，适用于$n \geq 1$，其中$1 \mapsto 1/n$。
:::

## 伴随函子

在A6中，首先出现的单射模是$\operatorname{Hom}_{\mathbb{Z}}(R, D)$，其中$D$可除。函子$\operatorname{Hom}_{\mathbb{Z}}(R, -)$是正合函子“遗忘$R$的作用”的右伴随。这就是一般原因。

::: proposition prop:resl-adjoint (正合函子的伴随)
设$F\colon \mathcal{A} \to \mathcal{B}$和$G\colon \mathcal{B} \to \mathcal{A}$是阿贝尔范畴之间的加法函子，其中$F$是$G$的左伴随。

1. 若$F$是正合的，则$G$把内射对象映为内射对象。
2. 若$G$是精确的，则$F$将投射对象映射为投射对象。
:::

::: proof
设$F$正合，设$J$是$\mathcal{B}$中的内射对象，设$f\colon A \to A'$是单态射，且$x\colon A \to G(J)$。由伴随关系，$x$对应一个态射$x'\colon F(A) \to J$。态射$F(f)$是单态射，所以存在某个$y'\colon F(A') \to J$使$x' = y'F(f)$成立。设$y\colon A' \to G(J)$对应$y'$。伴随关系在$A$中自然，所以$yf$对应$y'F(f) = x'$。因此$yf = x$。第二部分是对偶命题。
:::

::: lean prop:resl-adjoint
:::

::: example ex:resl-adjoints (三种用途)
1. 设$R \to S$是一个环映射。从$S$-模限制到$R$-模是正合的，它有左伴随$S \otimes_R -$和右伴随$\operatorname{Hom}_R(S, -)$（@thm:hadj-scalars，@thm:hadj-adjunction）。所以$S \otimes_R -$保持投射模，$\operatorname{Hom}_R(S, -)$保持内射模。
2. 如果$S$作为右$R$-模是平坦的，那么$S \otimes_R -$是正合的。因此，内射的$S$-模也是$R$上的内射模。
3. 设$x$是空间$X$中的一个点。点$x$处的茎是从阿贝尔群层到阿贝尔群的正合函子（@thm:shv-abelian）。它的右伴随是摩天楼函子$x_\ast$（@sec:resl-enough-injectives）。所以对每个可除群$D$，$x_\ast D$都是内射层。
:::

必须精确。沿$\mathbb{Z} \to \mathbb{Z}/2$的限制是$- \otimes \mathbb{Z}/2$的右伴随函子，而该函子不精确，并将注入的$\mathbb{Z}/2$-模$\mathbb{Z}/2$映射到一个不可分群。

::: check chk:resl-objects
1. $0$在每一个阿贝尔范畴中是否既是投射的又是单射的？
2. 域上的每个向量空间既投射又内射。一个向量空间的最短投射分解是什么？
3. 设$f\colon P \to M$是满射，且$P$是投射的，设$M$是投射的。为何$\ker f$是投射的？
:::
