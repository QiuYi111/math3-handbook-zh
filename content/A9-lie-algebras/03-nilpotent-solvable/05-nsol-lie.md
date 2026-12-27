---
title: 李氏定理
---

每个 $x \in \mathfrak{b}_n$ 都有 $x e_1 = x_{11} e_1$，所以 $e_1$ 是公共特征向量。李氏定理说明，在 $\mathbb{C}$ 上，每个可解的矩阵李代数都有一个公共特征向量。李代数 $L \subseteq \mathfrak{gl}(V)$ 的公共特征向量是满足 $v \ne 0$ 的向量，使得对每个 $x \in L$ 都有 $xv \in kv$。于是对函数 $\lambda \colon L \to k$ 有 $xv = \lambda(x) v$，且 $\lambda$ 是线性的，因为 $(sx + ty)v = (s\lambda(x) + t\lambda(y))v$。

证明的主要步骤是下一个引理，其中特征 $0$ 出现在引理的最后一行。

::: lemma lem:nsol-invariance (不变性引理) {lean="none: Mathlib uses the invariance lemma only inside its proof of Lie's theorem, in a private form"}
设 $k$ 是特征为 $0$ 的域，$L$ 是 $\mathfrak{gl}(V)$ 的子代数，$I$ 是 $L$ 的理想，且 $\lambda \colon I \to k$ 是线性的。那么空间

$$
W = \{w \in V : aw = \lambda(a) w \text{ for all } a \in I\}
$$

在每个 $x \in L$ 下都不变。
:::

::: proof
设 $x \in L$ 和 $w \in W$，并设 $a \in I$。由于 $[a, x] \in I$，

$$
a(xw) = x(aw) + [a, x]w = \lambda(a)\, xw + \lambda([a, x])\, w.
$$

所以只要 $\lambda([a, x]) = 0$ 对所有 $a \in I$ 成立，就有 $xw \in W$。若 $W = 0$，则无需证明，因此固定 $w \ne 0$∈$W$。设 $U_j$ 是 $w, xw, \dots, x^{j-1}w$ 的张成空间，且 $U_0 = 0$。设 $m$ 是满足 $x^j w \in U_j$ 的最小 $j$。则 $U = U_m$ 有基 $w, xw, \dots, x^{m-1}w$，且 $xU \subseteq U$。

我们证明，对每个 $a \in I$ 和 $1 \le j \le m$，

$$
a x^{j-1} w \in \lambda(a) x^{j-1} w + U_{j-1}.
$$

当 $j = 1$ 时，这即为 $aw = \lambda(a) w$。设它对 $j$ 和所有 $a \in I$ 成立，则 $a x^j w = x(a x^{j-1}w) + [a, x] x^{j-1} w$。第一项属于 $x(\lambda(a) x^{j-1}w + U_{j-1}) \subseteq \lambda(a) x^j w + U_j$。由对 $I$ 中元素 $[a, x]$ 的命题，第二项属于 $U_j$。由此对 $j + 1$ 的命题成立。

所以每个 $a \in I$ 都把 $U$ 映入 $U$，且它在基 $w, \dots, x^{m-1}w$ 下的矩阵是上三角矩阵，每个对角元都是 $\lambda(a)$。因此 $\operatorname{tr}(a|_U) = m\lambda(a)$。现在将其用于 $[a, x] \in I$。$a$ 和 $x$ 都把 $U$ 映入 $U$，所以 $[a, x]|_U = a|_U x|_U - x|_U a|_U$ 的迹是 $0$。因此 $m\lambda([a, x]) = 0$。由于 $k$ 的特征为 $0$，且 $m \ge 1$ 在 $k$ 中，故 $m \ne 0$，从而 $\lambda([a, x]) = 0$。
:::

该定理要求特征值存在，因此我们在 $\mathbb{C}$ 上工作。下一个结果是**李氏定理**。

::: theorem thm:nsol-lie (李定理)
设 $V \ne 0$ 是 $\mathbb{C}$ 上的有限维向量空间，$L$ 是 $\mathfrak{gl}(V)$ 的可解子代数。则 $L$ 有公共特征向量：存在 $v \ne 0$∈$V$ 和线性映射 $\lambda \colon L \to \mathbb{C}$，使得对每个 $x \in L$ 有 $xv = \lambda(x) v$。
:::

::: proof
对 $\dim L$ 作归纳。若 $L = 0$，则取任意 $v \ne 0$ 并令 $\lambda = 0$ 即可。设 $\dim L \ge 1$，并设定理对更低维的情形成立。由于 $L$ 可解，故 $[L, L] \ne L$；否则 $L^{(i)} = L \ne 0$ 对所有 $i$ 成立。选取 $L$ 的余维为 $1$ 的子空间 $K$，使其包含 $[L, L]$。则 $K$ 是理想，因为 $[L, K] \subseteq [L, L] \subseteq K$。由 @prop:nsol-solvable-closed 知它可解。由归纳法，$K$ 有公共特征向量 $w$，且对所有 $a \in K$ 有 $aw = \lambda(a) w$。由 @lem:nsol-invariance 知，空间 $W$（即每个 $a \in K$ 都按 $\lambda(a)$ 作用的向量所构成的空间）在 $L$ 下不变，且 $w \in W$。选取 $z \in L$ 不在 $K$ 中，使得 $L = K + \mathbb{C}z$。由于 $W \ne 0$ 且 $\mathbb{C}$ 代数闭，$z|_W$ 有特征向量 $v \in W$，特征值为 $zv = cv$。于是对所有 $a \in K$ 和 $s \in \mathbb{C}$ 有 $(a + sz)v = (\lambda(a) + sc)v$。
:::

::: lean thm:nsol-lie
:::

证明用到了 $\mathbb{C}$ 的两个性质：在引理中用到其特征为 $0$，在求 $z$ 的特征向量时用到它是代数闭的。因此，该证明适用于每个特征为 $0$ 的代数闭域。@fig:nsol-lie-eigenvector 展示了最后一步。

::: figure fig:nsol-lie-eigenvector {fig=a9-nsol-lie-eigenvector width=0.85}
@thm:nsol-lie 证明的最后一步。在 $V$ 中，$W$ 是理想 $K$ 中每个 $a$ 都按数 $\lambda(a)$ 作用的空间。不变性引理说明 $z$ 把 $W$ 映入自身。于是，$v$ 是 $z$ 的属于 $W$ 的特征向量，从而也是 $L = K + \mathbb{C}z$ 的公共特征向量。
:::

::: example ex:nsol-lie-r2 (对具有 $[x, y] = y$ 的代数进行验证的过程如下：)
设 $L$ 有基 $x, y$，满足 $[x, y] = y$，并令它按 $\operatorname{ad}$ 作用于自身。在基 $x, y$ 下，

$$
\operatorname{ad} x = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}, \qquad \operatorname{ad} y = \begin{pmatrix} 0 & 0 \\ -1 & 0 \end{pmatrix}.
$$

这里 $[L, L] = \mathbb{C} y$ 的余维为 $1$，所以 $K = \mathbb{C} y$。对 $K$ 的公共特征向量 $w = y$，有 $\lambda(y) = 0$。空间 $W$ 是 $\operatorname{ad} y$ 的核，即直线 $\mathbb{C} y$。由引理知，它在 $\operatorname{ad} x$ 下不变，因为 $[x, y] = y$。因此 $z = x$ 在 $W$ 中有特征向量 $v = y$，特征值为 $1$。公共特征向量是 $y$，满足 $\lambda(x) = 1$ 和 $\lambda(y) = 0$。
:::

当特征值为有理数时，该证明是一个算法。

::: algorithm alg:nsol-common-eigenvector (按李氏证明的步骤得到公共特征向量)
输入：可解李代数 $L \subseteq \mathfrak{gl}_n(\mathbb{Q})$ 的一组基，以及 $\mathbb{Q}^n$ 的子空间 $W$ 的一组基，满足 $L$ 把它映入自身，且初始时 $W = \mathbb{Q}^n$。输出：$L$ 在 $W$ 中的公共特征向量，或报告 $[L, L] = L$ 或某个特征值不是有理数。

1. 若 $L = 0$，则返回 $W$ 的第一个基向量。
2. 求 $[L, L]$ 的一组基。若其有 $\dim L$ 个元素，则报告 $L$ 不可解。
3. 将其扩充为 $L$ 的一组基。设 $K$ 是除最后一个向量 $z$ 外其余向量的张成空间；它包含 $[L, L]$。
4. 对 $K$ 和 $W$ 运行算法，得到 $w$，满足对每个 $a \in K$ 有 $aw = \lambda(a)w$。
5. 解线性方程组 $aw' = \lambda(a)w'$，求 $a$ 用 $K$ 中的基和 $W$ 中的 $w'$ 表示的式子。由此得到权空间 $W'$ 的一组基。验证 $z$ 把 $W'$ 映入 $W'$。
6. 取 $u \ne 0$∈$W'$。求 $u, zu, z^2u, \dots$ 中的第一个关系式 $m(z)u = 0$。用有理根检验法求出 $m$ 的有理根 $c$。返回 $q(z)u$，其中 $q = m/(t - c)$。
:::

在第 6 步，$q(z)u \ne 0$，因为 $q$ 的次数小于 $m$，且 $(z - c)q(z)u = m(z)u = 0$。由 @lem:nsol-invariance 知，第 5 步的检验在 $\mathbb{Q}$ 上绝不会失败。

```go file=examples/A9/series/series.go region=common-eigenvector
if len(l) == 0 {
    return w[0], nil // L = 0
}
d := BracketSpace(l, l)
if len(d) == len(l) {
    return nil, ErrNotSolvable
}
all := Basis(append(append([]Mat{}, d...), l...))
// K is an ideal of codimension 1.
k, z := all[:len(all)-1], all[len(all)-1]
u, err := lieStep(k, w) // a common eigenvector of K
if err != nil {
    return nil, err
}
ws := weightSpace(k, u, w)
for _, x := range ws { // the invariance lemma
    if !inSpan(ws, z.Apply(x)) {
        return nil, ErrNotInvariant
    }
}
return eigenvectorIn(z, ws)
```

::: corollary cor:nsol-triangular (可解代数是三角的) {lean="none: the flag form of Lie's theorem; Mathlib gives a common eigenvector, not a full flag"}
设$V$在$\mathbb{C}$上维数为$n \ge 1$。

1. 若$L \subseteq \mathfrak{gl}(V)$可解，则存在一个旗$0 = V_0 \subset V_1 \subset \dots \subset V_n = V$，使得对每一个$x \in L$和每一个$i$都有$x V_i \subseteq V_i$。在适于该旗的基底下，$L$中的每一个元素都是上三角矩阵。
2. 若$L$是维数为$n$的$\mathbb{C}$上的可解李代数，则存在理想$0 = L_0 \subset L_1 \subset \dots \subset L_n = L$满足$\dim L_i = i$。
:::

::: proof
1. 对$n$归纳。由利叶定理得到一个公共特征向量$v_1$，且$V_1 = \mathbb{C}v_1$在$L$下不变。在$V/V_1$上诱导的映射构成$\mathfrak{gl}(V/V_1)$中的一个可解子代数，它是$L$在@prop:nsol-solvable-closed下的像。由归纳法，它有不变旗，而$V$中的原像给出$V$的旗。
2. 像$\operatorname{ad} L \subseteq \mathfrak{gl}(L)$是可解的。把$V = L$代入第一部分，得到一组子空间旗$L_i$，使得对每一个$x \in L$都有$[x, L_i] \subseteq L_i$。它们都是理想。
:::

两个可交换的算子$S$和$T$张成一个阿贝尔李代数，因而是可解李代数。对它应用@thm:nsol-lie和@cor:nsol-triangular得到 A2，应用@prop:inv-common-eigenvector和@prop:inv-simultaneous-triangular（在$\mathbb{C}$上）得到相应结论。这里引理指的是：$T$把$S$的每个特征子空间映入自身。

::: corollary cor:nsol-derived-nilpotent (导出代数是幂零的) {lean="none: needs the flag form of Lie's theorem, which Mathlib does not state"}
设$L$是$\mathbb{C}$上的有限维可解李代数。则$[L, L]$是幂零的。
:::

::: proof
把@cor:nsol-triangular的第一部分用于可解代数$\operatorname{ad} L \subseteq \mathfrak{gl}(L)$，可知存在$L$的一组基，使每个$\operatorname{ad} x$都是上三角矩阵。两个上三角矩阵的括号运算是严格上三角矩阵，如@sec:nsol-opening和$\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$所示。因此，对每个$u \in [L, L]$，$\operatorname{ad}_L u$都是严格上三角矩阵，从而是幂零的。$\operatorname{ad}_L u$在$[L, L]$上的限制也是幂零的。由@thm:nsol-engel可知，$[L, L]$是幂零的。
:::

例如$[\mathfrak{b}_n, \mathfrak{b}_n] = \mathfrak{n}_n$是幂零的。其逆命题在每个域上成立。若$[L, L]$是幂零的，则由@prop:nsol-nilpotent-solvable它可解。此外，$L/[L, L]$是阿贝尔的，因此由@prop:nsol-solvable-closed，$L$可解。

::: corollary cor:nsol-irreducible-one (可解代数的不可约模) {lean="none: needs Lie's theorem over an algebraically closed field in the form of irreducible modules; Mathlib does not state it"}
设$L$是$\mathbb{C}$上的可解李代数，$V$是有限维不可约$L$-模。则$\dim V = 1$。
:::

::: proof
$L$在$\mathfrak{gl}(V)$中的像是可解的（由@prop:nsol-solvable-closed）。由@thm:nsol-lie可知，它有一个公共特征向量$v$。直线$\mathbb{C}v$是非零子模，所以它就是$V$。
:::

::: check chk:nsol-lie
1. 求$\mathfrak{b}_2$作用于$\mathbb{C}^2$的全部公共特征向量。
2. 在@lem:nsol-invariance的证明中，为什么$[a, x]|_U$的迹等于$0$？
3. 当$L = \mathfrak{gl}_2(\mathbb{C})$时，$[L, L]$是幂零的吗？为什么@cor:nsol-derived-nilpotent不适用？
:::
