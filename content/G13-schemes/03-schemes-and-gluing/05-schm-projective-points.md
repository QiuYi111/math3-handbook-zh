---
title: 映射到射影空间
---

## 单模向量

一个点$\mathbb{P}^n$在域上是指一个非零向量除一个因子外的情形。在环上，“非零”条件太弱。向量$(2, 0)$在$\mathbb{Z}$上是非零的，但在$\mathbb{F}_2$上它变为$0$，在那里它不表示任何点。正确的条件是要求在每个素理想处都有非零向量。

环$B$上的向量$a = (a_0, \dots, a_n) \in B^{n+1}$若满足理想$(a_0, \dots, a_n)$等于$B$，则称其为*幺模的*。等价地，对$B$的每个素理想$\mathfrak{p}$，都存在某个$a_i$不在$\mathfrak{p}$中。因此$a$是幺模的当且仅当$\operatorname{Spec} B = D(a_0) \cup \dots \cup D(a_n)$。

::: lemma lem:schm-vector-map (单模向量的态射) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$B$是一个环。

1. 对于一个单模向量$a \in B^{n+1}$，存在唯一的态射$[a] : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$，该态射通过同态$x_j/x_i \mapsto a_j/a_i$将$D(a_i)$映射到$U_i$，对所有$i$成立。$U_i$的原像为$D(a_i)$。
2. $[a] = [b]$ 当且仅当 $b = va$ 对于一个单位 $v \in B^\times$。
3. 像落在某个$U_i$中的态射$h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$具有形式$[a]$，其中$a_i = 1$。
:::

::: proof
1. 该公式给出一个态射$h_i : D(a_i) \to U_i$，因为$U_i$的环是关于$x_j/x_i$的多项式环，带有$j \ne i$。在$D(a_i) \cap D(a_j) = D(a_ia_j)$上，函数$x_j/x_i$映射到单位$a_j/a_i$。因此，$h_i$将这个集合映射到$U_{ij}$，且在$h_i$和$h_j$处由同一个同态$x_l/x_m \mapsto a_l/a_m$给出。由@prop:lrs-glue-morphisms可知，$h_i$拼接成一个态射。当$a_i/a_j$在$0$处不为零时，$D(a_j)$上的点映射到$U_{ji} = D(x_i/x_j)$。因此，$U_i$的原像为$D(a_i)$。
2. 若$b = va$，则$D(b_i) = D(a_i)$且$b_j/b_i = a_j/a_i$，所以$[b] = [a]$。反过来，设$[a] = [b]$。$U_i$的原像相等，所以$D(a_i) = D(b_i)$，且$v_i = b_i/a_i$在这个集合上可逆。在$D(a_i) \cap D(a_j)$上有$a_j/a_i = b_j/b_i$，所以$v_i = v_j$。$D(a_i)$覆盖$\operatorname{Spec} B$，所以$v_i$粘合成可逆元$v \in B^\times$。对每个$j$，等式$b_j = va_j$在每个$D(a_i)$上成立，因为在那里有$b_j = (a_j/a_i)b_i = a_jv_i$。所以它在$B$中成立。
3. 到$U_i$的态射是环同态。设$a_j$为$x_j/x_i$的像，且满足$a_i = 1$。
:::

## 局部环中的点的值

::: theorem thm:schm-local-points (有限局部环上的射影空间的点) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
设$R$为局部环。映射$a \mapsto [a]$诱导一个双射
$$ \{ \text{unimodular vectors in } R^{n+1} \} / R^\times \ \longrightarrow \ \mathbb{P}^n_{\mathbb{Z}}(R) , $$ {#eq:schm-local-points}
一个向量是单模的，当且仅当它至少有一个分量是单位元。如果$B = R_1 \times \dots \times R_m$是有限多个局部环的乘积，那么$B^{n+1}$中到单位元的单模向量到$\mathbb{P}^n_{\mathbb{Z}}(B)$的映射也是一个双射。
$$ \mathbb{P}^n_{\mathbb{Z}}(B) = \mathbb{P}^n_{\mathbb{Z}}(R_1) \times \dots \times \mathbb{P}^n_{\mathbb{Z}}(R_m) . $$ {#eq:schm-product-points}
:::

::: proof
这个映射由@lem:schm-vector-map的第2部分可知是良定义且单射的。对于满射性，设$h : \operatorname{Spec} R \to \mathbb{P}^n_{\mathbb{Z}}$是一个态射。$\operatorname{Spec} R$的闭点映射到某个$U_i$。由@eq:schm-local-in-affine可知，$\operatorname{Spec} R$全部映射到$U_i$，且由该引理的第3部分知$h = [a]$。若没有$a_i$是单位元，则所有$a_i$都位于极大理想中，因而$a$不是单模的。若$a_i$是单位元，则$a$是单模的。

对于该积，$\operatorname{Spec} B$是开集$\operatorname{Spec} R_i$的不相交并（@exr:aff-product，第一部分）。因此，$\operatorname{Spec} B$上的态射是一组$\operatorname{Spec} R_i$上的态射，且这构成@eq:schm-product-points。一个$B$上的向量是$R_i$上的向量族。它恰当且仅当每个向量都是单位模的，且它恰好是另一个向量的单位倍，当且仅当对每个$i$都成立。
:::

对一般环$B$，此映射仍是单射，但未必是满射。态射$h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$给出开集$V_i = h^{-1}(U_i)$的覆盖，以及每个开集上的一个向量$a^{(i)}$。在$V_i \cap V_j$上，两个这样的向量相差一个可逆元$v_{ij}$。要得到整个$\operatorname{Spec} B$上的一个向量，需要$V_i$上的可逆元$v_i$满足$v_{ij} = v_j/v_i$，而这样的可逆元可能不存在。在@exr:schm-class-group中可以找到$B = \mathbb{Z}[\sqrt{-5}]$的一个这样的态射。原因在于有一个非主理想。第9章用线丛刻画到$\mathbb{P}^n$的全部态射。

::: example ex:schm-integer-points (整数点与有理数点)
一个态射$h : \operatorname{Spec}\mathbb{Z} \to \mathbb{P}^n_{\mathbb{Z}}$通过与$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$的复合得到$\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q})$的一个点。我们证明了
$$ \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}) \to \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q}) $$
是一个双射。右边的一个点是某个非零有理向量（至一个因子）。我们将其乘以一个公分母，再除以最大公约数。这样得到一个整数向量 $a$，其最大公约数为 $1$，在符号上是唯一的。它在 $\mathbb{Z}$ 上是单模的，因此 $[a]$ 是一个原像。

设$h$和$h'$是两个具有相同有理点的态射，设$p$为一个素数。在局部环$\mathbb{Z}_{(p)}$上，它们是$[b]$和$[b']$，具有$b' = vb$和$v \in \mathbb{Q}^\times$。两个向量都有一个单位元属于$\mathbb{Z}_{(p)}$，所以$v$和$v^{-1}$位于$\mathbb{Z}_{(p)}$中。因此，$h$和$h'$在$\operatorname{Spec}\mathbb{Z}_{(p)}$上一致。特别地，它们将$(p)$映射到同一位置，在一个片段$U_i$上。在一个小的基本开集$D(f)$邻域内，围绕$(p)$，两者都是从$U_i$的环到$\mathbb{Z}_f \subseteq \mathbb{Q}$的同态。它们在$\mathbb{Q}$上一致，因此相等。由@prop:lrs-glue-morphisms得$h = h'$。
:::

所以，$\mathbb{P}^n$中的每一个有理点都是覆盖$\operatorname{Spec}\mathbb{Z}$的一条路径，如@fig:schm-opening所示。这一点在仿射线上不成立：$3/5$属于$\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Q})$，但不属于$\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Z})$。第六章将这一性质称为$\mathbb{P}^n$的「恰当性」。

## 有限环上的计数

::: proposition prop:schm-counts (有限环上的点) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
对于质数$p$和$e \ge 1$，
$$ |\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/p^e)| = p^{(e-1)n} (1 + p + \dots + p^n) . $$ {#eq:schm-count}
对于$m \ge 1$，数$|\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)|$是这些数在$m$中的素数幂的乘积。
:::

::: proof
环$\mathbb{Z}/p^e$是局部环，其极大理想为$(p)$，包含$p^{e-1}$个元素。一个向量不是单位向量当且仅当它的所有分量都在$(p)$中。因此有$p^{e(n+1)} - p^{(e-1)(n+1)} = p^{(e-1)(n+1)}(p^{n+1} - 1)$个单位向量。一个单位$v$带有$va = a$，是$1$，因为$a$中的某个分量是单位。所以每个类包含的元素个数等于单位的个数，即$p^{e-1}(p - 1)$个。商环是@eq:schm-count。最后一条结论由中国剩余定理（@thm:rcrt-crt）和@eq:schm-product-points得出。对于$m = 1$，乘积为空，空方案到$\mathbb{P}^n_{\mathbb{Z}}$只有一个态射。
:::

::: example ex:schm-counts (六、十二、二十四和九十一分)
1. $\mathbb{P}^1$在$\mathbb{Z}/4$上有$2 \cdot 3 = 6$个点。它们是$(1 : 0)$、$(1 : 1)$、$(1 : 2)$、$(1 : 3)$、$(0 : 1)$和$(2 : 1)$。其中两个点分别约化为$\mathbb{F}_2$上的三个点。
2. 在$\mathbb{Z}/6$上它有$3 \cdot 4 = 12$个点（@fig:schm-unimodular）。向量$(2 : 3)$是其中之一，且它的每个分量都不是单位元。因此，在一个非局部环上，一个点不必属于某一部分$U_i$。
3. 在$\mathbb{Z}/12$上它有$6 \cdot 4 = 24$个点。
4. $\mathbb{P}^2$在$7 \cdot 13 = 91$上共有$\mathbb{Z}/6$个点。
:::

::: figure fig:schm-unimodular {fig=g13-schm-unimodular width=0.95}
12个点$\mathbb{P}^1$在$\mathbb{Z}/6$上构成一个3个点在$\mathbb{F}_2$上、4个点在$\mathbb{F}_3$上的网格。每个格子表示一个单模向量。标记的格子是其向量的各个分量均不是单位值的点。
:::

::: check chk:schm-projective-points
1. 列出在$\mathbb{P}^1$除以$\mathbb{Z}/6$时化为$(0 : 1)$除以$\mathbb{F}_2$的点。
2. 下列向量$(6, 10, 15)$、$(2, 4)$和$(0, -1)$在$\mathbb{Z}$上哪些是单模向量？
3. 设$K$为域，$a \in K^2$为非零向量。当$K = \mathbb{Q}$且$a = (5, 3)$时，概形$\mathbb{P}^1_{\mathbb{Z}}$的哪个点是$[a]$的像？它是闭点吗？
4. $\mathbb{P}^2$在$\mathbb{Z}/4$上有多少个点？其中有多少个点约化到$\mathbb{F}_2$上的一个给定点？
:::
