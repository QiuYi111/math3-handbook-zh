---
title: 计算
---

在立方体$\{-1, 1\}^n$上，本章的所有量都是有限和。函数是一张$2^n$个数字的表格。将顶点表示为$n$位数字。那么符号的翻转就是一位数字的改变。

::: algorithm alg:lsi-cube (方差、熵与立方体上的差分)
输入：函数$f(x)$在立方体全部$2^n$个顶点$x$上的取值。

1. 分别计算$f(x)$的平均值$m_1$、$f(x)^2$的平均值$m_2$，以及$f(x)^2 \log f(x)^2$的平均值$q$，其中$0 \log 0 = 0$。
2. 计算$\sum_i (f(x) - f(x^{(i)}))^2$在每个$x$上的平均值$\Delta$，其中$x^{(i)}$是把$x$的位$i$翻转后得到的。
3. 返回 $\operatorname{Var} f = m_2 - m_1^2$、$\operatorname{Ent}(f^2) = q - m_2 \log m_2$ 和 $\Delta$。
:::

该算法大约需要$n 2^n$次运算。

```go file=examples/P8/entropy/entropy.go region=cube
// Cube takes the table of a function f on {-1, 1}^n. The bit i of an index x
// is 1 if the sign i is +1, so f has 2^n entries. It returns the variance of
// f, the entropy Ent(f^2), and the sum over i of the means of
// (f(x) - f(x with the sign i flipped))^2, all for the uniform law.
func Cube(f []float64) (variance, ent, energy float64) {
    size := float64(len(f))
    n := bits.Len(uint(len(f))) - 1
    var m1, m2, mlog float64
    for x, y := range f {
        m1 += y
        m2 += y * y
        mlog += XLogX(y * y)
        for i := 0; i < n; i++ {
            d := y - f[x^(1<<i)]
            energy += d * d
        }
    }
    m1, m2 = m1/size, m2/size
    return m2 - m1*m1, mlog/size - XLogX(m2), energy / size
}
```

这些检验在$\{-1, 1\}^8$上对$600$个随机函数分别检验@eq:lsi-cube-poincare和@eq:lsi-cube。下表取$n = 10$。最后一行是某个顶点的指示函数乘以$32$。

| $f(\varepsilon)$ | $\operatorname{Var} f$ | 界 $\frac14 \Delta$ | $\operatorname{Ent}(f^2)$ | 界 $\frac12 \Delta$ |
| --- | --- | --- | --- | --- |
| $(\varepsilon_1 + \cdots + \varepsilon_n)/\sqrt n$ | $1$ | $1$ | $0.708$ | $2$ |
| $\lvert \varepsilon_1 + \cdots + \varepsilon_n \rvert / \sqrt n$ | $0.394$ | $1$ | $0.708$ | $2$ |
| $\varepsilon_1 \varepsilon_2 \cdots \varepsilon_n$ | $1$ | $10$ | $0$ | $20$ |
| $32 \cdot \mathbf{1}_{\varepsilon = (1, \ldots, 1)}$ | $0.999$ | $5$ | $6.931$ | $10$ |

线性函数是方差的最佳情形。顶点的指示函数对熵而言也几乎同样好。乘以因子$2^{n/2}$后，其熵为$n \log 2$，界为$n$，因此对每个$n$，商为$\log 2 = 0.693$。

## 所比较的方法

第3章至第5章给出了四种方法，用以得到一个以至少$0.95$的概率包含$f(X)$的区间。下表列出四个函数对应这些区间的半宽。区间以均值为中心，或者在凸距离情形下以中位数为中心。

| 函数 | 有界差分 | 旋转，@thm:cms-gauss | 凸距离 | 本章 | 模拟 |
| --- | --- | --- | --- | --- | --- |
| $10^4$个符号之和除以$100$ | $2.72$ | | $8.37$ | $2.72$ | $1.96$ |
| $1{,}000$个高斯变量的最大值 | | $4.27$ | | $2.72$ | $0.7$ |
| $10^4$个点构成的最长链 | $136$ | | $67.5$ | $38.9$ | $8$ |
| $100 \times 100$符号矩阵的$\lambda_1$ | $193$ | | $11.8$ | $8.9$ | 约$1$ |

空位表示该方法不适用。表中的数值取自@thm:lsi-bounded-differences、@thm:cms-gauss、@thm:tcd-convex、@cor:tcd-increasing、@exr:tcd-eigenvalue、@thm:lsi-herbst和@thm:lsi-self-bounding。对于矩阵情形，对称矩阵每个元素的变化使$\lambda_1$的改变至多为$2$。数值$8.9$来自切比雪夫不等式。在@ex:lsi-eigenvalue中取$K = 1$时，符号的一个副本等于原符号的概率为$\frac12$，因此方差的上界为$4$，而非$8$。

没有任何一行中其他界比本章的界更小，但最后三行中所有界都与模拟结果相差很大。对于矩阵情形和概率$0.99$，切比雪夫不等式给出$20$，凸距离给出$13.8$。

::: check chk:lsi-computing
为什么第一个表的前两行中$\operatorname{Ent}(f^2)$是同一个数？
:::
