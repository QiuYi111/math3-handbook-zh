---
title: 等价度量
---

一个空间的开集和收敛序列只通过球来依赖它的度量，不同的度量可以给出相同的开集。在平面上，$d_1$、$d_2$和$d_\infty$给出不同的球，但任一度量的每个球都包含其他每个度量下以同一中心为圆心的小球（@fig:mtop-equivalent-balls）。

::: definition def:mtop-equivalent-metrics (等价度量)
集合$X$上的两个度量$d$和$d'$在给出相同开集时称为**等价度量**。
:::

::: lean def:mtop-equivalent-metrics
:::

::: proposition prop:mtop-equivalent-same-open (等价度量的检验)
对于$X$上的两个度量$d$和$d'$，以下条件等价：

1. $d$与$d'$等价；
2. 对每一个$x \in X$和$r > 0$，都存在一个$s > 0$满足$B_{d'}(x, s) \subseteq B_d(x, r)$，且当$d$和$d'$互换时同样成立；
3. $d$和$d'$有相同的收敛序列，且极限相同。

特别地，若存在常数$a, b > 0$使得$a\, d \le d' \le b\, d$，如@eq:ms-comparable那样，则$d$和$d'$等价。
:::

::: proof
从1到2：球$B_d(x, r)$是$d$下的开集（@prop:mtop-ball-open），所以也是$d'$下的开集，于是它包含一个球$B_{d'}(x, s)$。另一半同理。

从2到1：设$U$是$d$下的开集，并设$x \in U$。某个球$B_d(x, r)$包含于$U$，由2可知某个球$B_{d'}(x, s)$包含于$B_d(x, r)$。所以$U$是$d'$下的开集，反过来也一样。

从2到3：设$d'(x_n, x) \to 0$和$r > 0$。选择$s$如2所述。当$n$较大时，点$x_n$位于$B_{d'}(x, s)$，所以位于$B_d(x, r)$，因而$d(x_n, x) \to 0$。

从3到2：假设对某些$x$和$r$，2不成立，设没有球$B_{d'}(x, s)$位于$B_d(x, r)$。对每个$n$，选择$x_n \in B_{d'}(x, 1/n)$满足$d(x_n, x) \ge r$。则$x_n \to x$对$d'$成立，而对$d$不成立，这与3矛盾。

对于最后一个结论，$B_{d'}(x, a r) \subseteq B_d(x, r)$和$B_d(x, r/b) \subseteq B_{d'}(x, r)$，所以2成立。
:::

::: lean prop:mtop-equivalent-same-open
:::

::: figure fig:mtop-equivalent-balls {fig=n3-mtop-equivalent-balls width=0.5}
以原点为中心、半径为1的球在$d_1$（菱形）、$d_2$（圆盘）和$d_\infty$（正方形）中，其中菱形位于圆盘内，圆盘位于正方形内。边长为一半的$\tfrac12$的正方形位于菱形内部，因此每个度量下的球都包含其他度量下的球。
:::

::: example ex:mtop-equivalent-examples (等价度量)
1. 在$\mathbb{R}^n$上，度量$d_1$、$d_2$和$d_\infty$等价，因为$d_\infty \le d_2 \le d_1 \le n\, d_\infty$。所以“$\mathbb{R}^n$的开集”对这三个度量具有相同含义。
2. 对于每一个度量 $d$，度量 $d' = \min(d, 1)$ 和 $d'' = d/(1 + d)$ 关于 @exr:ms-truncated-metric 是等价于 $d$ 的。对于 $d'$，半径为 $r \le 1$ 的球就是那些半径为 $d$ 的球，而命题的第二部分只需考虑较小的半径。对于 $d''$，半径为 $r < 1$ 的球是半径为 $r/(1 - r)$ 的 $d$ 球。在 $\mathbb{R}$ 上这些度量是有界的，而 $d$ 没有界，因此不成立不等式 $d \le b\, d'$。等价的度量不一定可比较。
3. 在$\mathbb{R}$上，通常度量与离散度量不等价：集合$\{0\}$对离散度量是开集，而对通常度量不是开集。序列$1/n$对通常度量收敛于0，对离散度量没有极限。
4. 在 $C[0, 1]$ 中，指标 $d_1$ 和 $d_\infty$ 不等价。函数 $x^n$ 在 $d_1$ 下收敛于 $0$，而在 $d_\infty$（@eq:ms-l1-uniform）下不收敛。集合 $F$ 对 @ex:mtop-closed-depends 来说在一种情况下封闭，而在另一种情况下不封闭。
:::

等价度量具有相同的开集、闭集、闭包、稠密集以及收敛序列，因为这些概念都由开集定义。它们未必具有相同的有界集，如例题第二部分所示。第三章表明，它们也未必具有相同的柯西序列。仅依赖于开集的性质称为拓扑性质，而G1以开集为起点。与@eq:ms-comparable等价的度量还共享更多内容：有界集和柯西序列。

## 用计算机测试一个度量

电脑无法证明一个函数是度量，但可以搜索规则失效的点。以下测试对有限点列表中的所有点对和点组尝试验证三条规则。它允许一个小误差$\tau$，因为计算机会对实数进行四舍五入。

::: algorithm alg:mtop-axiom-check (度量规则的检验)
1. 给定一个函数$d$，点$p_1, \dots, p_N$以及一个容差$\tau \ge 0$
2. 对每一个$i$和$j$
3. | 若$d(p_i, p_j) < -\tau$，或$d(p_i, p_j)$超过$\tau$对于$p_i = p_j$，或最多为$\tau$对于$p_i \ne p_j$，则报告阳性
4. | 若 $|d(p_i, p_j) - d(p_j, p_i)| > \tau$，报告对称性
5. | 对每个$k$，若$d(p_i, p_k) > d(p_i, p_j) + d(p_j, p_k) + \tau$，则报告三角规则
6. 报告说这些点上没有规则失效
:::

测验的成本约为 $N^3$ 次 $d$ 的评估。Go 函数遵循该算法，对任意类型的点 `P`：

```go file=examples/N3/metrics/metrics.go region=check
for _, x := range pts {
    for _, y := range pts {
        dxy := d(x, y)
        if dxy < -tol || (same(x, y) && dxy > tol) || (!same(x, y) && dxy <= tol) {
            return &Violation[P]{"positivity", x, y, zero}
        }
        if math.Abs(dxy-d(y, x)) > tol {
            return &Violation[P]{"symmetry", x, y, zero}
        }
        for _, z := range pts {
            if d(x, z) > dxy+d(y, z)+tol {
                return &Violation[P]{"triangle", x, y, z}
            }
        }
    }
}
return nil
```

在$0, 1, 2$点上，对$\mathbb{R}$的检验拒绝了$(x - y)^2$，因为$(0 - 2)^2 = 4 > 1 + 1$，且由于对称性而拒绝了$|x - 2y|$。同一软件包还有一个函数`Ratios`，它返回$d'/d$在点对上的最小值和最大值。对于$d_1$与$d_\infty$在$\mathbb{R}^4$上的情况，数值保持在$[1, 4]$内，正如@eq:ms-comparable所预测的那样。对于$d/(1 + d)$与$d$的情况，当点远离时，最小值趋于0，因此这两个等价度量不可比较。该卷后续版本的软件包在其自身测试中使用了这一检验。

::: check chk:mtop-equivalent
1. 求 $s$ 以 $B_{d_\infty}(x, s) \subseteq B_{d_1}(x, r)$ 代入 $\mathbb{R}^3$。
2. 2进制度量在$\mathbb{Q}$上等价于通常度量吗？使用序列$2^n$。
3. 证明在$\mathbb{R}$上的度量$|x - y|$和$|x^3 - y^3|$是等价且不可比较的。
:::
