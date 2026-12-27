---
title: 计算
---

下一个函数使用第4.4节的两个栈和一个关系式$r$运行@alg:hypg-dehn-algorithm。大写字母表示逆元。表格给出词$rr$及其逆词。

```go file=examples/G17/hyperbolic/dehn.go region=dehn
// Dehn shortens the word w with the relator r and counts the replacements. It replaces a part u with at least run
// letters if uv is a cyclic conjugate of r or of its inverse. The inverse of the letter s is s^0x20.
func Dehn(w, r string, run int) (string, int) {
    table := r + r + "|" + Inverse(r+r)
    left, right := []byte{}, []byte{} // the tops of both stacks are at the end
    for i := len(w) - 1; i >= 0; i-- {
        right = append(right, w[i])
    }
    count := 0
    for len(right) > 0 {
        s := right[len(right)-1]
        right = right[:len(right)-1]
        if n := len(left); n > 0 && left[n-1] == s^0x20 {
            left = left[:n-1]
            continue
        }
        left = append(left, s)
        for k := min(len(r), len(left)); k >= run; k-- {
            cut := len(left) - k
            i := strings.Index(table, string(left[cut:]))
            if i < 0 {
                continue
            }
            for _, x := range []byte(table[i+k : i+len(r)]) {
                right = append(right, x^0x20)
            }
            left = left[:cut]
            count++
            break
        }
    }
    return string(left), count
}
```

对于表面群，关系式$r$为`abABcdCD`，且`run`是$5$。一次测试取$r$和$r^{-1}$的共轭元作$1000$个随机乘积，每个乘积都化为空。由@lem:hypg-surface-dehn，这对`run`$= 6$也成立，测试证实了这一点。

::: algorithm alg:hypg-four-points (四个点的条件常数)
已知有限度量空间中各点之间的距离。输出在@eq:hypg-four-sums中的最小$\eta$。

1. 对于每组四个点，计算三种方式构成两对时的三个距离和。
2. 把最大的和减去第二大的和。
3. 返回步骤2中找到的最大差值的一半。
:::

```go file=examples/G17/hyperbolic/fourpoints.go region=fourpoints
// FourPoints returns the least constant in the condition with four points for the distance table d.
func FourPoints(d [][]int) float64 {
    worst := 0
    for x := range d {
        for y := range x {
            for z := range y {
                for t := range z {
                    a, b, c := d[x][y]+d[z][t], d[x][z]+d[y][t], d[x][t]+d[y][z]
                    a, b = max(a, b), min(a, b)
                    a, b = max(a, c), max(b, min(a, c))
                    worst = max(worst, a-b)
                }
            }
        }
    }
    return float64(worst) / 2
}
```

时间按点数的四次方增长。一些数值如下：

| 空间 | 点 | 最小 $\eta$ |
| --- | --- | --- |
| 一棵随机树 | $40$ | $0$ |
| $n \times n$个点的网格，$n = 2, \dots, 7$ | $n^2$ | $n - 1$ |
| 一个由$12$和$24$条边构成的循环 | $12$, $24$ | $3$, $6$ |
| 八边形组中的球 $B(1)$ 和 $B(2)$ | $9$, $65$ | $0$, $0$ |
| 八边形群中的球 $B(3)$ | $457$ | $2$ |

八边形群是$\Gamma$的@thm:qiso-octagon，其八个边配对$t_k$作为生成元。对于网格，常数随直径增大而增长，这是@ex:hypg-lattice所要求的。群的有限部分只给出整个群的$\eta$的一个下界。关系词有$8$个字母，所以$B(2)$仍具有树一样的距离，而$B(3)$没有。

::: check chk:hypg-computing
1. “程序”对$B(2)$的$65$个点检查多少组四点？
2. 该程序对$2 \times 2$个点组成的网格返回$\eta = 1$。哪四个点给出了这个结果？
3. 函数`Dehn`对词`acAC`以及`run`$= 5$返回什么？这说明了$a$和$c$之间的什么关系？
:::
