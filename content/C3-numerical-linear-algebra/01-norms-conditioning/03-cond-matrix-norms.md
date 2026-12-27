---
title: 矩阵范数
---

A2 定义了方阵的算子范数（@def:man-operator-norm），并求出了 1-范数、2-范数和 $\infty$-范数（@prop:man-norm-formulas）。同样的定义适用于 $m \times n$ 矩阵 $A$，只要在 $F^n$ 和 $F^m$ 上各有范数：
$$ \lVert A \rVert = \max_{x \ne 0} \frac{\lVert Ax \rVert}{\lVert x \rVert} . $$ {#eq:cond-operator-norm}
两边都用 $p$-范数，记作 $\lVert A \rVert_p$。A2 的公式对矩形矩阵同样成立，证明也相同：$\lVert A \rVert_1$ 是 $|A|$ 的最大列和，$\lVert A \rVert_\infty$ 是最大行和，且 $\lVert A \rVert_2 = \sigma_1(A)$。这里 $|A|$ 是元素取模 $|a_{ij}|$ 得到的矩阵。由于 $A$ 的列和等于 $A^*$ 的行和，所以 $\lVert A \rVert_1 = \lVert A^* \rVert_\infty$。

秩为一的矩阵具有简单的算子范数。

::: lemma lem:cond-rank-one (秩为一的矩阵的范数)
设$a \in F^m$和$b \in F^n$，在$F^n$和$F^m$上各取范数，设$F^n$上范数的对偶范数为$\lVert \cdot \rVert_D$。则$\lVert a b^* \rVert = \lVert a \rVert \, \lVert b \rVert_D$。
:::

::: proof
对每个$x$，$ab^* x = (b^* x) a$，所以$\lVert ab^* x \rVert = |b^* x| \, \lVert a \rVert$。由@def:cond-dual-norm，$|b^* x|$在$\lVert x \rVert = 1$上的最大值是$\lVert b \rVert_D$。
:::

对于$\infty$-范数，$\lVert ab^* \rVert_\infty = \lVert a \rVert_\infty \lVert b \rVert_1$，这也正是$|ab^*|$的最大行和，与预期一致。

## 一致范数

有些有用的矩阵范数不是算子范数。我们需要矩阵范数满足的，是乘积的规则。

::: definition def:cond-consistent-norm (一致范数)
一族范数，对每个$m$和$n$各给$m \times n$矩阵定义一个范数，如果只要乘积$AB$有定义就有$\lVert AB \rVert \le \lVert A \rVert \, \lVert B \rVert$，就称这族范数是**一致的**。
:::

$p$-范数的算子范数是一致的，因为$\lVert ABx \rVert_p \le \lVert A \rVert_p \, \lVert B \rVert_p \, \lVert x \rVert_p$。向量是$n \times 1$矩阵，所以一致范数也满足$\lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$，其中向量范数就是同一族范数在$n \times 1$矩阵上的范数。弗罗贝尼乌斯范数$\lVert A \rVert_F = (\sum_{i,j} |a_{ij}|^2)^{1/2}$是一致的。$AB$的每个元素是$A$的一行与$B$的一列的内积，所以由柯西-施瓦茨不等式
$$ \lVert AB \rVert_F^2 = \sum_{i,j} \Big| \sum_k a_{ik} b_{kj} \Big|^2 \le \sum_{i,j} \Big( \sum_k |a_{ik}|^2 \Big) \Big( \sum_k |b_{kj}|^2 \Big) = \lVert A \rVert_F^2 \, \lVert B \rVert_F^2 . $$
弗罗贝尼乌斯范数不是算子范数，因为$\lVert I_n \rVert_F = \sqrt n$，而每一个算子范数都有$\lVert I \rVert = 1$。

反例：最大模 $\lVert A \rVert_{\max} = \max_{i,j} |a_{ij}|$ 是矩阵的范数，但它不一致。对于元素全为 1 的 $2 \times 2$ 矩阵 $J$，有 $J^2 = 2J$，因此 $\lVert J^2 \rVert_{\max} = 2 > 1 = \lVert J \rVert_{\max}^2$。

## 比较范数

有限维空间上的所有范数都等价（@def:equivalent-norms），对矩阵来说常数很简单。由@thm:norm-sigma，$\lVert A \rVert_2 = \sigma_1$ 和 $\lVert A \rVert_F^2 = \sigma_1^2 + \dots + \sigma_r^2$，其中 $r$ 为秩，所以
$$ \lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt r \, \lVert A \rVert_2 . $$ {#eq:cond-two-frobenius}
2-范数需要奇异值，而 1-范数和 $\infty$-范数只需遍历一遍元素。下一个结果用这些容易算的范数来估计较难算的范数。

::: proposition prop:cond-two-norm-bound (2-范数的界)
对于一个$m \times n$矩阵$A$，
$$ \lVert A \rVert_2^2 \le \lVert A \rVert_1 \, \lVert A \rVert_\infty , \qquad \frac{1}{\sqrt n} \lVert A \rVert_\infty \le \lVert A \rVert_2 \le \sqrt m \, \lVert A \rVert_\infty . $$ {#eq:cond-two-norm-bound}
:::

::: proof
矩阵$A^* A$是埃尔米特矩阵，且半正定，其最大特征值是$\sigma_1^2 = \lVert A \rVert_2^2$。谱半径不超过任何一个算子范数（@prop:man-rho-norm）。所以
$$ \lVert A \rVert_2^2 = \rho(A^* A) \le \lVert A^* A \rVert_\infty \le \lVert A^* \rVert_\infty \, \lVert A \rVert_\infty = \lVert A \rVert_1 \, \lVert A \rVert_\infty . $$
对于其他界，我们使用 $\lVert y \rVert_\infty \le \lVert y \rVert_2 \le \sqrt k \, \lVert y \rVert_\infty$，其中 $y \in F^k$，这来自 @eq:man-norm-compare。于是
$$ \lVert Ax \rVert_2 \le \sqrt m \, \lVert Ax \rVert_\infty \le \sqrt m \, \lVert A \rVert_\infty \lVert x \rVert_\infty \le \sqrt m \, \lVert A \rVert_\infty \lVert x \rVert_2 , $$
并且
$$ \lVert Ax \rVert_\infty \le \lVert Ax \rVert_2 \le \lVert A \rVert_2 \, \lVert x \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \, \lVert x \rVert_\infty . $$
:::

示例：对于$A$，其行为$(1, 2)$和$(3, 4)$、$\lVert A \rVert_1 = 6$和$\lVert A \rVert_\infty = 7$，因此$\lVert A \rVert_2 \le \sqrt{42} \approx 6.48$。真实值是$A^{\mathsf T} A$最大特征值的平方根，该矩阵的行为$(10, 14)$和$(14, 20)$：$\lVert A \rVert_2 = ((30 + \sqrt{884})/2)^{1/2} \approx 5.4650$。

@fig:cond-ellipse用图展示了其中两个范数。2-范数是单位圆的像的最长半轴（@prop:ellipse）。$\infty$-范数是包含单位正方形像的最小正方形（中心为 $0$）的半边长。

::: figure fig:cond-ellipse {fig=c3-cond-ellipse width=0.95}
矩阵 $A$ 的行为 $(1, 0.5)$ 和 $(0.25, 1)$。（a）$A$ 把单位圆映射成椭圆，半径为 $\lVert A \rVert_2 = \sigma_1 \approx 1.3828$ 的圆在长轴两端与它相切。（b）$A$ 把 $\infty$-范数下的单位正方形映射成平行四边形。它的顶点 $A(1, 1) = (1.5, 1.25)$ 位于半边长为 $\lVert A \rVert_\infty = 1.5$ 的正方形上。
:::

不用做完整的奇异值分解，就能计算$\lVert A \rVert_2$：对$A^* A$应用幂法。它的最大特征值是$\sigma_1^2$，对应特征向量$v_1$，即第一个右奇异向量。若初始向量不与$v_1$和$\sigma_1 > \sigma_2$都正交，则每步误差乘以因子$(\sigma_2 / \sigma_1)^2$。

::: algorithm alg:cond-norm-two (用幂法求 2-范数)
1. $v \leftarrow (1, \dots, 1)/\sqrt n$, $s \leftarrow 0$
2. 重复
3. | $w \leftarrow A^{\mathsf T} (A v)$
4. | $s_{\text{old}} \leftarrow s$, $s \leftarrow \lVert w \rVert_2^{1/2}$, $v \leftarrow w / \lVert w \rVert_2$
5. 直到 $|s - s_{\text{old}}| \le \text{tol} \cdot s$
6. 返回 $\lVert A v \rVert_2$
:::

返回值$\lVert Av \rVert_2$（其中$\lVert v \rVert_2 = 1$）总不大于$\sigma_1$，所以该方法给出一个下界。包`norms`中的函数`TwoNorm`对实矩阵运行该方法。对于上面例子的矩阵，它在不到 20 步内返回$5.4649857$；测试`TestTwoNorm`把随机矩阵的结果与雅可比方法求得的奇异值作比较。

```go file=examples/C3/norms/norms.go region=norm-two
n := A.Cols
v = make([]float64, n)
for i := range v {
    v[i] = 1 / math.Sqrt(float64(n)) // a fixed start; a random one avoids a start orthogonal to v₁
}
for steps = 1; steps <= maxit; steps++ {
    w := A.MulTVec(A.MulVec(v)) // w = AᵀA v
    nw := mat.Norm2(w)
    if nw == 0 {
        return 0, v, steps
    }
    for i := range v {
        v[i] = w[i] / nw
    }
    s := math.Sqrt(nw) // ‖AᵀAv‖ ≤ σ₁², with equality at v = v₁
    if math.Abs(s-sigma) <= tol*s {
        return mat.Norm2(A.MulVec(v)), v, steps
    }
    sigma = s
}
```

## 酉不变范数

当$A$乘以酉矩阵时，2-范数和弗罗贝尼乌斯范数不变。

::: definition def:cond-unitarily-invariant (酉不变范数)
$m \times n$矩阵上的范数称为**酉不变的**，如果对每个$A$、每个 $m$ 阶酉矩阵$U$和每个 $n$ 阶酉矩阵$V$，都有$\lVert UAV \rVert = \lVert A \rVert$。
:::

若$A = U \Sigma V^*$是奇异值分解（@thm:svd），则对酉不变范数有$\lVert A \rVert = \lVert \Sigma \rVert$。因此这样的范数只依赖奇异值，不依赖别的。反例：$\infty$-范数不是酉不变的。旋转$Q$的角度为$\pi/4$，有$\lVert Q \rVert_\infty = \sqrt 2$，而$\lVert I \rVert_\infty = 1$。

::: definition def:cond-schatten (Schatten 范数与 Ky Fan 范数)
设$A$的奇异值为$\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_\nu \ge 0$，且满足$\nu = \min(m, n)$。对于$1 \le p \le \infty$，$A$的**施特拉滕$p$-范数**是其奇异值向量的$p$-范数。
$$ \lVert A \rVert_{S_p} = \Big( \sum_{i=1}^\nu \sigma_i^p \Big)^{1/p} , \qquad \lVert A \rVert_{S_\infty} = \sigma_1 . $$ {#eq:cond-schatten}
对于$1 \le k \le \nu$，**Ky Fan $k$-范数**是$k$个最大奇异值之和，$\lVert A \rVert_{(k)} = \sigma_1 + \dots + \sigma_k$。
:::

Schatten $\infty$-范数和 Ky Fan 1-范数都是 2-范数。由@thm:norm-sigma，Schatten 2-范数是弗罗贝尼乌斯范数。Schatten 1-范数和 Ky Fan $\nu$-范数相同：都是所有奇异值之和，称为核范数或迹范数。例：对于$A = \operatorname{diag}(3, 2, 1)$，当$p = 1, 2, \infty$时 Schatten 范数为$6$、$\sqrt{14} \approx 3.742$ 和 $3$，Ky Fan 范数为$3$、$5$ 和 $6$。@fig:cond-schatten展示了该矩阵对所有$p$的 Schatten 范数。

::: figure fig:cond-schatten {fig=c3-cond-schatten width=0.8}
奇异值为$3$、$2$ 和 $1$ 的矩阵的 Schatten 范数，横轴为$1/p$。它从$1/p = 0$处的谱范数$3$开始，经过$1/p = \frac12$处的弗罗贝尼乌斯范数$\sqrt{14}$，到$1/p = 1$处的核范数$6$。虚线标出 Ky Fan 范数$3$、$5$ 和 $6$。
:::

这些函数满足三角不等式，这一点并不明显。证明用到冯·诺依曼的一个不等式，我们陈述该不等式而不加证明（@exr:cond-trace-inequality）。对于$m \times n$矩阵$A$和$B$，其奇异值分别为$\sigma_i(A)$和$\sigma_i(B)$，
$$ |\operatorname{tr}(B^* A)| \le \sum_{i=1}^\nu \sigma_i(A) \, \sigma_i(B) . $$ {#eq:cond-trace-inequality}
设$A = U \Sigma V^*$和$1/p + 1/p' = 1$。由@eq:cond-trace-inequality和@thm:cond-holder得$|\operatorname{tr}(B^* A)| \le \lVert A \rVert_{S_p} \lVert B \rVert_{S_{p'}}$。对于$B = U \operatorname{diag}(y) V^*$，其中$y$使霍尔德不等式在向量$(\sigma_1, \dots, \sigma_\nu)$处取等号，可得$\operatorname{tr}(B^* A) = \sum_i y_i \sigma_i$，且上界可达。所以
$$ \lVert A \rVert_{S_p} = \max \{ |\operatorname{tr}(B^* A)| : \lVert B \rVert_{S_{p'}} = 1 \} . $$
这是$A$的线性函数的模的最大值，因此满足三角不等式，如@eq:cond-p-norm-max所示。同样，Ky Fan $k$-范数是$|\operatorname{tr}(B^* A)|$在秩不超过$k$且满足$\lVert B \rVert_2 \le 1$的矩阵$B$上的最大值[@fan1951]。这两类范数都是酉不变的，因为$UAV$与$A$具有相同的奇异值。测试`TestTwoNorm`检查由奇异值计算出的 Schatten 2-范数是否与 Frobenius 范数一致。

::: check chk:cond-matrix-norms
1. 求 $\lVert A \rVert_1$、$\lVert A \rVert_\infty$ 和 $\lVert A \rVert_F$ 对于 $A$，使用行 $(2, -1)$ 和 $(0, 3)$，并验证 $\lVert A \rVert_2^2 \le \lVert A \rVert_1 \lVert A \rVert_\infty$。
2. 求$\lVert ab^{\mathsf T} \rVert_1$对于$a = (1, 2)$和$b = (3, -1)$的情形。
3. 一个矩阵的奇异值为$4$和$3$。求它的 Schatten 1、2 和$\infty$范数。
:::
