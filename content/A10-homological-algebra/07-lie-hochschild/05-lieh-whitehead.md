---
title: 怀特海德的引理
---

## 中心元使上同调消失

$U(\mathfrak{g})$的中心元素作用在$H^q(\mathfrak{g}, M)$上，既通过$k$作用，也通过$M$作用，而且这两个作用相同。若一个作用为$0$，另一个可逆，则没有剩余。

::: lemma lem:lieh-central (中央元素的运用) {lean="none: the proof is long and is left to a later pass"}
设$c$是$U(\mathfrak{g})$的中心元，且满足$\varepsilon(c) = 0$。设$M$是$\mathfrak{g}$-模，其中$c$的作用是双射。则对所有$q \geq 0$，有$H^q(\mathfrak{g}, M) = 0$。
:::

::: proof
设$P \to k$是自由$U$-模的分解。乘以$c$是$U$-线性映射$P \to P$，因为$c$是中心元。它提升$k$上的映射$\varepsilon(c) = 0$，所以同伦于$0$（@thm:resl-comparison）。因此它在$H^q(\operatorname{Hom}_U(P, M))$上诱导出$0$。但对$f \in \operatorname{Hom}_U(P_q, M)$，有$f(cp) = cf(p)$。因此这个诱导映射也就是由$M$上的双射$m \mapsto cm$得到的映射，所以它是双射。一个$0$的双射，其余核为$0$。
:::

## 代数$\mathfrak{sl}_2$

从本节此处到本节结束，$k$的特征为$0$，$\mathfrak{g} = \mathfrak{sl}_2$，且所有模都是有限维的。*子模*是指$\mathfrak{g}$映到自身子空间。模$V \neq 0$称为*单模*，如果$0$和$V$是它仅有的子模。@eq:lieh-casimir的Casimir元素$c$是中心元，且$\varepsilon(c) = 0$。

::: theorem thm:lieh-casimir (单模上的Casimir元素) {lean="none: the proof is long and is left to a later pass"}
设$V$为有限维的单$\mathfrak{sl}_2$-模。若$V$非平凡，则$c$在$V$上作用为双射。
:::

::: proof
先设$k$是代数闭域。设$v$是$h$的特征向量，满足$hv = \lambda v$。由@eq:lieh-sl2
$$ h(ev) = e(hv) + 2ev = (\lambda + 2)ev . $$ {#eq:lieh-raise}
所以$v, ev, e^2v, \dots$具有不同的特征值$\lambda, \lambda + 2, \lambda + 4, \dots$，只要它们不$0$。由于$\dim V$是有限的，因此某些$e^iv$是$0$。所以存在$w \neq 0$，使得$hw = \mu w$和$ew = 0$。代入$w_j = f^jw$。同样地$hw_j = (\mu - 2j)w_j$，并通过归纳法。
$$ ew_j = j(\mu - j + 1)w_{j-1} , $$ {#eq:lieh-lower}
因为$ew_{j+1} = few_j + hw_j$且$j(\mu - j + 1) + \mu - 2j = (j + 1)(\mu - j)$。设$m \geq 0$是使$w_{m+1} = 0$成立的最小整数。则@eq:lieh-lower给出$0 = (m + 1)(\mu - m)w_m$，所以$\mu = m$。由@eq:lieh-casimir
$$ cw = 2few + hw + \tfrac12h^2w = \tfrac12m(m + 2)w . $$ {#eq:lieh-casimir-value}
所有满足$v' \in V$且$cv' = \tfrac12m(m + 2)v'$的元素构成一个子模，因为$c$是中心元。它包含$w$，所以是$V$。若$m \geq 1$，则$c$是一个不同于$0$的标量。若$m = 0$，则$w$是不变的，因此$V = kw$是平凡的。

现在设$k$为特征为$0$的任意域。映射$c$在$V$上的核是一个子模，因此它是$0$或$V$。假设$c = 0$在$V$上成立。设$K$为$k$的代数闭包。则$c = 0$在$K \otimes_k V$上以及在其每个子模上成立。一个简单子模$W$有一个向量$w$，如上所述，满足$m = 0$由@eq:lieh-casimir-value得出。因此，关于$x \in \{e, f, h\}$的线性方程组$xv = 0$在$K$上存在一个不同于$0$的解，故也在$k$上存在解。于是$V^{\mathfrak{g}} \neq 0$，且$V$是平凡的。
:::

@eq:lieh-casimir-value在$V(m)$中的值属于@fig:lieh-casimir。证明中的公式也表明，若$k$是代数闭域，则$V \cong V(m)$成立。

::: figure fig:lieh-casimir {fig=a10-lieh-casimir width=0.85}
Casimir元素在$V(m)$上的标量$\tfrac12m(m + 2)$。它只有平凡模$V(0)$的标量为$0$，所以只有这个模有上同调。
:::

下一定理中度数$1$和$2$处的两个零是**Whitehead引理**。

::: theorem thm:lieh-whitehead ($\mathfrak{sl}_2$的Whitehead引理) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
设$M$是特征$0$的域上有限维$\mathfrak{sl}_2$-模。则$H^1(\mathfrak{sl}_2, M) = 0$且$H^2(\mathfrak{sl}_2, M) = 0$。若$M$是单模且非平凡，则对所有$q$，$H^q(\mathfrak{sl}_2, M) = 0$。
:::

::: proof
最后一个结论由@lem:lieh-central和@thm:lieh-casimir得出。下面设$M = k$。由@eq:lieh-sl2，每个元素都是括号的和，所以由@prop:lieh-h1得$H^1(\mathfrak{sl}_2, k) = 0$。空间$C^1$的维数为$3$，且$d\colon k \to C^1$为$0$。所以$d\colon C^1 \to C^2$是单射。由于$\dim C^2 = 3$，它是双射，且$H^2(\mathfrak{sl}_2, k) = 0$。

现在对$\dim M$进行归纳。如果$M$不是单模且不是$0$，取一个子模$N$满足$0 \neq N \neq M$。在长正合序列中
$$ H^q(\mathfrak{sl}_2, N) \to H^q(\mathfrak{sl}_2, M) \to H^q(\mathfrak{sl}_2, M/N) $$
外项对$q = 1, 2$为$0$，所以中间项为$0$。
:::

::: remark rem:lieh-h3 (3次)
在证明中，当$M = k$时$d\colon C^2 \to C^3$为$0$，所以$H^3(\mathfrak{sl}_2, k) \cong k$。
:::

::: corollary cor:lieh-reducible (完全可约性) {lean="none: the proof is long and is left to a later pass"}
设$k$的特征为$0$，设$W$是有限维$\mathfrak{sl}_2$-模$V$的子模。则$V = W \oplus W'$，其中$W'$是子模。所以$V$是单模的直和。
:::

::: proof
设$p\colon V \to V/W$为投影。模的序列
$$ 0 \to \operatorname{Hom}_k(V/W, W) \to \operatorname{Hom}_k(V/W, V) \to \operatorname{Hom}_k(V/W, V/W) \to 0 $$
是正合的。不变量是模同态，且$H^1(\mathfrak{sl}_2, \operatorname{Hom}_k(V/W, W)) = 0$。所以$\operatorname{id}_{V/W}$是某个同态$s\colon V/W \to V$的像，满足$ps = 1$。取$W' = s(V/W)$。第二个结论对$\dim V$用归纳法得到。
:::

::: example ex:lieh-char-p (特征 $p$)
设$k$的特征为$p > 2$，取$V(p - 2)$，维数为$p - 1$。这里$\tfrac12m(m + 2) = \tfrac12(p - 2)p = 0$。@alg:lieh-ce的方法对$p = 3, 5, 7$给出$H^1(\mathfrak{sl}_2, V(p - 2)) \neq 0$。所以这些引理和@cor:lieh-reducible需要特征$0$。@exr:lieh-char-p找出一个没有补子模的子模。
:::

::: check chk:lieh-whitehead
1. 用矩阵计算$c$在$V(1)$上的作用。
2. 证明：在特征$0$下，若$\dim M$是有限的，则$H^q(\mathfrak{sl}_2, M) \cong H^q(\mathfrak{sl}_2, k) \otimes M^{\mathfrak{sl}_2}$。
3. @thm:lieh-casimir的证明在哪里用到了特征$0$？
:::
