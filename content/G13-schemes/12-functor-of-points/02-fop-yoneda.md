---
title: 概形作为函子
---

## 概形的函子

固定一个基概形 $S$。本节中所有概形都是 $S$-概形，而 $X(T)$ 是 $S$-态射 $T \to X$ 的集合。对于 $S = \operatorname{Spec}\mathbb{Z}$，这不是额外的条件，因为每个概形都恰好有一个到 $\operatorname{Spec}\mathbb{Z}$ 的态射。

::: definition def:fop-points (点函子)
一个 $S$-概形 $X$ 的**点函子**是从 $S$-概形到集合的反变函子 $h_X$，并满足
$$ h_X(T) = X(T) = \operatorname{Hom}_S(T, X) . $$ {#eq:fop-points}
它将$S$-态射$g : T' \to T$映射到映射$X(T) \to X(T')$，$s \mapsto s \circ g$。
:::

::: lean def:fop-points
:::

对于$S = \operatorname{Spec} k$带环$k$，我们也使用$X(A) = X(\operatorname{Spec} A)$作为$k$-代数$A$的值。一个同态$A \to B$给出一个态射$\operatorname{Spec} B \to \operatorname{Spec} A$，因而得到一个映射$X(A) \to X(B)$。因此，在环上，该函子是协变的。本章采用一种约定：方案上的函子是逆变的，环上的函子是协变的，对于相同的$X$，它们仅相差$\operatorname{Spec}$。

::: example ex:fop-vectors (向量、单位与矩阵)
1. 从 $T$ 到 $\operatorname{Spec} B$ 的态射是同态 $B \to \Gamma(T, \mathcal{O}_T)$（@thm:aff-adjunction）。因此，$\mathbb{A}^n(T) = \Gamma(T, \mathcal{O}_T)^n$，且 $\mathbb{A}^n(A) = A^n$。
2. $\operatorname{Spec}\mathbb{Z}[x, x^{-1}]$ 的 $A$-值点是 $A^\times$。含 $n^2$ 个变量的环 $\mathbb{Z}[x_{ij}, 1/\det]$ 给出一个概形 $\operatorname{GL}_n$，而 $\operatorname{GL}_n(A)$ 是 $A$ 上的可逆矩阵群。
3. 设 $U = \mathbb{A}^n \setminus \{ 0 \}$ 是 $\mathbb{A}^n_{\mathbb{Z}}$ 的开子概形，它是集合 $D(x_i)$ 的并集。向量 $a \in A^n$ 是到 $\mathbb{A}^n$ 的态射，且 $D(x_i)$ 的原像是 $D(a_i)$。因此，该态射落在 $U$ 中，当且仅当集合 $D(a_i)$ 覆盖 $\operatorname{Spec} A$。所以 $U(A)$ 是幺模向量的集合。
4. 对于局部环 $A$，集合 $\mathbb{P}^n(A)$ 由模去单位后取等价类的幺模向量构成（@thm:schm-local-points）。对于其他环，点可能更多，如 @exr:schm-class-group 所示。
5. 集合$(X \times_S Y)(T)$是由集合$X(T) \times Y(T)$中的数对构成的，依据@eq:fpr-functor-base。
:::

## 态射是自然映射

一个$S$-态射$f : X \to Y$给出对每个$T$的映射$X(T) \to Y(T)$、$s \mapsto f \circ s$。这些映射与所有态射$T' \to T$相容。换句话说，它们构成一个自然变换$h_X \to h_Y$（@fig:fop-yoneda）。Yoneda引理（@thm:yon-lemma，@cor:yon-hom）指出，这样的自然变换$\alpha : h_X \to h_Y$都来自唯一的态射，即$\alpha_X(\operatorname{id}_X)$这个$Y(X)$中的元素。更一般地，对于从$S$-方案到集合的每个反变函子$F$，自然变换$h_X \to F$就是$F(X)$中的元素。方案范畴不是小范畴，引理并不需要这个条件。

::: figure fig:fop-yoneda {fig=g13-fop-yoneda width=0.95}
一个态射 $f : X \to Y$ 及其对点的作用。对于每个测试概形 $T$，它是集合映射 $X(T) \to Y(T)$，并且对每个态射 $T' \to T$，相应的方块图都交换。这里 $f$ 是仿射直线上的 $x \mapsto x^2$，$T = \operatorname{Spec}\mathbb{Z}/4$ 和 $T' = \operatorname{Spec}\mathbb{Z}/2$。元素 $3$ 沿两条路径都映到 $1$。
:::

特别地，若两个概形的函子同构，则这两个概形同构，并且给定函子的同构后，概形的同构是唯一的（@cor:yon-iso）。

## 环已经足够

要给出一个态射，我们需要对每个概形 $T$ 给出映射 $X(T) \to Y(T)$。通常我们可以描述对环 $A$ 的 $X(A)$，而 $X(T)$ 则不太清楚。下一个定理说明环已经足够。这比 Yoneda 引理更强，因为 $X$ 不必是某个环的谱。因此 $\operatorname{id}_X$ 不是允许的测试点。

::: theorem thm:fop-rings (取值在环中的点确定一个态射) {lean="none: the proof is long and is left to a later pass"}
设 $k$ 为一个环，$X$ 和 $Y$ 为 $k$-概形。将 $f$ 映到映射族 $X(A) \to Y(A)$、$s \mapsto f \circ s$ 的映射，是从 $k$-态射 $X \to Y$ 到 $k$-代数上函子 $A \mapsto X(A)$ 与 $A \mapsto Y(A)$ 之间自然变换的双射。
:::

::: proof
设 $U = \operatorname{Spec} B$ 是 $X$ 的仿射开集，令 $i_U \in X(B)$ 为包含映射 $U \to X$。

*构造$f$.* 设$\alpha$是自然变换，令$f_U = \alpha_B(i_U) : U \to Y$。设$V = \operatorname{Spec} B' \subseteq U$是更小的仿射开集。同态$B \to B'$将$i_U$映射到$i_V$。因此$f_V = f_U|_V$，因为$\alpha$是自然的。现在设$U$和$U'$是任意两个仿射开集。仿射开集$V \subseteq U \cap U'$覆盖$U \cap U'$（@prop:schm-basis），在每个开集上$f_U$和$f_{U'}$都等于$f_V$。所以$f_U = f_{U'}$在$U \cap U'$上成立。由@prop:lrs-glue-morphisms可知，存在唯一的态射$f : X \to Y$，使得对所有$U$都有$f|_U = f_U$。它是$k$-态射，因为$f_U$都是。

*映射 $f$ 将 $\alpha$ 重新得到。* 设 $s \in X(A)$。$X$ 的仿射开集的原像覆盖了 $\operatorname{Spec} A$。因此存在 $a_1, \dots, a_m \in A$，使得 $s$ 将 $D(a_j)$ 映入一个仿射开集 $U_j = \operatorname{Spec} B_j$。设 $t_j : D(a_j) \to U_j$ 为限制，于是有 $s|_{D(a_j)} = i_{U_j} \circ t_j$。我们利用 $\alpha$ 对 $A \to A_{a_j}$ 的自然性，进而对 $t_j$ 的同态 $B_j \to A_{a_j}$：
$$ \alpha(s)|_{D(a_j)} = \alpha(i_{U_j} \circ t_j) = f_{U_j} \circ t_j = (f \circ s)|_{D(a_j)} . $$ {#eq:fop-local-test}
因此 $\alpha(s)$ 与 $f \circ s$ 在 $\operatorname{Spec} A$ 的一个开覆盖上一致，且二者相等。

唯一性。如果$f$和$g$给出相同的映射，则对每个仿射开集$U$有$f|_U = f \circ i_U = g \circ i_U = g|_U$，因此$f = g$。
:::

$k$-代数构成真类，但自然变换由其在元素 $i_U$ 处的取值唯一确定。因此，这些变换构成一个集合。

::: example ex:fop-formulas (公式是态射)
1. @lem:schm-vector-map的规则$(a_0, \dots, a_n) \mapsto [a]$把幺模向量送到$\mathbb{P}^n(A)$的一点，并且它与环的同态相容。所以它是态射$\mathbb{A}^{n + 1} \setminus \{ 0 \} \to \mathbb{P}^n$。我们不需要图表。
2. 对每个 $A$ 上的可逆矩阵给出 $A$ 中一个元素、并与所有同态 $A \to B$ 相容的规则，是一个态射 $\operatorname{GL}_n \to \mathbb{A}^1$。因此它是 $\mathbb{Z}[x_{ij}, 1/\det]$ 的一个元素：一个在矩阵元素和 $1/\det$ 中的以整数为系数的多项式，对所有环都适用。
:::

::: pitfall pit:fop-fields (域不够)
域 $k$ 上的概形 $\operatorname{Spec} k$ 和 $\operatorname{Spec} k[\varepsilon]$，在每个是域的 $k$-代数 $K$ 中的点数相同：都只有一个点，因为 $\varepsilon$ 必须映到 $0$。但这两个概形不同。环 $A = k[\varepsilon]$ 能看出这一点。在那里，第二个概形的点是满足 $c \in k$ 的 $\varepsilon \mapsto c\varepsilon$。需要带有幂零元的测试环。
:::

::: check chk:fop-yoneda
1. 哪些规则 $A \to A$（对每个环 $A$ 各一个）与所有环同态相容？给出两个例子，以及一个不相容的规则。
2. 概形 $\mathbb{A}^2 \setminus \{ 0 \}$ 有多少个 $\mathbb{Z}/6$-值点？
3. 设 $X = \operatorname{Spec}\mathbb{Z}[x, y]/(xy)$。将 $X(\mathbb{Z}/6)$ 与 $(\mathbb{Z}/6)^2$ 中两条坐标轴的并集比较。
4. 在 @thm:fop-rings 的证明中，哪里用到了 $Y$ 是概形，或者至少是态射可以粘合的空间？
:::
