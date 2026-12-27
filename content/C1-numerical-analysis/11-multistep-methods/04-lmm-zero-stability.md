---
title: 差分方程与零稳定性
---

对 $y' = 0$ 应用一种方法。于是 $f = 0$，且 @eq:lmm-method 变为 $\sum_j \alpha_j y_{n + j} = 0$，这是 $y_n$ 的一个常系数递推关系。精确解是常数，方法应当使未知值对初始值的任何微小变化都保持有界。本节求出这类递推关系的所有解。

## 线性差分方程

常系数的 $k$ 阶**线性差分方程**是
$$ \sum_{j = 0}^{k} \alpha_j x_{n + j} = 0 \qquad (n = 0, 1, 2, \dots) , $$ {#eq:lmm-difference}
其中 $\alpha_k = 1$，$x_0, x_1, \dots$ 是复数序列。其特征多项式是 $\rho(\zeta) = \sum_j \alpha_j \zeta^{j}$。如果 $\rho(\zeta) = 0$，那么 $x_n = \zeta^{n}$ 是解，因为 @eq:lmm-difference 的左边等于 $\zeta^{n} \rho(\zeta)$。重根给出第二个解：由 $\rho(\zeta) = \rho'(\zeta) = 0$，
$$ \sum_{j} \alpha_j (n + j) \zeta^{n + j} = \zeta^{n} \big( n \rho(\zeta) + \zeta \rho'(\zeta) \big) = 0 , $$
所以$x_n = n \zeta^{n}$也是一个解。定理说，这些就是全部解。

::: theorem thm:lmm-difference-equation (线性差分方程的解) {lean="none: Mathlib has the geometric solutions of a linear recurrence, but not the general solution when the characteristic polynomial has repeated roots"}
设 $\alpha_0 \ne 0$，且设 $\rho$有互异的根 $\zeta_1, \dots, \zeta_r$，其重数为 $m_1, \dots, m_r$。若一个序列满足 @eq:lmm-difference，当且仅当
$$ x_n = \sum_{i = 1}^{r} p_i(n) \, \zeta_i^{n} \qquad (n \ge 0) $$ {#eq:lmm-general-solution}
其中 $p_i$ 是次数小于 $m_i$ 的多项式。满足 $0 \le l < m_i$ 的这 $k$ 个序列 $n^{l} \zeta_i^{n}$ 是解空间的一组基。
:::

::: proof
解由 $x_0, \dots, x_{k - 1}$ 唯一确定，因为 @eq:lmm-difference 可以由前面的 $k$ 个值给出 $x_{n + k}$，并且任意初始值都可以。所以所有解构成一个 $k$ 维向量空间 $V$。设 $X_n = (x_n, \dots, x_{n + k - 1})^{T}$。那么 $X_{n + 1} = A X_n$，其中
$$ A = \begin{bmatrix} 0 & 1 & & \\ & \ddots & \ddots & \\ & & 0 & 1 \\ -\alpha_0 & -\alpha_1 & \cdots & -\alpha_{k - 1} \end{bmatrix} , $$ {#eq:lmm-companion}
这就是伴随矩阵$C(\rho)$的转置@def:rcf-companion。因此，$A$的特征多项式为$\rho$（A2，第7章），每个$\zeta_i$都是特征值，其代数重数为$m_i$。其特征空间的维数为1：若$A v = \zeta v$，则前$k - 1$行给出$v_{j + 1} = \zeta v_j$，所以$v$是$(1, \zeta, \dots, \zeta^{k - 1})$的倍数。由@thm:jor-existence知，$A = S J S^{-1}$，其中$J$对每个根恰好有一个若尔当块$J_{m_i}(\zeta_i)$，其大小为$m_i$。

现在 $x_n$ 是 $X_n = A^{n} X_0 = S J^{n} S^{-1} X_0$ 的第一个分量，所以它是 $J^{n}$ 各分量的线性组合。$J_m(\zeta)^{n}$ 的元素 $(a, a + l)$ 等于 $\binom{n}{l} \zeta^{n - l}$，这是对 $(\zeta I + N)^{n}$ 用二项式定理得到的，其中 $N^{l}$ 是主对角线上方第 $l$ 条对角线上的全 1 矩阵。由于 $\rho(0) = \alpha_0 \ne 0$，每个 $\zeta_i \ne 0$ 都成立，且 $\binom{n}{l} \zeta^{n - l} = \zeta^{-l} \binom{n}{l} \zeta^{n}$，其中 $\binom{n}{l} = n (n - 1) \cdots (n - l + 1)/l!$ 是 $n$ 的 $l$ 次多项式，当 $n < l$ 时为零。这里 $l < m_i$。所以每个解都在 $k$ 个序列 $n^{l} \zeta_i^{n}$ 张成的空间 $W$ 中。于是 $V \subseteq W$，$\dim W \le k = \dim V$，所以 $V = W$，而这 $k$ 个序列线性无关。
:::

若 $\alpha_0 = 0$，根 0 会增添从某个 $n$ 起恒为零的解；对于阿当斯方法，$\rho(\zeta) = \zeta^{k - 1} (\zeta - 1)$，左边只出现 $y_{n + k - 1}$ 和 $y_{n + k}$。这个定理说明了每个根的作用。满足 $\lvert \zeta \rvert < 1$ 的根给出的解会衰减，即使带有因子多项式。单位圆上的单根给出有界的解。单位圆上的重根给出多项式增长，圆外的根给出指数增长。@fig:lmm-difference 展示了三种情况。

::: figure fig:lmm-difference {fig=c1-lmm-difference width=0.95}
三个二阶差分方程的解 $x_0, \dots, x_{30}$：(a) $x_{n + 2} - 1.8 \cos(0.5) x_{n + 1} + 0.81 x_n = 0$，根为 $0.9 e^{\pm 0.5 i}$，是衰减振荡；(b) $x_{n + 2} - 2 x_{n + 1} + x_n = 0$，重根 1，解是直线 $x_n = 1 + 0.1 n$；(c) $x_{n + 2} - 1.6 x_{n + 1} + 0.55 x_n = 0$，根为 $1.1$ 和 $0.5$，像 $1.1^{n}$ 那样增长。
:::

## 根的条件

::: definition def:lmm-root-condition (根条件)
多项式 $\rho$ 满足**根条件**，如果它的所有根都在闭单位圆盘 $\lvert \zeta \rvert \le 1$ 内，并且圆上的根 $\lvert \zeta \rvert = 1$ 都是单根。
:::

::: lean def:lmm-root-condition
:::

::: definition def:lmm-zero-stable (零稳定的方法)
如果线性多步法的第一个特征多项式满足根条件，就称线性多步法**零稳定**。
:::

::: lean def:lmm-zero-stable
:::

由 @thm:lmm-difference-equation，零稳定意味着 $\sum_j \alpha_j y_{n + j} = 0$ 的所有解都有界。这个名字指的是 $h = 0$：当 $h \to 0$ 时，@eq:lmm-method 的右边变为零，方法趋近于这个递推关系。阿当斯方法是零稳定的，因为 $\zeta^{k - 1} (\zeta - 1)$ 的根是 0 和 1。BDF2 的根是 1 和 $\frac{1}{3}$，Milne-Simpson 方法的根是 1 和 $-1$，都是单根，所以两者都零稳定。一致的方法总有根 1，零稳定性使它成为单根，所以 $\rho'(1) \ne 0$。程序用数值方法求根，并带容差检验条件。本章的方法，其根离单位圆足够远，或恰好在圆上，所以这样做是安全的。

```go file=examples/C1/multistep/multistep.go region=root-condition
z := Roots(m)
for i, zi := range z {
    r := cmplx.Abs(zi)
    if r > 1+1e-6 {
        return false // a root outside the unit circle
    }
    if r < 1-1e-6 {
        continue
    }
    for j, zj := range z {
        if j != i && cmplx.Abs(zi-zj) < 1e-6 {
            return false // a multiple root on the circle
        }
    }
}
return true
```

::: proposition prop:lmm-unstable-example (一个阶数为3的不稳定方法)
兰兰的方法$y_{n + 2} + 4 y_{n + 1} - 5 y_n = h (4 f_{n + 1} + 2 f_n)$具有三阶精度，误差常数为$\frac{1}{36}$，且不具零稳定性。在$y' = 0$中，当$y_0 = 0$和$y_1 = \varepsilon$时，它给出
$$ y_n = \frac{\varepsilon}{6} \big( 1 - (-5)^{n} \big) . $$
:::

::: proof
顺序和常数$C_4 = \frac{1}{6}$在@sec:lmm-general和$\sigma(1) = 6$中计算得出。方程$\rho(\zeta) = (\zeta - 1)(\zeta + 5)$的根为1和$-5$。由@thm:lmm-difference-equation、$y_n = c_1 + c_2 (-5)^{n}$和$c_1 + c_2 = 0$可知，$c_1 - 5 c_2 = \varepsilon$给出$c_2 = -\varepsilon/6$和$c_1 = \varepsilon/6$。
:::

::: lean prop:lmm-unstable-example
:::

$10^{-16}$ 的误差在 $y_1$ 中经过 40 步增长为原来的 $5^{40}/6 \approx 1.5 \cdot 10^{27}$ 倍。在 $y' = y$ 上也是如此：每个大小为 $h^{4}$ 的局部误差都会引发一个每步增长接近 5 倍的解。步长越小，走到 $t = 1$ 所需的步数越多，增长也越大，正如 @fig:lmm-opening 所示。当递推关系放大误差时，单步的阶和精度都无济于事。

## 伴随矩阵的幂有界

收敛性的证明需要适用于方程组和扰动递推关系的零稳定性表述。它是关于矩阵 @eq:lmm-companion 的一个结论。

::: lemma lem:lmm-companion-norm (伴随矩阵与根条件) {lean="none: the proof needs the Jordan form of the companion matrix, and it is long"}
设$A$为$\rho$的矩阵@eq:lmm-companion。下列条件等价：

1. $\rho$满足根条件；
2. 幂 $A^{n}$ 有界，其中 $n \ge 0$；
3. 存在可逆的复矩阵 $S$，使 $\lVert S^{-1} A S \rVert_\infty \le 1$。

在情形 3 中，$\mathbb{C}^{k}$ 上的范数 $\lVert x \rVert_* = \lVert S^{-1} x \rVert_\infty$ 满足 $\lVert A x \rVert_* \le \lVert x \rVert_*$。
:::

::: proof
从 1 到 3。设 $A = S_0 J S_0^{-1}$ 是 @thm:lmm-difference-equation 证明中的若尔当标准形，每个根对应一个块。大小为 1 的块就是数 $\zeta$，其 $\lvert \zeta \rvert \le 1$。大小为 $m \ge 2$ 的块属于重根，所以由根条件有 $\lvert \zeta \rvert < 1$。设 $\varepsilon = 1 - \lvert \zeta \rvert > 0$，$D = \operatorname{diag}(1, \varepsilon, \dots, \varepsilon^{m - 1})$。则 $D^{-1} J_m(\zeta) D$ 对角线上是 $\zeta$，其上方是 $\varepsilon$，所以每行元素之和至多为 $\lvert \zeta \rvert + \varepsilon = 1$。设 $D$ 是这些缩放组成的块对角矩阵，大小为 1 的块取 1。$S = S_0 D$。于是 $S^{-1} A S = D^{-1} J D$ 每行元素之和至多为 1，这在 $\lVert \cdot \rVert_\infty$ 中就是算子范数。

从 3 到 2。在范数 $\lVert \cdot \rVert_*$ 下，对所有 $n$ 都有 $\lVert A^{n} x \rVert_* \le \lVert x \rVert_*$，而 $\mathbb{C}^{k}$ 上的所有范数都等价。

从 2 到 1。如果 $A v = \zeta v$，其中 $v \ne 0$ 且 $\lvert \zeta \rvert > 1$，那么 $A^{n} v = \zeta^{n} v$ 无界。如果 $\lvert \zeta \rvert = 1$ 是重根，若尔当标准形中有一个块 $J_m(\zeta)$，其中 $m \ge 2$，其 $n$ 次幂的元素 $n \zeta^{n - 1}$ 无界。于是 $J^{n} = S_0^{-1} A^{n} S_0$，因此 $A^{n}$ 也无界。
:::

@fig:lmm-companion-powers 展示了四种方法的 $\lVert A^{n} \rVert_\infty$。即使方法零稳定，情形 2 中的界也可能很大。对于 BDF6，各次幂保持有界，但它们的范数达到 17.4，所以初始值中的误差可能被放大这么多倍。

::: figure fig:lmm-companion-powers {fig=c1-lmm-companion-powers width=0.8}
伴矩阵的范数 $\lVert A^{n} \rVert_\infty$ 对 $n = 0, \dots, 40$，在对数尺度上，针对四种方法。Milne-Simpson 方法具有根 $\pm 1$，且对所有 $n$ 的范数为 1。BDF6 方法保持有界，最高达 17.4。对于 $\rho(\zeta) = (\zeta - 1)^{2}$，存在一个圆上的二重根，其范数为 $2n + 1$。最后一行是 @prop:lmm-unstable-example 方法，其根为 $-5$；其范数增长类似于 $5^{n}$，到 $n = 40$ 时约为 $10^{28}$。
:::

::: check chk:lmm-zero-stability
1. 用 $x_0 = 0$ 和 $x_1 = 1$ 解 $x_{n + 2} - x_{n + 1} - x_n = 0$。
2. 使用$\rho(\zeta) = \zeta^{3} - \zeta$的方法是否零稳定？使用$\rho(\zeta) = \zeta^{3} - \zeta^{2} - \zeta + 1$的呢？
3. 写出BDF2方法的矩阵@eq:lmm-companion，并给出其特征值。
:::
