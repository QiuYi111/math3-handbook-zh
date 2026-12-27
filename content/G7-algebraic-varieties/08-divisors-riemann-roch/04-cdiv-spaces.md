---
title: L(D) 空间
---

## 极点有界的函数

::: definition def:cdiv-space (空间 $L(D)$)
设$D$是曲线$C$上的一个除子。曲线$C$关于$D$的**黎曼-罗赫空间**是
$$ L(D) = \{ f \in k(C) : f = 0 \ \text{or} \ \operatorname{div} f + D \ge 0 \} , $$ {#eq:cdiv-space}
和 $l(D) = \dim_k L(D)$。
:::

::: lean def:cdiv-space
:::

所以$f \in L(D)$表示对所有$p$都有$\operatorname{ord}_p f \ge -n_p(D)$。系数$D$为正时，允许有一个不超过该阶的极点。系数为负时，要求有零点。由@eq:cdiv-order-rules，$L(D)$是$k$上的向量空间。

在$\mathbb{P}^1$上，空间$L(n[\infty])$由次数不超过$n$的多项式组成，因此$l(n[\infty]) = n + 1$对所有$n \ge 0$成立。在每条曲线$L(0) = k$上，这是因为没有极点的函数都是常数。若$\deg D < 0$，则$L(D) = 0$：一个非零的$f \in L(D)$将导致$0 = \deg \operatorname{div} f \ge -\deg D > 0$。

::: lemma lem:cdiv-one-step (一个点再加一点) {lean="none: this library has only the inclusion of the two spaces, not the bounds for the dimension"}
对任意除子$D$和任意点$p$，我们有$L(D) \subseteq L(D + p)$和$l(D) \le l(D + p) \le l(D) + 1$。
:::

::: proof
设$n = n_p(D)$，并设$t$是$p$处的局部参数。对$f \in L(D + p)$，函数$t^{n + 1}f$在$p$处正则。从$L(D + p)$到$k$的映射$f \mapsto (t^{n + 1}f)(p)$是线性的。其核由满足$\operatorname{ord}_p f \ge -n$的$f$组成，所以它等于$L(D)$。
:::

::: proposition prop:cdiv-bound (一个上界）{lean="none：Lean 文件中说明了从 L(D) 到 L(D + p) 的步骤，但由 deg D + 1 给出的界需要 L(D + p)/L(D) 的维数) at most 1, which needs the residue field at p equal to k"}
若$\deg D \ge -1$，则$l(D) \le \deg D + 1$。特别地，对每个除子$D$，$l(D)$都是有限的。
:::

证明是 @exr:cdiv-bound。这条线在所有这些 $D$上都成立等式。每一条其他曲线在某个 $D$处都有更小的 $l(D)$，例如在每个点（@cor:cdiv-one-pole）处有 $l(p) = 1$。

若$D - E = \operatorname{div} h$，则$f \mapsto fh$是同构$L(D) \to L(E)$，因为$\operatorname{div}(fh) + E = \operatorname{div} f + D$。所以$l(D)$仅依赖于$D$的类。

## 三次曲线的表格

::: example ex:cdiv-cubic-table ($L(nO)$的基)
设$C$为曲线$y^2 = x^3 - x$，带有$\operatorname{char} k \ne 2$。根据第8.1节，没有在$O$外极点的函数是$A(x) + B(x)y$，其在$O$处的极点阶数是$2 \deg A$与$2\deg B + 3$中的较大者。因此，$L(nO)$的单项式基为$x^i$和$x^iy$。

| $n$ | $L(nO)$ 的基 | $l(nO)$ |
| --- | --- | --- |
| $0$ | $1$ | $1$ |
| $1$ | $1$ | $1$ |
| $2$ | $1, x$ | $2$ |
| $3$ | $1, x, y$ | $3$ |
| $4$ | $1, x, y, x^2$ | $4$ |
| $5$ | $1, x, y, x^2, xy$ | $5$ |
| $6$ | $1, x, y, x^2, xy, x^3$ | $6$ |

七个单项式$1, x, y, x^2, xy, x^3, y^2$都属于$L(6O)$。这个空间的维数是$6$，所以它们之间存在一个线性关系。这个关系就是曲线的方程$y^2 = x^3 - x$。
:::

在@exr:cdiv-genus-one-cubic中我们将这一思路倒过来：由各维数$l(nO) = n$求出三次曲线的方程。同样的计数对@ex:cdiv-hyperelliptic-model中所有满足$\deg h = 2m + 1$的曲线$y^2 = h(x)$都适用。

::: algorithm alg:cdiv-rr-basis ($L(nO)$对于$y^2 = h(x)$的基)
输入：多项式$h$的奇次数$e = 2m + 1$（该多项式只有单根），以及$n \ge 0$。输出：$L(nO)$的一个基，按在$O$处的极点阶排列。

1. 列出满足$i \ge 0$和$2i \le n$的函数$x^i$。
2. 列出满足$i \ge 0$和$2i + e \le n$的函数$x^iy$。
3. 按极点阶数$2i$和$2i + e$将两个列表合并排序。
:::

```go file=examples/G7/divisors/divisors.go region=basis
// Monomial is the function x^I y^J, with J = 0 or 1.
type Monomial struct{ I, J, Pole int }

// Basis returns a basis of L(nO) for y^2 = h(x) with deg h = e odd. The
// functions are ordered by the order of their pole at O.
func Basis(e, n int) []Monomial {
    var r []Monomial
    for j := 0; j <= 1; j++ {
        for i := 0; 2*i+e*j <= n; i++ {
            r = append(r, Monomial{i, j, 2*i + e*j})
        }
    }
    sort.Slice(r, func(a, b int) bool { return r[a].Pole < r[b].Pole })
    return r
}
```

在$O$之外没有极点的函数是$A(x) + B(x)y$，因为$k[x, y]/(y^2 - h)$是仿射部分的坐标环。所列函数的极点阶各不相同，因此它们线性无关，并且$A$与$B$的首项无法抵消。这就证明了输出构成一组基。出现的极点阶是从$2m + 1$开始的所有偶数和所有奇数。缺少的$m$个奇数是$1, 3, \dots, 2m - 1$，并且
$$ l(nO) = n + 1 - m \qquad \text{for } n \ge 2m . $$ {#eq:cdiv-hyperelliptic-count}
当$m = 2$时，对$n = 0, \dots, 6$的维数为$1, 1, 2, 2, 3, 4, 5$。程序的检验用另一种方式核对这些数。它们计算由所有满足$2i + ej \le n$和$j \le 3$的$x^iy^j$在$\mathbb{F}_{101}$上超过$n$个点处的取值所组成的矩阵的秩。若$L(nO)$中的函数在$n$处以上取零，则它不是$0$，因此这个秩为$l(nO)$。

## 线性系统与映射

设 $l(D) \ge 1$。每一个非零的 $f \in L(D)$ 给出有效除子 $\operatorname{div} f + D$，并且它给出了类 $D$ 中的所有有效除子。两个函数若给出相同的除子，则当且仅当它们相差一个常数因子。因此，该集合
$$ |D| = \{ E \ge 0 : E \sim D \} $$ {#eq:cdiv-linear-system}
是一个维数为$l(D) - 1$的射影空间。它是$D$的*完全线性系*。$p$若位于$|D|$中每个除子上，就是$|D|$的*基点*。由$L(D - p)$的定义，这意味着$L(D - p) = L(D)$。所以，当且仅当对每个$p \in C$都有$l(D - p) = l(D) - 1$时，$|D|$没有基点。

$L(D)$的一组基$f_0, \dots, f_r$给出有理映射
$$ \varphi_D : C \to \mathbb{P}^r , \qquad p \mapsto [f_0(p) : \dots : f_r(p)] , $$ {#eq:cdiv-map}
由@prop:cdiv-extend可知它是态射。换一组基只会使它相差一个射影变换。它的像不落在超平面内，因为$f_i$线性无关。

假设$|D|$没有基点。设$p \in C$、$n = n_p(D)$，并设$t$是$p$处的局部参数。函数$g_i = t^nf_i$在$p$处正则，且它们不会全部在$p$处为$0$。因此在$p$附近$\varphi_D = [g_0 : \dots : g_r]$。对线性形式$\sum a_iX_i \ne 0$和$f = \sum a_if_i$，有$\operatorname{ord}_p \sum a_ig_i = \operatorname{ord}_p f + n$。因此
$$ \text{the hyperplane } \sum a_iX_i = 0 \text{ cuts out the divisor } \operatorname{div} f + D \text{ of } |D| . $$ {#eq:cdiv-hyperplanes}

::: example ex:cdiv-maps (三个映射)
对于$\mathbb{P}^1$和$d \ge 1$上的$D = d[\infty]$，该映射为$t \mapsto [1 : t : \dots : t^d]$，其像是次数为$d$的有理正规曲线。在$y^2 = x^3 - x$上，除子$2O$给出$[1 : x]$，这是到$\mathbb{P}^1$的次数为$2$的映射。除子$3O$给出$[1 : x : y]$。这就是该平面三次曲线本身，而$|3O|$的除子是它的直线截线。
:::

$\varphi_D$在什么情况下是其像上的同构？可能有两种出错方式：两个点可能有相同的像；映射也可能在某点导数为$0$，如$0$处$t \mapsto (t^2, t^3)$的情形。

::: lemma lem:cdiv-closed-embedding (嵌入性检验) {lean="none: Mathlib has no morphisms from a smooth projective curve to P^r and no criterion for isomorphisms of curves, so this test has no statement there"}
设$\varphi : C \to \mathbb{P}^r$为单射态射。假设对每个$p \in C$，存在$\mathbb{P}^r$上的有理函数$g$，它在$\varphi(p)$处正则且满足$\operatorname{ord}_p(\varphi^*g) = 1$。则$C' = \varphi(C)$是光滑射影曲线，且$\varphi : C \to C'$是同构。
:::

::: proof
像$C'$是闭的（@cor:mrat-image）且不可约。由于$\varphi : C \to C'$的所有纤维都是单点，$\varphi$是有限态射（@prop:vdim-finite-fibres）。$C'$中的每个点都有一个仿射开邻域$V \subseteq C'$，使得$\varphi^{-1}(V)$是仿射的，且$B = k[\varphi^{-1}(V)]$是$A = k[V]$上的有限生成模。由于$\varphi$是满射，$A \to B$是单射，于是我们将$A$看作$B$的子环。我们来证明$A = B$。

设$q \in V$，设$\mathfrak{m}$是其在$A$中的极大理想，设$p$是$q$上方的点。如同@thm:cdiv-degree的证明中所述，$B_{\mathfrak{m}}$的极大理想对应于$q$上方的点。这样的点只有一个，因此$B_{\mathfrak{m}} = \mathcal{O}_{C,p}$。假设中的函数$\varphi^*g$是$p$处的一个一致化参数，所以$g(q) = 0$且$\varphi^*g \in \mathfrak{m}A_{\mathfrak{m}}$。因此$\mathfrak{m}B_{\mathfrak{m}}$是$\mathcal{O}_{C,p}$的极大理想，且$B_{\mathfrak{m}}/\mathfrak{m}B_{\mathfrak{m}} = k$。这就得到$B_{\mathfrak{m}} = A_{\mathfrak{m}} + \mathfrak{m}B_{\mathfrak{m}}$。由中山引理（A6，@thm:jrad-nakayama）得$B_{\mathfrak{m}} = A_{\mathfrak{m}}$。

所以模$B/A$在$A$的每个极大理想处局部化后都是$0$，且它是$0$（A7，@prop:lclz-exact-local）。于是$\varphi : \varphi^{-1}(V) \to V$是同构。这些集合$V$覆盖$C'$，且$\varphi$是双射，因此$\varphi^{-1}$是态射。曲线$C'$是光滑的，维数为$1$，因为它同构于$C$。
:::

::: proposition prop:cdiv-embedding (用$|D|$给出的嵌入) {lean="none: Mathlib 没有由 L(D) 给出的曲线到射影空间的映射 phi_D), so the embedding by a linear system has no statement there"}
设$D$是$C$上的一个除子，且
$$ l(D - p - q) = l(D) - 2 \qquad \text{for all } p, q \in C , \text{ also for } p = q . $$ {#eq:cdiv-embedding}
然后 $|D|$ 没有基点，且 $\varphi_D$ 是从 $C$ 到 $\mathbb{P}^r$ 中一条光滑射影曲线的同构映射，具有 $r = l(D) - 1$。其超平面截面的次数为 $\deg D$。
:::

证明是@exr:cdiv-embedding。$p \ne q$的条件分离点，$p = q$的条件分离方向。在三次曲线上，$2O$不满足该条件：若$p = (a, b)$且$q = (a, -b)$，则$2O - p - q \sim 0$，且$l(2O - p - q) = 1 = l(2O) - 1$。对于$3O$，条件是：对每个次数为$1$的除子$E$都有$l(E) = 1$。第8.7节直接给出这一结论。

::: check chk:cdiv-spaces
1. 在$\mathbb{P}^1$中求$L(2[0] - [1] + [\infty])$的一个基。
2. 在$y^2 = x^3 - x$中找出$L(3O - (0, 0))$和$L(4O - 2 \, (0, 0))$的一个基。
3. 这个三次曲线上的$|O|$和$|3O|$的基点分别是哪些点？
:::
