---
title: 不存在稳定的方法，能用少得多的测量次数
---

随机矩阵大约需要$k \log \frac Nk$行。聪明的矩阵能否用更少的行？对于基追踪，答案是否定的，最多只能相差一个常数因子。但如果放弃稳定性，$2k$个数字就足够了。

## 基追踪的下界

思路是找出许多彼此相距较远的稀疏向量，这里用的是 1-范数。在$\mathbb{R}^m$上取一个合适的范数，它们的像也必须彼此相距较远。但在$\mathbb{R}^m$中，这样的点最多只能放$3^m$个。证明参照[@foucartrauhut2013, 第10章]。

::: lemma lem:cpsr-packing (许多交集较小的集合) {lean="none: the packing of k-sets with small intersections needs a counting argument with binomial coefficients and a greedy choice, which has no short proof from Mathlib"}
设$1 \le k \le \frac N2$。在$\{1, \dots, N\}$中，至少存在$\big( \frac{N}{4k} \big)^{k/2}$个由$k$个指标组成的集合，使得任意两个集合的公共指标都少于$\frac k2$个。
:::

::: proof
逐个选取集合。每选一个，就删去所有与所选集合至少有$\frac k2$个公共指标的大小为$k$的集合。设$p = \lfloor \frac k2 \rfloor$和$q = \lceil \frac k2 \rceil$，于是$p + q = k$。被删去的集合在所选集合中有$j \ge q$个指标，在所选集合外有$k - j \le p$个指标。因此被删去的集合数至多为
$$ \sum_{j=q}^{k} \binom kj \binom{N-k}{k-j} \le 2^k \binom{N-k}{p} . $$
这里用到了两点：$\binom{N-k}{i}$随$i$增大，直到$\frac{N-k}{2}$；以及$p \le \frac k2 \le \frac{N-k}{2}$。只要还有集合剩下，就可以继续。因此选出的集合至少有
$$ \frac{\binom Nk}{2^k \binom{N-k}{p}} = \frac{1}{2^k} \cdot \frac{N (N-1) \cdots (N-k+1)}{(N-k) \cdots (N-k-p+1)} \cdot \frac{p!}{k!} \ge \frac{1}{2^k} \prod_{i=0}^{q-1} \frac{N-i}{k-i} \ge \frac{1}{2^k} \Big( \frac Nk \Big)^{q} . $$
在第一个不等式中，分子的最后$p$项至少等于分母的$p$项。由于$q \ge \frac k2$，结果至少为$\big( \frac{N}{4k} \big)^{k/2}$。
:::

::: theorem thm:cpsr-lower-bound (测量值的一个下界) {lean="none: the lower bound for the measurements needs the packing lemma and a volume argument for the images of the 1-balls, which Mathlib does not give in this form"}
设$A$为一个实$m \times N$矩阵，满足$2k \le N$。假设每一个$2k$-稀疏向量$x \in \mathbb{R}^N$都是$y = Ax$的基追踪解。则
$$ m \ge \frac{1}{\log 9} \, k \log \frac{N}{4k} . $$ {#eq:cpsr-lower}
:::

::: proof
对于值域中的$w$，设$A$为$\lVert w \rVert_A$，其中$\lVert z \rVert_1$遍历所有满足$z$的$Az = w$。这是定义在@exr:cpsr-quotient上的一个范数。该假设是说，对每一个$\lVert Ax \rVert_A = \lVert x \rVert_1$-稀疏向量$2k$，都有$x$。

设$T_1, \dots, T_n$是一组@lem:cpsr-packing，再设$x_i$在$\frac1k$处的元素为$T_i$，其余位置为$0$。则$\lVert x_i \rVert_1 = 1$。差值$x_i - x_j$是$2k$-稀疏的，且包含超过$2 (k - \frac k2) = k$个大小为$\frac1k$的非零项。所以
$$ \lVert A x_i \rVert_A = 1 \qquad \text{and} \qquad \lVert A x_i - A x_j \rVert_A = \lVert x_i - x_j \rVert_1 > 1 \quad (i \ne j) . $$

值域的维数为$r \le m$。在范数$\lVert \cdot \rVert_A$下，以$\frac12$为半径、以$n$个点$Ax_i$为中心的球彼此不相交，并且都位于以$\frac32$为中心、半径为$0$的球内。我们在$\mathbb{R}^r$中比较体积，得到$n \big( \frac12 \big)^r \le \big( \frac32 \big)^r$，因此$n \le 3^r \le 3^m$。由该引理，
$$ m \log 3 \ge \log n \ge \frac k2 \log \frac{N}{4k} . $$
我们除以$\log 3$。
:::

所以，数量级$k \log \frac Nk$（定理@thm:cpsr-gaussian）无法改进。常数$\frac{1}{\log 9} = 0.455$很小，当$N$不太大时，简单计数给出的结果更强。设$4k \le N$。如果每个$2k$-稀疏向量都是唯一解，那么任意$4k$列都线性无关（@exr:cpsr-injective），并且$m \ge 4k$。当$N = 10^6$且$k = 10$时，定理给出$m \ge 47$，计数给出$m \ge 40$。当$N = 256$且$k = 8$时，两者分别给出$8$和$32$。对数结论是对很大的$N$而言的。

## 普朗尼方法

1795年，普朗尼研究了蒸气的压力，并希望把测量值写成指数函数之和[@prony1795]。**普朗尼法**用$2k$个数解决我们的问题。

::: proposition prop:cpsr-prony (由$2k$个数得到稀疏向量) {lean="none: Prony's method needs the Hankel matrices of the power sums as products of Vandermonde matrices with their ranks and the polynomial with the given zeros, which has no short proof from Mathlib"}
设$t_1, \dots, t_N \in \mathbb{K}$互不相同，设$x \in \mathbb{K}^N$是$k$-稀疏的，且$2k \le N$，并设
$$ y_j = \sum_{i=1}^{N} x_i t_i^{\,j} , \qquad j = 0, 1, \dots, 2k - 1 . $$ {#eq:cpsr-powers}
对$1 \le n \le k$，设$H_n$为$n \times n$矩阵，其$y_{i+j}$处的元素为$0 \le i, j < n$。设$r = \lVert x \rVert_0 \ge 1$。

1. $H_r$可逆，而当$r < n \le k$时$H_n$不可逆。
2. 方程组$H_r c = -(y_r, \dots, y_{2r-1})$有唯一解$c = (c_0, \dots, c_{r-1})$。多项式$p(z) = z^r + c_{r-1} z^{r-1} + \dots + c_0$的零点就是满足$x_i \ne 0$的数$t_i$。

所以$x$由这$2k$个数$y_0, \dots, y_{2k-1}$确定。
:::

思路是：序列$y_j$满足一个差分方程，如@sec:ztrf-difference所述。设$p$为以满足$x_i \ne 0$的$r$个数$t_i$为零点的首一多项式。我们把$p(t_i) = 0$乘以$x_i t_i^{\,j}$，再对$i$求和：
$$ y_{j+r} + c_{r-1} y_{j+r-1} + \dots + c_0 y_j = 0 , \qquad j = 0, \dots, r - 1 . $$ {#eq:cpsr-recurrence}
这是关于系数的$r$个线性方程。已知零点后，值$x_i$由一个系数矩阵为范德蒙德矩阵（@def:itp-vandermonde）的方程组求出。@exr:cpsr-prony要求给出证明。

取$t_i = e^{-2\pi i (i-1)/N}$，其中括号前的$i$是虚数单位，这$2k$个数就是$x$的离散傅里叶变换（@def:cip-dft）的前$2k$个系数，但不含因子$\frac{1}{\sqrt N}$。对于运行向量$16$，用复数就够了，不必用$64$个实数。

::: example ex:cpsr-prony (用四个数演示普朗尼法)
设$k = 2$，且$y = (5, -0.5, 2.75, -1.625)$。关于$c$的方程组是
$$ \begin{aligned} 5 c_0 - 0.5 c_1 &= -2.75 , \\ -0.5 c_0 + 2.75 c_1 &= 1.625 , \end{aligned} $$
其解为$c_0 = -0.5$、$c_1 = 0.5$。多项式是$z^2 + 0.5 z - 0.5 = (z + 1)(z - 0.5)$。权重满足$w_1 + w_2 = 5$和$-w_1 + 0.5 w_2 = -0.5$，所以$w_1 = 2$，$w_2 = 3$。数据为
$$ y_j = 2 \cdot (-1)^j + 3 \cdot 0.5^j . $$

现在设最后一个数有$0.01$的误差，于是$y_3 = -1.615$。同样的步骤给出零点$-0.99778$和$0.50148$，以及权重$2.0059$和$2.9941$。这里小误差的影响很小。
:::

::: algorithm alg:cpsr-prony (普朗尼方法)
数$t_i$是`node`的元素。函数`gauss`求解一个线性方程组，若矩阵在舍入误差内奇异，就报告`false`。程序依次尝试$n = k, k - 1, \dots$，直到$H_n$可逆，然后选出使$|p|$最小的$r$个节点。

```go file=examples/C6/sensing/prony.go region=prony

// Prony returns the vector x with at most k entries that are not 0 and with
// y[i] = sum over l of x[l] node[l]^i for i = 0, ..., 2k-1.
func Prony(y, node []complex128, k int) []complex128 {
    x := make([]complex128, len(node))
    for r := k; r > 0; r-- {
        h, b := make([][]complex128, r), make([]complex128, r)
        for i := range h {
            h[i], b[i] = append([]complex128(nil), y[i:i+r]...), -y[i+r]
        }
        c, ok := gauss(h, b)
        if !ok {
            continue // x has fewer than r entries that are not 0
        }
        order, size := make([]int, len(node)), make([]float64, len(node))
        for l, z := range node {
            p := complex(1, 0)
            for i := r - 1; i >= 0; i-- {
                p = p*z + c[i]
            }
            order[l], size[l] = l, cmplx.Abs(p)
        }
        sort.Slice(order, func(i, j int) bool { return size[order[i]] < size[order[j]] })
        v := make([][]complex128, r)
        for i := range v {
            v[i] = make([]complex128, r)
            for j, l := range order[:r] { // the r nodes nearest to a zero
                v[i][j] = cmplx.Pow(node[l], complex(float64(i), 0))
            }
        }
        if w, ok := gauss(v, append([]complex128(nil), y[:r]...)); ok {
            for j, l := range order[:r] {
                x[l] = w[j]
            }
        }
        break
    }
    return x
}

```
:::

用精确数据时，该方法表现完美；用含噪数据时，它可能完全失效。我们用$8$个非零元素在$\mathbb{R}^{256}$中随机生成$200$个向量，取前$16$个傅里叶系数，并对其运行该程序。我们在每个数的实部和虚部上都加了标准差为$s$的正态误差。下表显示支持集判断正确的次数。

| $s$ | $0$ | $10^{-9}$ | $10^{-6}$ | $10^{-4}$ | $10^{-2}$ |
| --- | --- | --- | --- | --- | --- |
| 支持集正确 | 200 | 196 | 145 | 72 | 4 |$200$

原因是$x$中有些非零项彼此靠近。在这$200$个向量中，有$178$个向量存在两个非零项在圆周上最多相隔$8$个位置。于是两个数$t_i$之差小于$0.2$，相邻两个只差$0.025$。它们的$15$次幂以内都很接近，因此$H_8$几乎奇异。

所以本节的两部分并不矛盾。下界是关于基追踪的。对于任何具有像@eq:cpsr-stable这样的稳定误差界的方法，都成立类似的下界：至少需要$m \ge c \, k \log \frac Nk$个测量值[@foucartrauhut2013, 第10章]。因子$\log \frac Nk$是稳定性的代价。

::: check chk:cpsr-lower
1. 在证明@thm:cpsr-lower-bound时，哪里用到了具有$2k$个非零项的向量，而不只是具有$k$个非零项的向量？
2. 当向量$x$只有一个非零项$x_i = 4$，且$t_i = 3$时，$H_1$和$H_2$分别是什么？
3. 要找出一个只有一个非零项的向量，需要多少个最前面的傅里叶系数？又该如何找出它的位置？
:::
