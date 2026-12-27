---
title: 逐分量条件数
---

把方程组$Ax = b$的第一个方程乘以$10^{10}$。解不变，也没有任何合理的方法会认为新方程组比原方程组更难处理。然而，如@fig:cond-scaling所示，$\kappa_\infty$可能增大到接近$10^{10}$倍。范数条件数用同一个数$\lVert \Delta A \rVert$来衡量$A$的变化；而相对于第一行很小的变化，相对于其他行却可能很大。舍入不会造成这样的变化。它让每个元素只发生很小的相对改变：存储的$a_{ij}$是$a_{ij}(1 + \delta_{ij})$，其中$|\delta_{ij}| \le u$。本节衡量的是$Ax = b$在这类变化下的条件数。

## 矩阵间的不等式

对于矩阵$M$，我们记$|M|$为元素取模得到的矩阵$|m_{ij}|$，与向量的情况相同；当$m_{ij} \le n_{ij}$对所有$i$和$j$成立时，记作$M \le N$。于是$|M + N| \le |M| + |N|$和$|MN| \le |M| \, |N|$，这对每个元素分别用三角不等式即可得到。若$M \ge 0$且$|x| \le |y|$，则$M|x| \le M|y|$。$\infty$-范数是绝对且单调的（@prop:cond-absolute-monotone），所以由$|x| \le |y|$得$\lVert x \rVert_\infty \le \lVert y \rVert_\infty$，并且$\lVert\, |M| \,\rVert_\infty = \lVert M \rVert_\infty$。此外，对于$M \ge 0$，有$\lVert M \rVert_\infty = \lVert Me \rVert_\infty$，其中$e = (1, \dots, 1)$，因为$Me$是各行行和组成的向量。

## 斯凯尔条件数

设$Ax = b$和$(A + \Delta A)(x + \Delta x) = b + \Delta b$满足
$$ |\Delta A| \le \varepsilon |A| , \qquad |\Delta b| \le \varepsilon |b| . $$ {#eq:cond-componentwise-change}
如同@thm:cond-perturbation的证明一样，有$\Delta x = A^{-1}(\Delta b - \Delta A \, x - \Delta A \, \Delta x)$。现在不取范数，而是对每个元素取模。由于$|b| = |Ax| \le |A| \, |x|$，
$$ |\Delta x| \le \varepsilon |A^{-1}| \big( |A| \, |x| + |A| \, |x| + |A| \, |\Delta x| \big) = \varepsilon \big( 2 |A^{-1}| \, |A| \, |x| + |A^{-1}| \, |A| \, |\Delta x| \big) . $$
取$\infty$-范数。由此可以引出两个条件数。

::: definition def:cond-skeel (分量条件数)
设$A$可逆且$x \ne 0$。矩阵$Ax = b$在$x$处的**分量条件数**为
$$ \operatorname{cond}(A, x) = \frac{\lVert\, |A^{-1}| \, |A| \, |x| \,\rVert_\infty}{\lVert x \rVert_\infty} , $$ {#eq:cond-componentwise}
以及$A$的**斯凯尔条件数**是
$$ \operatorname{cond}(A) = \lVert\, |A^{-1}| \, |A| \,\rVert_\infty . $$ {#eq:cond-skeel}
:::

代入上述数值，上面的不等式给出$\lVert \Delta x \rVert_\infty \le \varepsilon ( 2 \operatorname{cond}(A, x) \lVert x \rVert_\infty + \operatorname{cond}(A) \lVert \Delta x \rVert_\infty )$，所以当$\varepsilon \operatorname{cond}(A) < 1$时，
$$ \frac{\lVert \Delta x \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{2 \varepsilon \operatorname{cond}(A, x)}{1 - \varepsilon \operatorname{cond}(A)} . $$ {#eq:cond-componentwise-bound}
这是把@eq:cond-perturbation用于@eq:cond-componentwise-change这类变化时的对应结果，并且除因子 2 外是精确的[@higham2002，第 7.2 节]。

这三个数有如下大小关系：
$$ \operatorname{cond}(A, x) \le \operatorname{cond}(A) \le \kappa_\infty(A) . $$ {#eq:cond-order}
第一个不等式成立，因为$|A^{-1}| \, |A| \, |x| \le \lVert x \rVert_\infty |A^{-1}| \, |A| \, e$，当$x = e$时取等号。所以$\operatorname{cond}(A)$是$\operatorname{cond}(A, x)$能取到的最大值。第二个不等式成立，因为$\lVert\, |A^{-1}| \, |A| \,\rVert_\infty \le \lVert\, |A^{-1}| \,\rVert_\infty \lVert\, |A| \,\rVert_\infty = \lVert A^{-1} \rVert_\infty \lVert A \rVert_\infty$。

例：对于$A$，两行为$(1, 2)$和$(3, 4)$，
$$ |A^{-1}| \, |A| = \begin{bmatrix} 2 & 1 \\ 1.5 & 0.5 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 5 & 8 \\ 3 & 5 \end{bmatrix} , $$
所以$\operatorname{cond}(A) = 13$，而$\kappa_\infty(A) = 21$。测试`TestSkeelAndScaling`检验这个值。

$\operatorname{cond}(A)$的主要性质是：对行进行缩放不会改变它。设$D$为可逆对角矩阵。则$|(DA)^{-1}| = |A^{-1}| \, |D^{-1}|$且$|DA| = |D| \, |A|$，因为对角因子只是对行或列做数乘。由于$|D^{-1}| \, |D| = I$，
$$ \operatorname{cond}(DA) = \lVert\, |A^{-1}| \, |D^{-1}| \, |D| \, |A| \,\rVert_\infty = \operatorname{cond}(A) . $$ {#eq:cond-row-scaling}
这些变化@eq:cond-componentwise-change并未看到缩放现象：如果$|\Delta A| \le \varepsilon |A|$，那么$|D \Delta A| \le \varepsilon |DA|$。列的缩放是另一回事。它会改变未知数，并且会改变$\operatorname{cond}(A)$。

## 行的最优缩放

函数$\kappa_\infty(DA)$依赖于$D$，由@eq:cond-order和@eq:cond-row-scaling可知，它始终不小于$\operatorname{cond}(A)$。Bauer 证明了，最优的$D$能达到这个值[@bauer1963]。

::: theorem thm:cond-bauer-scaling (Bauer 的行缩放定理)
设$A$可逆。对于每个可逆对角矩阵$D$，有$\kappa_\infty(DA) \ge \operatorname{cond}(A)$。当$D = \operatorname{diag}(d_1, \dots, d_n)$满足$d_i = 1/(|A| e)_i$时取等号，这时$A$的每一行都被缩放成 1-范数为 1。所以
$$ \operatorname{cond}(A) = \min_D \kappa_\infty(DA) . $$ {#eq:cond-bauer}
:::

::: proof
由@eq:cond-row-scaling和@eq:cond-order得$\operatorname{cond}(A) = \operatorname{cond}(DA) \le \kappa_\infty(DA)$。现在令$d_i = 1/(|A|e)_i$，即矩阵$A$第$i$行的 1-范数的倒数；它不为零，因为$A$可逆。$DA$的每一行的 1-范数都是 1，所以$\lVert DA \rVert_\infty = 1$。矩阵$|A^{-1} D^{-1}| = |A^{-1}| \, |D^{-1}|$非负，且$|D^{-1}| e = |A| e$。所以
$$ \lVert A^{-1} D^{-1} \rVert_\infty = \lVert\, |A^{-1}| \, |D^{-1}| e \,\rVert_\infty = \lVert\, |A^{-1}| \, |A| e \,\rVert_\infty = \lVert\, |A^{-1}| \, |A| \,\rVert_\infty = \operatorname{cond}(A) . $$
因此$\kappa_\infty(DA) = 1 \cdot \operatorname{cond}(A)$。
:::

这种缩放称为行**均衡**：把各行缩放到具有相同的范数。实际中，既缩放行，也常常缩放列，并把缩放因子舍入到 2 的幂，这样缩放本身不会产生舍入误差。LAPACK 例程`xGEEQUB`计算这类缩放因子。下面的算法计算$\operatorname{cond}(A)$和均衡后的矩阵。

::: algorithm alg:cond-skeel (Skeel 条件数与行均衡)
1. 用部分主元的LU分解计算$X = A^{-1}$
2. 返回 $\operatorname{cond}(A) = \lVert\, |X| \, |A| \,\rVert_\infty$
3. 对于$i = 1, \dots, n$
4. | $d_i \leftarrow 1 / \lVert \text{row } i \text{ of } A \rVert_1$
5. | 第$i$行 of $DA$ $\leftarrow d_i \cdot$ 第$i$行 of $A$
6. 返回 $d$ 和 $DA$
:::

`Skeel`函数处理第1和第2行，`norms`包的`Equilibrate`处理第3到第6行。

```go file=examples/C3/norms/norms.go region=skeel
X, err := mat.Inverse(A)
if err != nil {
    return math.Inf(1), err
}
return mat.Mul(X.Abs(), A.Abs()).NormInf(), nil
```

```go file=examples/C3/norms/norms.go region=equilibrate
d := make([]float64, A.Rows)
DA := A.Copy()
for i := range d {
    d[i] = 1 / mat.Norm1Vec(A.Row(i))
    for j := range DA.Row(i) {
        DA.Row(i)[j] *= d[i]
    }
}
```

@fig:cond-scaling展示了三组对角线严重失衡的矩阵数值。测试`TestSkeelAndScaling`生成一个五阶随机矩阵。它验证在行缩放下，$\operatorname{cond}$不会改变至$10^8$以内。它还验证等价化矩阵的$\kappa_\infty$等于$\operatorname{cond}(A)$，精确到十位数字，并且随机对角缩放永远不会使$\kappa_\infty$变小。

::: figure fig:cond-scaling {fig=c3-cond-scaling width=0.8}
矩阵$D_k B$，其中$B$的行分别为$(4, 1, 0, 1)$、$(1, 4, 1, 0)$、$(0, 1, 4, 1)$、$(1, 0, 2, 5)$和$D_k = \operatorname{diag}(10^k, 1, 1, 1)$，对应$k = 0, \dots, 10$。条件数$\kappa_\infty(D_k B)$（点）从$4$增长到约$2.8 \cdot 10^{10}$。Skeel数$\operatorname{cond}(D_k B)$（线）以及$\kappa_\infty$的等价化矩阵（圆圈）在每一个$k$时均保持在$101/29 \approx 3.48$。
:::

::: check chk:cond-componentwise
1. 求 $\operatorname{cond}(A)$ 对 $A = \operatorname{diag}(1, 10^{-8})$ 的导数，并与 $\kappa_\infty(A)$ 比较。
2. 求 $\operatorname{cond}(A, x)$，已知 $A$，使用行 $(1, 2)$ 和 $(3, 4)$ 在 $x = (1, 0)$ 处。
3. 求 $A$ 中以 $(1, 2)$ 和 $(3, 4)$ 为行的 $D$ 对 @thm:cond-bauer-scaling 的行缩放，并验证 $\kappa_\infty(DA) = 13$。
:::
