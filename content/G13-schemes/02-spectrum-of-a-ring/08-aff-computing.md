---
title: 用算法粘合分式
---

## 许多分数中的一个元素

@thm:aff-exact的证明是一个算法。它需要一个环，在其中我们可以进行计算，判断一个元素是否为$0$，并把$1$写成给定元素的组合。当$R$为$\mathbb{Z}$或$\mathbb{F}_p[x]$时，环$R$和$R/(m)$具有这种性质，因为欧几里得算法可以给出这个组合。

::: algorithm alg:aff-glue (分数中一个共同的元素)
输入：如上所述的$A = R/(m)$，以及对$i = 1, \dots, n$的$a_i, f_i \in A$。输出：元素$b \in A$，使得对所有$i$都有$b = a_i/f_i$在$A_{f_i}$中；或者输出两个分式在重叠部分不一致，或者输出集合$D(f_i)$不覆盖$\operatorname{Spec} A$。

1. 找出满足以下条件的最小$N \ge 0$：对所有$i, j$，在$A$中都有$(f_if_j)^N(a_if_j - a_jf_i) = 0$。若不存在，则两个分式不同。
2. 找出满足以下条件的$c_1, \dots, c_n$：在$A$中有$c_1f_1^{N + 1} + \dots + c_nf_n^{N + 1} = 1$。若不存在这样的元素，则这些集合不覆盖。
3. 返回 $b = \sum_i c_ia_if_i^N$。
:::

这对应@eq:aff-glued，其中$r = 1$。第一步中的搜索是有限的。当$m = 0$时，环是整环，所以$N \le 1$就足够了；只有当某个$f_i$是$0$时，才需要$N = 1$。当$m \ne 0$时，设$e$是$m$的因式分解中最大的指数。对$m$中的每个素数幂$q^s$：若$q$整除$f$，则元素$f^e$模$q^s$为$0$；否则它是单位。所以，若$f$的某个幂消去$A$中的元素，则$f^e$就能消去它，于是$N \le e$就足够了。程序不对$m$作因式分解。它在一个固定界限`limit`处停止：当$m = 0$时该界限为$1$，当$m \ne 0$时为$62$。对于小于$2^{63}$的整数和次数不超过$62$的多项式，有$e \le 62$。在程序中，$d$是$m$与幂$f_i^{N + 1}$的最大公因数。

```go file=examples/G13/spec/spec.go region=glue
for N = 0; !A.agree(a, f, N); N++ { // (f_i f_j)^N (a_i f_j - a_j f_i) = 0 for all i, j
    if N == limit {
        return b, N, ErrAgree
    }
}
d, c := m, make([]E, len(f)) // d = c_0 f_0^(N+1) + ... in A
for i := range f {
    var s, t E
    d, s, t = Gcd(R, d, A.pow(f[i], N+1))
    for j := range i {
        c[j] = A.mul(s, c[j])
    }
    c[i] = A.mod(t)
}
if R.IsZero(d) {
    return b, N, ErrCover
}
u, r := R.DivMod(R.Const(1), d)
if !R.IsZero(r) {
    return b, N, ErrCover // d is not a unit
}
b = R.Const(0)
for i := range f { // b is the sum of the c_i a_i f_i^N
    b = A.mod(R.Add(b, A.mul(A.mul(u, c[i]), A.mul(a[i], A.pow(f[i], N)))))
}
return b, N, nil
```

::: example ex:aff-glue-z12 (在两点上粘合)
在$\operatorname{Spec}\mathbb{Z}/12$上，在$D(2)$上取$1/2$，在$D(3)$上取$1/3$。重叠部分是$D(6) = \varnothing$，所以分式在那里一致。但$a_1f_2 - a_2f_1 = 3 - 2 = 1$在$\mathbb{Z}/12$中不是$0$。它被$6^2 = 0$消去，而不被$6$消去，所以$N = 2$。关于三次幂的关系式是$2 \cdot 2^3 + 7 \cdot 3^3 = 205 = 1$。所以
$$ b = 2 \cdot 1 \cdot 2^2 + 7 \cdot 1 \cdot 3^2 = 71 = 11 . $$
验证：$11 \cdot 2 = 22 = 1$在$\mathbb{Z}/3 = A_2$中，且$11 \cdot 3 = 33 = 1$在$\mathbb{Z}/4 = A_3$中。在有限离散谱上，粘合就是中国剩余定理。
:::

## 曲线在纤维中的点

第二个程序求出素数$p$上$V(I) \subseteq \operatorname{Spec}\mathbb{Z}[x]$的点。A7 对一个多项式用试除法（@alg:prsp-fibre-zx）做了这件事。有多个多项式时，我们对曲线取交。

::: algorithm alg:aff-arithmetic-plane (曲线在$\mathbb{Z}$上的点)
多项式 $F_1, \dots, F_n \in \mathbb{Z}[x]$ 和一个素数 $p$。输出：$V(F_1, \dots, F_n)$在$p$上的点 $(p, g)$，每个点带有其次数 $\deg g$ 和其重数，或回答整个纤维属于该集合。

1. 计算 $h$ 与 $\bar F_1, \dots, \bar F_n$ 在 $\mathbb{F}_p[x]$ 中的最大公约数。若 $h = 0$，则整个纤维在该集合中。
2. 因式分解$h$。每个不可约因式$\bar g$对应一个点，且它在$h$中的指数是其重数。
:::

```go file=examples/G13/spec/spec.go region=fibre
R := Poly{p}
var h []int // a generator of the image of I in F_p[x]
for _, f := range eqs {
    h, _, _ = Gcd(R, h, R.Reduce(f))
}
factors, ok := zx.FibreZx(h, p) // the irreducible factors of h, by trial division
var out []Point
for _, g := range factors {
    out = append(out, Point{P: p, G: g.G, Deg: g.G.Deg(), Mult: g.Mult})
}
return out, ok
```

对于$x^2 + 1$以及不超过$29$的质数，输出有三种形式。

| $p$ | $V(x^2 + 1)$在$p$上的点 | 次数 | 重数 |
| --- | --- | --- | --- |
| $2$ | 一：$(2, x + 1)$ | $1$ | $2$ |
| $5$, $13$, $17$, $29$ | 两，用于 $p = 13$：$(13, x + 5)$ 和 $(13, x + 8)$ | $1$ | $1$ |
| $3$, $7$, $11$, $19$, $23$ | 一：$(p, x^2 + 1)$ | $2$ | $1$ |

对于所有$p < 100$，度数乘以重数的和为$2$，正如@prop:aff-fibre-degree所述，这些情况正是高斯素数在@sec:aff-fibres中给出的情形。

结合$x^2 + 1$和$2x - 1$，该程序找到点$(5, x - 3)$，且不找到其他点$p < 200$。这与@sec:aff-nilpotents中的环$\mathbb{Z}/5$一致。对于$x^2 + 1$和$x - 7$，它找到位于$2$和$5$上的点，两者具有重数$1$。此处环为$\mathbb{Z}[x]/(x^2 + 1, x - 7) = \mathbb{Z}/50$，因为$7^2 + 1 = 50$。在点$5$上方的茎是$\mathbb{Z}/25$。因此曲线在此处相切，而程序未能察觉：增厚方向是$\mathbb{Z}$，而非纤维方向。

::: check chk:aff-computing
1. 在$\operatorname{Spec}\mathbb{Z}/6$上粘贴$1/2$，在$D(2)$上粘贴$1/3$，并在$D(3)$上粘贴。算法使用了哪一种$N$？
2. 为什么@alg:aff-glue拒绝在$\operatorname{Spec}\mathbb{Z}$上接受$a_1/4$和$a_2/6$，即使它们相等？
3. 求$V(x^2 - 2)$在$2$、$3$和$7$上的点，并给出其次数与重数。
4. 求曲线$x^2 + 1 = 0$与$x = 3$交点处的环。曲线在哪些素数处相交？
:::
