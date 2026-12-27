---
title: 幂法
---

对于$2 \times 2$或$3 \times 3$矩阵，你可以手动求出特征多项式及其根。实际应用中的矩阵可能有数千甚至数百万行，@rem:eig-no-formula说明了为何多项式不适合处理这类矩阵。但@sec:diagonalization指出了一个更简单的事实：当你反复用$A$乘一个向量时，向量的方向会转向模最大的特征值对应的特征向量。计算机做矩阵乘法的速度很快（用$A$乘向量也一样）。所以，就反复相乘，观察方向的变化。

从$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$和$\mathbf{x}_0 = (1, 0)$开始：
$$ A\mathbf{x}_0 = (4, 2), \quad A^2\mathbf{x}_0 = (18, 14), \quad A^3\mathbf{x}_0 = (86, 78), \quad A^4\mathbf{x}_0 = (422, 406) . $$
各项的比值是$0.5$，$0.78$，$0.91$，$0.96$，并趋近于特征向量$(1, 1)$的比值。每个新向量大约是前一个的5倍，5就是特征值。本节将这一观察转化为一种方法，并证明它在什么条件下成立。

## 方法

$A^k\mathbf{x}_0$的各分量按$5^k$增长，当$k$很大时，会超出计算机能表示的数值范围。只有方向重要，所以我们每一步都除以一个数。一个简单的选择是除以绝对值最大的分量。为了读出特征值，我们使用一个对特征向量恰好等于特征值的商。

::: definition def:eig-rayleigh (瑞利商)
$n \times n$矩阵$A$在非零向量$\mathbf{x}$上的[瑞利商]{.idx}是
$$ R(\mathbf{x}) = \frac{\mathbf{x} \cdot A\mathbf{x}}{\mathbf{x} \cdot \mathbf{x}} . $$ {#eq:eig-rayleigh}
若$A\mathbf{x} = \lambda\mathbf{x}$，则$R(\mathbf{x}) = \lambda(\mathbf{x} \cdot \mathbf{x})/(\mathbf{x} \cdot \mathbf{x}) = \lambda$。此外，对每个数$c \neq 0$，都有$R(c\mathbf{x}) = R(\mathbf{x})$。
:::

第12章研究对称矩阵的商$R$（@def:rayleigh-quotient），在那里它有更多的结构。

::: algorithm alg:power-method (幂法)
1. 选择一个起点$\mathbf{x}_0 \neq \mathbf{0}$
2. 对于$k = 0, 1, 2, \dots$重复以下步骤，直到估计值不再变化：
3. $\quad \mathbf{y} \gets A\mathbf{x}_k$
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y} / m$，其中$m$是向量$\mathbf{y}$各分量绝对值的最大值。
5. 以$\mathbf{x}_k$作为特征向量、以$R(\mathbf{x}_k)$作为特征值返回
:::

缩放不会改变方向，所以$\mathbf{x}_k$是$A^k\mathbf{x}_0$的正倍数。用Go语言实现如下：

```go file=examples/A1/eigen/power.go region=iterate
x = append([]float64(nil), x...)
for range k {
    x = scale(mulVec(a, x)) // x <- Ax, divided by its largest entry
}
return x, Rayleigh(a, x)
```

```go file=examples/A1/eigen/power.go region=rayleigh
ax := mulVec(a, x)
return dot(x, ax) / dot(x, x)
```

::: example ex:eig-power-table (对$A$使用幂法)
取$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$和$\mathbf{x}_0 = (1, 0)$，各向量$\mathbf{x}_k$的第一个分量都是1，其第二个分量和瑞利商如下：

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| $\mathbf{x}_k$的第二个分量 | 0 | 0.5 | 0.7778 | 0.9070 | 0.9621 | 0.9847 | 0.9939 |
| $R(\mathbf{x}_k)$ | 4 | 5 | 5.0769 | 5.0415 | 5.0182 | 5.0075 | 5.0030 |

误差$1 - (\text{second entry})$分别为$0.5, 0.222, 0.093, 0.038, 0.015, 0.006$。每个误差约是前一个的$0.4$倍，这里的$0.4 = 2/5$是两个特征值的比值。@fig:power-method展示了方向的变化。
:::

::: figure fig:power-method {fig=a1-power-method width=0.7}
从$\mathbf{x}_0 = (1, 0)$出发，对$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$使用幂法得到的前几个迭代向量，按单位向量绘制。它们转向特征值5的特征线（用强调色表示），每一步与该特征线的夹角约缩小为原来的$2/5$。特征值2的特征线用虚线表示。
:::

## 为何可行

::: proposition prop:power-method (幂法的收敛性)
设$A$是$n \times n$矩阵，有一组特征向量基$\mathbf{v}_1, \dots, \mathbf{v}_n$，实特征值为$\lambda_1, \dots, \lambda_n$，并按如下顺序排列：
$$ |\lambda_1| > |\lambda_2| \ge |\lambda_3| \ge \dots \ge |\lambda_n| . $$
设$\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$，其中$c_1 \neq 0$。则
$$ \frac{A^k\mathbf{x}_0}{c_1\lambda_1^k} = \mathbf{v}_1 + \mathbf{e}_k , \qquad \|\mathbf{e}_k\| \le K \left|\frac{\lambda_2}{\lambda_1}\right|^k , $$ {#eq:eig-power-error}
其中$K = \sum_{i \ge 2} |c_i/c_1|\,\|\mathbf{v}_i\|$与$k$无关。因此$A^k\mathbf{x}_0$的方向趋近于$\mathbf{v}_1$的方向，并且当$k \to \infty$时，$R(A^k\mathbf{x}_0) \to \lambda_1$。
:::

::: proof
条件$|\lambda_1| > |\lambda_2|$给出$\lambda_1 \neq 0$。由@prop:eig-recurrence，
$$ A^k\mathbf{x}_0 = c_1\lambda_1^k\mathbf{v}_1 + \sum_{i \ge 2} c_i\lambda_i^k\mathbf{v}_i = c_1\lambda_1^k\Big(\mathbf{v}_1 + \sum_{i \ge 2} \frac{c_i}{c_1}\Big(\frac{\lambda_i}{\lambda_1}\Big)^k\mathbf{v}_i\Big) . $$
这就是@eq:eig-power-error，其中$\mathbf{e}_k$等于最后那个和式。由三角不等式，以及对$i \ge 2$有$|\lambda_i| \le |\lambda_2|$，可得
$$ \|\mathbf{e}_k\| \le \sum_{i \ge 2} \Big|\frac{c_i}{c_1}\Big|\,\Big|\frac{\lambda_i}{\lambda_1}\Big|^k\|\mathbf{v}_i\| \le K\Big|\frac{\lambda_2}{\lambda_1}\Big|^k . $$
由于$|\lambda_2/\lambda_1| < 1$，该上界趋于0，所以$\mathbf{e}_k \to \mathbf{0}$。

对于商$R$，其自变量乘以非零数时它不变，因此$R(A^k\mathbf{x}_0) = R(\mathbf{v}_1 + \mathbf{e}_k)$。$R(\mathbf{v}_1 + \mathbf{e}_k)$的分子和分母都是$\mathbf{v}_1 + \mathbf{e}_k$各分量乘积之和，所以它们分别趋近于$\mathbf{v}_1 \cdot A\mathbf{v}_1$和$\mathbf{v}_1 \cdot \mathbf{v}_1 \neq 0$。它们的商趋近于$R(\mathbf{v}_1) = \lambda_1$。
:::

::: lean prop:power-method
:::

证明也给出了收敛速度。每一步误差都乘以$|\lambda_2/\lambda_1|$。当两个最大的特征值大小接近时，方法收敛很慢。@fig:power-convergence比较了三个矩阵。

::: figure fig:power-convergence {fig=a1-power-convergence width=0.8}
从$\mathbf{x}_k/\|\mathbf{x}_k\|$到对应最大特征值的最近单位特征向量的距离（以10的幂为尺度），对三个矩阵的情况如下。对本章的$A$，该比值为$|\lambda_2/\lambda_1| = 0.4$；对@ex:eig-three-by-three中的矩阵$B$，比值为$0.5$；对$G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$（特征值为1和0.9），比值为$0.9$。每条线的斜率都是$\log_{10}|\lambda_2/\lambda_1|$。
:::

::: example ex:eig-power-fail (一个非例)
矩阵$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$的特征值是1和$-1$，两者绝对值相同。从$\mathbf{x}_0 = (1, 0)$出发，该方法得到$(0, 1), (1, 0), (0, 1), \dots$，永不稳定下来。假设$|\lambda_1| > |\lambda_2|$不成立。对于@ex:eig-real-form中的旋转-缩放矩阵，两个模最大的特征值是一对模相等的共轭复数，迭代向量会一直转动，永不收敛。
:::

## 逆迭代

幂法只能求出绝对值最大的特征值。要找其他特征值，可以改变矩阵。如果$A\mathbf{v} = \lambda\mathbf{v}$，且$\sigma$不是特征值，那么$(A - \sigma I)\mathbf{v} = (\lambda - \sigma)\mathbf{v}$。由@prop:eig-powers，
$$ (A - \sigma I)^{-1}\mathbf{v} = \frac{1}{\lambda - \sigma}\mathbf{v} . $$
$(A - \sigma I)^{-1}$中绝对值最大的特征值，对应$A$中离[移位]{.idx}$\sigma$最近的特征值$\lambda$。所以在$(A - \sigma I)^{-1}$上使用幂法，可以求出$\lambda$。我们从不真正计算逆矩阵。每一步用消元法解一个线性方程组。

::: algorithm alg:inverse-iteration (逆迭代)
1. 选择一个靠近目标特征值的移位$\sigma$，再选一个起点$\mathbf{x}_0 \neq \mathbf{0}$
2. 对于$k = 0, 1, 2, \dots$重复以下步骤，直到估计值不再变化：
3. $\quad$解方程组$(A - \sigma I)\mathbf{y} = \mathbf{x}_k$
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y}/m$，其中$m$是向量$\mathbf{y}$各分量绝对值的最大值。
5. 返回 $\mathbf{x}_k$ 和 $R(\mathbf{x}_k)$
:::

```go file=examples/A1/eigen/power.go region=inverse
n := len(a)
m := make(Matrix, n) // the matrix A - sI
for i := range a {
    m[i] = append([]float64(nil), a[i]...)
    m[i][i] -= s
}
for range k {
    y, err := det.Solve(m, x) // solve (A - sI) y = x
    if err != nil {
        return nil, 0, err
    }
    x = scale(y)
}
return x, Rayleigh(a, x), nil
```

::: example ex:eig-inverse-iteration (求较小的特征值)
对$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$，取$\sigma = 1.5$。$(A - 1.5I)^{-1}$的特征值是$1/(5 - 1.5) \approx 0.29$和$1/(2 - 1.5) = 2$，所以该方法求出$A$的特征值2，收敛速度为$0.29/2 \approx 0.14$。从$\mathbf{x}_0 = (1, 0)$出发，$\mathbf{x}_k$的第二个分量在$k \ge 1$时为$-1$，数值如下：

| $k$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $\mathbf{x}_k$的第一个分量 | 0.75 | 0.53125 | 0.50439 | 0.50063 | 0.50009 |
| $R(\mathbf{x}_k)$ | 1.92 | 1.9772 | 1.9965 | 1.9995 | 1.9999 |

这些向量趋近于$(0.5, -1)$，它是特征向量$(1, -2)$的倍数。
:::

移位越靠近$\lambda$，比值越小，方法收敛越快。每一步的最佳移位就是当前的估计值$R(\mathbf{x}_k)$本身。这种选择称为[瑞利商迭代]{.idx}。对于对称矩阵，它每一步获得正确数字的位数约为三倍[@trefethenbau1997，第27讲]。

::: remark rem:eig-power-practice (幂法用在哪里)
第九章使用幂法对网页进行排序：其中的矩阵有数百万行，但非零元素很少，因此每次计算$A\mathbf{x}$都很便宜。对于中等规模的稠密矩阵，程序采用QR算法，该算法同时对所有特征向量运行幂法的一种形式[@trefethenbau1997, 第28讲]。
:::

::: pitfall pit:eig-power-start
若$c_1 = 0$，精确迭代永远不会到达$\mathbf{v}_1$。对$A$和$\mathbf{x}_0 = (1, -2)$，该方法一直停留在特征向量上；这个特征向量对应特征值2。在浮点运算中，舍入误差通常会产生一个很小的$c_1$，然后逐渐增长，但你不应依赖这一点。随机初始值使$c_1 = 0$不太可能发生。
:::

::: pitfall pit:eig-power-stop
“估计值不再变化”并不能证明它们正确。当$|\lambda_2/\lambda_1|$接近1时，早在估计值接近$\lambda_1$之前，它们就已经变化得很慢了。计算$\|A\mathbf{x} - R(\mathbf{x})\mathbf{x}\|$来检验结果；对于精确的特征对，它等于0。
:::

::: check chk:eig-power
1. 对$\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$从$\mathbf{x}_0 = (1, 1)$出发，手动进行两次幂法迭代。它找到哪个特征值？收敛速度如何？
2. 对于特征值为 10、9 和 1 的矩阵，大约需要多少步才能将误差减少到原来的千分之一？
3. 要用反迭代法求$B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$的特征值2，你会选哪种平移？
:::
