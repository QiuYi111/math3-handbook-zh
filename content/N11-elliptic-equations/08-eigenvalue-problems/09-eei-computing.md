---
title: 计算特征值
---

## 两边的界限

@ex:eei-barta取了一个正函数，应用了$L$的逆运算，得到了一个更好的下界。我们在网格上重复这一过程。对于在$(0, 1)$上、边界值为零的$-u'' + bu'$，采用$n$步长为$h = \frac1n$且使用中心差分的方法，得到矩阵
$$ (Lw)_i = - \frac{w_{i+1} - 2 w_i + w_{i-1}}{h^2} + b \, \frac{w_{i+1} - w_{i-1}}{2h} , \qquad w_0 = w_n = 0 . $$ {#eq:eei-grid}
若$|b| < 2n$，则$w_{i+1}$和$w_{i-1}$的因子为负，且每行远离两端的项之和为$0$。令$Lw \ge 0$。在$w$取最小值的点处，方程表明$w_i$至少是其两个邻项的平均值。因此，一个最小值为$\le 0$的值会传播到边界值，且$w = 0$。这是网格上的最大原理。它说明$L^{-1}$存在，并且所有项均为正。

根据佩龙定理（@exr:eei-perron），对于$L^{-1}$的矩阵$L$，存在一个特征值$\lambda_1 > 0$及其对应的正特征向量。对转置矩阵应用同一定理，可得一个具有正分量的向量$\ell$，且满足$\ell^{\mathsf T} L^{-1} = \lambda_1^{-1} \, \ell^{\mathsf T}$。（该特征值相同：将$L$的正特征向量乘以一个正数即可。）设$v$为任一具有正分量的向量，且$w = L^{-1} v$。则
$$ \min_i \frac{v_i}{w_i} \le \lambda_1 \le \max_i \frac{v_i}{w_i} . $$ {#eq:eei-bounds}
证明时令$q$为最小值。由$v \ge qw$得$\ell \cdot v \ge q \, \ell \cdot w = \frac{q}{\lambda_1} \, \ell \cdot v$和$\ell \cdot v > 0$。上界证明方法相同。

现在将$w$作为新的$v$。界限不会变差：$v \ge qw$给出$w = L^{-1} v \ge q L^{-1} w$，说明下一个最小值至少为$q$。将$v$除以其最大项的因数不会产生任何变化。

::: algorithm alg:eei-principal (带边界的反迭代法)
输入一个逆矩阵元素全为正的矩阵$L$和一个容差。输出两个数$q_- \le \lambda_1 \le q_+$以及一个正向量$v$。从$v = (1, \dots, 1)$开始。重复：求解$Lw = v$。令$q_-$和$q_+$分别为商$v_i / w_i$中的最小值和最大值。将$v$替换为$w / \max_i w_i$。当$q_+ - q_-$不超过容差，或已进行$1000$步时停止。
:::

```go file=examples/N11/eigen/eigen.go region=principal
// Principal computes the principal eigenvalue of l by inverse iteration. The
// inverse of l must have positive entries. The eigenvalue lies between low and
// high in each step, and the loop ends when high - low <= tol, or after 1000
// steps.
func Principal(l Tridiagonal, tol float64) (low, high float64, v []float64, steps int) {
    v = make([]float64, len(l.Di))
    for i := range v {
        v[i] = 1
    }
    for {
        w := l.Solve(v)
        low, high = math.Inf(1), 0
        top := 0.0
        for i := range v {
            q := v[i] / w[i] // the quotient Lw / w at the point i
            low, high = math.Min(low, q), math.Max(high, q)
            top = math.Max(top, w[i])
        }
        for i := range v {
            v[i] = w[i] / top
        }
        steps++
        if high-low <= tol || steps == 1000 {
            return low, high, v, steps
        }
    }
}
```

矩阵有三条对角线，因此每一步的成本是$n$次运算的固定倍数。对于$b = 4$和$n = 800$，程序给出这些界限。

| 步骤 | $q_-$ | $q_+$ | 步骤 | $q_-$ | $q_+$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $9.5817$ | $3458.8$ | $6$ | $13.8403$ | $13.9011$ |
| $2$ | $12.3713$ | $23.9819$ | $8$ | $13.8665$ | $13.8727$ |
| $3$ | $13.2229$ | $15.3181$ | $10$ | $13.8693$ | $13.8699$ |
| $4$ | $13.6164$ | $14.2295$ | $12$ | $13.8695$ | $13.8696$ |

微分算子的精确值为 $\pi^2 + 4 = 13.86960$。距离 $q_+ - q_-$ 在每一步中最终缩小为 $\lambda_1 / \lambda_2 = \frac{\pi^2 + 4}{4 \pi^2 + 4} = 0.319$ 倍。无需对称性。对于对称矩阵，瑞利商可给出上界，但此处它毫无意义。

::: pitfall pit:eei-grid-bounds (它们所围成的区域)
矩阵的界限@eq:eei-bounds成立。结合$n = 800$后，其收敛于$13.86957$而非$13.86960$。这种差异源于网格，且随$h^2$衰减。减小容差无法消除该现象。对于适用于微分算子的界限，应使用@cor:eei-min-max与函数相配，而非与向量相配。
:::

## 数零件

要计算节点域，我们观察网格上的符号。符号相同的两个邻点属于同一个域。我们从每个点对应一个域开始，然后一对一对地合并域。每组点构成一棵树，其中每个点知道自己的父点，根节点代表该组。

::: algorithm alg:eei-nodal (节点域的数量)
输入网格内点的$u$值，以及一个数$\varepsilon \ge 0$。输出节点域的数量。跳过满足$|u| \le \varepsilon$的点。按行访问其余点。对每个点，将$1$加到计数上，并使其成为一棵新树的根。将其与上方邻居和左侧邻居比较。若符号相同且两个根不同，则合并两棵树，并减去$1$。
:::

```go file=examples/N11/eigen/eigen.go region=nodal
// NodalDomains counts the nodal domains of a function on a grid. Two neighbors
// in a row or a column belong together if their values have the same sign.
// Values of size at most eps count as zero.
func NodalDomains(u [][]float64, eps float64) int {
    m := len(u[0])
    parent := make([]int, len(u)*m)
    var root func(i int) int
    root = func(i int) int {
        if parent[i] != i {
            parent[i] = root(parent[i])
        }
        return parent[i]
    }
    count := 0
    for i, row := range u {
        for j, v := range row {
            k := i*m + j
            parent[k] = k
            if math.Abs(v) <= eps {
                continue
            }
            count++ // a new domain, until it meets an old one
            if i > 0 && v*u[i-1][j] > 0 && math.Abs(u[i-1][j]) > eps {
                if a, b := root(k), root(k-m); a != b {
                    parent[a] = b
                    count--
                }
            }
            if j > 0 && v*row[j-1] > 0 && math.Abs(row[j-1]) > eps {
                if a, b := root(k), root(k-1); a != b {
                    parent[a] = b
                    count--
                }
            }
        }
    }
    return count
}
```

网格只能看到比其步长更宽的部分。同一符号两个域在交叉点相接时仍保持分离，因为对角邻居不算。但若通道宽度小于$h$，则会丢失，导致计数偏大。因此我们修改$n$，并检查计数是否保持不变。

利用$n = 240$，该程序找出小于@fig:eei-nodal的数。这些结果与@ex:eei-square-ten中的理论一致。对于边长为$1$和$\sqrt2$的矩形，特征函数$\sin j \pi x \, \sin \frac{k \pi y}{\sqrt2}$有$jk$个节点域，对应的特征值为$\frac{\pi^2}{2} (2 j^2 + k^2)$。前几项是

| 地点 | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(j, k)$ | $(1, 1)$ | $(1, 2)$ | $(2, 1)$ | $(1, 3)$ | $(2, 2)$ | $(2, 3)$ | $(1, 4)$ | $(3, 1)$ | $(3, 2)$ | $(2, 4)$ |
| 定义域 | $1$ | $2$ | $2$ | $3$ | $4$ | $6$ | $4$ | $3$ | $6$ | $8$ |

兰兰的界限在$1$、$2$和$6$处达到。@exr:eei-compute-nodal进一步定位了$50$，并未发现其他位置。这其中有一个原因，它使用了我们仅曾陈述过的两个定理。设$u$是平面域$U$中关于$\lambda_k$的特征函数，具有$m$个节点区域$G$。每个区域都有$\lambda_1(G) \le \lambda_k$，因此由@eq:eei-faber-krahn得$|G| \ge 18.168 / \lambda_k$。对所有$G$求和得到$m \le \lambda_k |U| / 18.168$。根据韦伊定律，当$k$足够大时，有$\lambda_k |U| \approx 4 \pi k$，因而
$$ \limsup_{k \to \infty} \frac{m}{k} \le \frac{4 \pi}{18.168} = \frac{4}{j_{0,1}^2} = 0.692 . $$ {#eq:eei-pleijel}
所以柯朗的界仅在有限次被达到。这是普莱耶尔的一个定理 [@pleijel1956]。

## 韦伊定律带余项 {#sec:eei-n12-link link=N12}

这一选学节把本章与 N12 谱理论联系起来。本书其余部分不依赖这一节。

还有两个问题待解决，N12 接着处理了它们。

*韦伊定律的精确程度如何？* 设$N(\lambda)$为算子$-\Delta$在平面区域$U$内的特征值个数$\lambda_k \le \lambda$。对于矩形$(0, a) \times (0, b)$，其数量等于整数对$j, k \ge 1$的个数，满足$\frac{j^2}{a^2} + \frac{k^2}{b^2} \le \frac{\lambda}{\pi^2}$。这些点是位于四分之一椭圆内的整数坐标点。该区域的面积为$\frac{ab}{4\pi} \lambda$。两轴上的点被排除，这导致损失了长度$\frac{a \sqrt\lambda}{\pi}$和$\frac{b \sqrt\lambda}{\pi}$的一半。因此人们期望
$$ N(\lambda) \approx \frac{|U|}{4 \pi} \, \lambda - \frac{|\partial U|}{4 \pi} \, \sqrt\lambda , $$ {#eq:eei-weyl-two}
其中$|\partial U|$是边界长度。对于单位正方形和$\lambda = 10000$，第一项为$795.8$，两项均给出$763.9$，计数结果为$764$。韦伊于1913年猜想，一般情况下存在第二项@weyl1913b。伊夫里在1980年证明，对于光滑区域，若弹球的周期路径构成零测集，则其为@ivrii1980。该证明基于对波的短期演化，N12展示了波与特征值之间的关联。

*如果逆算子不是紧算子呢？* 在$\mathbb{R}^n$的整个空间中，方程$-\Delta u = \lambda u$有有界解$e^{i \xi \cdot x}$，且对每个$\lambda \ge 0$满足$|\xi|^2 = \lambda$，但其中没有一个在$L^2$中。特征值列表变成了连续谱。为了讨论它，需把$-\Delta$看作无界算子，它仅在$L^2$的一个稠密子空间上有定义。势能可以让列表恢复：在$\mathbb{R}$上的$-u'' + x^2 u$有特征值$1, 3, 5, \dots$，并且逆算子是紧的。

::: check chk:eei-computing
1. 在@eq:eei-grid中设$b = 4$和$n = 2$。计算$\lambda_1$的矩阵。为什么@eq:eei-bounds在第一步就给出了精确值？
2. 为什么@alg:eei-principal找不到$\lambda_2$？
3. @alg:eei-nodal只使用上方和左方的邻居，不使用下方和右方的邻居。为什么它们不会被遗忘？
4. 设$b = 9$和$n = 3$，使得$|b| < 2n$不成立。计算@eq:eei-grid的$2 \times 2$矩阵。它的特征值是实数吗？
:::
