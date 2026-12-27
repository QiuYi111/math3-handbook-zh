---
title: 平坦模
---

## 张量积保持单射映射

第五章将单射映射$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$与$\mathbb{Z}/2$张量（@fig:tnsm-not-left-exact）。结果是$\mathbb{Z}/2$上乘以$2$的映射，即零映射，不是单射。与$\mathbb{Q}$张量后，同一个映射变成$\mathbb{Q}$上乘以$2$的映射，是单射。与$\mathbb{Z}^n$张量后，它变成$\mathbb{Z}^n$上乘以$2$的映射，也是单射。@fig:injf-flat展示了前两种情形。

::: definition def:injf-flat (平坦模)
设$R$为一个环。一个左$R$-模$N$是**平坦模**，如果对每个右$R$-模的单射线性映射$f: A \to B$，对应的映射$f \otimes 1: A \otimes_R N \to B \otimes_R N$也是单射。
:::

::: lean def:injf-flat
:::

由@thm:tnsm-right-exact可知，$N$是平坦的，当且仅当$- \otimes_R N$将每个短正合序列映射为短正合序列。

::: figure fig:injf-flat {fig=a6-injf-flat width=0.9}
单射映射$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$经张量后。上：与$\mathbb{Q}$张量后变为$\mathbb{Q} \xrightarrow{2} \mathbb{Q}$，不同的点仍保持不同。下：与$\mathbb{Z}/2$张量后变为零映射$\mathbb{Z}/2 \to \mathbb{Z}/2$，它把$1 \otimes 1$送到$2 \otimes 1 = 1 \otimes 2 = 0$。
:::

::: proposition prop:injf-projective-flat (投射模是平坦的)
设$R$是一个环。

1. 左 $R$-模 $R$是平坦的。
2. 左 $R$-模的直和 $\bigoplus_j N_j$ 是平坦的，当且仅当每个 $N_j$ 是平坦的。
3. 每一个自由模和每一个射影模都是平坦的。
:::

::: proof
1. 由@prop:tnsm-unit，$A \otimes_R R \cong A$，其中$a \otimes r \mapsto ar$。由于$f(a) r = f(ar)$，这个同构将$f \otimes 1$变成$f$。

2. 由@prop:tnsm-direct-sums，$A \otimes \bigoplus_j N_j \cong \bigoplus_j (A \otimes N_j)$，这使$f \otimes 1$变成映射$(f \otimes 1_{N_j})_j$，它在每个坐标上分别作用。这样的映射是单射，当且仅当每个坐标上的映射都是单射。

3. 自由模是$R$的若干个副本的直和，射影模是自由模的直和项（@thm:proj-equivalent）。应用1和2。
:::

::: lean prop:injf-projective-flat
:::

## 主理想整环上的平坦模

设$R$是整环，$N$是$R$-模，且$rn = 0$，其中$r \neq 0$和$n \neq 0$。乘以$r$在$R$上是单射。与$N$张量后，它变成$N$上乘以$r$的映射，它把$n$消去。所以整环上的平坦模没有挠元素。这解释了$\mathbb{Z}/2$。为了证明$\mathbb{Q}$是平坦的，我们归结到有限生成子模的情形。

::: lemma lem:injf-finite (由有限生成部分看平坦性) {lean="none: the proof needs that each element of a tensor product comes from a finitely generated submodule, a flatness lemma that Mathlib does not have in this form"}
设$N$是左$R$-模，且$N$的每一个有限生成子模都包含在一个$N$的平坦子模中。则$N$是平坦的。
:::

::: proof
设$f: A \to B$是单射的，且$u = \sum_i a_i \otimes n_i$在$A \otimes N$中，其中$(f \otimes 1)(u) = 0$。按@def:tnsm-tensor-product写出$B \otimes N = F/K$。则$\sum_i [f(a_i), n_i] \in K$，所以它是生成元@eq:tnsm-relations的有限整数线性组合。这些生成元只涉及$N$中的有限多个元素。设$N'$是$N$的一个平坦子模，它包含这些元素和$n_i$。同样的生成元落在$B \otimes N'$的子群$K'$中。所以$\sum_i f(a_i) \otimes n_i = 0$在$B \otimes N'$中。由于$N'$是平坦的，$u' = \sum_i a_i \otimes n_i$在$A \otimes N'$中是$0$。由包含映射给出的映射$A \otimes N' \to A \otimes N$把$u'$送到$u$，所以$u = 0$。
:::

::: theorem thm:injf-flat-torsion-free (平坦即无挠)
设$R$是一个整环，$N$是$R$-模。

1. 如果$N$是平坦的，则$N$中除了$0$外没有扭元素。
2. 若$R$是主理想整环，且$N$除了$0$以外没有挠元，则$N$是平坦的。
:::

::: proof
第一部分是上面的论证。对于第二部分，设$N_0$是$N$的一个有限生成子模。它有限生成且无挠，因此由@cor:snf-torsion-free知其为自由模，由@prop:injf-projective-flat知其为平坦模。由@lem:injf-finite及$N' = N_0$，可知$N$是平坦的。
:::

::: lean thm:injf-flat-torsion-free
:::

::: proposition prop:injf-q-not-projective (有理数群是平坦的，不是投射的。)
在$\mathbb{Z}$上，群$\mathbb{Q}$是平坦且单射的，但不是投射的。
:::

::: proof
$\mathbb{Q}$无挠，所以由@thm:injf-flat-torsion-free知它是平坦的；它又是可除的，所以是单射的（@ex:injf-divisible-groups）。假设$\mathbb{Q}$是投射的。由@thm:proj-equivalent知，它是自由群$F$的直和项，而自由群的基为$(e_k)$。某个坐标函数$F \to \mathbb{Z}$在$\mathbb{Q}$上不为零，这就给出一个非零同态$\mathbb{Q} \to \mathbb{Z}$。但$\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$（@ex:injf-first）。
:::

::: lean prop:injf-q-not-projective
:::

@exr:proj-q-not-projective给出了另一种证明。由@thm:injf-flat-torsion-free可知，整数序列群$\mathbb{Z}^{\mathbb{N}}$也是平坦的。它不是自由群（@thm:pidm-baer-specker），因此也不是投射群（@sec:injf-table）。

## 特征模判别法

平坦模与单射模通过特征模联系起来。设$R$是交换环，$N$是$R$-模，则特征模$N^+$是一个$R$-模，其模作用为$(r\varphi)(n) = \varphi(rn)$。

::: proposition prop:injf-lambek (特征模判别法)
设$R$是交换环，$N$是$R$-模。则$N$是平坦的，当且仅当$N^+$是单射$R$-模。
:::

::: proof
设$f: A \to B$是单射的。由于$R$是交换的，由@thm:tnsm-universal在两个方向上的应用可知，$a \otimes n \mapsto n \otimes a$是同构$A \otimes N \cong N \otimes A$，它将$f \otimes 1$变成$1 \otimes f$。对@thm:hadj-adjunction应用$S = \mathbb{Z}$，取双模$N$和$P = \mathbb{Q}/\mathbb{Z}$：
$$ (N \otimes_R A)^+ = \operatorname{Hom}_{\mathbb{Z}}(N \otimes_R A, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}_R(A, N^+) . $$
由该定理的第3部分，这些同构将$(1 \otimes f)^+$变成$f^*: \operatorname{Hom}_R(B, N^+) \to \operatorname{Hom}_R(A, N^+)$。由@prop:injf-character的第2部分，$1 \otimes f$是单射的当且仅当$(1 \otimes f)^+$是满射，即当且仅当$f^*$是满射。所以，对每个单射$f$，$1 \otimes f$都是单射，当且仅当每个$f^*$都是满射，即当且仅当$N^+$是单射。
:::

::: lean prop:injf-lambek
:::

对于$N = \mathbb{Z}$，$N^+ = \mathbb{Q}/\mathbb{Z}$是单射的，$\mathbb{Z}$是平坦的。对于$N = \mathbb{Z}/n$，$N^+ \cong \mathbb{Z}/n$不是单射的，$\mathbb{Z}/n$也不是平坦的。对于$N = \mathbb{Q}$，判别法表明$\mathbb{Q}^+ = \operatorname{Hom}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z})$是可除的。这也可以直接验证：对$\varphi \in \mathbb{Q}^+$和$n \geq 1$，映射$\psi(x) = \varphi(x/n)$满足$n\psi = \varphi$。对于非交换环，同样的证明表明：左模$N$是平坦的，当且仅当右模$N^+$是单射的[@lambek1964]。

::: check chk:injf-flat
1. 找出一个阿贝尔群上的单射映射 $f$，使得 $f \otimes 1$ 在 $- \otimes (\mathbb{Z} \oplus \mathbb{Z}/3)$ 上不是单射。
2. $\mathbb{Z}[1/2]$、$\mathbb{Q}/\mathbb{Z}$和$\mathbb{Z}^3 \oplus \mathbb{Q}$中哪些是$\mathbb{Z}$上的平坦模？
3. 在$R = \mathbb{Z}/4$上，把单射映射$\mathbb{Z}/2 \to \mathbb{Z}/4$，$1 \mapsto 2$，与$\mathbb{Z}/2$作张量积。$\mathbb{Z}/2$是平坦的$\mathbb{Z}/4$-模吗？
:::
