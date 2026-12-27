---
title: 模的复合级数
---

## 简单模与合成列

模$S$称为*单模*，如果$S \neq 0$，且它的子模只有$0$和$S$。单$\mathbb{Z}$-模是$\mathbb{Z}/p$，其中$p$为素数；在域$k$上，单模就是直线$k$。第10章研究单模。这里只需要一个事实：由@thm:modh-isomorphism-theorems中的对应关系，$M/N$是单模当且仅当$N \neq M$，且没有子模严格介于$N$与$M$之间。这时称$N$是$M$的*极大子模*。

::: definition def:flen-composition-series (模的合成列)
模$M$的合成列是一条子模链
$$ M = M_0 \supset M_1 \supset \dots \supset M_n = 0 $$
其中每个因子$M_{i-1}/M_i$都是单的，数$n$是它的长度，这些因子称为合成因子。若两个合成列长度相同，且其因子之间存在双射，使每个因子与一个同构的因子对应，则这两个合成列等价。
:::

::: lean def:flen-composition-series
:::

这就是把@def:jh-composition-series中的子群换成子模的情形。对$\mathbb{Z}$-模，两个定义一致，因为阿贝尔群的每个子群都是正规子群。合成列不能再加长，因为没有子模能插在$M_i$与$M_{i-1}$之间。零模的合成列是$0$，长度为$0$。

::: example ex:flen-z60 ($\mathbb{Z}/60$的两个合成列)
写出$\mathbb{Z}/60$中由$d$生成的子群$(d)$。两个composition系列是
$$ \mathbb{Z}/60 \supset (2) \supset (4) \supset (12) \supset 0 , \qquad \mathbb{Z}/60 \supset (5) \supset (15) \supset (30) \supset 0 . $$
第一个的因子依次为$\mathbb{Z}/2$、$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/5$，第二个的因子为$\mathbb{Z}/5$、$\mathbb{Z}/3$、$\mathbb{Z}/2$、$\mathbb{Z}/2$。因此这两个合成列等价（@fig:flen-jordan-holder）。
:::

::: figure fig:flen-jordan-holder {fig=a6-flen-jordan-holder width=0.9}
$\mathbb{Z}/60$的两个合成列，标出每个子群的次序。每一步都标明其因子$\mathbb{Z}/p$。中间的连线把左列中的每个因子与右列中的同构因子一一对应。
:::

## 约当-霍尔德定理

A3 由扎森豪斯引理（@lem:jh-zassenhaus）对有限群证明了约当-霍尔德定理。对模，同样的证明成立，只需把子群的乘积换成子模的和。由于模可能是无限的，我们给出完整证明。

::: lemma lem:flen-zassenhaus (模块的扎森豪斯引理) {lean="none: Mathlib has no Zassenhaus butterfly lemma for modules"}
设$A' \subseteq A$和$B' \subseteq B$是$M$的子模，则
$$ \frac{A' + (A \cap B)}{A' + (A \cap B')} \cong \frac{A \cap B}{(A' \cap B) + (A \cap B')} \cong \frac{B' + (A \cap B)}{B' + (A' \cap B)} . $$
:::

::: proof
把$A \cap B$通过$x \mapsto x + A' + (A \cap B')$映射到左边。每个$A' + (A \cap B)$中的元素都可写成$a + x$，其中$a \in A'$且$x \in A \cap B$，且$a$映到$0$。因此该映射是满射。它的核是所有满足$x = a + y$的$x \in A \cap B$，其中对某些$a \in A'$和$y \in A \cap B'$成立。于是$a = x - y \in B$，所以$a \in A' \cap B$。反过来，若$(A' \cap B) + (A \cap B')$，则它既在$A \cap B$中也在$A' + (A \cap B')$中。因此核是$(A' \cap B) + (A \cap B')$，由第一同构定理得到第一个$\cong$。第二个$\cong$是交换$A$和$B$后的第一个结论。
:::

::: theorem thm:flen-jordan-holder (模的乔丹-霍尔德定理)
设$M$有一个长度为$n$的合成列。

1. $M$的每个合成列都与它等价。
2. $M$的每个严格子模链$L_0 \supset L_1 \supset \dots \supset L_r$都满足$r \leq n$，并且可以往里添加项得到合成列。
:::

::: proof
设$M = M_0 \supset \dots \supset M_n = 0$是一个合成列。对于第2部分，若顶部缺$M$或底部缺$0$，就补上。这不会使$r$变小。于是设$M = L_0 \supset \dots \supset L_r = 0$是严格链。对于$0 \leq i \leq n$和$0 \leq j \leq r$，取
$$ M_{i,j} = M_{i+1} + (M_i \cap L_j) , \qquad L_{j,i} = L_{j+1} + (L_j \cap M_i) , $$
第一式取$i < n$，第二式取$j < r$。于是$M_{i,0} = M_i$、$M_{i,r} = M_{i+1}$、$L_{j,0} = L_j$、$L_{j,n} = L_{j+1}$，且各项在$j$中、在$i$中都是递降的。由@lem:flen-zassenhaus，取$A = M_i$，$A' = M_{i+1}$，$B = L_j$和$B' = L_{j+1}$，
$$ M_{i,j}/M_{i,j+1} \cong L_{j,i}/L_{j,i+1} \qquad (0 \leq i < n,\ 0 \leq j < r) . $$ {#eq:flen-match}
因此，$M_{i,j}$组成的链（它是$M_i$的加细）与$L_{j,i}$组成的链（它是$L_j$的加细）的$nr$个因子在同构意义下相同。

由于$M_i/M_{i+1}$是单模，链$M_i = M_{i,0} \supseteq \dots \supseteq M_{i,r} = M_{i+1}$恰好只有一步的因子非零，且该因子是$M_i/M_{i+1}$。因此第一次加细恰好有$n$个非零因子，这就是合成因子。由@eq:flen-match，第二次加细也恰好有$n$个非零因子，且它们在同构意义下相同。每一步$L_j \supset L_{j+1}$至少给出其中一个，所以$r \leq n$。去掉$L_{j,i}$的链中的重复项，得到一条经过所有$L_j$、共$n$步的链，其因子都与$M_i/M_{i+1}$同构，故都是单模。这就是第2部分。若$L_j$本身已是合成列，就什么也不添加，于是$r = n$且因子对应一致。这就是第1部分。
:::

::: lean thm:flen-jordan-holder
:::

## 长度

::: definition def:flen-length (模的长度)
当模$M$有合成列时，称它具有**有限长度**。此时模$M$的**长度**记为$\ell(M)$，就是其合成列的长度。若$M$没有合成列，则记$\ell(M) = \infty$。
:::

::: lean def:flen-length
:::

由@thm:flen-jordan-holder可知长度是良定义的，合成因子及其重数也是良定义的。例如$\ell(\mathbb{Z}/60) = 4$。一个模是单模，当且仅当它的长度为$1$。

::: theorem thm:flen-finite-length (有限长度等价于两个链条件都成立)
一个模具有有限长度，当且仅当它既是诺特的又是阿廷的。
:::

::: proof
若$\ell(M) = n$，则由@thm:flen-jordan-holder的第2部分，每条严格链至多有$n$步。因此每条链在两个方向上都终止。

现在设$M$是诺特的且是阿廷的，且$M \neq 0$。除$M$外的子模集合包含$0$，因此有极大元$M_1$，且$M/M_1$是单的。若$M_1 \neq 0$，则由@prop:flen-extension知$M_1$是诺特的，同理它有极大子模$M_2$。这样得到一条因子为单模的链$M \supset M_1 \supset M_2 \supset \cdots$。由于$M$是阿廷的，该链终止，且只能终止于$M_n = 0$。这就是一个合成列。
:::

::: lean thm:flen-finite-length
:::

所以$\mathbb{Z}$不是阿廷的，具有无限长度，这又给出了@prop:jh-z-no-series。群$\mathbb{Z}(p^\infty)$不是诺特的，也具有无限长度。

::: check chk:flen-jordan-holder
1. 写出$\mathbb{Z}/12$的所有合成列。一共有多少个？
2. 求$\mathbb{Z}/2 \oplus \mathbb{Z}/4$的一个合成列及其因子。
3. 设$V = k^2$是$k$上的模，且$k$无限。$V$有多少个合成列？
:::
