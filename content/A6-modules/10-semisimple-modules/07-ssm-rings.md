---
title: 半单环
---

## 所有模都可分解的环

对某些环，每个模都是半单的。在域上，这就是每个子空间都有补空间。开头提到的环$\mathbb{Q}[C_6]$也具有这个性质。只需把环看作它自身上的模即可。

::: definition def:ssm-semisimple-ring (半单环)
一个环$R$是**半单环**，当且仅当它的左$R$-模${}_R R$是半单的。
:::

::: lean def:ssm-semisimple-ring
:::

::: theorem thm:ssm-ring-modules (一个半单环上的模)
对于环 $R$，下列条件等价。

1. $R$是半单的。
2. 每一个左 $R$-模都是半单的。
3. 每一个左 $R$-模都是投射的。
:::

::: proof
1 推出 2。每个模 $M$都是一个自由模 $R^{(I)}$的商，是 $R$的直和（@prop:modh-quotient-of-free）。自由模是半单的，其商模 $M$也是半单的，依据 @prop:ssm-sub-quotient。

2 推出 3。设 $p : F \to M$ 是满射，其中 $F$ 是自由模，核为 $K$。由 2，$F$ 是半单的，所以 $F = K \oplus P$，其中 $P$ 是子模（@thm:ssm-equivalent）。于是 $p$ 限制到 $P \cong M$ 上是同构。所以 $M$ 是自由模的直和项，因而是投射的（@thm:proj-equivalent）。

3 蕴含 1。设 $L$ 是一个左理想。模 $R/L$ 是投射的，因此精确序列 $0 \to L \to R \to R/L \to 0$ 分裂（@thm:proj-equivalent）。所以 $L$ 在 $R$ 中有补子模，且 $R$ 是半单的，由 @thm:ssm-equivalent 得出。
:::

::: lean thm:ssm-ring-modules
:::

::: corollary cor:ssm-ring-finite (半单环是有限和) {lean="none: this library has not stated the finite direct sum and the finite number of simple modules yet"}
设$R$是一个半单环。则 $R = L_1 \oplus \dots \oplus L_N$，其中 $L_a$ 是有限多个简单左理想。每个简单左$R$-模都同构于某个$L_a$，所以$R$只有有限多个两两不同构的简单模。
:::

::: proof
由@thm:ssm-equivalent，$R = \bigoplus_{a \in I} L_a$，其中 $L_a$ 是简单左理想。元素$1$只有有限个非零分量，因此$1$落在有限和$\bigoplus_{a \in F} L_a$中。这个和是包含$1$的左理想，所以它就是$R$，从而$I = F$。设$S$是单模，$s \neq 0$在$S$中。映射$R \to S$，$r \mapsto rs$，是满射，所以它在某个$L_a$上非零。由@thm:ssm-schur可知它是同构$L_a \cong S$。
:::

所以$R$作为左模具有有限长度，而简单模是$R$的直和项。按类型将它们分组得$R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$。于是由@thm:lmod-end-of-r和@thm:ssm-end-isotypic得
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) , $$
其中$D_i = \operatorname{End}_R(S_i)$。第 11 章将把它变成阿廷–韦德伯恩定理。

## 例子

::: proposition prop:ssm-matrix-ring (矩阵环与乘积)
1. 对于除环 $D$ 和 $n \geq 1$，$M_n(D)$ 是一个半单环。
2. 有限个半单环的积 $R_1 \times \dots \times R_r$ 是半单环。
:::

::: proof
1. 在@prop:ssm-matrix-simple的证明中，$M_n(D) = C_1 \oplus \dots \oplus C_n$，其中每个 $C_j \cong D^n$ 都是单模。

2. 设 $R = R_1 \times \dots \times R_r$，设 $e_i$ 是第 $i$ 个位置为 $1$、其余位置为 $0$ 的元素。则 $R = Re_1 \oplus \dots \oplus Re_r$ 作为左模，且 $Re_i = 0 \times \dots \times R_i \times \dots \times 0$。环 $R$ 通过它的因子 $R_i$ 作用于 $Re_i$，所以 $Re_i$ 的 $R$-子模就是 $R_i$ 的左理想。因此 $Re_i$ 是简单 $R$-模的和，因为 $R_i$ 是半单的，所以 $R$ 也是半单的。
:::

::: lean prop:ssm-matrix-ring
:::

所以每个有限积 $\prod M_{n_i}(D_i)$ 都是半单的。域是半单的，所以对每个 $n$，$\mathbb{Q}[C_n]$ 也是半单的；对没有平方因子的 $n$，$\mathbb{Z}/n$ 也是半单的，因为它是域的乘积。由 @thm:ssm-ring-modules 可知，它们上的每个模都是半单的。环 $\mathbb{Z}/4$ 不是半单的（@fig:ssm-simple），$\mathbb{F}_2[C_2]$ 也不是（@prop:ssm-f2-c2）。

环 $\mathbb{Z}$ 不是半单的：它的非零理想 $n\mathbb{Z}$ 都同构于 $\mathbb{Z}$，所以它没有简单子模。在定理的第三种形式中，模 $\mathbb{Z}/2$ 在 $\mathbb{Z}$ 上不是投射的，因为它不是自由的（@thm:proj-pid-free）。由同样的理由，$k[x]$ 也不是半单的。半单环具有有限长度（@cor:ssm-ring-finite），而这些环有无限长的理想链。

上三角矩阵环 $T_2(k)$ 具有有限长度，但仍然不是半单的。它的列模 $k^2$ 有子模 $ke_1$（@pit:ssm-schur-converse）。第二个分量为 $c \neq 0$ 的向量生成 $k^2$，因为 $E_{22}$ 和 $E_{12}$ 把它分别变成 $ce_2$ 和 $ce_1$。所以子模有 $0$、$ke_1$ 和 $k^2$，而且 $ke_1$ 没有补子模。所以 $k^2$ 不是半单的，从而 @thm:ssm-ring-modules 适用。第 12 章用雅各布森根来度量这个缺陷。

::: example ex:ssm-f2-c3 (环 $\mathbb{F}_2[C_3]$ 与置换模)
设 $R = \mathbb{F}_2[C_3]$，其中 $C_3 = \langle g \rangle$。由 @thm:ssm-cyclic-group 可知它是半单的，在 $\mathbb{F}_2$ 上分解为 $x^3 - 1 = (x + 1)(x^2 + x + 1)$。元素 $e = 1 + g + g^2$ 满足 $ge = e$，所以 $e^2 = 3e = e$。于是 $f = 1 + e = g + g^2$ 也满足 $f^2 = f$，且 $ef = 0$。所以
$$ R = Re \oplus Rf , \qquad Re = \{0, e\} \cong \mathbb{F}_2 , \qquad Rf = \{0, f, 1 + g, 1 + g^2\} \cong \mathbb{F}_4 . $$
在$Re$上，元素$g$表现为$1$。在$Rf$上，它表现为域$\mathbb{F}_4$中的一个阶为$3$的元素，单位元为$f$。由@cor:ssm-ring-finite可知，这些是两个简单$R$-模。

现在让$C_3$循环置换$V = \mathbb{F}_2^3$的坐标。由@thm:ssm-ring-modules可知，$V$是半单的。事实上，$V = eV \oplus fV$，其中$eV$是由$(1, 1, 1)$张成的直线，$fV$是坐标和为$0$的向量构成的平面。它们相交于$0$，因为在$\mathbb{F}_2$中$1 + 1 + 1 = 1$。在$\mathbb{F}_3$上，同一个模不是半单的：那里$1 + 1 + 1 = 0$，所以由$(1, 1, 1)$张成的直线落在和为$0$的平面里。这里$V \cong \mathbb{F}_3[x]/((x - 1)^3)$，因为在$\mathbb{F}_3$上$x^3 - 1 = (x - 1)^3$。它的子模构成一条链，就像@thm:ssm-operator的证明中那样，所以这条直线没有补子模。
:::

::: check chk:ssm-rings
1. $\mathbb{Z}/30$是半单环吗？$\mathbb{Z}/12$是吗？
2. $M_2(\mathbb{C}) \times \mathbb{C}$有多少个两两不同构的简单模？
3. 哪些左理想是$M_2(k)$的单理想？给出$M_2(k)$作为两个单左理想的和的两种不同分解。
:::
