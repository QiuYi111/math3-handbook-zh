---
title: 交错张量
---

微分形式像余向量场一样，把切向量变成数。一个$2$-形式取两个向量，交换这两个向量的顺序时改变符号。第一幅图是平面。对两个向量$u = (u^1, u^2)$和$v = (v^1, v^2)$，令
$$ (dx \wedge dy)(u, v) = u^1 v^2 - u^2 v^1 = \det \begin{pmatrix} u^1 & v^1 \\ u^2 & v^2 \end{pmatrix} . $$
这是由$u$和$v$构成的平行四边形的面积；当从$u$转到$v$是逆时针方向时，符号为$+$。对于$u = (2, 0.5)$和$v = (0.5, 1.5)$，值为$2 \cdot 1.5 - 0.5 \cdot 0.5 = 2.75$；对于交换后的配对，值为$-2.75$，如@fig:dfm-wedge所示。

::: figure fig:dfm-wedge {fig=g4-dfm-wedge width=1.0}
$2$-形式$dx \wedge dy$看作有向面积。(a) 平面上的向量$u = (2, 0.5)$和$v = (0.5, 1.5)$及其平行四边形。值$(dx \wedge dy)(u, v) = 2.75$是它的面积，由于从$u$转到$v$为逆时针方向，符号为$+$。(b) $\mathbb{R}^3$中的向量$u = (1.6, 0.3, 0.8)$和$v = (0.4, 1.2, 1.0)$、它们的平行四边形，以及它在$(x, y)$-平面上的“影子”。值$(dx \wedge dy)(u, v) = 1.8$是影子的有向面积，而不是平行四边形的面积$\lvert u \times v \rvert \approx 2.305$。
:::

## 向量空间上的交错张量

设$V$是一个$n$维实向量空间。第七章用$T^k(V^*)$表示$V$上的协变$k$-张量构成的空间，也就是$k$-线性映射$V^k \to \mathbb{R}$（@def:tlie-tensor-field）。平行四边形的面积就是其中一员，但还多一条性质。

::: definition def:dfm-alternating-tensor (交错张量)
$V$上的协变$k$-张量$\alpha$，如果每当交换它的两个参数时都改变符号，就称为**交错张量**：
$$ \alpha(v_1, \dots, v_i, \dots, v_j, \dots, v_k) = -\alpha(v_1, \dots, v_j, \dots, v_i, \dots, v_k) . $$
交错$k$-张量构成$T^k(V^*)$的子空间$\Lambda^k(V^*)$。我们令$\Lambda^0(V^*) = \mathbb{R}$，并令$\Lambda^1(V^*) = V^*$，因为当$k = 1$时，这个条件没有内容。
:::

::: lean def:dfm-alternating-tensor
:::

交错张量就是 A2（@def:wedge-alternating）意义下的交错映射：当两个参数相等时，它的值为$0$。事实上，若$v_i = v_j$，则交换后得到$\alpha = -\alpha$。反过来，展开$\alpha(\dots, v + w, \dots, v + w, \dots) = 0$就能得到符号法则。对于$\{1, \dots, k\}$的一个排列$\sigma$，它是若干次交换的乘积，于是
$$ \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn}(\sigma) \, \alpha(v_1, \dots, v_k) . $$ {#eq:dfm-alt-permutation}
交错张量在相关的向量组上取值为零。重新排列后，得到$v_k = \sum_{i<k} c_i v_i$；再对最后一个位置用线性性，就得到若干带重复参数的项之和。因此当$k > n$时，$\Lambda^k(V^*) = 0$。

行列式是第一个例子。在$V = \mathbb{R}^n$上，$\det(v_1, \dots, v_n)$是以列$v_j$为输入的交错$n$-张量。$\mathbb{R}^n$上的点积是$2$-张量，但不是交错的，因为当$u \ne 0$时，$u \cdot u > 0$。

## 余向量的楔积

余向量通过行列式产生交错张量。对$V^*$中的余向量$\omega^1, \dots, \omega^k$，定义
$$ (\omega^1 \wedge \dots \wedge \omega^k)(v_1, \dots, v_k) = \det \big( \omega^i(v_j) \big)_{i, j = 1}^{k} . $$ {#eq:dfm-wedge-det}
行列式对每一列都是线性的，交换两列时改变符号，所以这是交错的$k$-张量。它对每个$\omega^i$也是线性的，作为行来看，对余向量也是交错的。对两个余向量，
$$ (\omega \wedge \eta)(u, v) = \omega(u) \, \eta(v) - \omega(v) \, \eta(u) . $$

楔积可以推广到任意阶的交错张量。对于$\alpha \in \Lambda^k(V^*)$和$\beta \in \Lambda^l(V^*)$，张量$\alpha \wedge \beta$是$(k + l)$-张量
$$ (\alpha \wedge \beta)(v_1, \dots, v_{k+l}) = \frac{1}{k! \, l!} \sum_{\sigma} \operatorname{sgn}(\sigma) \, \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) \, \beta(v_{\sigma(k+1)}, \dots, v_{\sigma(k+l)}) , $$ {#eq:dfm-wedge}
其中$\sigma$遍历$\{1, \dots, k + l\}$的所有排列。交换两个参数会重新排列各项，并让每一项变号，所以$\alpha \wedge \beta$是交错的。因子$1/(k! \, l!)$去掉了重复：只重排前$k$个或后$l$个位置的排列给出相同的项。当$\alpha \in \Lambda^0(V^*) = \mathbb{R}$时，楔积就是与一个数的乘积。

楔积@eq:dfm-wedge与@eq:dfm-wedge-det一致。对两个余向量，和式有两项：等同排列项$\sigma = \mathrm{id}$和交换项，再乘因子$1$。对$k$个余向量，对$k$作归纳，利用@eq:dfm-wedge，可以证明乘积是$\operatorname{sgn}(\sigma) \, \omega^1(v_{\sigma(1)}) \cdots \omega^k(v_{\sigma(k)})$对所有$\sigma$的和。这个和就是行列式。楔积满足 N2（@prop:df-wedge-rules）和 A2（@prop:wedge-product-rules）的规则。

对于$\alpha \in \Lambda^k(V^*)$、$\beta \in \Lambda^l(V^*)$和$\gamma \in \Lambda^m(V^*)$：

1. $\alpha \wedge \beta$对$\alpha$和$\beta$是双线性的。
2. $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
3. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$。特别地，对余向量$\omega$，有$\omega \wedge \omega = 0$。

规则1由@eq:dfm-wedge直接看出。对规则2，把求和重新分组后，两边都是$1/(k! \, l! \, m!)$乘以对$k + l + m$个位置的所有排列求和。对规则3，把最后$l$个位置移到前$k$个位置之前的排列，是$kl$次交换的乘积。规则$\omega \wedge \omega = 0$对每个奇数次的$\omega$都成立，但对偶数次可能不成立。在$\mathbb{R}^4$上，
$$ (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) \wedge (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) = 2 \, dx^1 \wedge dx^2 \wedge dx^3 \wedge dx^4 , $$ {#eq:dfm-square}
这是因为两项交叉项由规则3相等，而平方项$dx^1 \wedge dx^2 \wedge dx^1 \wedge dx^2$含有一个重复的因子。

## 按递增指标排列的一组基

设$e_1, \dots, e_n$是$V$的一组基，$\varepsilon^1, \dots, \varepsilon^n$是$V^*$的对偶基。对递增的指标集$I = (i_1 < \dots < i_k)$，记
$$ \varepsilon^I = \varepsilon^{i_1} \wedge \dots \wedge \varepsilon^{i_k} . $$
由@eq:dfm-wedge-det可知，$\varepsilon^I(e_{j_1}, \dots, e_{j_k})$是$1$的$(j_1, \dots, j_k) = I$，且对任意其他递增元组$J$也是$0$，因为此时矩阵$\big( \varepsilon^{i_a}(e_{j_b}) \big)$的某一行是$0$。

::: proposition prop:dfm-wedge-basis (交错张量的一组基) {lean="none: this library has not stated it yet"}
对$\{1, \dots, n\}$的递增$k$-元组$I$，张量$\varepsilon^I$构成$\Lambda^k(V^*)$的一组基。每个$\alpha \in \Lambda^k(V^*)$都等于
$$ \alpha = \sum_{I} \alpha(e_{i_1}, \dots, e_{i_k}) \, \varepsilon^I , $$ {#eq:dfm-basis-expansion}
所以$\dim \Lambda^k(V^*) = \binom{n}{k}$。当$k = n$时，只有一个基元素，而$\varepsilon^1 \wedge \dots \wedge \varepsilon^n (v_1, \dots, v_n)$是$v_1, \dots, v_n$的坐标矩阵的行列式。
:::

::: proof
设$\beta$为@eq:dfm-basis-expansion的右边。由上面$\varepsilon^I$的取值，$\beta$和$\alpha$在每个递增的基向量组上都相等。由@eq:dfm-alt-permutation可知，它们在每个由不同基向量组成的向量组上也相等，而两者在含有重复项的向量组上都为$0$。两个$k$-线性映射若在所有基向量组上都相等，就处处相等，所以$\alpha = \beta$，且$\varepsilon^I$张成整个空间。若$\sum_I c_I \varepsilon^I = 0$，则在一个递增的$J$上对$(e_{j_1}, \dots, e_{j_k})$求值，得到$c_J = 0$，所以$\varepsilon^I$线性无关。当$k = n$时，由@eq:dfm-wedge-det得到坐标矩阵$\big( \varepsilon^i(v_j) \big)$的行列式。
:::

在$\mathbb{R}^n$的坐标$x^1, \dots, x^n$中，像第七章那样，用$dx^i$表示对偶基，用$dx^I$表示$\varepsilon^I$。则$dx^I(v_1, \dots, v_k)$是坐标矩阵$(v_1 \cdots v_k)$在行$I$上的子式。$dx^i$的楔积不论顺序如何，都是$0$或$\pm dx^I$：把指标排序，并计算交换次数。例如$dx^3 \wedge dx^1 \wedge dx^2 = dx^1 \wedge dx^2 \wedge dx^3$，这是三个因子的循环移位。

::: example ex:dfm-oriented-plane ($\mathbb{R}^3$上的$2$-形式看作有向平面)
由@prop:dfm-wedge-basis可知，$\mathbb{R}^3$上的$2$-形式是$\alpha = a \, dy \wedge dz + b \, dz \wedge dx + c \, dx \wedge dy$，有三个数值。它在$u$和$v$上的值为
$$ \alpha(u, v) = a (u^2 v^3 - u^3 v^2) + b (u^3 v^1 - u^1 v^3) + c (u^1 v^2 - u^2 v^1) = \mathbf{n} \cdot (u \times v) , \qquad \mathbf{n} = (a, b, c) . $$
所以$\alpha$是向量$\mathbf{n}$通过由$u$和$v$构成的平行四边形的通量。当$\mathbf{n} \ne 0$时，它是平行四边形在平面$\mathbf{n}^\perp$上的投影的有向面积，再乘以$\lvert \mathbf{n} \rvert$。我们可以把$\alpha$画成平面$\mathbf{n}^\perp$，并规定旋转方向：从$\mathbf{n}$的端点看是逆时针，再配上比例$\lvert \mathbf{n} \rvert$。当$\alpha = dx \wedge dy$，并有$\mathbf{n} = (0, 0, 1)$时，图@fig:dfm-wedge的(b)图显示了在$(x, y)$-平面上的投影。对于图上的这些向量，$u \times v = (-0.66, -1.28, 1.8)$。所以$(dy \wedge dz)(u, v) = -0.66$、$(dz \wedge dx)(u, v) = -1.28$和$(dx \wedge dy)(u, v) = 1.8$。平行四边形的面积为$\sqrt{0.66^2 + 1.28^2 + 1.8^2} \approx 2.305$。
:::

在$\mathbb{R}^4$中，这个图景不再成立。@eq:dfm-square不是两个余向量的楔积$\omega \wedge \eta$，因为$(\omega \wedge \eta) \wedge (\omega \wedge \eta) = 0$可由规则3得出，而@eq:dfm-square不是$0$。

## 内乘

一个向量$v$把一个$k$-张量变成$(k - 1)$-张量：把$v$代入第一个位置。

::: definition def:dfm-interior-product (内乘)
对$v \in V$和$\alpha \in \Lambda^k(V^*)$，且$k \ge 1$，$v$与$\alpha$的**内乘**是交错$(k - 1)$-张量
$$ (i_v \alpha)(v_1, \dots, v_{k-1}) = \alpha(v, v_1, \dots, v_{k-1}) . $$
对于$k = 0$我们设$i_v \alpha = 0$。
:::

::: lean def:dfm-interior-product
:::

对余向量，沿行列式@eq:dfm-wedge-det的第一列展开：
$$ i_v (\omega^1 \wedge \dots \wedge \omega^k) = \sum_{r=1}^k (-1)^{r-1} \, \omega^r(v) \, \omega^1 \wedge \dots \wedge \widehat{\omega^r} \wedge \dots \wedge \omega^k , $$ {#eq:dfm-interior-covectors}
其中尖帽表示被省略的因子。在$\mathbb{R}^3$中取$v = e_1$，得到$i_{e_1}(dx \wedge dy \wedge dz) = dy \wedge dz$和$i_{e_2}(dx \wedge dy \wedge dz) = -dx \wedge dz = dz \wedge dx$。对一般的$v$，$i_v(dx \wedge dy \wedge dz) = v^1 \, dy \wedge dz + v^2 \, dz \wedge dx + v^3 \, dx \wedge dy$，所得$2$-形式与@ex:dfm-oriented-plane中的向量$v$的内乘结果为：

内乘有两条规则。第一，$i_v i_v \alpha = 0$，因为$\alpha(v, v, \dots) = 0$。第二，$i_v$是反对导子：对$\alpha \in \Lambda^k(V^*)$和$\beta \in \Lambda^l(V^*)$，
$$ i_v(\alpha \wedge \beta) = (i_v \alpha) \wedge \beta + (-1)^k \, \alpha \wedge (i_v \beta) . $$ {#eq:dfm-interior-antiderivation}
两边关于$\alpha$和$\beta$都是双线性的，所以根据@prop:dfm-wedge-basis，只需取$\alpha$和$\beta$的余向量楔积。然后@eq:dfm-interior-covectors把它的和拆成前$k$个因子与后$l$个因子。末尾的$l$项得到额外符号$(-1)^k$，因为它们在列表中的位置移动了$k$位。

## 用计算机计算交错张量

定义在$\mathbb{R}^n$上的形式，如果系数是多项式，就可以在程序中精确表示。递增的索引集$I \subseteq \{1, \dots, n\}$是一个位掩码，第$i - 1$位对应$dx^i$。形式就是从掩码到多项式的映射。只有楔积$dx^I \wedge dx^J$的符号需要额外处理。

::: algorithm alg:dfm-exterior-algebra (多项式形式的外代数)
输入：$\alpha = \sum_I a_I \, dx^I$和$\beta = \sum_J b_J \, dx^J$，它们是$\mathbb{R}^n$上系数为多项式的形式，存储为从位掩码到多项式的映射；一个多项式映射$F \colon \mathbb{R}^m \to \mathbb{R}^n$；一个点和若干向量。

1. 对每一对满足$I \cap J = \emptyset$的$(I, J)$，$dx^I \wedge dx^J = \pm dx^{I \cup J}$的符号是$(-1)^N$，其中$N$是满足$i > j$的数对$i \in I$、$j \in J$的个数。对每个$j \in J$，$I$中位于$j$上方的位数。
2. 楔积$\alpha \wedge \beta$对每一对满足条件的（I，J）把$\pm a_I b_J$加到$I \cup J$的系数上。
3. 拉回$F^* \alpha$把每一项$a_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$替换为$(a_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$，其中$dF^i = \sum_j (\partial F^i / \partial y^j) \, dy^j$，依据步骤2。
4. $\alpha$在点$x$处对向量$v_1, \dots, v_k$的取值是$\sum_I a_I(x) \det(v_j^{i})_{i \in I}$：它是若干子式之和，每个子式由带符号的排列求和得到。

输出：$\alpha \wedge \beta$、$F^* \alpha$以及值$\alpha_x(v_1, \dots, v_k)$。
:::

```go file=examples/G4/forms/forms.go region=algebra
// Form is a k-form on R^n with polynomial coefficients. The key of a term is the increasing index set I as a bit
// mask, bit i for dx_{i+1}, and its value is the coefficient of dx^I.
type Form struct {
    N, K int
    C    map[uint32]Poly
}

// NewForm returns the zero k-form on R^n.
func NewForm(n, k int) Form { return Form{N: n, K: k, C: map[uint32]Poly{}} }

// Fn returns the 0-form f.
func Fn(n int, f Poly) Form { return NewForm(n, 0).Plus(0, f) }

// Plus adds the term f dx^I, with I given as a bit mask, and returns the form.
func (w Form) Plus(I uint32, f Poly) Form {
    g := w.C[I].Add(f)
    if len(g) == 0 {
        delete(w.C, I)
    } else {
        w.C[I] = g
    }
    return w
}

// Sign returns the sign of the permutation p of 0, ..., len(p)-1: +1 for an even and -1 for an odd count of
// inversions.
func Sign(p []int) int {
    s := 1
    for i := range p {
        for j := i + 1; j < len(p); j++ {
            if p[i] > p[j] {
                s = -s
            }
        }
    }
    return s
}

// wedgeSign returns the sign of dx^I ∧ dx^J = sign dx^{I∪J}, which is 0 when I and J meet. It is the sign of the
// shuffle that sorts the indices of I followed by those of J, (-1) to the count of pairs i in I, j in J with i > j.
func wedgeSign(I, J uint32) int {
    if I&J != 0 {
        return 0
    }
    s := 1
    for j := J; j != 0; j &= j - 1 {
        low := uint32(1)<<bits.TrailingZeros32(j) - 1
        if bits.OnesCount32(I&^low&^(low+1))%2 == 1 {
            s = -s
        }
    }
    return s
}

// Add returns w + v, two forms of one degree.
func (w Form) Add(v Form) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        out.Plus(I, f)
    }
    for I, f := range v.C {
        out.Plus(I, f)
    }
    return out
}

// Wedge returns w ∧ v: the products of the coefficients times dx^I ∧ dx^J = ± dx^{I∪J}.
func (w Form) Wedge(v Form) Form {
    out := NewForm(w.N, w.K+v.K)
    for I, f := range w.C {
        for J, g := range v.C {
            if s := wedgeSign(I, J); s != 0 {
                out.Plus(I|J, f.Mul(g).Scale(int64(s)))
            }
        }
    }
    return out
}

// Pullback returns F^*w for the polynomial map F: R^m -> R^n with the components F[0], ..., F[n-1]: each term
// f dx^I becomes (f∘F) dF^{i_1} ∧ ... ∧ dF^{i_k}, with dF^i = sum_j (∂F^i/∂y^j) dy^j.
func (w Form) Pullback(F []Poly, m int) Form {
    out := NewForm(m, w.K)
    for I, f := range w.C {
        term := Fn(m, f.Compose(F))
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                term = term.Wedge(Diff(m, F[i]))
            }
        }
        out = out.Add(term)
    }
    return out
}

// Value returns w_x(v_1, ..., v_k) = sum_I f_I(x) det(v_j^{i}) with i in I, the rows of I of the vectors v_j.
func (w Form) Value(x []float64, v [][]float64) float64 {
    s := 0.0
    for I, f := range w.C {
        var rows []int
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                rows = append(rows, i)
            }
        }
        s += f.Eval(x) * minor(rows, v)
    }
    return s
}

// minor returns the determinant of the k x k matrix (v_j^{rows[a]}), by the sum over permutations.
func minor(rows []int, v [][]float64) float64 {
    k := len(rows)
    perm := make([]int, k)
    for i := range perm {
        perm[i] = i
    }
    s := 0.0
    var walk func(a int)
    walk = func(a int) {
        if a == k {
            t := float64(Sign(perm))
            for j := 0; j < k; j++ {
                t *= v[j][rows[perm[j]]]
            }
            s += t
            return
        }
        for b := a; b < k; b++ {
            perm[a], perm[b] = perm[b], perm[a]
            walk(a + 1)
            perm[a], perm[b] = perm[b], perm[a]
        }
    }
    walk(0)
    return s
}
```

包的测试在整系数多项式上精确地检验本节的规则。它们检验@fig:dfm-wedge的取值$\pm 2.75$、$30$上随机三组形式（来自$\mathbb{R}^4$）的楔积结合律与规则3、等式@eq:dfm-square，以及在$20$上随机$i_v i_v = 0$组形式上的@eq:dfm-interior-antiderivation。

## A2 的外幂 {#sec:dfm-alternating-link-a2 link=A2}

A2 用泛性质构造了向量空间的外幂$\Lambda^k V$（@def:wedge-exterior-power）：每个交错映射$f \colon V^k \to W$都唯一地经由一个线性映射$\Lambda^k V \to W$分解。当$W = \mathbb{R}$时，这说明$V$上的交错$k$-张量就是$\Lambda^k V$上的线性形式，所以$\Lambda^k(V^*) \cong (\Lambda^k V)^*$。A2 还证明了元素$e_S$构成$\Lambda^k V$的一组基（@thm:wedge-basis）。@prop:dfm-wedge-basis的基$\varepsilon^I$是其对偶基。

还有第二种观点。配对$\langle \omega^1 \wedge \dots \wedge \omega^k , v_1 \wedge \dots \wedge v_k \rangle = \det(\omega^i(v_j))$把$\Lambda^k(V^*)$与$V^*$的$\Lambda^k$等同起来，于是 A2（@def:wedge-exterior-product）在$\Lambda(V^*)$上的外积就是楔积@eq:dfm-wedge-det。A2 把行列式看作一个算子作用在最高次外幂$\Lambda^n V$上（@thm:wedge-det-top）。在对偶一边，线性映射$T \colon V \to V$通过$\alpha \mapsto \alpha(T \cdot, \dots, T \cdot)$作用在$\Lambda^n(V^*)$上，这就是乘以$\det T$。@sec:dfm-pullback把这一规则用于流形的映射。

::: check chk:dfm-alternating
1. 计算$u = (1, 2)$和$v = (3, 1)$的$(dx \wedge dy)(u, v)$和$(dy \wedge dx)(u, v)$。从$u$到$v$的转向是逆时针吗？
2. 把$\mathbb{R}^3$上的$\alpha = dx \wedge dy + 2 \, dy \wedge dz$写成$\mathbf{n} \cdot (u \times v)$。哪些向量$u$满足$i_u \alpha = 0$？
3. 当$\dim V = 4$时，$\Lambda^2(V^*)$的维数是多少？$\Lambda^5(V^*)$的维数又是多少？
:::
