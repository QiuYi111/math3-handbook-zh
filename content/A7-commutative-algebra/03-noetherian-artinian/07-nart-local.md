---
title: Artinian局部环
---

结构定理把阿廷环的研究归结为局部情形。A6 定义了局部环（A6，@def:flen-local-ring），我们现在为当前情形命名。

::: definition def:nart-artinian-local (Artinian局部环)
一个**阿廷局部环**是既是阿廷环又是局部环的环。我们记作 $(A, \mathfrak{m}, k)$，其极大理想为 $\mathfrak{m}$，剩余域为 $k = A/\mathfrak{m}$。
:::

::: lean def:nart-artinian-local
:::

在阿廷局部环中，$\mathfrak{m}$ 是唯一的素理想，由 @prop:nart-primes-maximal 可知。因此 $\mathfrak{m}$ 是幂零根基，$\mathfrak{m}$ 中的每个元素都是幂零元，而 $\mathfrak{m}$ 外的每个元素都是单位。

::: proposition prop:nart-local-length (阿廷局部环的长度)
设 $(A, \mathfrak{m}, k)$ 是阿廷局部环。则对某个 $n$ 有 $\mathfrak{m}^n = 0$，每个 $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ 都是有限维的 $k$-向量空间，且
$$ \ell(A) = \sum_{i = 0}^{n - 1} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1} . $$ {#eq:nart-local-length}
:::

::: proof
由 @cor:nart-artinian-radical 和 $r = 1$ 得 $\mathfrak{m}^n = 0$。将 @lem:nart-chain-length 的证明应用于 $\mathfrak{m}_1 = \dots = \mathfrak{m}_n = \mathfrak{m}$。链 $A \supseteq \mathfrak{m} \supseteq \dots \supseteq \mathfrak{m}^n = 0$ 的各因子是空间 $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$，它们维数有限，因为 $A$ 是阿廷环。维数为 $d$ 的 $k$-向量空间，作为 $A$-模的长度为 $d$，因为它的 $A$-子模就是它的子空间。长度沿链相加（A6，@thm:flen-length-additive）。
:::

::: lean prop:nart-local-length
:::

::: example ex:nart-local-small (小阿廷局部环)
1. $k[x]/(x^n)$有$\mathfrak{m} = (x)$，每个$\mathfrak{m}^i/\mathfrak{m}^{i + 1}$的维度为$1$，对应于$i < n$，且长度为$n$。它的理想构成一条链（@exr:nart-chain）。
2. $\mathbb{Z}/p^n$ 的极大理想为 $\mathfrak{m} = (p)$，剩余域为 $\mathbb{F}_p$，长度为 $n$。
3. $k[x, y]/(x, y)^2$ 的极大理想为 $\mathfrak{m} = (x, y)$，且 $\mathfrak{m}^2 = 0$，长度为 $1 + 2 = 3$。由于 $\mathfrak{m}^2 = 0$，$\mathfrak{m}$ 的每个子空间都是理想。因此当 $k$ 为无限域时，直线 $(ax + by)$ 给出无穷多个理想（@exr:nart-square-zero）。
4. $k[x, y]/(x^2, y) \cong k[x]/(x^2)$的长度是$2$。
:::

环3和环4是平面上的厚点：它们只有一个点，即原点，但原点周围有额外的“厚度”。$\mathfrak{m}/\mathfrak{m}^2$ 的对偶空间描述的是点在哪些方向上变厚。环3在每个方向上都变厚，而环4只在 $x$-轴方向上变厚（@fig:nart-fat-points）。

::: figure fig:nart-fat-points {fig=a7-nart-fat-points width=0.95}
原点处的两个厚点。对 $k[x, y]/(x, y)^2$，空间 $\mathfrak{m}/\mathfrak{m}^2$ 以 $x, y$ 为基，点在每个方向上都变厚。对 $k[x, y]/(x^2, y)$，它以 $x$ 为基，点只在 $x$-轴方向上变厚。
:::

::: example ex:nart-length-four (长度为$4$的环)
设 $A = k[x, y]/(x^2, xy, y^3)$，它是 @fig:nart-staircase 中的环。它唯一的素理想是 $\mathfrak{m} = (x, y)$，因为 $x$ 和 $y$ 是幂零元。这里 $\mathfrak{m}/\mathfrak{m}^2$ 以 $x, y$ 为基。空间 $\mathfrak{m}^2/\mathfrak{m}^3$ 以 $y^2$ 为基，因为 $x^2 = xy = 0$，且 $\mathfrak{m}^3 = 0$。所以 $\ell(A) = 1 + 2 + 1 = 4$。这个长度也等于理想外单项式的个数；这些单项式构成 $A$ 的一组基（A4，@prop:noeth-standard-basis）。
:::

::: algorithm alg:nart-length (当 $k[x_1, \dots, x_n]/I$ 中的理想为单项式理想时，它的长度)
输入：生成 $k[x_1, \dots, x_n]$ 的真理想 $I$ 的单项式的指数向量。输出：$\ell(k[x_1, \dots, x_n]/I)$，或回答长度为无穷。

1. 对每个 $i$，在生成元中找出满足 $x_i^{b_i}$ 的最小 $b_i$。如果某个 $x_i$ 没有这样的幂，则长度为无穷。
2. 统计满足对所有 $i$ 都有 $a_i < b_i$ 的单项式 $x^a$，且这些单项式不被任何生成元整除。
:::

```go file=examples/A7/artinian/artinian.go region=length
bound := make([]int, n) // x_i^bound[i] is the least power of x_i in I
for _, g := range gens {
    for i := 0; i < n; i++ {
        pure := g[i] > 0
        for j := 0; j < n; j++ {
            pure = pure && (j == i || g[j] == 0)
        }
        if pure && (bound[i] == 0 || g[i] < bound[i]) {
            bound[i] = g[i]
        }
    }
}
total := 1
for _, b := range bound {
    if b == 0 {
        return 0, false // no power of this variable lies in I
    }
    total *= b
}
count := 0
m := make([]int, n)
for c := 0; c < total; c++ { // every monomial with m[i] < bound[i]
    for i, r := 0, c; i < n; i++ {
        m[i], r = r%bound[i], r/bound[i]
    }
    standard := true
    for _, g := range gens {
        divides := true
        for i := 0; i < n; i++ {
            divides = divides && g[i] <= m[i]
        }
        standard = standard && !divides
    }
    if standard {
        count++
    }
}
```

这个计数就是长度，因为该环是局部环，剩余域为 $k$。当每个 $x_i$ 在 $I$ 中都有幂时，唯一的素理想是 $(x_1, \dots, x_n)$，下面的 @prop:nart-finite-algebra 给出 $\ell = \dim_k$。测试得到 $(x^2, xy, y^3)$ 的值为 $4$，$(x, y)^2$ 的值为 $3$，$(x^3, y^4)$ 的值为 $12$。对于 $(x^2, xy)$，测试报告长度为无穷，就像带嵌入点的直线那样。

## 域上的有限代数

::: proposition prop:nart-finite-algebra (域上的有限代数)
设 $A$ 是域 $k$ 上的有限维 $k$-代数。则 $A$ 是阿廷环，设其极大理想为 $\mathfrak{m}_1, \dots, \mathfrak{m}_r$，则
$$ \dim_k A = \sum_{i = 1}^{r} \ell(A_{\mathfrak{m}_i}) \, [A/\mathfrak{m}_i : k] . $$ {#eq:nart-finite-algebra}
特别是 $r \le \dim_k A$。
:::

::: lean prop:nart-finite-algebra
:::

第一个命题是 A4，@prop:noeth-artinian-examples。对于公式，@thm:nart-structure 将 $A$ 分解为局部环 $A_{\mathfrak{m}_i}$，其剩余域为 $A/\mathfrak{m}_i$。$A_{\mathfrak{m}_i}$ 的合成列有 $\ell(A_{\mathfrak{m}_i})$ 个因子，每个因子都同构于 $A/\mathfrak{m}_i$。细节见 @exr:nart-finite-algebra。

对 $\mathbb{Q}[x]/(x^4 - 1)$，公式写为 $4 = 1 \cdot 1 + 1 \cdot 1 + 1 \cdot 2$。对 @ex:nart-spec-eight 的环，公式写为 $8 = 3 \cdot 1 + 1 \cdot 1 + 2 \cdot 2$。这些是 @fig:nart-spec-artinian 的长度。

最后一个结果将本章的条件并列呈现（@fig:nart-map）。

::: corollary cor:nart-discrete (Artinian环及其谱)
对于诺特环$A$，下列条件等价。

1. $A$是阿廷环。
2. $A$ 只有有限多个素理想，且它们都是极大理想。
3. $\operatorname{Spec} A$是有限且离散的。
:::

::: proof
由 @prop:nart-primes-maximal 和 @prop:nart-finite-maximal，第1部分推出第2部分。由 @cor:nart-artinian-radical 之后的论证，第2部分推出第3部分。若第3部分成立，则每个点 $\mathfrak{p}$ 都是闭点，因此由 @eq:prsp-closure-point 得 $V(\mathfrak{p}) = \{\mathfrak{p}\}$。没有素理想严格包含 $\mathfrak{p}$，所以 $\mathfrak{p}$ 是极大理想。然后由 @thm:nart-akizuki 推出第1部分。
:::

::: lean cor:nart-discrete
:::

::: figure fig:nart-map {fig=a7-nart-map width=0.95}
本章的条件。根据阿基祖基定理，阿廷环就是维数为 $0$ 的诺特环。由 @lem:nart-chain-length 可知它是有限长度的环，再由结构定理可知它是有限个阿廷局部环的乘积。
:::

去掉诺特条件后，第3部分推不出第1部分：例如，$k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ 的谱只有一个点。谱也看不出幂零元；局部环的长度可以度量它们。

::: check chk:nart-local
1. 求 $A = k[x, y]/(x^2, y^2)$ 的 $\ell(A)$ 以及 $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ 的维数。
2. $\mathbb{F}_2[x, y]/(x, y)^2$有多少个理想？
3. 维数为 $3$ 的 $\mathbb{Q}$-代数有一个极大理想，其剩余域为 $\mathbb{Q}(\sqrt[3]{2})$。这个环可能是什么？
:::
