---
title: 带括号的计算
---

Dynkin 系列中单词的数量随次数增长而迅速增加。对次数进行递推时，所需括号要少得多。

::: proposition prop:gexp-recursion (各部分的递推关系) {lean="none: the statement uses the parts of the Baker, Campbell and Hausdorff series, which this library has not defined yet"}
设 $\kappa(z) = \frac{z}{2} \coth \frac{z}{2} = \sum_{p \ge 0} b_{2p} z^{2p} = 1 + \frac{z^2}{12} - \frac{z^4}{720} + \frac{z^6}{30240} - \cdots$。曲线 $Z(s) = (sX) * (sY)$ 在 $s$ 很小时满足
$$ Z' = \kappa(\operatorname{ad} Z)(X + Y) + \tfrac{1}{2} [X - Y, Z] , \qquad Z(0) = 0 . $$ {#eq:gexp-ode}
所以 $Z_1 = X + Y$，而且对 $n \ge 1$
$$ (n + 1) Z_{n + 1} = \tfrac{1}{2} [X - Y, Z_n] + \sum_{p \ge 1} b_{2p} T_{2p, n} , \qquad T_{j, n} = \sum_{k = 1}^{n} [Z_k, T_{j - 1, n - k}] , $$ {#eq:gexp-recursion}
其中 $T_{0, 0} = X + Y$，对 $n \ge 1$ 有 $T_{0, n} = 0$。这里，对 $n < j$ 有 $T_{j, n} = 0$。
:::

::: proof
设 $A = \operatorname{ad} Z(s)$ 和 $g(s) = \exp Z(s)$。在证明 @thm:gexp-bch-integral时，$\frac{e^A - 1}{A} Z' = X + e^{s \operatorname{ad} X} Y$。由于 $e^{-s \operatorname{ad} Y} Y = Y$，最后一项是 $\operatorname{Ad}(g) Y = e^A Y$。所以
$$ Z' = \frac{A}{e^A - 1} X + \frac{A}{1 - e^{-A}} Y = \big( \kappa(A) - \tfrac{1}{2} A \big) X + \big( \kappa(A) + \tfrac{1}{2} A \big) Y , $$
这即为@eq:gexp-ode。令$Z = \sum s^n Z_n$。那么$T_{j, n}$是$(\operatorname{ad} Z)^j (X + Y)$中$s^n$的系数，而@eq:gexp-ode中$s^n$的系数是@eq:gexp-recursion。
:::

::: algorithm alg:gexp-bch ($X * Y$按次数的各部分)
输入：$\mathfrak{g}$的括号运算，元素$X$和$Y$，次数$N$。

1. 将$\cosh \frac{z}{2}$的级数除以$\frac{2}{z} \sinh \frac{z}{2}$的级数，求得$b_0, b_2, \dots$。
2. 对$n = 1, \dots, N - 1$，计算$1 \le j \le n$时的$T_{j, n}$，再按@eq:gexp-recursion计算$Z_{n + 1}$。

输出：$Z_1, \dots, Z_N$，共用了约$N^3/6$次括号运算。当$C(|X| + |Y|) < \ln 2$时，求和的误差不超过界@eq:gexp-remainder。
:::

```go file=examples/G12/bch/bch.go region=parts
// Parts returns Z[1], ..., Z[n], the homogeneous parts of X * Y. T[j][m] is the part of degree m+1 of
// (ad Z)^j (X + Y).
func Parts(br Bracket, x, y Vec, n int) []Vec {
    b, zero := CothCoefficients(n), make(Vec, len(x))
    d, z := Comb(1, x, -1, y), make([]Vec, n+1)
    z[0], z[1] = zero, Comb(1, x, 1, y)
    T := [][]Vec{{z[1]}}
    for m := 1; m < n; m++ {
        T[0] = append(T[0], zero)
        T = append(T, make([]Vec, m))
        next := Comb(0.5, br(d, z[m]), 0, zero)
        for j := 1; j <= m; j++ {
            t := zero
            for k := 1; k <= m-j+1; k++ {
                t = Comb(1, t, 1, br(z[k], T[j-1][m-k]))
            }
            T[j] = append(T[j], t)
            next = Comb(1, next, b[j], t)
        }
        z[m+1] = Comb(1/float64(m+1), next, 0, zero)
    }
    return z
}
```

括号运算作为一个参数，因此同一段代码既可用于叉积，也可用于矩阵。测试对$200$对随机矩阵比较$Z_2$、$Z_3$和$Z_4$，参考值为@eq:gexp-low。对两次$90^\circ$的旋转，在次数$3$、$6$和$12$之后的误差分别为$0.0599$、$0.0040$和$0.000020$，尽管角度之和远大于$\ln 2$。

::: algorithm alg:gexp-dexp (exp 的导数及其逆)
在某一基底下，矩阵$A$属于$\operatorname{ad} X$，以及一个向量$v$。

1. 选取最小的$m \ge 0$，使$A/2^m$的行和范数不超过$\frac{1}{2}$。把$\beta$和$e^{-z}$的级数在$A/2^m$处求和到$18$阶。
2. 做$m$次加倍：$\beta(2B) = \frac{1}{2}(I + e^{-B}) \beta(B)$和$e^{-2B} = (e^{-B})^2$。
3. 用消元法解$\beta(A) x = v$。若某个主元在四舍五入后为$0$，则报告$\exp$在$X$处不是局部微分同胚。

$\beta(A)$，以及速度$x = X'$，使得$\exp X(t)$具有左侧速度$v$。
:::

$\beta(2B)$的公式是恒等式$1 - e^{-2z} = (1 + e^{-z})(1 - e^{-z})$。在$100$个随机矩阵上，结果与$e^{X(t)}$的差商在$10^{-8}$精度内一致。

## 分裂法

设$A, B \in \mathfrak{g}$。假设$\exp(tA)$和$\exp(tB)$都有闭式表达式，而$\exp(t(A + B))$没有。分裂法取步长为$h = \frac{1}{n}$的$n$步，每步使用下列乘积之一：
$$ P_h = \exp(hA) \exp(hB) , \qquad S_h = \exp(\tfrac{h}{2} A) \exp(hB) \exp(\tfrac{h}{2} A) $$ {#eq:gexp-splitting}
每一步中，幂$P_h^n$都趋于$\exp(A + B)$。对矩阵来说，这就是李乘积公式（@eq:lgp-lie-product）。下一个命题对每个李群证明这一点，并给出收敛速度。

::: proposition prop:gexp-splitting (分裂法的误差) {lean="none: the statement uses the logarithm of a matrix, which Mathlib does not have"}
对于$h = \frac{1}{n}$和$n \to \infty$，
$$ \log P_h^n = A + B + \tfrac{h}{2} [A, B] + O(h^2) , \qquad \log S_h^n = A + B - \tfrac{h^2}{24} [A, [A, B]] - \tfrac{h^2}{12} [B, [A, B]] + O(h^4) , $$
其中$\log$是$n \log P_h$或$n \log S_h$所表示的向量，它以$\exp$为原像。
:::

::: proof
由@eq:gexp-low得$\log P_h = h(A + B) + \frac{h^2}{2} [A, B] + O(h^3)$。由于$(\exp V)^n = \exp(nV)$，乘以$n = \frac{1}{h}$。对于$S_h$，使用@eq:gexp-low两次，先用于$\frac{h}{2} A$和$hB$，再用于结果与$\frac{h}{2} A$。次数为$2$的项相消，次数为$3$的项得出公式。由@exr:gexp-symmetric可知，不存在次数为$4$的项。
:::

因此，另一种方法成本几乎相同，误差阶为$h^2$，而不是$h$。取沿$\exp A$和$\exp B$各转$90^\circ$的两次旋转。经过$1$、$2$、$4$、$8$和$16$步后，第一种方法的结果与旋转$\exp(A + B)$的偏差角依次为$62.35^\circ$、$29.18^\circ$、$14.34^\circ$、$7.14^\circ$和$3.57^\circ$。第二种方法的偏差角依次为$18.63^\circ$、$4.38^\circ$、$1.08^\circ$、$0.27^\circ$和$0.07^\circ$（@fig:gexp-splitting）。

::: figure fig:gexp-splitting {fig=g12-gexp-splitting width=0.85}
分裂法结果与$\exp(A + B)$之间的夹角随步数$n$的变化，采用对数坐标。浅色直线的斜率为$-1$和$-2$，当$n$很大时，两种误差分别趋近于这两个斜率。
:::

::: check chk:gexp-computing
1. 由@eq:gexp-recursion结合$n = 2$求得$Z_3$。为何$T_{2, 2} = 0$？
2. 若$[A, B] = 0$，则$\log P_h^n$是什么？
3. 第一种方法在$n = 16$时的误差为$3.57^\circ$。要使误差约为$0.5^\circ$，需要多少步？第二种方法又需要多少步？
:::
