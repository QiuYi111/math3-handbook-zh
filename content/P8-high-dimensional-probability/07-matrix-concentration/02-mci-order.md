---
title: 对称矩阵的顺序
---

要说一个矩阵不超过另一个矩阵，我们比较它们的二次型。

::: definition def:mci-loewner (洛温纳序)
设$A$和$B$为对称$n \times n$矩阵。当$B - A$是半正定矩阵时，记作$A \preceq B$，即对每个$x \in \mathbb{R}^n$都有$\langle x, Ax \rangle \le \langle x, Bx \rangle$。这称为**洛恩纳序**。
:::

它是一个偏序：如果$A \preceq B$和$B \preceq A$，则$B - A$的所有特征值都是$0$和$A = B$。对于$n \ge 2$来说，它不是全序。@fig:mci-cone展示了矩阵$X \succeq 0$和集合$0 \preceq X \preceq B$对应于$n = 2$。

::: figure fig:mci-cone {fig=p8-mci-cone width=0.85 panels=2}
对称矩阵以行$(z + x, y)$和$(y, z - x)$为点$(x, y, z)$。（a）正半定矩阵的锥$z \ge \sqrt{x^2 + y^2}$。（b）位于$0$与矩阵$B$之间的部分，上方的点。其两个锥在虚线椭圆处相交。
:::

::: lemma lem:mci-order-rules (运算顺序规则)
设$A$和$B$为对称$n \times n$矩阵。

1. 如果$A \preceq B$和$C$是一个$m \times n$矩阵，则$CAC^{\mathsf T} \preceq CBC^{\mathsf T}$。
2. 若$A \preceq B$，则$A$的$k$-大特征值不超过$B$的对应特征值，对每个$k$成立。
3. 若$f \le g$在区间上且$A$的所有特征值，则$f(A) \preceq g(A)$。
4. 如果$A \preceq B$和$P \succeq 0$，那么$\operatorname{tr}(PA) \le \operatorname{tr}(PB)$。
:::

::: proof
1. $\langle x, C(B - A)C^{\mathsf T} x \rangle = \langle C^{\mathsf T} x, (B - A) C^{\mathsf T} x \rangle \ge 0$.
2. 这是@cor:man-weyl对于$B = A + (B - A)$，其中$\lambda_{\min}(B - A) \ge 0$。
3. 矩阵$g(A) - f(A)$的特征值为$g(\lambda_i) - f(\lambda_i) \ge 0$。
4. $PD$与$D = B - A$的迹等于$P^{1/2} D P^{1/2}$，后者由第1部分知为半正定。
:::

规则3两边具有相同的$A$。下一个规则包含两个矩阵，但仅涉及迹。

::: proposition prop:mci-trace-monotone (单调迹函数) {lean="none: not in Mathlib"}
设$f$在包含$A$和$B$所有特征值的区间上是递增的。若$A \preceq B$，则$\operatorname{tr} f(A) \le \operatorname{tr} f(B)$。
:::

证明是@exr:mci-trace-monotone。没有迹时，该命题为假，正方形也是如此。

::: example ex:mci-square (正方形并不保持顺序)
设$P = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$和$Q = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$。则$Q - P = \operatorname{diag}(1, 0)$，所以$0 \preceq P \preceq Q$。但
$$ Q^2 - P^2 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix} - \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 1 \\ 1 & 0 \end{bmatrix} $$
具有行列式$-1$和特征值$(3 \pm \sqrt{13})/2$。其中一个是$-0.303$。
:::

在区间上的一个函数$f$是**算子单调函数**，当且仅当对任意大小的对称矩阵，其特征值位于该区间内时，$A \preceq B$给出$f(A) \preceq f(B)$。

::: theorem thm:mci-log-monotone (反函数与对数)
设$A$为正定矩阵且$A \preceq B$。则$B$为正定矩阵，且
$$ B^{-1} \preceq A^{-1} , \qquad \log A \preceq \log B . $$ {#eq:mci-log-monotone}
:::

::: proof
对于$x \ne 0$我们有$\langle x, Bx \rangle \ge \langle x, Ax \rangle > 0$。由规则1结合$C = B^{-1/2}$，矩阵$D = B^{-1/2} A B^{-1/2}$满足$D \preceq I$。因此$D$的特征值位于$(0, 1]$，$D^{-1} = B^{1/2} A^{-1} B^{1/2}$的特征值至少为$1$，且$I \preceq D^{-1}$。再次应用规则1结合$C = B^{-1/2}$得到$B^{-1} \preceq A^{-1}$。

对数是反函数的积分。对于一个数 $a > 0$
$$ \log a = \int_0^\infty \Big( \frac{1}{1 + s} - \frac{1}{a + s} \Big) \, ds , $$ {#eq:mci-log-integral}
由于从起点到$R$的积分是$\log(1 + R) - \log(a + R) + \log a$。将$a$替换为$A$的特征值后，这变为$\log A = \int_0^\infty \big( (1 + s)^{-1} I - (A + sI)^{-1} \big) \, ds$，逐项成立。对于每一个$s \ge 0$，我们有$A + sI \preceq B + sI$，其中第一部分给出$-(A + sI)^{-1} \preceq -(B + sI)^{-1}$。因此，对于每一个$x$，函数$\langle x, (\log A) x \rangle$的被积函数不超过$\langle x, (\log B) x \rangle$的被积函数。
:::

在@fig:mci-monotone中，对于另一个$P$，我们有$P \preceq Q_s$，但在（a）图中，两条曲线均低于$0$。因此指数函数不是算子单调的。由$X \preceq Y$可取对数，但仅在迹的意义下可取指数。

::: figure fig:mci-monotone {fig=p8-mci-monotone width=0.85 panels=2}
$f(Q_s) - f(P)$相对于$s$的最小特征值，对应$Q_s = P + s \operatorname{diag}(1, \frac1{20})$和$P$，行分别为$(2, 1)$和$(1, 1)$。（a）$f(x) = e^x$，实线，以及$f(x) = x^2$，虚线。（b）$f(x) = \log x$，实线，以及$f(x) = -1/x$，虚线。
:::

::: check chk:mci-order
1. 找出两个对称矩阵 $2 \times 2$ $A$ 和 $B$，它们既不是 $A \preceq B$ 也不是 $B \preceq A$。
2. 设 $A \preceq B$。是 $\operatorname{tr} A^3 \le \operatorname{tr} B^3$吗？是 $\operatorname{tr} A^2 \le \operatorname{tr} B^2$吗？
3. 对于哪些对称的$A$，$A \preceq \lVert A \rVert I$成立，以及对于哪些$I + A \preceq e^A$？
:::
