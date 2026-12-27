---
title: 阿贝尔群表
---

## 三类模

@fig:injf-dual-triangles 将本章和第三章的三个性质并列展示。投射模可以沿满射提升映射，单射模可以沿单射延拓映射，平坦模在张量后保持单射仍为单射。对每种模，三个函子 $\operatorname{Hom}_R(P, -)$、$\operatorname{Hom}_R(-, E)$、$- \otimes_R N$ 中有一个变成正合的。

::: figure fig:injf-dual-triangles {fig=a6-injf-dual-triangles width=0.95}
模的三个性质。(a) $P$ 是投射模：每个映射 $P \to C$ 都能沿每个满射 $B \to C$ 提升。(b) $E$ 是单射模：每个映射 $A \to E$ 都能沿每个单射 $A \to B$ 延拓。(c) $N$ 是平坦模：每个单射 $A \to B$ 在 $- \otimes N$ 之后仍是单射。
:::

每个投射模都是平坦的（@prop:injf-projective-flat）；在交换环上，$N$ 是平坦的当且仅当 $N^+$ 是单射模（@prop:injf-lambek）。在主理想整环上，这三个性质很容易检验。有限生成模是投射模当且仅当它是自由模（@thm:proj-pid-free）。模是平坦的当且仅当它无挠（@thm:injf-flat-torsion-free），是单射模当且仅当它是可除的（@thm:injf-pid-divisible）。在 $\mathbb{Z}$ 上，每个投射模都是自由模，因为它是自由群的子群，而自由阿贝尔群的子群是自由的 [@rotman1995，第10章]。

## 表格

@fig:injf-table表示八个$\mathbb{Z}$-模。这里$\mathbb{Z}^{(\mathbb{N})}$是可数多个$\mathbb{Z}$的直和，而$\mathbb{Z}^{\mathbb{N}}$是它们的积。

::: figure fig:injf-table {fig=a6-injf-table width=0.9}
八个 $\mathbb{Z}$-模和五个性质：有限生成、自由、投射、平坦和单射。实心圆表示该模具有该性质，空心圆表示不具有。在 $\mathbb{Z}$ 上，平坦就是无挠，单射就是可除。
:::

图中的标记理由如下。

- $\mathbb{Z}$和$\mathbb{Z}^{(\mathbb{N})}$是自由的，因此是投射的且是平坦的。它们不可除。
- $\mathbb{Z}/n$（$n \geq 2$）有挠，因此不是平坦的；它是有限群，因此不可除。
- $\mathbb{Z}^{\mathbb{N}}$ 无挠，因此是平坦的。它不是自由模（@thm:pidm-baer-specker），因此不是投射模，也不可除。
- 由 @prop:injf-localization-exact，$\mathbb{Z}_{(p)}$ 和 $\mathbb{Q}$ 是平坦的。它们不是有限生成的，因为 $\mathbb{Q}$ 的有限生成子群有公共分母。由 @prop:injf-q-not-projective 的证明，非零投射群到 $\mathbb{Z}$ 有非零映射，而这两个群没有这样的映射（@exr:injf-zp-not-projective）。$\mathbb{Q}$ 可除，而 $\mathbb{Z}_{(p)}$ 不可除，因为 $1 \notin p\mathbb{Z}_{(p)}$。
- $\mathbb{Q}/\mathbb{Z}$和$\mathbb{Z}(p^\infty)$可除，因此是单射的。它们是挠群，所以不是平坦群，也不是有限生成的。

非零有限生成群 $A$ 永远不可除。由 @cor:snf-abelian-groups，$A \cong \mathbb{Z}^r \oplus T$，其中 $T$ 有限。若 $r > 0$，则 $A$ 满射到 $\mathbb{Z}$，而可除群的商群也是可除的（@exr:injf-quotient-divisible）。若 $r = 0$，则 $A$ 有限。所以没有非零的有限生成阿贝尔群是单射模。
