---
title: 计算范数
---

给定矩阵$A$从$\ell^p$到$\ell^q$的范数有多大？有三种情况有公式。从$\ell^1$到$\ell^q$，它是列的最大的$\ell^q$范数。从$\ell^p$到$\ell^\infty$，它是行的最大的$\ell^{p'}$范数。从$\ell^2$到$\ell^2$，它是最奇异值。一般地，$\lVert Ax \rVert_q$在$\ell^p$的单位球面上可能有许多局部最大值。

对于向量$y \ne 0$和$1 < q < \infty$，令$D_q(y)$为将各项取为$\operatorname{sgn}(y_i) |y_i|^{q-1}$的向量，再除以它在$\ell^{q'}$中的范数。这是霍尔德不等式取等的情形：$D_q(y)$是唯一的向量$u$，满足$\lVert u \rVert_{q'} = 1$和$\sum_i y_i \overline{u_i} = \lVert y \rVert_q$。

::: algorithm alg:hip-norm (计算范数的幂法)
1. 输入：矩阵$A \ne 0$，指数$1 < p, q < \infty$，起点$x$满足$\lVert x \rVert_p = 1$和$Ax \ne 0$，以及步数$N$
2. 重复$N$次：令$u = D_q(Ax)$，再令$z = A^* u$，再令$x = D_{p'}(z)$
3. 返回 $\lVert Ax \rVert_q$ 和 $x$
:::

```go file=examples/N13/interpolation/interpolation.go region=power
value := Norm(Mul(a, x), q)
for k := 0; k < steps && value > 0; k++ {
    u := Dual(Mul(a, x), q)
    x = Dual(MulAdj(a, u), Conj(p))
    value = Norm(Mul(a, x), q)
}
```

对于$p = q = 2$，这是矩阵$A^* A$的通常幂法。

::: proposition prop:hip-power (该方法得到什么) {lean="none: Mathlib has no norms of matrices between two different spaces of this kind computed by iteration"}
设$1 < p, q < \infty$，并设$\lVert A \rVert$为$A \ne 0$从$\ell^p$到$\ell^q$的范数。

1. $\lVert Ax \rVert_q$的值从一步到下一步从不下降，且没有一个超过$\lVert A \rVert$。
2. 设 $A$ 的所有元素至少为 $0$，且设 $p \ge q$。若一个向量 $x$ 的元素为 $x_j > 0$ 和 $\lVert x \rVert_p = 1$，满足 $A^{T} (Ax)^{q-1} = \lambda^q x^{p-1}$ 与 $\lambda > 0$，且幂运算按元素逐项进行，则有 $\lVert A \rVert = \lambda$。
3. 若$A$的所有元素都为正且$p \ge q$，则从每个元素至少为$0$的起点出发，数值都收敛到$\lVert A \rVert$。
:::

::: proof
1. 设 $y = Ax$, $u = D_q(y)$, $z = A^* u$ 和 $x^+ = D_{p'}(z)$。由霍尔德不等式
$$ \lVert Ax \rVert_q = \sum_i y_i \overline{u_i} = \sum_j x_j \overline{z_j} \le \lVert z \rVert_{p'} = \sum_j x_j^+ \overline{z_j} = \sum_i (A x^+)_i \overline{u_i} \le \lVert A x^+ \rVert_q . $$ {#eq:hip-power}

2. 设$f$是向量。由于$|Af| \le A|f|$，可取$f_j \ge 0$。设$y = Ax$。函数$t \mapsto t^q$是凸的，且$\sum_j a_{ij} x_j = y_i$。因此詹森不等式给出
$$ (Af)_i^q = \Big( \sum_j a_{ij} x_j \, \frac{f_j}{x_j} \Big)^q \le y_i^{q-1} \sum_j a_{ij} x_j \Big( \frac{f_j}{x_j} \Big)^q . $$
对$i$求和，并结合$x$的等式，得到$\lVert Af \rVert_q^q \le \lambda^q \sum_j x_j^p (f_j / x_j)^q$。由于$\sum_j x_j^p = 1$和$q \le p$，这个和至多为$\big( \sum_j x_j^p (f_j / x_j)^p \big)^{q/p} = \lVert f \rVert_p^q$。对于$f = x$，每一步都是等式。

3. 这是@exr:hip-hilbert-compute的第一部分。
:::

::: example ex:hip-power (三次运行)
设$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$，$p = 3$和$q = 2$，起点$(1, 0)$。各值为$3.162278$，$6.089615$，$6.089672$，极限为$6.089671801$，在$x = (0.719185, 0.856362)$处取得。由第3部分，它是范数。@thm:hip-riesz-thorin在端点$\ell^2 \to \ell^2$和$\ell^\infty \to \ell^2$处给出界$5.4650^{2/3} \cdot 7.6158^{1/3} = 6.1042$。

对于@ex:hip-real-complex中的矩阵，$p = 4$和$q = \frac43$，20个实数起点中最好的给出$1.732051$，20个复数起点中最好的给出$2$。该矩阵有一个负元素，所以一次运行只给出下界。

对于从$\ell^2$到$\ell^4$的恒等式，起点$\frac{1}{\sqrt2} (1, 1)$不动。它的值是$0.8409$，但范数是$1$。这里$p < q$。
:::

::: check chk:hip-computing
1. $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$从$\ell^1$到$\ell^2$的范数，以及从$\ell^2$到$\ell^\infty$的范数是多少？
2. 对一个含正负元素的矩阵运行，最终值为$5$。关于其范数你知道什么？
3. 在证明第2部分时，哪一步对$p < q$不成立？
:::
