---
title: 对称三对角矩阵、斯图姆序列与雅可比
---

对于实对称矩阵，特征值是实数且条件数良好（@cor:man-weyl），计算从化为特殊形式开始。把@thm:nla-hessenberg中的Householder反射作用到对称矩阵$A$上，得到对称的赫森伯格矩阵，也就是三对角矩阵。利用对称性，这一过程约需$\frac{4}{3} n^{3}$次浮点运算[@golubvanloan2013，第8.3节]。本节不计算三对角矩阵的特征值，而是数出它们的个数，然后回到雅可比较早提出的方法，该方法作用于完整矩阵。

## Sturm计数

设$T$为对称三对角矩阵，其对角线元素为$a_1, \dots, a_n$，非对角线元素为$b_1, \dots, b_{n - 1}$，设$T_i$为其前导$i \times i$块。

::: definition def:evc-sturm (Sturm 序列)
$T$在点$x$处的**Sturm序列**是$q_0(x), q_1(x), \dots, q_n(x)$，其中$q_i(x) = \det(T_i - xI)$。它满足
$$ q_0 = 1 , \qquad q_1 = a_1 - x , \qquad q_i = (a_i - x) \, q_{i - 1} - b_{i - 1}^{2} \, q_{i - 2} \quad (i \ge 2) . $$ {#eq:evc-sturm}
[Sturm计数]{.idx}$\nu(x)$是序列中符号变化的次数。
:::

::: lean def:evc-sturm
:::

递推关系来自把$\det(T_i - xI)$沿最后一行展开。它与正交多项式的三项递推关系（@eq:bap-three-term）形式相同，这并非偶然，第6节会说明。在浮点运算中，我们不计算$q_i$，它们会溢出，而是计算比值$d_i = q_i / q_{i - 1}$；这些比值正是对$T - xI$进行高斯消元时的主元：
$$ d_1 = a_1 - x , \qquad d_i = a_i - x - \frac{b_{i - 1}^{2}}{d_{i - 1}} . $$
序列在$q_{i - 1}$到$q_i$之间变号，当且仅当$d_i < 0$。因此$\nu(x)$就是负主元的个数。

::: theorem thm:evc-sturm-count (Sturm计数) {lean="none: the proof needs Cauchy interlacing for the leading submatrices, which Mathlib does not have"}
设$T$为实对称三对角矩阵，设$x$为实数，且满足$q_i(x) \ne 0$对于$i = 1, \dots, n$。则$\nu(x)$是$T$的特征值中小于$x$的个数。
:::

::: proof
设$\nu_i$是$T_i$的小于$x$的特征值个数，且$\nu_0 = 0$。由于$q_i(x) = \prod (\mu - x)$在$T_i$的特征值$\mu$上取值，且没有因式为0，所以$q_i(x)$的符号是$(-1)^{\nu_i}$。又因为$T_{i - 1}$是把$T_i$删去最后一行和最后一列得到的，由@cor:man-interlacing，$T_i$的特征值$\mu_1 \le \dots \le \mu_i$和$T_{i - 1}$的特征值$\mu'_1 \le \dots \le \mu'_{i - 1}$满足$\mu_j \le \mu'_j \le \mu_{j + 1}$。令$m = \nu_{i - 1}$。若$m \ge 1$，则$\mu_m \le \mu'_m < x$，所以$\nu_i \ge m$。若$m + 2 \le i$，则$\mu_{m + 2} \ge \mu'_{m + 1} \ge x$，所以$\nu_i \le m + 1$。因此$\nu_i - \nu_{i - 1}$是0或1，且它等于1，当且仅当$q_{i - 1}(x)$与$q_i(x)$符号相反。对$i$求和，得到$\nu_n = \nu(x)$。
:::

还有另一种证明方法。消去法不使用主元时，将$T - xI = L D L^{\mathsf T}$写成$D = \operatorname{diag}(d_1, \dots, d_n)$，根据西尔维斯特惯性定律，$D$与$T - xI$具有相同数量的负特征值。该程序在遇到零主元时，会将$x$向右移动一小段距离。

## 二分法

所以第$k$小的特征值$\lambda_{(k)}$低于$x$当且仅当$\nu(x) \ge k$。从一个包含所有特征值的区间$[\ell, h]$出发，例如Gershgorin区间的并集（@thm:man-gershgorin），将其二等分：

```go file=examples/C1/eigen/eigen.go region=sturm-bisect
for hi-lo > tol {
    mid := (lo + hi) / 2
    if mid <= lo || mid >= hi {
        break // the interval holds no more floating point numbers
    }
    if SturmCount(a, b, mid) >= k {
        hi = mid // at least k eigenvalues lie below mid
    } else {
        lo = mid
    }
}
```

每步耗费 $O(n)$ 次浮点运算，获得一位精度，因此约需 50 步才能将特征值精确到相对于 $\lVert T \rVert$ 的单位舍入误差。@fig:evc-sturm 展示了该计数作为阶梯图，每遇到一个特征值就上升一位，同时显示了 $\lambda_{(3)}$ 的前几个二分区间。

::: figure fig:evc-sturm {fig=c1-evc-sturm width=0.8}
兰兰对三对角矩阵$6 \times 6$进行斯图姆计数$\nu(x)$，该矩阵的对角线元素为$(2, -1, 3, 0, 1, 4)$，非对角线元素为1。每遇到一个特征值（轴上带短刻线），计数就增加一。轴下方的条形表示第三小特征值$1.2245$的前五个二分区间，这些区间从吉尔戈林区间$[-3, 5]$开始划分。
:::

计算得到的个数是三对角矩阵的精确个数，该矩阵的元素与$T$相比，在相对意义下只相差若干舍入误差单位。因此，计算出的特征值误差为阶$u \lVert T \rVert$[@parlett1998]。二分法还有三个用途：它只找出给定区间内的特征值，或者只找出$\lambda_{(k)}$。不同的特征值可以并行求出。它还能提供逆迭代求特征向量所需的良好移位（@pit:evc-rqi-target）。

## 雅可比方法

**雅可比特征值方法**直接作用于完整的对称矩阵[@jacobi1846]。每一步都是在坐标$p$和$q$所在的平面内作旋转$A \mapsto J^{\mathsf T} A J$，使$a_{pq}$变为零，转角由@eq:jacobi-angle给出。A1按循环顺序（@alg:jacobi-eigen）执行旋转，每遍历全部$n(n - 1)/2$对坐标一次称为一轮[sweep]{.idx}。在我们的Go代码中，一轮扫过为：

```go file=examples/C1/eigen/eigen.go region=jacobi-eig
for p := 0; p < n-1; p++ {
    for q := p + 1; q < n; q++ {
        if a[p][q] == 0 {
            continue
        }
        theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
        t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // the smaller root of t^2 + 2 theta t = 1
        if theta < 0 {
            t = -t
        }
        c := 1 / math.Sqrt(t*t+1)
        rotate(a, V, p, q, c, t*c) // A <- J^T A J makes a_pq zero
    }
}
```

较晚的旋转会重新填充先前已置零的元素，因此该方法不会终止。衡量进展的量是$\operatorname{off}(A)$，即非对角部分的弗罗贝尼乌斯范数。

::: proposition prop:evc-jacobi-off (雅可比旋转的进展) {lean="none: this library has no Jacobi rotation as a matrix yet, and the proof is a long computation"}
一个使$a_{pq}$为零的旋转得到$\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{pq}^{2}$。如果$\lvert a_{pq} \rvert$是最大的非对角线元素，则
$$ \operatorname{off}(A')^{2} \le \Bigl( 1 - \frac{2}{n (n - 1)} \Bigr) \operatorname{off}(A)^{2} . $$ {#eq:evc-jacobi-off}
:::

::: proof
弗罗贝尼乌斯范数在$A \mapsto J^{\mathsf T} A J$下不变。旋转作用于$2 \times 2$块的行和列$p, q$上，作为相似变换，因此该块的弗罗贝尼乌斯范数也不变。其非对角线元素从$a_{pq}$变为0。所以$a_{pp}^{2} + a_{qq}^{2}$增加$2 a_{pq}^{2}$。其他对角线元素保持不变，总和固定，因此$\operatorname{off}^{2}$减少$2 a_{pq}^{2}$。共有$n(n - 1)$个非对角线元素，故$\operatorname{off}(A)^{2} \le n(n - 1) a_{pq}^{2}$为其中最大值，得到@eq:evc-jacobi-off。
:::

这个上界只能给出线性收敛：每进行$n(n - 1)/2$次旋转，$\operatorname{off}$大约缩小为原来的$e^{-1/2}$倍。搜索最大元素的代价为$O(n^{2})$，比执行一次旋转更高，因此采用循环顺序。当$\operatorname{off}(A)$相对特征值之间的间距变得很小时，循环法每轮扫过都会二次收敛[@wilkinson1965; @golubvanloan2013，第8.5节]。图@fig:evc-jacobi展示了这两个阶段。

::: figure fig:evc-jacobi {fig=c1-evc-jacobi width=0.8}
在循环雅可比方法的每次旋转之后，$\operatorname{off}(A)$的值；测试矩阵是随机的$8 \times 8$对称矩阵。虚线标出每轮28次旋转的边界。每轮扫过之后，$\operatorname{off}(A)$依次为$5.4$、$2.6$、$0.29$、$8.4 \cdot 10^{-3}$、$1.5 \cdot 10^{-6}$和$5 \cdot 10^{-14}$。
:::

计算特征向量时，每次扫过约需$6 n^{3}$次乘法；通常需要六到十次扫过，因此雅可比方法比先三对角化再使用QR方法更慢。它至今仍在使用，原因有两点。它的旋转可以按组并行执行，适合并行计算机。它还能对某些矩阵的小特征值达到较高的相对精度，而QR方法只能给出绝对精度[@golubvanloan2013，第8.5节]。

::: check chk:evc-sturm
1. 计算三对角矩阵在$x = 0$处的Sturm数，该矩阵的对角线元素为$(1, -2, 1)$，非对角线元素为$(1, 1)$。
2. 二分法从长度为8的区间开始。需要多少步才能把特征值精确到$10^{-10}$？
3. 一个对称的$3 \times 3$矩阵满足$\operatorname{off}(A)^{2} = 6$，且最大的非对角元素为$a_{12} = \sqrt{2}$。在平面$(1, 2)$内旋转后，$\operatorname{off}(A')^{2}$是多少？
:::
