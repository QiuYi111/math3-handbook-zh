---
title: 比较定理
---

## 提升一个态射

在消解@eq:resl-over-z4上，恒等式$\mathbb{Z}/2$可提升为各次数上的恒等式，也可提升为乘以$3$的恒等式。这两个提升相差乘以$2$，而该乘法是一个微分。这一结论在一般情况下成立，且每一步都使用同一个引理。

::: lemma lem:resl-lift (通过正合列提升)
设$A \xrightarrow{f} B \xrightarrow{g} C$在阿贝尔范畴中于$B$处正合，设$P$是投射对象。对每个满足$gx = 0$的$x\colon P \to B$，都存在一个$y\colon P \to A$，使$fy = x$成立。
:::

::: proof
态射$x$经过$\ker g$分解，并且$\ker g = \operatorname{im} f$。态射$A \to \operatorname{im} f$是满射，所以$P \to \operatorname{im} f$能提升为$A$。
:::

::: lean lem:resl-lift
:::

::: theorem thm:resl-comparison (比较定理)
设$f\colon M \to N$是abelian范畴$\mathcal{A}$中的一个态射。

1. 设$P$是由投射对象构成的复形，当$i > 0$时$P^i = 0$，设$\varepsilon\colon P \to M$是复形之间的态射。设$\eta\colon Q \to N$是从一个满足当$i > 0$时$Q^i = 0$的复形出发的拟同构。那么存在一个复形态射$\varphi\colon P \to Q$，使$\eta\varphi = f\varepsilon$成立，且任意两个这样的态射都同伦。
2. 设$I$是由内射对象构成的复形，当$i < 0$时$I^i = 0$，设$\eta\colon N \to I$是复形之间的态射。设$\varepsilon\colon M \to Q$是到某个复形的拟同构，该复形满足当$i < 0$时$Q^i = 0$。那么存在一个复形态射$\varphi\colon Q \to I$，使$\varphi\varepsilon = \eta f$成立，且任意两个这样的态射都同伦。
:::

::: lean thm:resl-comparison
:::

这是**分解的比较定理**。在第1部分中，$Q$的项不必是投射对象，$P$也不必正合。@fig:resl-lift展示了证明中的一步。

::: figure fig:resl-lift {fig=a10-resl-lift width=0.95}
证明中的一步。彩色复合映射$P_n \to P_{n-1} \to Q_{n-1}$在$Q_{n-2}$中变为$0$。下面一行在$Q_{n-1}$处正合，且$P_n$是投射对象，所以这个复合映射能提升为虚线箭头$\varphi_n$。
:::

::: proof
第2部分就是第1部分在范畴$\mathcal{A}^{\mathrm{op}}$中的情形。我们证明第1部分，并同样记$Q_n = Q^{-n}$。行$\cdots \to Q_1 \to Q_0 \xrightarrow{\eta} N \to 0$是正合的。

*存在一个提升。* 由于$\eta$是满射，$f\varepsilon\colon P_0 \to N$可提升为$\varphi_0\colon P_0 \to Q_0$。当$n = 1$时，有$\eta\varphi_0 d = f\varepsilon d = 0$；当$n \geq 2$时，有$d\varphi_{n-1}d = \varphi_{n-2}dd = 0$。因此，在每种情况下，@lem:resl-lift都给出$\varphi_n\colon P_n \to Q_n$，满足$d\varphi_n = \varphi_{n-1}d$。

*任意两个提升都是同伦的。* 设$\theta = \varphi - \varphi'$，其中它们是两个提升。我们构造$s_n\colon P_n \to Q_{n+1}$，使得
$$ \theta_n = d s_n + s_{n-1} d , $$ {#eq:resl-homotopy-step}
其中$s_{-1} = 0$。对于$n = 0$，我们有$\eta\theta_0 = 0$，因此@lem:resl-lift给出$s_0$，且$ds_0 = \theta_0$。对于$n \geq 1$，
$$ d(\theta_n - s_{n-1}d) = \theta_{n-1}d - ds_{n-1}d = (\theta_{n-1} - ds_{n-1})d = s_{n-2}dd = 0 . $$
因此，$\theta_n - s_{n-1}d$可提升为$s_n\colon P_n \to Q_{n+1}$。取$s^{-n} = s_n$，这些态射构成一个同伦（@def:chcx-homotopy）。
:::

::: corollary cor:resl-unique (一个对象的两个分解)
设$P$和$P'$是$M$的投射分解。存在一个同伦等价$\varphi\colon P \to P'$，满足$\varepsilon'\varphi = \varepsilon$，且在同伦意义下唯一。对于$M$的两个单射分解$I$和$I'$也同样成立，存在一个同伦等价$\varphi\colon I \to I'$，使得$\varphi\eta = \eta'$。
:::

::: lean cor:resl-unique
:::

@exr:resl-unique要求给出证明。设$\mathcal{A}$有足够多的投射对象，并为每个对象$M$选取一个投射分解$P_M$。提升的复合提升复合。因此，提升$P_M \to P_N$的类构成一个加法函子$\mathcal{A} \to \mathsf{K}(\mathcal{A})$，而另选一组分解会给出同构的函子。对单射分解也同样成立。

## 每个分解的共同特征

::: proposition prop:resl-invariant (选择的独立性) {lean="none: the proof is long and is left to a later pass"}
设$F\colon \mathcal{A} \to \mathcal{B}$是阿贝尔范畴之间的加法函子，设$P$和$P'$是$M$的投射分解。则对每个$i$，都有$H^i(F(P)) \cong H^i(F(P'))$。若$H^{-n}(F(P)) \neq 0$，则$M$的每个投射分解在次数$-n$处都有一个非零项。对单射分解以及次数$n$的情况也同样成立。
:::

::: proof
$F$保持同伦等价（@prop:chcx-additive-homotopy），且同伦的态射在上同调上相同（@prop:chcx-homotopy-cohomology）。非零的上同调需要一个非零项。
:::

这解答了@sec:resl-opening的问题。第四章为对象$H^i(F(P))$赋予了名称。

::: example ex:resl-infinite (永不终止的行)
设$F = - \otimes \mathbb{Z}/2$。在$\mathbb{Z}/4$上，它把@eq:resl-over-z4的每个映射都变为$0$。因此，对每个$n \geq 0$，都有$H^{-n}(F(P)) = \mathbb{Z}/2$。在$R = \mathbb{Z}[C_2]$上，环元素$2$、$1 - g$和$1 + g$在$\mathbb{Z}/2$上作用均为$0$。因此，$F$把@eq:resl-over-zc2的每个映射都变为$0$，且对每个$n \geq 1$，都有$H^{-n}(F(P)) = (\mathbb{Z}/2)^2$。所以在这两个环上，$\mathbb{Z}/2$都没有有限投射分解。
:::

## 两个提升及其同伦

::: example ex:resl-compare (一个短分解和一个长分解)
设$k$是域，$R = k[x]$，且$x$在$k$上的作用为$0$。模$k$有分解$P$，其中$P_1 = P_0 = R$，$d(r) = xr$。第二个人取两个生成元，都等于$1$。于是$Q_1 = Q_0 = R^2$，其中$d(u, v) = (xu + v, -v)$，$\eta(a, b) = a(0) + b(0)$。这个$Q$是一个分解。映射$d$是一对一的，而$\eta(a, b) = 0$意味着对某个$u$有$a + b = xu$，所以$(a, b) = d(u, -b)$。

*态射。* 我们通过$\varphi_0(1) = \varphi_1(1) = (1, 0)$和$\psi_0(a, b) = a + b$分别在两个方向上提升$k$的恒等态射，得到$\psi_1(u, v) = u$。于是$d\varphi_1(1) = (x, 0) = \varphi_0(x)$和$\psi_0d(u, v) = xu = d\psi_1(u, v)$。此外$\psi\varphi = 1$，且$\varphi\psi$不是恒等态射。令$s_0(a, b) = (0, -b)$。在次数$0$处得到$ds_0(a, b) = (-b, b) = (a, b) - \varphi_0\psi_0(a, b)$。在次数$-1$处得到$s_0d(u, v) = (0, v) = (u, v) - \varphi_1\psi_1(u, v)$。因此$1 - \varphi\psi = ds + sd$，且$P$和$Q$同伦等价。

*另一个提升。* 第一个人也可以把$1$送到第二个生成元：$\varphi'_0(1) = (0, 1)$。于是$\varphi'_1(1) = (1, -x)$，因为$d(1, -x) = (0, x)$。从$\varphi'$到$\varphi$的同伦是$s_0(1) = (0, 1)$。确实，$ds_0(1) = (1, -1) = \varphi_0(1) - \varphi'_0(1)$和$s_0d(1) = (0, x) = \varphi_1(1) - \varphi'_1(1)$。见@fig:resl-homotopy。
:::

::: figure fig:resl-homotopy {fig=a10-resl-homotopy width=0.95}
$k$的恒等态射在$R = k[x]$上的两个提升，从短分解到长分解。虚线箭头$s_0$连接它们：右侧为$\varphi_0 - \varphi'_0 = ds_0$，左侧为$\varphi_1 - \varphi'_1 = s_0d$。
:::

::: algorithm alg:resl-lift (映射的提升与两个提升之间的同伦)
输入：在有限域上的有限维代数上，一个由有限秩自由模构成的复形$P$，以及$N$的由这类模构成的分解$Q$。此外，还有$P_0$上的映射$\varphi_0$和$\varphi'_0$，它们提升同一个$f\colon M \to N$，以及最后一个次数$L$。输出：在次数$n \leq L$中的提升$\varphi$和$\varphi'$，以及在次数$n < L$中从$\varphi'$到$\varphi$的同伦$s$。

1. 对于$n = 1, \dots, L$，以及$P_n$的每一个基元素$e$，解$d(y) = \varphi_{n-1}(d(e))$在$Q_n$中，并得到$\varphi_n(e) = y$。同样方式求$\varphi'$。
2. 对于$n = 0, \dots, L - 1$以及$P_n$的每一个基元素$e$，在$Q_{n+1}$中求解$d(y) = \varphi_n(e) - \varphi'_n(e) - s_{n-1}(d(e))$，并得到$s_n(e) = y$。
:::

在`examples/A10/resl`中，第2步是对映射`t[n]`$= \varphi_n - \varphi'_n$的循环。

```go file=examples/A10/resl/resl.go region=homotopy
var s []Map
for n := 0; n < len(t) && n < len(q); n++ {
    var rhs [][]int64
    for j, v := range t[n].Cols {
        if n > 0 {
            v = a.sub(v, a.Apply(s[n-1], p[n-1].Cols[j]), 1)
        }
        rhs = append(rhs, v)
    }
    sol, err := a.Solve(q[n], rhs)
    if err != nil {
        return nil, err
    }
    s = append(s, Map{Rank: len(q[n].Cols), Cols: sol})
}
```

::: check chk:resl-comparison
1. 证明中，我们在哪里用到$P_n$是投射模？又在哪里用到$Q$的行是正合的？
2. 本节开头的两个提升，分别是@eq:resl-over-z4上乘以$3$和乘以$1$的映射。求$s_n$，使对一切$n \geq 0$都有$2 = ds_n + s_{n-1}d$。
3. 求$\mathbb{Z}$在$\mathbb{Z}$上的一个投射分解，满足$P_1 \neq 0$；再求从该分解到$\mathbb{Z}$的同伦等价。
:::
