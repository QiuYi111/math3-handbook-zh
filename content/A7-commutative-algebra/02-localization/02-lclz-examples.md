---
title: 在元素处及在素理想处的局部化
---

有两种乘法集会反复出现：一个元素的所有幂，以及一个素理想的补集。

::: definition def:lclz-away (在元素处的局部化)
设 $f \in A$ 和 $S = \{1, f, f^2, \dots\}$。环 $A_f = S^{-1}A$ 是环 $A$ 在元素 $f$ 处的局部化。其元素是分数 $a/f^n$。
:::

::: lean def:lclz-away
:::

若$f$是幂零元，即$f^n = 0$，则$0 \in S$且$A_f = 0$。@exr:lclz-nilpotent证明了逆命题。环$A_f$也可以再多加一个变量来给出呈现。

::: proposition prop:lclz-away-quotient (把一个元素取倒数)
对$f \in A$，存在同构$A[x]/(fx - 1) \to A_f$，它在$A$上就是典范映射，并把$x$送到$1/f$。
:::

::: lean prop:lclz-away-quotient
:::

证明用到@exr:lclz-away-quotient。在$B = A[x]/(fx - 1)$中，$f$所在的类是单位，逆元为$x$，因此由@thm:lclz-universal得到反方向的映射。所以$k[x]_x \cong k[x, y]/(xy - 1)$，即双曲线环，以及$k[x, y]_x \cong k[x, y, z]/(xz - 1)$，空间中的一个曲面。$k[x, y]_x$的谱是$D(x)$，即去掉一条直线的平面（@fig:lclz-away），@sec:lclz-ideals证明了这一点。

::: figure fig:lclz-away {fig=a7-lclz-away width=0.55}
平面上实点的基本开集$D(x)$。移除直线$V(x)$。剩余部分上的函数环是$k[x, y]_x$，其中$x$的逆为$1/x$。
:::

若$\mathfrak{p}$是素理想，则集合$A \setminus \mathfrak{p}$是乘法集。它包含$1$；若$s, t \notin \mathfrak{p}$，则$st \notin \mathfrak{p}$，因为$\mathfrak{p}$是素理想。

::: definition def:lclz-at-prime (在素理想处的局部化)
设$\mathfrak{p}$是$A$的素理想，$S = A \setminus \mathfrak{p}$。环$A_{\mathfrak{p}} = S^{-1}A$是$A$在素理想$\mathfrak{p}$处的局部化。它的元素是分数$a/s$，其中$s \notin \mathfrak{p}$。
:::

::: lean def:lclz-at-prime
:::

$\mathfrak{p}$之外的元素就是那些在点$\mathfrak{p}$处不为零的函数。因此$A_{\mathfrak{p}}$允许所有在$\mathfrak{p}$处不为零的函数作分母。当$A = \mathbb{Z}$且$\mathfrak{p} = (p)$时，这给出$\mathbb{Z}_{(p)}$，即形如$a/b$的分数，其中$p \nmid b$，见A4（@prop:idom-local）。当环是整环且$\mathfrak{p} = (0)$时，它给出分式域。在$k[x, y]_{(x, y)}$中，分母是满足$h(0, 0) \neq 0$的多项式$h$。它的元素是在原点处有定义的有理函数。@sec:lclz-ideals找出$A_{\mathfrak{p}}$的素理想：它们是包含在$\mathfrak{p}$中的素理想。当$\mathbb{Z}_{(5)}$时，这些是$(0)$和$(5)$（@fig:lclz-z-p）。

::: pitfall
这两种记号只差一对括号。$\mathbb{Z}_2$是把$\mathbb{Z}$中的$2$取倒数，得到分数$a/2^n$。$\mathbb{Z}_{(2)}$是把$\mathbb{Z}$中所有奇数取倒数，得到分数$a/b$，其中$b$为奇数。它们只交于$\mathbb{Z}$，唯一的公共素理想是$(0)$。数论中还把$\mathbb{Z}_2$记为$2$进整数，那是第三个环，第8章会构造它。
:::

::: figure fig:lclz-z-p {fig=a7-lclz-z-p width=0.9}
$\mathbb{Z}_{(5)}$的谱在$\mathbb{Z}$的谱之上。在$\operatorname{Spec}\mathbb{Z}$的所有点中，局部化只保留闭点$(5)$和一般点$(0)$。
:::

$A$中所有非零因子构成的集合也是乘法集。**全分式环** $Q(A)$就是对这个集合$S$的局部化$S^{-1}A$。由@eq:lclz-kernel，典范映射$A \to Q(A)$是单射，并且$S$是具有这一性质的最大乘法集。当环是整环时$Q(A) = \operatorname{Frac} A$。在有限环中，每个非零因子$s$都是单位，因为$a \mapsto sa$是单射，从而也是满射。所以$Q(\mathbb{Z}/12) = \mathbb{Z}/12$。

环$\mathbb{Z}/12$有两个素理想，$(2)$和$(3)$，其局部环都很小。

::: proposition prop:lclz-z12 ($\mathbb{Z}/12$的局部环)
$(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$ 和 $(\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$。
:::

::: proof
在$(2)$时，集合$S$是奇数类。映射$\mathbb{Z}/12 \to \mathbb{Z}/4$把奇数类送到单位，所以@thm:lclz-universal给出$\psi(a/s) = as^{-1}$，它是满射。若$as^{-1} = 0$在$\mathbb{Z}/4$中，则$4 \mid a$，所以$3a = 0$在$\mathbb{Z}/12$中。因为$3 \in S$，$a/s = 0$，且$\psi$是单射。在$(3)$时，同样的论证适用于$\mathbb{Z}/3$，用的是$4 \notin (3)$消去$3$的每个倍数。
:::

::: lean prop:lclz-z12
:::

$\mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)}$ 的核是 $(4)$：$12$ 中的因子 $3$ 变为单位，仅剩下因子 $4$。同样地，$(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ 中，$p^e$ 是能整除 $n$ 的 $p$ 的最高次幂（@exr:lclz-z12）。

::: algorithm alg:lclz-zn-local ($\mathbb{Z}/n$的局部环)
输入：$n \ge 2$。输出：对每个满足$p \mid n$的素数，输出环$(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$。

1. 分解 $n$，对于每个质因数 $p \mid n$，用 $p^e \mid n$ 和 $p^{e + 1} \nmid n$ 求出其指数 $e$。
2. 报告 $\mathbb{Z}/p^e$。映射 $\mathbb{Z}/n \to (\mathbb{Z}/n)_{(p)}$ 是 $a \mapsto a \bmod p^e$。
:::

```go file=examples/A7/localize/localize.go region=zn-local
var out []Local
for _, p := range rings.PrimeFactors(n) {
    e, q := 0, 1
    for m := n; m%p == 0; m /= p {
        e, q = e+1, q*p // q = p^e is the largest power of p that divides n
    }
    out = append(out, Local{p, e, q}) // the other factors of n are units at p, so (Z/n)_(p) = Z/q
}
return out
```

这些环与由@alg:lclz-fraction构造的分式环进行比较。对于$n = 360$，两者都给出$\mathbb{Z}/8$、$\mathbb{Z}/9$和$\mathbb{Z}/5$。它们还检验了$a \mapsto (a \bmod 8, a \bmod 9, a \bmod 5)$在$\mathbb{Z}/360$上的单射性。@sec:lclz-local解释了为何一个环总是可以嵌入到其局部环的积中。

::: check chk:lclz-examples
1. 求$\mathbb{Z}_6$，即$\mathbb{Z}$在元素$6$处的局部化，作为$\mathbb{Q}$的一个子环。
2. 求 $(\mathbb{Z}/12)_4$。
3. 哪些多项式是$k[x, y]_{(x, y)}$中的单位？
:::
