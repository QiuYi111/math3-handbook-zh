---
title: 练习
---

::: exercise exr:mci-signs {level=1}
设$S = \sum_{i \le n} \varepsilon_i e_i e_i^{\mathsf T}$。计算$\sigma^2$和$\lVert S \rVert$，以及对于$\mathbb{E} \lVert S \rVert$，@thm:mci-khinchin和@cor:mci-expectation给出的界。
:::

::: exercise exr:mci-projection {level=1}
设$P$是秩为$k$的正交投影矩阵，且$s \in \mathbb{R}$。证明$e^{sP} = I + (e^s - 1)P$。当$a > -1$时，$\operatorname{tr} e^{sP}$和$\log(I + aP)$分别是多少？
:::

::: exercise exr:mci-congruence {level=1}
设$A \preceq B$和$C \succeq 0$。$CAC \preceq CBC$是否成立？是否需要$C \succeq 0$？
:::

::: exercise exr:mci-number {level=1}
计算@cor:mci-expectation对$\sigma = M = 1$和$n = 100$的界限，然后计算对$n = 10^6$的界限。
:::

::: exercise exr:mci-trace-monotone {level=2}
证明 @prop:mci-trace-monotone。
:::

::: exercise exr:mci-inverse {level=2}
设$A$为正定矩阵。证明$\langle x, A^{-1} x \rangle = \max_y \big( 2 \langle x, y \rangle - \langle y, Ay \rangle \big)$，并再次得出：由$A \preceq B$可推出$B^{-1} \preceq A^{-1}$。
:::

::: exercise exr:mci-rectangular {level=2}
用矩阵$X^\ast = \begin{bmatrix} 0 & X \\ X^{\mathsf T} & 0 \end{bmatrix}$证明@cor:mci-rectangular。首先证明$\lambda_{\max}(X^\ast) = \lVert X \rVert$。
:::

::: exercise exr:mci-expectation {level=2}
证明 @cor:mci-expectation。

1. 对于$0 < \lambda < 3/M$，证明$\mathbb{E} \lambda_{\max}(S) \le \frac1\lambda (\log n + g\sigma^2)$，利用@thm:mci-bernstein证明中的$g$。然后取$\frac1\lambda = \frac M3 + \frac{\sigma}{\sqrt{2 \log n}}$。
2. 对于范数，使用对角线上为$S$和$-S$的块矩阵。
:::

::: exercise exr:mci-commuting {level=2}
设$A$和$B$是对称矩阵。

1. 设$AB = BA$。证明$e^{A+B} = e^A e^B$，从而@eq:mci-golden-thompson取等号。
2. 设 $e^{A+B} = e^A e^B$。证明 $AB = BA$。
:::

::: exercise exr:mci-three {level=3}
设$A$、$B$和$C$为@ex:mci-three的矩阵。证明$\operatorname{tr}(e^A e^B e^C) = \cosh s \, (2 - \sinh^2 s)$。对于哪些$s$，$\operatorname{tr} e^{A+B+C}$的绝对值大于该数值？
:::

::: exercise exr:mci-variational {level=3}
证明@lem:mci-variational。提示：对$P = e^{H + \log A}$计算$D(T \Vert P)$。
:::

::: exercise exr:mci-root {level=3}
设 $0 \preceq A \preceq B$。证明 $A^{1/2} \preceq B^{1/2}$。提示：对于正定矩阵 $B$，证明 $\lVert A^{1/2} B^{-1/2} \rVert \le 1$，并比较 $A^{1/2} B^{-1/2}$ 与 $B^{-1/4} A^{1/2} B^{-1/4}$ 的特征值。
:::

::: exercise exr:mci-coupons {level=3}
代入$0 < \eta < 1$和$N \le (1 - \eta) n \log n$至@ex:mci-coupons，设$Z$为未出现的优惠券数量。

1. 证明 $\operatorname{Var} Z \le \mathbb{E} Z$，证明 $\mathbb{E} Z \to \infty$，并证明 $\mathbb{P}(Z = 0) \to 0$ 对于 $n \to \infty$。
2. 推得，@eq:mci-chernoff第二行中的因子$n$不能被常数替代。
:::

::: exercise exr:mci-khinchin {level=3}
证明@thm:mci-khinchin，对符号情形及高斯变量成立。
:::

::: exercise exr:mci-lower {level=3}
设 $S = \sum_i \varepsilon_i A_i$ 和 $\sigma^2 = \lVert \sum_i A_i^2 \rVert$。证明对每个 $x \in \mathbb{R}^n$，有 $\mathbb{E} \lvert Sx \rvert^4 \le 3 \big( \mathbb{E} \lvert Sx \rvert^2 \big)^2$，并由此得出 $\mathbb{E} \lVert S \rVert \ge \sigma/\sqrt3$。
:::

::: exercise exr:mci-schatten {level=4 source=buchholz2005}
设$S = \sum_i \varepsilon_i A_i$，$V = \sum_i A_i^2$，并设$p \ge 1$为整数。证明
$$ \mathbb{E} \operatorname{tr} S^{2p} \le (2p - 1)^p \operatorname{tr} V^p . $$

1. 设$q \ge 1$为奇数，且对对称矩阵$W$、$Z$和$A$有$W - Z = 2A$。证明$\operatorname{tr}\big( A(W^q - Z^q) \big) \le q \operatorname{tr}\big( A^2 (W^{q-1} + Z^{q-1}) \big)$。
2. 先对一个符号取平均值$\varepsilon_i$，并证明$\mathbb{E} \operatorname{tr} S^{2p} \le (2p - 1) \, \mathbb{E} \operatorname{tr}(V S^{2p-2})$。
3. 证明正半定矩阵乘积的迹的赫尔德不等式，并由此完成证明。
4. 由此找出$\mathbb{E} \lVert S \rVert$的阶为$\sigma \sqrt{1 + \log n}$的界，且不涉及指数函数。
:::

::: exercise exr:mci-families {level=2 compute=true}
这个包包含三组矩阵：第一组是$i \le n$（`DiagonalFamily`）的矩阵$e_i e_i^{\mathsf T}$；第二组是矩阵，其所有满足$\lvert i - j \rvert = k$的位置$1$，其中$0 \le k < n$（`ToeplitzFamily`）；第三组是@ex:mci-gaussian-full的矩阵$A_{ij}$（`FullFamily`）。将每组矩阵除以其$\sigma$，使所有矩阵的方差相同。计算$n = 8, 16, 32$时$\lVert \sum_i \varepsilon_i A_i \rVert$的均值，并与@eq:mci-khinchin比较。
:::

::: exercise exr:mci-lean-congruence {level=2 lean=true}
证明对称矩阵$C$的@lem:mci-order-rules的第一部分，在Lean中成立。Mathlib中矩阵的序关系是@def:mci-loewner所定义的。

```lean
open scoped MatrixOrder

example {n : Type*} [Fintype n] (A B C : Matrix n n ℝ) (hC : C.IsSymm) (h : A ≤ B) :
    C * A * C ≤ C * B * C := by
  sorry
```
:::

## 讨论一下

- **和同学讨论。** 解释为何霍夫丁不等式的证明对矩阵失效，以及利布定理用什么代替$e^{a+b} = e^a e^b$。
- **讨论。** 一家公司用矩阵 $\hat A$ 的 @prop:mci-completion 填充评分表中的空缺。人们会评价他们选择观看的电影。哪一个假设不成立，误差会朝哪个方向偏移？
- **项目。** 将`EdgeSum`中的符号替换为取值为$1$和$0$，减去均值，然后分别对少量项和大量项，将范数与@eq:mci-expectation比较。
