---
title: 算子的极分解与奇异值分解
---

每个复数都有极坐标形式$z = e^{i\theta}|z|$，其中$|z| = \sqrt{\overline{z}z}$。第一个因子的模为 1，第二个因子不小于 0。对算子来说，酉算子相当于单位圆，正算子相当于不小于 0 的数。所以我们期望$T = U\sqrt{T^*T}$成立，而它确实成立。

## 极分解

::: definition def:spec-polar (极分解)
有限维内积空间上算子$T$的**极分解**是指分解成$T = UP$，其中$U$是酉算子，$P$是正算子。
:::

::: lean def:spec-polar
:::

::: theorem thm:spec-polar (极分解) {lean="none: Mathlib has no polar decomposition of an operator"}
有限维复内积空间$V$上的每个算子$T$都有极分解$T = U\sqrt{T^*T}$。在任何极分解$T = UP$中，因子$P$就是$\sqrt{T^*T}$。如果$T$可逆，那么$U$也是唯一的。
:::

::: proof
由@thm:spec-square-root知算子$T^*T$是正的，所以$P = \sqrt{T^*T}$存在。对每个$v$，
$$ \lVert Pv \rVert^2 = \langle v, P^2v \rangle = \langle v, T^*Tv \rangle = \lVert Tv \rVert^2 . $$ {#eq:spec-polar-norm}
由$\operatorname{range} P$到$\operatorname{range} T$定义$S$：$S(Pv) = Tv$。若$Pv = Pw$，则由@eq:spec-polar-norm得$\lVert T(v - w) \rVert = \lVert P(v - w) \rVert = 0$，所以$Tv = Tw$，且$S$是良定义的。它线性、满射，并由@eq:spec-polar-norm保持长度。所以两个值域的维数相同，它们的正交补维数也相同。令$S'$把$(\operatorname{range} P)^\perp$的一组标准正交基一一对应地映到$(\operatorname{range} T)^\perp$的一组标准正交基。在$\operatorname{range} P$上令$U = S$，在其补空间上令$U = S'$。则$U$保持向量两个正交分量的长度，并把它们映到正交的向量。所以$U$保持长度，由@thm:cip-unitary-equivalent知它是酉算子。此外，对每个$v$都有$UPv = S(Pv) = Tv$。

若$T = UP$，其中$U$是酉算子，$P$是正算子，则$T^*T = PU^*UP = P^2$。所以$P$是$T^*T$的正平方根，由@thm:spec-square-root知它是唯一的。若$T$可逆，则由@eq:spec-polar-norm知$P$可逆，且$U = TP^{-1}$。
:::

同样的证明在$\mathbb{R}$上也成立，只是$U$是正交算子。当$T$不可逆时，因子$U$在$(\operatorname{range} P)^\perp$上可以任意选取，所以它不唯一（@exr:spec-polar-unique）。

::: example ex:spec-polar-shear (剪切的极分解)
设$T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$。则$T^{\mathsf T}T = \begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$，可以验证$P = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & 3 \end{pmatrix}$是正的，因为$P^2 = T^{\mathsf T}T$。所以$P = \sqrt{T^{\mathsf T}T}$，并且
$$ U = TP^{-1} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}\frac{1}{\sqrt2}\begin{pmatrix} 3 & -1 \\ -1 & 1 \end{pmatrix} = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix} . $$
这个剪切是先沿两条正交直线拉伸$P$，再旋转$U$角度$-45$。算子$P$的特征值为$\sqrt2 + 1$和$\sqrt2 - 1$。
:::

@fig:spec-polar展示了两个步骤。

::: figure fig:spec-polar {fig=a2-spec-polar width=0.95}
剪切$T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$的极分解$T = UP$。左：单位圆及$P$的标准正交特征向量$e_1$和$e_2$。中：$P$把$e_1$拉伸$\sqrt2 + 1$倍，把$e_2$缩小到$\sqrt2 - 1$倍。右：$U$把椭圆旋转$-45$度，所得结果就是单位圆在$T$作用下的像。
:::

## 奇异值分解

把$P$的谱定理与极分解结合起来，就得到不用坐标表示的奇异值分解。

::: corollary cor:spec-svd (算子的奇异值分解) {lean="none: Mathlib has no singular value decomposition of an operator"}
设$T$是$n$维复内积空间$V$上的算子。则$V$有两组标准正交基$e_1, \dots, e_n$和$f_1, \dots, f_n$，以及数$\sigma_1 \ge \dots \ge \sigma_n \ge 0$，使得
$$ Tv = \sigma_1\langle e_1, v \rangle f_1 + \dots + \sigma_n\langle e_n, v \rangle f_n \quad \text{for every } v \text{ in } V . $$
$\sigma_k$是$\sqrt{T^*T}$的特征值，是$T$的奇异值。
:::

::: proof
设$T = UP$，其中$P = \sqrt{T^*T}$。由@thm:spec-complex，$P$有标准正交特征向量基$e_1, \dots, e_n$，满足$Pe_k = \sigma_ke_k$，且由@thm:spec-square-root知$\sigma_k \ge 0$。把它们排序，使$\sigma_1 \ge \dots \ge \sigma_n$。令$f_k = Ue_k$。因为$U$是酉算子，所以这是一组标准正交基。则$v = \sum_k \langle e_k, v \rangle e_k$，且$Tv = UPv = \sum_k \sigma_k\langle e_k, v \rangle f_k$。
:::

用矩阵表示：设$V$的列为$e_k$，$W$的列为$f_k$，并设$\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_n)$。则$A = W\Sigma V^*$，这就是@thm:svd在矩阵中的形式。反过来，奇异值分解给出极分解的两个因子$U = WV^*$和$P = V\Sigma V^*$。在@ex:spec-polar-shear中，剪切矩阵的奇异值为$\sqrt2 + 1$和$\sqrt2 - 1$。

## 计算幺正因子

高姆（Higham）找到了一种快速计算$U$的方法，适用于$T$可逆的情形[@higham1986]。从$X_0 = T$开始，反复做
$$ X_{k+1} = \tfrac12\left(X_k + X_k^{-*}\right) , $$ {#eq:spec-newton}
其中$X^{-*}$是$X^*$的逆。为说明其原理，写出$T = W\Sigma V^*$。若$X_k = W\Sigma_kV^*$，其中$\Sigma_k$是对角的正矩阵，则$X_k^{-*} = W\Sigma_k^{-1}V^*$，因此$X_{k+1} = W\Sigma_{k+1}V^*$仍成立。每个奇异值都按规则$s \mapsto \frac12(s + 1/s)$变化。这是求方程$s^2 = 1$的牛顿法，对任意$s > 0$都收敛到 1。所以$X_k$收敛到$WV^* = U$。接近极限时，每步正确的位数大约翻倍。

::: algorithm alg:spec-polar-newton (极分解的牛顿迭代)
1. 输入：可逆的$n \times n$矩阵$T$，以及容差$\varepsilon$
2. $X \leftarrow T$
3. 重复
4. | $Y \leftarrow \frac12(X + (X^{-1})^*)$
5. | 当$\lVert Y - X \rVert_F \le \varepsilon\lVert Y \rVert_F$时停止
6. | $X \leftarrow Y$
7. $U \leftarrow Y$ 和 $P \leftarrow U^*T$
8. 返回 $U$ 和 $P$
:::

兰兰编写的 Go 包`polar`使用带部分主元的高斯-约旦消元法求逆$X$。

```go file=examples/A2/polar/polar.go region=newton
for done := false; !done; {
    if steps == maxSteps {
        return nil, nil, steps, ErrNoConvergence
    }
    y, err := Inverse(x)
    if err != nil {
        return nil, nil, steps, err
    }
    yh := cmat.ConjTranspose(y) // X^{-*}
    next := cmat.Zero(n, n)
    for i := range next {
        for j := range next[i] {
            next[i][j] = (x[i][j] + yh[i][j]) / 2
        }
    }
    done = cmat.Dist(next, x) <= tol*frobenius(next)
    x = next
    steps++
}
```

测试检查@ex:spec-polar-shear，阶数最多为 20 的随机矩阵，以及奇异矩阵的误差。@fig:spec-newton显示每一步的误差。

::: figure fig:spec-newton {fig=a2-spec-newton width=0.95}
牛顿迭代@eq:spec-newton的误差$\lVert X_k - U \rVert_F$的对数图。彩色：例@ex:spec-polar-shear中的剪切。黑色虚线：一个6阶随机复矩阵。灰色：一个6阶矩阵，其奇异值从1降到$10^{-4}$。它的第一步把大奇异值变成$10^4/2$，之后的各步只把它减半，直到快速阶段开始。
:::

灰色曲线的缓慢起步是有办法补救的。高姆在每一步之前先用一个标量乘$X_k$，使它的最大和最小奇异值一起向 1 靠拢。经过这样的缩放，缓慢起步几乎消失了。

::: check chk:spec-polar
求$T = \begin{pmatrix} -2 & 0 \\ 0 & 3i \end{pmatrix}$的极分解。
:::
