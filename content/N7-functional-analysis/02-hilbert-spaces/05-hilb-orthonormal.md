---
title: 标准正交基
---

在$\ell^2$中，单位向量$e_1, e_2, \ldots$是标准正交的，且每个$x \in \ell^2$都等于和$\sum_k x_k e_k$，其中$x_k = \langle e_k, x \rangle$。对于$x = (2^{-k})_{k \ge 1}$，部分和$S_N = \sum_{k \le N} 2^{-k} e_k$的误差为
$$ \lVert x - S_N \rVert^2 = \sum_{k > N} 4^{-k} = \frac{4^{-N}}{3} , $$
它趋于$0$。去掉$e_1$后，这个系仍然是标准正交的，但$x$的系数平方和降到$\frac{1}{12} < \lVert x \rVert^2$。本节说明哪些标准正交系能展开每个向量，并说明每个希尔伯特空间都有这样的系。

## 贝塞尔不等式与级数

一个内积空间中的族 $(e_i)_{i \in I}$ 是正交归一的，当且仅当 $\langle e_i, e_j \rangle$ 是 $1$ 对于 $i = j$，且 $0$ 是 $i \ne j$。对于数 $t_i \ge 0$，和 $\sum_{i \in I} t_i$ 是 $I$ 的所有有限子集上和的上确界。如果这个和是有限的，则至多可数个 $t_i$ 非零，因为对于每个 $n$，只有有限个 $t_i$ 超过 $\frac1n$。

::: proposition prop:hilb-bessel (一般族的贝塞尔不等式)
设$(e_i)_{i \in I}$是内积空间$H$中的标准正交族。对每个$x \in H$，
$$ \sum_{i \in I} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2 . $$
所以数$\langle e_i, x \rangle$中至多可数个是非零的。
:::

::: proof
对每个有限集$F \subseteq I$，列表$(e_i)_{i \in F}$是标准正交的，由@prop:cip-bessel可得$\sum_{i \in F} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2$。@prop:cip-bessel的证明也适用于实标量。对$F$取上确界。
:::

::: lean prop:hilb-bessel
:::

接下来在希尔伯特空间中对级数$\sum c_k e_k$求和。

::: lemma lem:hilb-series (正交级数)
设$(e_k)_{k \ge 1}$是希尔伯特空间$H$中的正交归一序列，$(c_k)$是标量数列。级数$\sum_k c_k e_k$在$H$中收敛，当且仅当$\sum_k |c_k|^2 < \infty$。此时$\lVert \sum_k c_k e_k \rVert^2 = \sum_k |c_k|^2$，且改变各项的顺序，和不变。
:::

::: proof
设$S_n = \sum_{k \le n} c_k e_k$。由勾股定理，对$m < n$有$\lVert S_n - S_m \rVert^2 = \sum_{m < k \le n} |c_k|^2$。因此，$(S_n)$是柯西序列，当且仅当$\sum |c_k|^2 < \infty$。由于$H$是完备的，柯西序列收敛。和的范数的平方，等于$\lVert S_n \rVert^2 = \sum_{k \le n} |c_k|^2$的极限。

设$s$和$s'$分别为级数按两种顺序求和所得的和。对每个$j$，由内积的连续性得$\langle e_j, s \rangle = c_j = \langle e_j, s' \rangle$。因此，对每个$j$都有$s - s' \perp e_j$。$s$和$s'$都是$e_k$的有限线性组合的极限，故由连续性得$\langle s - s', s \rangle = \langle s - s', s' \rangle = 0$。因此$\lVert s - s' \rVert^2 = \langle s - s', s \rangle - \langle s - s', s' \rangle = 0$。
:::

::: lean lem:hilb-series
:::

所以，对于族$(e_i)_{i \in I}$及$\sum_{i \in I} |c_i|^2 < \infty$，和$\sum_{i \in I} c_i e_i$只涉及可数个非零的$c_i$，因而是有意义的。

## 完备正交系

::: definition def:hilb-complete-system (完备正交系)
希尔伯特空间$H$中的正交归一族$(e_i)_{i \in I}$称为**完备正交系**，如果与每个$e_i$都正交的向量只有$0$。
:::

::: lean def:hilb-complete-system
:::

由@prop:hilb-perp-perp可知，该族完备当且仅当$e_i$的有限线性组合在$H$中稠密。它也叫正交基或希尔伯特基，尽管大多数向量都是$e_i$中的无穷多个向量的和。在$\ell^2$中，单位向量构成完备正交系：若对所有$k$都有$\langle e_k, x \rangle = x_k = 0$，则$x = 0$。族$e_2, e_3, \ldots$不完备，因为$e_1$与它正交。

::: theorem thm:hilb-parseval (帕塞瓦尔恒等式)
设$(e_i)_{i \in I}$是希尔伯特空间$H$中的正交归一族。以下条件等价。

1. 该族是完备的。
2. 每个$x \in H$都等于和$x = \sum_{i \in I} \langle e_i, x \rangle e_i$。
3. 每个$x \in H$都满足$\lVert x \rVert^2 = \sum_{i \in I} |\langle e_i, x \rangle|^2$。
4. 每个$x, y \in H$都满足$\langle x, y \rangle = \sum_{i \in I} \overline{\langle e_i, x \rangle} \, \langle e_i, y \rangle$。
:::

::: proof
假设条件1，并设$x \in H$。由@prop:hilb-bessel和@lem:hilb-series，和$y = \sum_i \langle e_i, x \rangle e_i$存在。对每个$j$，由内积的连续性得$\langle e_j, y \rangle = \langle e_j, x \rangle$。因此$x - y$与每个$e_j$正交，从而$x = y$。这就是条件2。

假设条件2。设$S_n$和$T_n$分别是$x$和$y$的级数在同样一列递增的有限指标集上的部分和，这些指标集同时包含两个级数的所有非零系数。则$\langle S_n, T_n \rangle$是有限个乘积$\overline{\langle e_i, x \rangle} \langle e_i, y \rangle$之和，并趋于$\langle x, y \rangle$。这就是条件4。条件3是条件4中令$y = x$的情形。最后，假设条件3，并设$x$与每个$e_i$正交。则$\lVert x \rVert^2 = 0$，因此该族完备。
:::

::: lean thm:hilb-parseval
:::

第3部分中的等式，及其在第4部分中的形式，称为**帕塞瓦尔恒等式**。第2部分是$x$的展开，其中的傅里叶系数$\langle e_i, x \rangle$见A1。

对于一个完备族，定理与@lem:hilb-series共同表明，映射$x \mapsto (\langle e_i, x \rangle)_{i \in I}$是从$H$到$\ell^2(I)$的线性双射，即满足$\sum |c_i|^2 < \infty$的族$(c_i)_{i \in I}$构成的空间。它保持内积，由第4部分可知。这样的映射是酉的，如同A2中那样。

## 每个希尔伯特空间都有完备系

::: proposition prop:hilb-zorn (完备系的存在性)
希尔伯特空间$H$中的每个正交归一族，都可扩充为完备正交系的一部分。特别地，每个希尔伯特空间$H \ne \{0\}$都有完备正交系。
:::

::: proof
设$\mathcal{E}$是$H$中的正交归一集。以包含关系为序，考虑所有包含$\mathcal{E}$的正交归一集。这类集合的链之并仍是正交归一的，因为其中任意两个向量都属于链中的同一个集合。由佐恩引理（@thm:fld-zorn）可知，存在极大的正交归一集$\mathcal{B} \supseteq \mathcal{E}$。若$x \ne 0$与$\mathcal{B}$中所有向量都正交，则$\mathcal{B} \cup \{ x / \lVert x \rVert \}$会是更大的正交归一集。因此$\mathcal{B}$完备。对于$H \ne \{0\}$，从某个$x \ne 0$的$\mathcal{E} = \{ x / \lVert x \rVert \}$开始。
:::

::: lean prop:hilb-zorn
:::

该证明没有给出公式。实际中，完备系来自格拉姆-施密特过程。设$x_1, x_2, \ldots$是线性无关的向量，且它们的有限线性组合在$H$中稠密。格拉姆-施密特过程（@alg:cip-gram-schmidt）给出正交归一序列$(e_n)$，使得对每个$n$都有$\operatorname{span}\{e_1, \dots, e_n\} = \operatorname{span}\{x_1, \dots, x_n\}$。因此$e_n$的有限线性组合稠密，从而$(e_n)$完备。

## 勒让德多项式

取$L^2[-1, 1]$中的$x^0, x^1, x^2, \ldots$。不做除法的格拉姆-施密特过程给出正交多项式$v_0, v_1, v_2, \ldots$，其中$v_n$是$x^n$加上低次项。次数小于$n$的多项式张成$v_0, \dots, v_{n-1}$，所以$v_n$与它们都正交。这一性质把$v_n$确定到只差一个标量倍。设$w$的次数至多为$n$，且与次数小于$n$的多项式都正交，并设$c$是它在$x^n$中的系数。则$w - c v_n$次数小于$n$，且与自身正交，所以$w = c v_n$。

多项式$v_n$在$(-1, 1)$中的$n$个点处变号。若它只在$t_1, \dots, t_k$（其中$k < n$）处变号，则$v_n (x - t_1) \cdots (x - t_k)$就保持同号，且积分非零，与$v_n \perp (x - t_1) \cdots (x - t_k)$矛盾。所以$v_n$的所有根都在$(-1, 1)$中，且$v_n(1) > 0$。勒让德多项式$P_n$定义为$v_n / v_n(1)$。@fig:hilb-legendre的左图显示了$P_0, \dots, P_5$。例如，$v_2 = x^2 - \frac13$给出$P_2 = \frac12 (3 x^2 - 1)$，下面的Go函数给出$P_4 = \frac18 (35 x^4 - 30 x^2 + 3)$。范数为$\lVert P_n \rVert^2 = \frac{2}{2n + 1}$。另见N4和C1，其中罗德里格斯公式给出这些范数和一个递推式（@thm:frob-legendre-orthogonal、@eq:frob-legendre-norm、@eq:bap-legendre）。

::: algorithm alg:hilb-gram-schmidt (对单项式做格拉姆-施密特过程)
1. 给定 $n$
2. 对于$k = 0, \dots, n$
3. | 令$w = x^k$
4. | 对于 $j = 0, \dots, k - 1$
5. | | 设 $w = w - \frac{\langle v_j, w \rangle}{\langle v_j, v_j \rangle} v_j$
6. | 令$v_k = w$
7. 返回 $v_0, \dots, v_n$
:::

内积$\langle x^i, x^j \rangle$都是分数，因此Go函数使用精确分数。多项式写成系数列表，从常数项开始向上排列。

```go file=examples/N7/hilbert/hilbert.go region=gram-schmidt
for k := 0; k <= n; k++ {
    w := make([]*big.Rat, k+1) // w = x^k
    for i := range w {
        w[i] = new(big.Rat)
    }
    w[k].SetInt64(1)
    for _, u := range v {
        c := new(big.Rat).Quo(Inner(u, w), Inner(u, u))
        for i := range u { // w = w - c u
            w[i].Sub(w[i], new(big.Rat).Mul(c, u[i]))
        }
    }
    v = append(v, w)
}
```

::: proposition prop:hilb-legendre (勒让德系统是完备的)
函数$q_n = v_n / \lVert v_n \rVert$、$n \ge 0$构成$L^2[-1, 1]$的完备正交系。
:::

::: proof
$v_n$两两正交，所以$q_n$是正交归一的。$q_0, \dots, q_n$张成空间等于$1, x, \dots, x^n$的张成空间，所以$q_n$的有限线性组合就是多项式。设$f \in L^2[-1, 1]$，$\varepsilon > 0$。由@thm:lsp-dense可知，在$[-1, 1]$上存在连续的$g$，使得$\lVert f - g \rVert_2 < \varepsilon$。取$g$在$\mathbb{R}$中紧支，并将其截断到$[-1, 1]$上。由魏尔斯特拉斯定理（@thm:sw-weierstrass）可知，在$[-1, 1]$上存在多项式$p$，使得$|g - p| < \varepsilon$，因此$\lVert g - p \rVert_2 \le \sqrt2 \, \varepsilon$。所以多项式稠密，从而该系统完备。
:::

::: lean prop:hilb-legendre
:::

由$P_n$的范数可得$q_n = \sqrt{(2n + 1)/2} \, P_n$。

::: example ex:hilb-legendre-abs ($|x|$的勒让德级数)
设$f(x) = |x|$。它在$P_n$上的系数为$a_n = \langle P_n, f \rangle / \lVert P_n \rVert^2 = \frac{2n + 1}{2} \int_{-1}^{1} P_n f$。因为$f$是偶函数，所以对奇数$n$有$a_n = 0$。例如
$$ a_0 = \frac12 \int_{-1}^{1} |x| \, dx = \frac12 , \qquad a_2 = \frac52 \cdot 2 \int_0^1 \frac{3 x^3 - x}{2} \, dx = \frac58 . $$
所以，到次数不超过$2$的多项式的投影是$\frac12 + \frac58 \cdot \frac12 (3 x^2 - 1) = \frac{3}{16} + \frac{15}{16} x^2$，即$p$的@ex:hilb-best-quadratic，无需线性系统。接下来的系数是$a_4 = -\frac{3}{16}$、$a_6 = \frac{13}{128}$、$a_8 = -\frac{17}{256}$和$a_{10} = \frac{49}{1024}$。

在次数不超过$n$的多项式上的投影$p_n$满足$\lVert f - p_n \rVert^2 = \frac23 - \sum_{k \le n} a_k^2 \lVert P_k \rVert^2$，由@thm:hilb-decomposition可得。所以
$$ \lVert f - p_0 \rVert^2 = \frac23 - \frac14 \cdot 2 = \frac16 , \qquad \lVert f - p_2 \rVert^2 = \frac16 - \frac{25}{64} \cdot \frac25 = \frac{1}{96} . $$
同样的步骤给出$n = 4$时的$\frac{1}{384}$和$n = 10$时的$\frac{147}{524288}$，所以$\lVert f - p_{10} \rVert \approx 0.0167$。由@thm:hilb-parseval可知，误差趋于$0$。
:::

@fig:hilb-legendre的另外两个面板显示投影$p_2$、$p_4$和$p_{10}$，以及$n = 0, 2, \dots, 10$的误差。误差在$|x|$的拐角$0$附近最大。

::: figure fig:hilb-legendre {fig=n7-hilb-legendre width=0.95}
左：勒让德多项式$P_0, \dots, P_5$在$[-1, 1]$上的图像。多项式$P_n$在$(-1, 1)$中有$n$个根，且$P_n(1) = 1$。中：函数$|x|$（黑色）以及它在次数不超过$2$、$4$、$10$的多项式上的投影$p_2$、$p_4$、$p_{10}$。右：误差$\lVert |x| - p_n \rVert_2$随$n = 0, 2, \dots, 10$变化的图像，从$\frac{1}{\sqrt 6} \approx 0.408$到$0.0167$。
:::

## 可分希尔伯特空间

具有可数稠密子集的希尔伯特空间（@def:mtop-separable）称为**可分希尔伯特空间**。空间$\mathbb{K}^n$、$\ell^2$和$L^2[-1, 1]$都是可分的。

::: theorem thm:hilb-separable (可分希尔伯特空间)
设$H$是希尔伯特空间。则$H$可分，当且仅当它有可数完备正交系。此时存在从$H$到$\mathbb{K}^n$的酉映射，其中$n$取某个值；或者存在到$\ell^2$的酉映射。
:::

::: lean thm:hilb-separable
:::

@exr:hilb-separable给出了证明。其中一个方向对稠密序列应用格拉姆-施密特过程。另一个方向使用$e_k$的有理系数有限组合。

所以，在酉变换意义下只有一个无限维可分希尔伯特空间，$\ell^2$。空间$L^2[-1, 1]$、$L^2[0, 1]$和$H_0^1$都是$\ell^2$的副本。对于$H_0^1$，映射$f \mapsto f'$是映入$L^2[0, 1]$的等距映射，所以$H_0^1$可分。

::: check chk:hilb-orthonormal
1. 级数$\sum_k \frac1k e_k$在$\ell^2$中收敛吗？$\sum_k \frac{1}{\sqrt k} e_k$收敛吗？
2. 求$e^x$在$[-1, 1]$上的勒让德级数中$P_1$的系数。
3. 设$(e_k)$为完备正交系，且$x = \sum_k c_k e_k$、$y = \sum_k d_k e_k$。给出$\lVert x - y \rVert^2$关于$c_k$和$d_k$的表达式。
:::
