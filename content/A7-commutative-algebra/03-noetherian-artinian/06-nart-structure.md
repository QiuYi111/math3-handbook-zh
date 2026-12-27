---
title: 结构定理
---

$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$，且每个因子只有一个素理想。每个阿廷环都以这种方式分解。这些因子就是第二章中谱上各点处的局部环。

::: theorem thm:nart-structure (阿廷环的结构定理)
设$A$是一个阿廷环，其极大理想为$\mathfrak{m}_1, \dots, \mathfrak{m}_r$。则自然映射
$$ A \longrightarrow A_{\mathfrak{m}_1} \times A_{\mathfrak{m}_2} \times \dots \times A_{\mathfrak{m}_r} $$ {#eq:nart-structure}
是同构，且每个$A_{\mathfrak{m}_i}$都是阿廷局部环。若$A \cong B_1 \times \dots \times B_s$，其中$B_j$是阿廷局部环，则$s = r$，并在重新编号后得到$B_i \cong A_{\mathfrak{m}_i}$。
:::

::: lean thm:nart-structure
:::

这就是**阿廷环的结构定理**。下面证明第一部分；唯一性见@exr:nart-structure-unique。

::: proof
由@cor:nart-artinian-radical，$(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$对某个$N$成立，因此$\mathfrak{m}_1^N \mathfrak{m}_2^N \cdots \mathfrak{m}_r^N = 0$。不同的极大理想互素，它们的幂也互素（A4，@lem:rcrt-coprime-product）。中国剩余定理（A4，@thm:rcrt-crt）给出
$$ A \cong A/\mathfrak{m}_1^N \times \dots \times A/\mathfrak{m}_r^N . $$
$A/\mathfrak{m}_i^N$的素理想来自$A$中包含$\mathfrak{m}_i^N$的素理想，因而就是$\mathfrak{m}_i$。所以$A/\mathfrak{m}_i^N$只有一个素理想$\mathfrak{m}_i/\mathfrak{m}_i^N$；它是局部环，且作为$A$的商环是阿廷环。

剩下要证明$A/\mathfrak{m}_i^N$与$A_{\mathfrak{m}_i}$同构。在$\mathfrak{m}_i$处局部化与有限乘积可交换。对$j \neq i$，取$s \in \mathfrak{m}_j^N$满足$s \notin \mathfrak{m}_i$。它在$A/\mathfrak{m}_j^N$上的作用为$0$，在$\mathfrak{m}_i$处成为单位，所以$(A/\mathfrak{m}_j^N)_{\mathfrak{m}_i} = 0$。在局部环$A/\mathfrak{m}_i^N$中，$\mathfrak{m}_i$之外的每个元素都是单位，所以$(A/\mathfrak{m}_i^N)_{\mathfrak{m}_i} = A/\mathfrak{m}_i^N$。因此$A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$。复合映射$A \to A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$把$a$映到它的类，所以它就是商映射。因此映射@eq:nart-structure就是上面的同构。
:::

反过来，由@prop:nart-stability第4部分关于下降链的论证，有限个阿廷环的乘积是阿廷环。所以阿廷环恰好是有限个阿廷局部环的乘积。

## 幂等元

局部环只有幂等元$0$和$1$。若$e^2 = e$，则$e(1 - e) = 0$；又$e$和$1 - e$不可能都在极大理想中，因为它们的和是$1$。其中一个因此是单位，另一个就是$0$。所以$\prod_{i = 1}^r A_{\mathfrak{m}_i}$的幂等元就是$2^r$个由 0 和 1 组成的元组。这与@prop:prsp-idempotents一致：谱是离散的，有$r$个点，有$2^r$个子集，每个子集既开又闭。

::: example ex:nart-z360 ($\mathbb{Z}/360$的幂等元)
这里$360 = 8 \cdot 9 \cdot 5$，且$\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$。在$\mathbb{Z}/8$中为$1$、在其他因子中为$0$的幂等元是$225$。确实，$225 = 28 \cdot 8 + 1$且$225 = 45 \cdot 5 = 25 \cdot 9$。同样，$280$在$\mathbb{Z}/9$中，$216$在$\mathbb{Z}/5$中。把它们相加，得到其余五个幂等元$0$、$145$、$81$、$136$、$1$（@fig:nart-structure）。
:::

::: figure fig:nart-structure {fig=a7-nart-structure width=0.7}
$\mathbb{Z}/360$的八个幂等元，对应立方体的八个顶点。从$0$出发的三条棱分别通向$225$、$280$、$216$，即因子$\mathbb{Z}/8$、$\mathbb{Z}/9$、$\mathbb{Z}/5$的幂等元。每个顶点是它在其中取值为$1$的那些因子的幂等元之和，并对$360$取模。
:::

::: algorithm alg:nart-split-zn ($\mathbb{Z}/n$的局部因子)
输入：$n \ge 2$。输出：对每个素数$p \mid n$，恰好整除$n$的素数幂$q = p^e$，以及因子$\mathbb{Z}/q$的幂等元。

1. 将 $n$分解为质数幂 $q_1, \dots, q_r$。
2. 对每个$q = q_i$，令$m = n/q$，用欧几里得算法求出满足$mu \equiv 1 \pmod q$的$u$。
3. 幂等元是$e = mu \bmod n$。它模$q$为$1$，模$m$为$0$。
4. $\mathbb{Z}/n$的$2^r$个幂等元，就是$\{e_1, \dots, e_r\}$的各子集元素之和。
:::

```go file=examples/A7/artinian/artinian.go region=split-zn
for i, q := range rings.PrimePowers(n) {
    e := 0
    for r := q; r > 1; r /= ps[i] {
        e++
    }
    m := n / q           // the product of the other prime powers
    u := inverse(m%q, q) // m u = 1 modulo q, by the Euclidean algorithm
    idem := m * u % n    // 1 modulo q and 0 modulo m
    fs = append(fs, Factor{P: ps[i], E: e, Q: q, Idem: idem})
}
```

## 模$f$的多项式环

设$k$是一个域，$f \in k[x]$是次数为$d \ge 1$的首一多项式，分解为$f = g_1^{e_1} \cdots g_r^{e_r}$，其中各因子是互异的首一不可约多项式。$k[x]/(f)$的极大理想是$(g_i)$，由中国剩余定理得
$$ k[x]/(f) \cong k[x]/(g_1^{e_1}) \times \dots \times k[x]/(g_r^{e_r}) . $$ {#eq:nart-split-poly}
因子$k[x]/(g_i^{e_i})$是局部环，其剩余域为$k[x]/(g_i)$。所以$k[x]/(f)$的形状取决于$f$在$k$上如何分解。

::: example ex:nart-x4 (三个域上的环 $k[x]/(x^4 - 1)$)
在 $\mathbb{Q}$ 上，$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，因此 $\mathbb{Q}[x]/(x^4 - 1) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$，即三个域的乘积。在 $\mathbb{F}_5$ 上，该多项式有四个根 $1, 2, 3, 4$，因此环同构于 $\mathbb{F}_5^4$。在 $\mathbb{F}_2$ 上，$x^4 - 1 = (x + 1)^4$，因此 $\mathbb{F}_2[x]/(x^4 - 1)$ 是局部环。其极大理想为 $(x + 1)$，唯一的幂等元是 $0$ 和 $1$。
:::

::: algorithm alg:nart-split-poly ($\mathbb{F}_p[x]/(f)$的局部因子)
输入：一个素数 $p$ 和一个首一多项式 $f \in \mathbb{F}_p[x]$，次数至少为 $1$。输出：@eq:nart-split-poly 的因式 $g^e$，每个因式都附带其幂等元。

1. 对 $d = 1, 2, \dots$，只要 $2d$ 不超过 $f$ 剩余部分的次数，就把每个次数为 $d$ 的首一多项式 $g$ 反复除尽。这样的 $g$ 不可约，因为次数更低的因式都已除去。
2. 如果剩余部分的次数至少为$1$，则它是不可约的，其指数为$1$。
3. 对每个因子 $q = g^e$，令 $m = f/q$。则 $e_q = m \cdot (m^{-1} \bmod q) \bmod f$ 在模 $q$ 下等于 $1$，在模 $m$ 下等于 $0$。
:::

```go file=examples/A7/artinian/artinian.go region=split-poly
rest := f
for d := 1; 2*d <= len(rest)-1; d++ {
    pd := 1
    for i := 0; i < d; i++ {
        pd *= p
    }
    for c := 0; c < pd; c++ { // every monic g of degree d; one that divides rest is irreducible
        g, e := monic(d, c, p), 0
        for {
            q, r := divmod(rest, g, p)
            if len(r) > 0 {
                break
            }
            rest, e = q, e+1
        }
        if e > 0 {
            fs = append(fs, PolyFactor{G: g, E: e})
        }
    }
}
if len(rest) > 1 { // what is left has no factor of degree at most half its own, so it is irreducible
    fs = append(fs, PolyFactor{G: rest, E: 1})
}
for i := range fs {
    q := Poly{1}
    for j := 0; j < fs[i].E; j++ {
        q = mul(q, fs[i].G, p)
    }
    m, _ := divmod(f, q, p)                                  // f = q m with q and m coprime
    _, fs[i].Idem = divmod(mul(m, invMod(m, q, p), p), f, p) // 1 modulo q and 0 modulo m
}
```

测试验证：在 $\mathbb{F}_2[x]/(x^4 - 1)$ 中，因子 $(x + 1)^4$ 的幂等元为 $1$。在 $\mathbb{F}_5$ 上，测试找到四个线性因子，它们的幂等元之和为 $1$。在 $\mathbb{F}_3$ 上，因子为 $x - 1$、$x + 1$ 和 $x^2 + 1$。次数很大时，试除法很慢。A4 第6章的伯莱坎普方法通过 $\mathbb{F}_p$ 上的线性代数运算，能更快地完成因式分解（A4，@ex:irrt-berlekamp）。

::: check chk:nart-structure
1. 将 $\mathbb{Z}/72$ 分解为局部环，并列出其幂等元。
2. $\mathbb{R}[x]/(x^2 + 1)^2$是局部的吗？$\mathbb{C}[x]/(x^2 + 1)^2$是局部的吗？
3. 求 $\mathbb{F}_5[x]/(x^4 - 1)$ 的因子 $\mathbb{F}_5[x]/(x - 1)$ 的幂等元。
:::
