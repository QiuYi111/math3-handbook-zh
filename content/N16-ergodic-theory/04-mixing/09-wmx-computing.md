---
title: 计算相关性
---

有些相关性是精确的有限和：如@eq:wmx-markov-correlation中矩阵的幂，@ex:wmx-cat中的波。对查康映射和每个时间$n$，一个有限词能精确给出$B = [0, \frac23)$的相关性。

设$n \ge 1$，选取一座塔$k$，其中$h_k \ge n$。设$x$在塔的第$i$层。若$i + n < h_k$，则$T^n x$在第$i + n$层。否则，$x$会经过塔顶一次。由@ex:wmx-chacon知，该层的一半在那里没有遇到间隔段，到达第$i + n - h_k$层，另一半遇到一个间隔段，到达其下方位置。

::: algorithm alg:wmx-correlation (相关性，精确值与样本值)
输入：一个时间$n \ge 1$。对抽样，还输入一个在有限点集上精确的映射$T$、一个集合$A$、一个数$N$和随机数。

1. 对查康映射的精确方法：构造词$B_0, B_1, \dots$，直到第一个长度满足$h_k \ge n$的$B_k$。设$p = 0$。
2. 对每个满足$B_k(i) = 0$的$i$，查看位置$i + n$。若它在$B_k$内且符号为$0$，就把$2$加到$p$上。若它在外面，就对$B_k$在位置$i + n - h_k$和$i + n - h_k - 1$处的每个符号$0$加$1$；位置$-1$视为间隔段。
3. 输出分数 $p / 3^{k+1}$。
4. 对任意系统抽样：选取$N$个随机点$x$，输出其中满足$x \in A$和$T^n x \in A$的点所占比例$\hat p$，并给出标准误差$\sqrt{\hat p (1 - \hat p) / N}$。
:::

分母来自 $w_k = 2 / 3^{k+1}$。

```go file=examples/N16/mixing/mixing.go region=chacon-correlation
// Correlation returns p and q such that the set of the x with x and T^n x in
// [0, 2/3) has the measure p/q, where T is Chacon's map.
func Correlation(n int) (p, q int) {
    k := 0
    for len(Word(k)) < n {
        k++
    }
    w := Word(k)
    h := len(w)
    for i, s := range w {
        j := i + n
        switch {
        case s == 1:
        case j < h:
            p += 2 * int(1-w[j])
        case j == h:
            p += int(1 - w[0])
        default:
            p += int(1-w[j-h]) + int(1-w[j-h-1])
        }
    }
    return p, int(math.Round(math.Pow(3, float64(k+1))))
}
```

对每个$n$，结果都是精确的（@fig:wmx-correlations，右图）。在高度处，到$\frac49 = 0.4444$的距离趋于$\frac1{18}$。在$3$的$9, 27, 81, 243, 729$次幂处，它大于高度$13, 40, 121, 364, 1093$处的值：

| $n$ | $1$ | $3$ | $4$ | $9$ | $13$ | $27$ | $40$ | $729$ | $1093$ | $1095$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $m(B \cap T^{-n}B)$ | 0.3333 | 0.4444 | 0.4444 | 0.5185 | 0.4815 | 0.5432 | 0.4938 | 0.5551 | 0.4998 | 0.3890 |

在$1 \le n \le 2000$中，最大值是$\frac{1214}{2187}$，出现在$n = 729$。但距离较大的时间很少。当$N = 10$时，$n < N$内到$\frac49$的距离的平均值是$0.0519$，当$100$时是$0.0257$，当$1000$时是$0.0164$。由@eq:wmx-weak，它趋于$0$。

对于猫映射和一个圆盘$A$，我们取一组随机点。这些点的坐标为$a / 2^{64}$。程序使用整数$a$对$2^{64}$取模进行计算，因此轨道是精确的。对于中心为$(\frac12, \frac12)$、半径为$0.3$的圆盘，且有$N = 10^6$个点，我们得到：

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $6$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\hat p$ | 0.2826 | 0.0000 | 0.0893 | 0.0743 | 0.0786 | 0.0798 | 0.0801 |
| 标准误差 | 0.0005 | 0.0000 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 |

乘积为$m(A)^2 = 0.0799$。经过一步后，圆盘中没有任何点仍在圆盘中；从$n = 6$起，各值都在乘积的一个标准误差范围内。

一个样本无法证明极限存在。

## 到目前为止的系统

| 系统 | 遍历 | 弱混合 | 混合 |
| --- | --- | --- | --- |
| 无理数$\alpha$的旋转 | 是，@thm:mps-rotation | 否，@ex:wmx-rotation-square | 否 |
| 二倍映射 | 是 | 是 | 是，@thm:wmx-mixing-examples |
| 伯努利移位 | 是 | 是 | 是，@thm:wmx-mixing-examples |
| 猫映射 | 是，@thm:wmx-toral | 是 | 是，@thm:wmx-mixing-examples |
| 查康映射 | 是 | 是，@thm:wmx-chacon | 否 |

::: check chk:wmx-computing
1. 计算 Chacon 映射在 @alg:wmx-correlation 和 $k = 1$ 条件下的 $m(B \cap T^{-2}B)$。
2. 样本需要多少个点，才能使标准误最多为$10^{-4}$，对任何$\hat p$成立？
:::
