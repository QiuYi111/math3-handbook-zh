---
title: 分解的长度
---

## Schanuel的引理

::: proposition prop:resl-schanuel (Schanuel的引理) {lean="none: the proof is long and is left to a later pass"}
设$0 \to K \to P \to M \to 0$和$0 \to K' \to P' \to M \to 0$是阿贝尔范畴中的精确序列，其中$P$和$P'$是投射对象。则$K \oplus P' \cong K' \oplus P$。
:::

这是**Schanuel引理**。证明把两边与一个对象比较，即在@fig:resl-schanuel中，$P$和$P'$在$M$上的拉回。@exr:resl-schanuel要求的就是它。

::: figure fig:resl-schanuel {fig=a10-resl-schanuel width=0.95}
两个满射的拉回$W$。彩色行和彩色列都正合，并以投射对象结尾，所以都分裂。因此$W \cong K' \oplus P$且$W \cong K \oplus P'$。
:::

## 维度

::: definition def:resl-syzygy (合冲) {lean="none: the definition is left to a later pass, with the results that use it"}
设$P$是$M$的一个投射分解。对$n \geq 2$，令$\Omega_0(P) = M$、$\Omega_1(P) = \ker \varepsilon$和$\Omega_n(P) = \ker d_{n-1}$。对于模，$\Omega_n(P)$是$M$在分解$P$中的第$n$个**syzygy模**。
:::

所有$n \geq 0$的行$0 \to \Omega_{n+1}(P) \to P_n \to \Omega_n(P) \to 0$都正合。对于@eq:resl-over-z4，每个合冲都是$\mathbb{Z}/2$。

::: definition def:resl-dimension (射影维数和单射维数)
**投射维数**$\operatorname{pd} M$是使得$M$有长度至多为$n$的投射分解的最小$n \geq 0$。**内射维数**$\operatorname{id} M$是使得$M$有长度至多为$n$的内射分解的最小$n \geq 0$。如果不存在这样的$n$，则维数为$\infty$。
:::

::: lean def:resl-dimension
:::

所以$\operatorname{pd} M = 0$当且仅当$M$是投射的，且$\operatorname{pd} 0 = 0$。一个短分解给出上界。下一个定理说明，一个分解就能决定。

::: theorem thm:resl-syzygy (一个分解就能决定) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{A}$是一个有足够射影对象的阿贝尔范畴，$M$是其中的一个对象，$n \geq 0$。下列条件等价。

1. $\operatorname{pd} M \leq n$.
2. $\Omega_n(P)$对$M$的某个投射分解$P$是投射的。
3. $\Omega_n(P)$对$M$的每一个投射解析$P$都是投射的。
:::

::: proof
1 蕴含 2。取一个长度至多为 $n$ 的解析折衷 $P$。满射 $P_n \to \Omega_n(P)$ 的核是 $\Omega_{n+1}(P)$，它是 $P_{n+1} = 0$ 的商。因此 $\Omega_n(P) \cong P_n$。

*2 推出 1。当 $n = 0$ 时，对象 $M$ 是它自身的投射分解。当 $n \geq 1$ 时，序列 $0 \to \Omega_n(P) \to P_{n-1} \to \cdots \to P_0 \to M \to 0$ 是长度至多为 $n$ 的投射分解。

*3 推出 2，因为分解总是存在。

*2 推出 3。若存在投射对象 $A$ 和 $A'$，使 $X \oplus A \cong X' \oplus A'$ 成立，就称两个对象 $X$ 和 $X'$ *稳定等价*。设 $P$ 和 $P'$ 是两个投射分解，它们的合冲模分别为 $\Omega_i$ 和 $\Omega'_i$。我们用归纳法证明 $\Omega_i$ 和 $\Omega'_i$ 稳定等价。这在 $i = 0$ 时成立。设 $\Omega_i \oplus A \cong \Omega'_i \oplus A'$，把这个对象记为 $Z$。序列 $0 \to \Omega_{i+1} \to P_i \oplus A \to Z \to 0$ 和 $0 \to \Omega'_{i+1} \to P'_i \oplus A' \to Z \to 0$ 是正合的，中间项都是投射模。由 @prop:resl-schanuel，得 $\Omega_{i+1} \oplus P'_i \oplus A' \cong \Omega'_{i+1} \oplus P_i \oplus A$。所以结论对 $i + 1$ 成立。若 $\Omega_n$ 是投射模，则 $\Omega'_n$ 是投射模 $\Omega_n \oplus A$ 的直和项，所以也是投射模。
:::

对偶定理对单射分解 $I$ 成立，其中用对象 $\operatorname{coker}(I^{n-2} \to I^{n-1})$ 代替 $\Omega_n(P)$。

::: example ex:resl-dimensions (三个环上的域 k)
设 $k$ 是一个域，并令每个变量在 $k$ 上的作用为零（$0$）。

1. *在 $k[x]$ 上。* 分解 $0 \to R \xrightarrow{x} R \to k \to 0$ 说明 $\operatorname{pd} k \leq 1$。对自由模而言，$x$ 的核是 $0$，所以 $k$ 不是自由模的子模，因而也不是投射模。所以 $\operatorname{pd} k = 1$。
2. *在 $k[x, y]$ 上。* Koszul 分解（@thm:proj-koszul）的长度为 $2$。它的矩阵元素为 $x$ 和 $\pm y$，所以 $- \otimes_R k$ 把所有映射都变成 $0$，而次数 $-2$ 处的上同调为 $k$。由 @prop:resl-invariant，不存在更短的分解。所以 $\operatorname{pd} k = 2$。
3. *在 $k[x]/(x^2)$ 上。* 分解 @prop:proj-periodic 的所有映射都乘上 $x$，而 $- \otimes_R k$ 把它们变成 $0$。每个次数 $-n$ 的模的上同调都是 $k$，所以 $\operatorname{pd} k = \infty$。
:::

在 $\mathbb{Z}$ 上，我们有 $\operatorname{id} \mathbb{Z} = 1$ 和 $\operatorname{id} \mathbb{Z}/n = 1$ 对 $n \geq 2$，依据是 @ex:resl-z-injective，因为这些群不是可除群。在主理想整环上，没有模的内射维数更大（@exr:resl-pid）。

## 极小自由分解

取一个局部环 $R$，它是域 $k$ 上的有限维代数，且 $R/\mathfrak{m} = k$，其中 $\mathfrak{m} = J(R)$ 是极大理想。一个有限秩自由分解 $P$ 称为*极小*的，当 $d_n(P_n) \subseteq \mathfrak{m}P_{n-1}$ 对所有 $n \geq 1$ 成立。

::: proposition prop:resl-minimal-free (极小自由分解) {lean="none: the statement uses minimal free resolutions over a local ring, which Mathlib does not have"}
设 $R$ 是这样的代数，$M$ 是有限生成模。

1. $M$ 有极小自由分解 $P$。
2. $P_n$ 的秩是 $\dim_k H^{-n}(k \otimes_R P)$。所以它只依赖于 $M$，并且在 $M$ 的任何有限秩自由分解中，项 $P'_n$ 的秩至少与之一样大。
:::

::: proof
对有限生成模 $K$，选取一些元素，使它们的像构成 $K/\mathfrak{m}K$ 的基。这些元素生成 $K$（@prop:jrad-minimal-generators），所以给出满射 $f\colon R^r \to K$。若 $f(v) = 0$，则 $v$ 在 $k^r \cong K/\mathfrak{m}K$ 中的像是 $0$，所以 $v \in \mathfrak{m}R^r$。因此 $\ker f \subseteq \mathfrak{m}R^r$，且 $\ker f$ 是 $k$ 上的有限维空间。把这一结论用于 $K = M$，再用于 $\ker \varepsilon$，再用于 $\ker d_1$，如此继续。这就得到第1部分。

在 $k \otimes_R P$ 中所有映射都是 $0$，因为 $k \otimes_R \mathfrak{m}P_{n-1} \to k \otimes_R P_{n-1}$ 是 $0$。所以 $H^{-n}(k \otimes_R P) = k \otimes_R P_n$，它的维数是 $P_n$ 的秩。由 @prop:resl-invariant，这个空间也是 $k \otimes_R P'$ 的上同调，并且是 $k \otimes_R P'_n$ 的一个子空间的商空间。
:::

::: algorithm alg:resl-minimal (极小自由分解)
输入：一个有限维局部代数 $R$，基域为 $\mathbb{F}_p$，且 $R/\mathfrak{m} = \mathbb{F}_p$，以基元素 $1, b_1, \dots, b_m$ 的乘积表给出，其中 $b_i \in \mathfrak{m}$；一个子模 $K \subseteq \mathfrak{m}R^r$ 的基；一个数 $N$。输出：$R^r/K$ 的极小分解的前 $d_1, \dots, d_N$ 个映射。

1. 对 $K$ 的基元素 $v$，把乘积 $b_iv$ 化为 $\mathfrak{m}K$ 的基。
2. 遍历 $K$ 的基。若一个元素不在 $\mathfrak{m}K$ 与之前已保留元素的张成空间中，就保留它。保留的元素是下一个基的像。
3. 用线性代数计算新映射的核。用它替换 $K$，回到步骤1，直到得到 $N$ 个映射。
:::

```go file=examples/A10/resl/resl.go region=minimal
for len(res) < n {
    span := &Span{p: a.P}
    for _, v := range k {
        for i := 1; i < a.Dim; i++ {
            span.Add(a.Scale(i, v), nil) // the span is mK
        }
    }
    d := Map{Rank: rank}
    for _, v := range k {
        if span.Add(v, nil) { // v is new modulo mK
            d.Cols = append(d.Cols, v)
        }
    }
    res = append(res, d)
    k, rank = a.Kernel(d), len(d.Cols)
}
```

::: example ex:resl-ranks (不断增长的秩)
对于 $k = \mathbb{F}_2$、$R = k[x]/(x^2)$ 和 $M = k$，程序在每一阶求出秩 $1$，如 @ex:resl-dimensions 所示。对于 $R = k[x, y]/(x^2, y^2)$，它求出秩 $1, 2, 3, 4, \dots$。理想 $\mathfrak{m}$ 的生成元是 $x$ 和 $y$，所以 $P_1 = R^2$。$(a, b) \mapsto ax + by$ 的核需要三个生成元 $(x, 0)$、$(0, y)$ 和 $(y, -x)$。@exr:resl-ranks 要求给出前十个秩，并给出证明。
:::

::: check chk:resl-length
1. $\operatorname{pd} \mathbb{Z}/6$ 在 $\mathbb{Z}$ 上和 $\mathbb{Z}/6$ 上分别是多少？
2. 设 $0 \to K \to P \to M \to 0$ 正合，其中 $P$ 是投射模，且 $\operatorname{pd} M = 3$。$\operatorname{pd} K$ 是什么？
3. 设 $R$ 如 @prop:resl-minimal-free 中所述，并设 $s \neq 0$ 属于 $R$，满足 $s\mathfrak{m} = 0$。这样的 $s$ 存在，因为 $\mathfrak{m}$ 的某次幂为 $0$。设 $P$ 为 $M$ 的极小分解。证明：没有满足 $n \geq 1$ 和 $P_n \neq 0$ 的 $d_n$ 是单射，并且 $\operatorname{pd} M$ 是 $0$ 或 $\infty$。
:::
