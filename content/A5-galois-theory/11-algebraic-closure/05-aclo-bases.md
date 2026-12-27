---
title: 超越基与超越次数
---

超越基类似于向量空间的一组基。本节证明超越基存在、所有超越基都有相同的大小，并举例计算这个大小。

## 超越基

::: definition def:aclo-basis (超越基与超越次数)
设 $L/K$ 是一个扩张。$L/K$ 的一个**超越基**是 $B \subseteq L$ 的一个子集，它在 $K$ 上代数无关，且 $L$ 在 $K(B)$ 上代数。$L/K$ 的**超越度**，记作 $\operatorname{trdeg}_K L$，是某个超越基的基数。
:::

::: lean def:aclo-basis
:::

超越次数的定义只有在@thm:aclo-degree-invariant之后才有意义，该结果说明所有超越基都有相同的大小。一个超越基把扩张分成两部分（@fig:aclo-tower）：纯粹超越的部分$K(B)/K$（@def:aclo-pure），它同构于一个有理函数域；以及代数的部分$L/K(B)$。

::: figure fig:aclo-tower {fig=a5-aclo-tower width=0.8}
超越基$B$对应的塔$K \subseteq K(B) \subseteq L$。左：一般情形。右：$L = \mathbb{Q}(x, y, \sqrt{x^2 + y^2})$，其中$B = \{x, y\}$，并且$L$在$\mathbb{Q}(x, y)$上的次数为 2。
:::

由@lem:aclo-adjoin，代数无关集$B$是超越基，当且仅当不能再往里添加元素：每个$t \in L$都在$K(B)$上代数。所以超越基就是一个极大的代数无关集。

::: theorem thm:aclo-degree-invariant (超越基的存在性及其大小相同)
设$L/K$为一个扩张。

1. 设$S \subseteq T \subseteq L$，其中$S$在$K$上代数无关，且$L$在$K(T)$上代数。则存在超越基$B$，满足$S \subseteq B \subseteq T$。特别地，$L/K$有超越基。
2. $L/K$的任意两个超越基的基数相同。
:::

::: proof
1. 设$P$是由满足$S \subseteq A \subseteq T$的代数无关集$A$组成的集合，按包含关系排序。它包含$S$。$P$中任一链的并是无关的，因为它的有限个元素都在该链的某一个成员中。由Zorn引理（@thm:fld-zorn），$P$有极大元$B$。由@lem:aclo-adjoin和$B$的极大性，每个$t \in T \setminus B$都在$K(B)$上代数。$L$中在$K(B)$上代数的元素由@thm:fext-algebraic-subfield构成一个域。它包含$T$，因此也包含$K(T)$，且$K(T)$在$K(B)$上代数。由于$L$在$K(T)$上代数，由@thm:fext-algebraic-tower知$L$在$K(B)$上代数。最后一句取$S = \emptyset$和$T = L$。

2. 首先设$B = \{b_1, \dots, b_n\}$是一个有限的超越基，并设$c_1, \dots, c_m$是一个代数无关集$C$中的互不相同的元素。我们证明$m \leq n$。

我们对$k \leq \min(m, n)$进行归纳，证明：对$b_i$重新编号后，集合$B_k = \{c_1, \dots, c_k, b_{k+1}, \dots, b_n\}$是超越基。当$k = 0$时，它就是$B$。假设对$k < \min(m, n)$成立。由@lem:aclo-adjoin，元素$c_{k+1}$在$K(B_k)$上代数，而在$K(c_1, \dots, c_k)$上超越。设$D \subseteq \{b_{k+1}, \dots, b_n\}$是使$c_{k+1}$在$K(c_1, \dots, c_k, D)$上代数的（按包含关系）最小的集合。它非空。重新编号，使$b_{k+1} \in D$。由$D$的选取，$c_{k+1}$在$K(c_1, \dots, c_k, D \setminus \{b_{k+1}\})$上超越。由@prop:aclo-exchange，$b_{k+1}$在$K(B_{k+1})$上代数。

所以$B_k$的每个元素都在$K(B_{k+1})$上代数，并且由第1部分的论证，$L$在$K(B_{k+1})$上代数。还剩下要证$B_{k+1}$无关。取$R = B_{k+1} \setminus \{c_{k+1}\} = B_k \setminus \{b_{k+1}\}$。作为$B_k$的子集，它是无关的。若$c_{k+1}$在$K(R)$上代数，则$b_{k+1}$在$K(R \cup \{c_{k+1}\})$上代数，从而也在$K(R)$上代数，这与$B_k$无关矛盾。所以$c_{k+1}$在$K(R)$上超越，由@lem:aclo-adjoin知$B_{k+1} = R \cup \{c_{k+1}\}$无关。

若$m > n$，则归纳进行到$k = n$，此时$B_n = \{c_1, \dots, c_n\}$是超越基。于是$c_{n+1}$在$K(c_1, \dots, c_n)$上代数，这与$C$无关矛盾。所以$m \leq n$。因此任何无关集至多有$n$个元素。于是其他每个超越基$C$都是有限的，且$|C| \leq n$，再由对称性得$n \leq |C|$。

现在设$B$和$C$是两个无限超越基。每个$b \in B$都在$K(C)$上代数，因此它在某个有限的$C_b \subseteq C$上代数，该有限集记为$K(C_b)$。令$C' = \bigcup_{b \in B} C_b$。于是$B \subseteq \operatorname{cl}(C')$，所以$L$在$K(C')$上代数。若某个$c \in C$不在$C'$中，则$c$会在$K(C')$上代数，这与$C$无关矛盾。所以$C = C'$是$|B|$个有限集合的并，由@thm:crd-union-bound得$|C| \leq |B| \cdot \aleph_0$。由于$B$无限，有$|B| \cdot \aleph_0 = |B|$（@prop:crd-max），因此$|C| \leq |B|$。由对称性有$|B| \leq |C|$，再由Schröder–Bernstein定理（@thm:schroeder-bernstein）得$|B| = |C|$。
:::

::: lean thm:aclo-degree-invariant
:::

第1部分是@thm:fld-basis-exists在“向量空间构造基”上的对应版本。

## 计算超越次数

::: example ex:aclo-trdeg (超越次数)
1. $\operatorname{trdeg}_K K(x_1, \dots, x_n) = n$，以$\{x_1, \dots, x_n\}$为超越基。
2. $L/K$是代数扩张，当且仅当$\operatorname{trdeg}_K L = 0$；此时超越基为空集。所以$\operatorname{trdeg}_{\mathbb{Q}} \overline{\mathbb{Q}} = 0$和$\operatorname{trdeg}_{\mathbb{F}_p} \overline{\mathbb{F}}_p = 0$。
3. 设$L = \mathbb{Q}(x, y, z)$，其中$z = \sqrt{x^2 + y^2}$。则$\{x, y\}$是超越基，因为$z$是$Z^2 - x^2 - y^2$在$\mathbb{Q}(x, y)$上的根。所以$\operatorname{trdeg}_{\mathbb{Q}} L = 2$。集合$\{x, z\}$也是超越基，因为$y$是$Y^2 - (z^2 - x^2)$的根；同理，$\{y, z\}$也是超越基。
4. $\mathbb{Q}(e, e^2) = \mathbb{Q}(e)$的超越次数为1，因为由@prop:aclo-hermite-lindemann可知$e$是超越元。
5. $\mathbb{Q}(e, \pi)$的超越次数为1或2。猜想它是2（见注释）。
6. 圆的函数域（@prop:aclo-circle）是$\mathbb{Q}(x, y)$，其中$x$是超越元，且$y^2 = 1 - x^2$。其超越次数为1，超越基是$\{x\}$。
:::

由定理的第1部分，若$L$由$n$个元素生成，则其超越次数不超过$n$；若恰好等于$n$，则这$n$个元素构成超越基。

在特征为0的情形有一个实用的判别法，要用到雅可比矩阵$J = (\partial f_i/\partial x_j)$。

::: remark rem:aclo-jacobian (雅可比判别法)
设$K$的特征为0，且$f_1, \dots, f_m \in K[x_1, \dots, x_n]$。则$\operatorname{trdeg}_K K(f_1, \dots, f_m)$等于雅可比矩阵$J$在$K(x_1, \dots, x_n)$上的秩。这里不证明。其中一个方向用链式法则。假设$F(f_1, \dots, f_m) = 0$，其中$F$非零且次数最低。则向量$(\partial F/\partial y_i)(f_1, \dots, f_m)$非零，且$J$左乘它等于零。$J$在一点的秩不超过它在$K(x_1, \dots, x_n)$上的秩，并且在离开一个真超曲面后处处相等。所以在几个随机点上取到的最大秩，以高概率等于超越次数。
:::

该软件包在五个固定点上，在$\mathbb{Q}$上精确计算秩。

```go file=examples/A5/transcend/transcend.go region=jacobian
// Term is a monomial c x_1^e_1 ... x_n^e_n.
type Term struct {
    Coef int64
    Exp  []int
}

// MPoly is a polynomial in n variables with integer coefficients, a sum
// of terms.
type MPoly []Term

// Diff returns the partial derivative of f by the variable j.
func (f MPoly) Diff(j int) MPoly {
    var g MPoly
    for _, t := range f {
        if t.Exp[j] == 0 {
            continue
        }
        e := append([]int(nil), t.Exp...)
        e[j]--
        g = append(g, Term{t.Coef * int64(t.Exp[j]), e})
    }
    return g
}

// Eval returns the value of f at the rational point x.
func (f MPoly) Eval(x []*big.Rat) *big.Rat {
    s := new(big.Rat)
    for _, t := range f {
        v := new(big.Rat).SetInt64(t.Coef)
        for j, e := range t.Exp {
            for range e {
                v.Mul(v, x[j])
            }
        }
        s.Add(s, v)
    }
    return s
}

// TrDeg returns the transcendence degree over Q of the field generated by
// the polynomials fs in n variables. In characteristic 0 it is the rank of
// the Jacobian matrix (d f_i / d x_j) over Q(x_1, ..., x_n), and the rank at
// a point is at most that rank, with equality off a proper hypersurface.
// TrDeg takes the largest rank at a few fixed points.
func TrDeg(fs []MPoly, n int) int {
    best := 0
    seed := int64(7)
    for range 5 {
        x := make([]*big.Rat, n)
        for j := range x {
            seed = (seed*1103515245 + 12345) % 2147483648
            x[j] = big.NewRat(seed%97+2, seed%13+1)
        }
        m := make([][]*big.Rat, len(fs))
        for i, f := range fs {
            m[i] = make([]*big.Rat, n)
            for j := range n {
                m[i][j] = f.Diff(j).Eval(x)
            }
        }
        best = max(best, rank(m))
    }
    return best
}

// rank returns the rank of a matrix over Q by Gaussian elimination.
func rank(m [][]*big.Rat) int {
    r := 0
    if len(m) == 0 {
        return 0
    }
    for c := 0; c < len(m[0]) && r < len(m); c++ {
        piv := -1
        for i := r; i < len(m); i++ {
            if m[i][c].Sign() != 0 {
                piv = i
                break
            }
        }
        if piv < 0 {
            continue
        }
        m[r], m[piv] = m[piv], m[r]
        for i := r + 1; i < len(m); i++ {
            if m[i][c].Sign() == 0 {
                continue
            }
            k := new(big.Rat).Quo(m[i][c], m[r][c])
            for j := c; j < len(m[i]); j++ {
                m[i][j] = new(big.Rat).Sub(m[i][j], new(big.Rat).Mul(k, m[r][j]))
            }
        }
        r++
    }
    return r
}
```

::: example ex:aclo-jacobian (由雅可比矩阵的秩求超越次数)
1. $x + y$、$xy$和$x^2 + y^2$在$\mathbb{Q}(x, y)$中：矩阵$J$的各行依次是$(1, 1)$、$(y, x)$、$(2x, 2y)$。秩为2，因为$x - y \neq 0$，所以$\operatorname{trdeg} = 2$。确实，$x^2 + y^2 = (x + y)^2 - 2xy$。
2. $x$和$x^2$：各行依次是$(1)$、$(2x)$，秩为1。
3. 三个变量的初等对称多项式 $e_1, e_2, e_3$：秩为 3，且 $J$ 的行列式为 $\pm(x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$。
4. 三变量的幂和$p_1, p_2, p_3, p_4$：秩至多为 3，因为共有三列，且前三个$p_1, p_2, p_3$的秩已经为 3。牛顿恒等式（@prop:splf-newton-identities）将$p_4$表示为关于$p_1$、$p_2$和$p_3$的多项式。
5. $x^2 + y^2 - z^2$、$x$和$y$：秩为 3。事实上，$\mathbb{Q}(x, y, z)$是这三个元素生成的域的代数元，因为$z^2 = x^2 + y^2 - (x^2 + y^2 - z^2)$。在环$\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$中，第一个多项式变为 0，其分式域的超越度为 2（@exr:aclo-cone）。
:::

::: pitfall pit:aclo-jacobian-char-p (雅可比判别法在特征为 p 时失效)
在$\mathbb{F}_p(x)$中，元素$x^p$关于$\mathbb{F}_p$是超越的，但其导数$px^{p-1}$为 0。因此，单个多项式$x^p$的雅可比行列式的秩为 0，而$\operatorname{trdeg} \mathbb{F}_p(x^p) = 1$。该判别准则要求特征为 0，或至少要求扩张是可分的。
:::

## 相同超越度的代数闭域

一个代数闭域由两个不变量确定：它的特征，以及它关于素域的超越度。这是斯坦尼茨于 1910 年证明的定理 [@steinitz1910]。

::: proposition prop:aclo-closed-isomorphic (代数闭域的分类)
设$L$和$L'$是特征相同的代数闭域，它们的公共素域为$k$，即$\mathbb{Q}$或$\mathbb{F}_p$。若$\operatorname{trdeg}_k L = \operatorname{trdeg}_k L'$，则$L \cong L'$。
:::

::: proof
设$B$和$B'$是$L/k$和$L'/k$的超越基，设$\beta \colon B \to B'$是一个双射。由于$B$和$B'$代数无关，$\beta$可扩展为一个同构$\sigma \colon k(B) \to k(B')$，如@def:aclo-independent之后的讨论所示。现在$L$关于$k(B)$是代数的，并且是代数闭的，因此它是$k(B)$的代数闭包。同样地，$L'$是$k(B')$的代数闭包，因此通过$\sigma$，它也是$k(B)$的代数闭包。由@thm:aclo-uniqueness，$\sigma$可扩展为一个同构$L \to L'$。
:::

::: lean prop:aclo-closed-isomorphic
:::

对于$\mathbb{C}$，它关于$\mathbb{Q}$的超越度是$\mathbb{R}$的基数。超越基$B$不可能可数：否则$\mathbb{Q}(B)$就可数，由@prop:aclo-countable的证明可知，在它之上代数的元素也可数，而这些元素就是$\mathbb{C}$的全部元素。同样的计数方法更精细一些，可给出$|B| = |\mathbb{R}|$。

::: example ex:aclo-automorphisms-c (复数域的野自同构)
将$\{\pi\}$扩充为$\mathbb{C}/\mathbb{Q}$的超越基$B$，并将$\{e\}$扩充为基$B'$。集合$B \setminus \{\pi\}$和$B' \setminus \{e\}$的基数都是$\mathbb{R}$，因此存在一个双射$B \to B'$，它将$\pi$映为$e$。由@prop:aclo-closed-isomorphic的证明，它成为$\mathbb{C}$的一个自同构$\sigma$，满足$\sigma(\pi) = e$。这样的$\sigma$不连续，因为$\mathbb{C}$的连续自同构只有恒等映射和复共轭，而这两者都固定$\pi$。它只由佐恩引理保证存在，没有人能把它写出来。
:::

::: check chk:aclo-bases
1. 找出$\mathbb{Q}(x, y, z, xy/z)$关于$\mathbb{Q}$的超越基，并求出其超越度。
2. 计算 $x^2 - y^2$ 和 $x - y$ 在 $\mathbb{Q}(x, y)$ 中的雅可比矩阵。这两个多项式是否独立？
3. 为什么$\mathbb{C}$不与$\mathbb{Q}(t)$的代数闭包同构？
:::
