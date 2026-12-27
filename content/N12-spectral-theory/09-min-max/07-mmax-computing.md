---
title: 计算界限
---

雷利-里茨法需要在正交归一基底下求出矩阵及其特征值。Temple 不等式还需要其余谱的下界$A u$和$\nu$。在埃尔米特基底中，对于$A = -\frac{d^2}{dx^2} + x^4$，这两项都已具备，两个界在$1.0603620905$处相交。

::: algorithm alg:mmax-ritz (雷利-里茨法结合雅可比旋转)
1. 输入：对于$L$的正交归一基底$\varphi_1, \ldots, \varphi_n$，给出对称的$n \times n$矩阵$h = (q(\varphi_i, \varphi_j))$
2. 设$S = h$和$V = I$
3. 对每一对满足$p < q$的条目$S_{pq} \ne 0$，取位于$p$和$q$所确定平面内的旋转$J$，同时取$(J^T S J)_{pq} = 0$，并令$S \leftarrow J^T S J$和$V \leftarrow V J$；当$\sum_{p < q} S_{pq}^2 \le 10^{-26} \sum_{i, j} h_{ij}^2$时停止
4. 将$S$的对角元素按递增顺序排列，得到 Ritz 值和对应的$V$中的列，即 Ritz 向量的系数
:::

```go file=examples/N12/minmax/minmax.go region=ritz
theta := (s[q][q] - s[p][p]) / (2 * s[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
sn := t * c
for k := 0; k < n; k++ {
    skp, skq := s[k][p], s[k][q]
    s[k][p] = c*skp - sn*skq
    s[k][q] = sn*skp + c*skq
    vkp, vkq := v[k][p], v[k][q]
    v[k][p] = c*vkp - sn*vkq
    v[k][q] = sn*vkp + c*vkq
}
for k := 0; k < n; k++ {
    spk, sqk := s[p][k], s[q][k]
    s[p][k] = c*spk - sn*sqk
    s[q][k] = sn*spk + c*sqk
}
```

该列表是步骤 3 中一对满足$p < q$的旋转。它使$S$与$h$保持相似，并将权重从$S_{pq}$转移到对角线上；一旦非对角线元素平方和变小，每次迭代都会将它平方，直到达到某个常数。设$V$的列始终保持正交归一。步骤 4 中返回的第一列，即对应$S$最小对角元素的那一列，给出 Ritz 向量$u = \sum_j V_{j1} \varphi_j$，其范数为$1$，且满足$q(u) = \nu_1$。

::: algorithm alg:mmax-temple (Temple 的下界)
1. 输入：单位向量$u = \sum_{j < n} c_j \varphi_j$的系数$c$、数$a_{ij} = \langle \varphi_i, A \varphi_j \rangle$（对应所有满足$j < n$的$i$，以及$A \varphi_j$的正交归一族，其张成空间包含这些向量），以及$\nu$
2. 设$w = a c$，使得$A u = \sum_i w_i \varphi_i$，并设$e = \sum_{i < n} c_i w_i$和$s = \sum_i w_i^2$
3. 若$e \ge \nu$，停止：无法给出下界
4. 返回 $e - (s - e^2)/(\nu - e)$
:::

```go file=examples/N12/minmax/minmax.go region=temple
ax2 := 0.0
for i := range a {
    w := 0.0
    for j := range c {
        w += a[i][j] * c[j]
    }
    ax2 += w * w
    if i < len(c) {
        e += c[i] * w
    }
}
if e >= nu {
    return 0, e, ErrGap
}
lower = e - (ax2-e*e)/(nu-e)
```

对于四次振子，$x^4 g_j$位于$g_{j-4}, \ldots, g_{j+4}$的张成空间内，因此$A$将$g_0, \ldots, g_{n-1}$的张成空间映射到$g_0, \ldots, g_{n+3}$的张成空间，而@alg:krel-hermite-matrix的矩阵的$(n+4) \times n$块恰好给出$A u$。每个$g_j$属于$D(A)$：它是多项式乘以$e^{-x^2/2}$，并且对于$v \in Q(A)$，乘积$v \bar g_j'$有可积的导数，并在$\pm\infty$处趋于$0$。因此分部积分给出当$f = -g_j'' + x^4 g_j \in L^2$时的$q(v, g_j) = \langle v, f \rangle$，且@thm:qfrm-representation的第 4 部分适用。

数$\nu$来自比较。由于$(x^2 - a)^2 \ge 0$，对每个$a > 0$都有$x^4 \ge 2a x^2 - a^2$，所以作为形式有$A \ge A_a = -\frac{d^2}{dx^2} + 2a x^2 - a^2$，并且$Q(A) \subset Q(A_a)$。通过缩放@ex:sadj-oscillator，$A_a$具有特征值$\sqrt{2a} (2k + 1) - a^2$，而@cor:mmax-monotone给出$\mu_{k+1}(A) \ge \sqrt{2a}(2k + 1) - a^2$。最佳选择$2a = (2k+1)^{2/3}$给出
$$ \mu_{k+1}(A) \ge \tfrac34 (2k + 1)^{4/3} . $$ {#eq:mmax-quartic-lower}
对于$k = 1$，这是$\nu = \frac34 \cdot 3^{4/3} \approx 3.2451 \le \mu_2$，所以@thm:mmax-temple适用。粗略的$\nu$代价很小，因为误差等于残差的平方除以$\nu - e$。

该表给出$n$个埃尔米特函数的 Ritz 向量的上界$\nu_1$和 Temple 界，这些值由`Quartic`在`examples/N12/minmax`中计算得出。对于偶数$n$，最后一个函数$g_{n-1}$是奇函数，因此两个值都等于$n - 1$的值。

| $n$| 上界 | Temple 下界 |
| --- | --- | --- |
| $2$ | $1.25$ | $-0.504$ |
| $4$ | $1.071091654200$ | $0.904398942895$ |
| $8$ | $1.065027659535$ | $0.924230457674$ |
| $12$ | $1.060452950654$ | $1.050753193820$ |
| $16$ | $1.060387843121$ | $1.059009894350$ |
| $24$ | $1.060362169240$ | $1.060346896207$ |
| $40$ | $1.060362090614$ | $1.060362064351$ |
| $60$ | $1.060362090484$ | $1.060362090458$ |

因此，$1.0603620904 \le \mu_1 \le 1.0603620905$中关于$60$个函数，在@sec:krel-computing中给出了每一位数字的证明，仅差算术中的舍入。上界如@prop:mmax-ritz所述而减小，但下界未必增加，因为残差在$n$中并不单调。上误差约为 Ritz 向量的形式范数误差的平方，下误差约为其残差的平方，后者更大（@fig:mmax-temple）。

::: figure fig:mmax-temple {fig=n12-mmax-temple width=0.95}
(a) 对于$-\frac{d^2}{dx^2} + x^4$的基态，Rayleigh-Ritz 上界和 Temple 下界随埃尔米特函数个数$n$的变化，$n = 4, 6, \ldots, 30$，逼近$1.0603620905$（虚线）。(b) 两个界到$\mu_1 = 1.06036209048418$的距离（用$120$个埃尔米特函数计算）随$n = 4, 6, \ldots, 60$的变化（对数坐标）。
:::

@sec:qfrm-computing中 L 形区域的有限元值也是 Ritz 值。空间$V_\ell$包含于$Q_U$中，且@alg:qfrm-fem-eigen的广义特征问题是将$-\Delta_U$压缩到$V_\ell$上，所用基底并非正交归一。因此$9.91655, 9.72837, \ldots, 9.64366$是$9.6397238440$的上界，并随网格细化而递减，因为$V_{\ell/2} \supset V_\ell$。Temple 界无法得到：分段线性的$u$不在$D(-\Delta_U)$中，因为$\Delta u$是边上的测度。

::: check chk:mmax-computing
1. 使用@eq:mmax-quartic-lower证明$-\frac{d^2}{dx^2} + x^4$在$10$以下至多有三个特征值。
2. 为什么表格中$n = 2$时的 Temple 界不为正？
:::
