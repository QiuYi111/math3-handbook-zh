---
title: 限制、叠加、映射与细化
---

P3将直线上的两个泊松过程合并，并用固定倾向的硬币把一个过程拆开。这两种操作在任意波兰空间上都成立；第三种操作则用映射移动点。

::: proposition prop:ppp-restriction (限制与叠加) {lean="none: this library has not stated the independence of the restrictions yet"}
1. 设$N$为强度是$\Lambda$的泊松点过程，并设$B_1, B_2, \ldots$为两两不相交的博雷尔集。限制$N(\cdot \cap B_1), N(\cdot \cap B_2), \ldots$是相互独立的泊松点过程，强度分别为$\Lambda(\cdot \cap B_j)$。
2. 设$N_1, N_2, \ldots$是$S$上相互独立的泊松点过程，强度分别为$\Lambda_1, \Lambda_2, \ldots$，并设$\Lambda = \sum_j \Lambda_j$是σ-有限的。则$\sum_j N_j$是强度为$\Lambda$的泊松点过程。
:::

::: proof
1. 每个限制都满足@def:ppp-poisson。要证独立性，只需取有限个限制，并对每个限制取有限个计数，因为这些计数构成π-系统，而该π-系统生成相应的σ-代数（@thm:indep-pi-system）。$B_j$中用到的集合把$B_j$切成有限多个两两不相交的部分。对所有$j$合在一起看，这些部分的计数相互独立。因此由@thm:indep-grouping可知，不同的$j$对应的计数组相互独立。

2. 设$N = \sum_j N_j$。由@lem:ppp-poisson-sum得$N(A) \sim \operatorname{Poisson}(\Lambda(A))$。当$A_1, \ldots, A_k$两两不相交时，所有变量$N_j(A_i)$相互独立，因此对$j$求和后仍相互独立。若$S_n$递增趋于$S$，且$\Lambda(S_n) < \infty$，则$N(S_n) < \infty$几乎必然成立；并且如同@thm:ppp-existence的第2步，所有$N_j$的点可排成一个列表。因此$N$是点过程。
:::

第二部分将@prop:mkv-superposition推广到任意波兰空间上的可数多个过程。

## 映射

设$f \colon S \to S'$是到另一个波兰空间的可测映射。把每个点$X_i$移到$f(X_i)$。新点在$A$中的计数等于旧点在$f^{-1}(A)$中的计数。

::: theorem thm:ppp-mapping (映射定理)
设$N$是$S$上的泊松点过程，其点为$X_i$，强度为$\Lambda$，并设$f \colon S \to S'$为博雷尔可测映射。假设像测度$\Lambda' = \Lambda \circ f^{-1}$是σ-有限的。则点$f(X_i)$在$S'$上构成泊松点过程，其强度为$\Lambda'$。若对每个$y \in S'$都有$\Lambda'(\{y\}) = 0$，则几乎必然地，点$f(X_i)$互不相同。
:::

::: proof
该计数为$N'(A) = \sum_{i \le \kappa} \mathbf{1}_A(f(X_i)) = N(f^{-1}(A))$，服从分布$\operatorname{Poisson}(\Lambda(f^{-1}(A))) = \operatorname{Poisson}(\Lambda'(A))$。若$A_1, \ldots, A_k$两两不相交，则$f^{-1}(A_1), \ldots, f^{-1}(A_k)$也两两不相交，且计数相互独立。由于$\Lambda'$是σ-有限的，存在$S_n' \uparrow S'$满足$\Lambda'(S_n') < \infty$，因此$N'(S_n') < \infty$几乎必然成立。这就证明了第一个结论；第二个结论是@thm:ppp-existence的第3部分。
:::

::: lean thm:ppp-mapping
:::

这是**泊松过程的映射定理**。两个条件都重要。投影$(x, y) \mapsto x$将平面上的齐次过程映射为每个区间内都有无穷多个点的集合，而$\Lambda'$表明每个区间上都是无穷的。如果$f$在正质量集上为常数，则$\Lambda'$存在原子，多个点会落在同一位置。带有重数的计数仍服从泊松分布。

::: example ex:ppp-distances (到原点的距离)
设$N$是$\mathbb{R}^2$上速率为$\lambda$的齐次泊松过程，并设$f(x) = \lvert x \rvert$。则$\Lambda'([0, r])$等于圆盘面积的$\lambda$倍，因此$\Lambda'([0, r]) = \lambda \pi r^2 = \int_0^r 2 \pi \lambda s \, ds$。这些距离在$[0, \infty)$上构成泊松过程，其密度$2 \pi \lambda r$随$r$增大（@fig:ppp-mapping）。再用$r \mapsto \lambda \pi r^2$映射一次。新强度使$[0, t]$的质量为$t$，因此它就是勒贝格测度。因此，对应有序距离$R_k$的面积$\lambda \pi R_1^2 < \lambda \pi R_2^2 < \cdots$是一个速率为$1$的泊松过程的到达时刻。特别地，$\lambda \pi R_1^2 \sim \operatorname{Exp}(1)$，如@ex:ppp-nearest所示，并且$\lambda \pi R_k^2$服从分布$\operatorname{Gamma}(k, 1)$。
:::

::: figure fig:ppp-mapping {fig=p4-ppp-mapping width=1.0 panels=2}
兰兰在单位圆盘内对一个速率$40$的模拟过程使用映射$x \mapsto \lvert x \rvert$，numpy随机种子为$2$。（a）点的位置，以及半径为$0.25$、$0.5$、$0.75$和$1$的圆。（b）距离以刻度标出，四个环中的计数以条形图表示，其均值$40 \pi (r_2^2 - r_1^2)$用点标出。
:::

## 细化

每个点被保留的概率取决于它的位置。

::: proposition prop:ppp-thinning (按位置细化) {lean="none: the proof rests on the marking theorem, which is not in Lean yet"}
设$N$为一个泊松点过程，其点集为$X_i$，强度为$\Lambda$，且$p \colon S \to [0, 1]$为可测函数。在已知点集的前提下，独立抛掷硬币，并以概率$p(X_i)$保留$X_i$。被保留的点与未被保留的点分别构成两个相互独立的泊松点过程，其强度分别为$\Lambda_1(A) = \int_A p \, d\Lambda$和$\Lambda_0(A) = \int_A (1 - p) \, d\Lambda$。
:::

::: proof
设$\varepsilon_i \in \{0, 1\}$为$X_i$的标记。这是下一节中标记$\varepsilon_i$在@thm:ppp-marking上的情形，其证明不使用本命题。根据该定理，点对$(X_i, \varepsilon_i)$构成$S \times \{0, 1\}$上的泊松点过程。它在$S \times \{1\}$上的强度为$\Lambda_1$，在$S \times \{0\}$上的强度为$\Lambda_0$。这两部分互不相交，由@prop:ppp-restriction的第 1 部分可得结论。
:::

对于直线上的常数$p$，这是@thm:mkv-thinning。@exr:ppp-thinning通过计数证明了该命题。

减薄也可用于生成非恒定速率的采样器。若$\lambda(x) \le c$在$[a, b]$上成立，则采样一个速率为$c$的过程，并以概率$\lambda(x)/c$保留点$x$，正如函数`SampleRate`所做的。

::: algorithm alg:ppp-thin (减薄)
```go file=examples/P4/pointproc/pointproc.go region=thin
// Thin splits a list of points by independent coins: the point x goes to
// kept with the probability p(x), and to rest otherwise.
func Thin[P any](rng *rand.Rand, pts []P, p func(P) float64) (kept, rest []P) {
    for _, x := range pts {
        if rng.Float64() < p(x) {
            kept = append(kept, x)
        } else {
            rest = append(rest, x)
        }
    }
    return kept, rest
}
```
:::

::: lean alg:ppp-thin
:::

Go 测试以$p(x, y) = x$对单位正方形上速率为$50$的过程进行减薄，运行$10^5$次，种子为$2$。两种强度的总质量均为$50 \int_0^1 x \, dx = 25$。保留点的均值为$25.004$，方差为$24.93$；其余点的均值为$25.011$，方差为$24.85$。两个计数的协方差为$-0.110$，标准误差约为$25 / \sqrt{10^5} \approx 0.08$。@fig:ppp-thinning展示了一次运行的结果。

::: figure fig:ppp-thinning {fig=p4-ppp-thinning width=1.0 panels=2}
用 numpy 种子$3$，以$p(x, y) = x$对单位正方形上速率为$200$的模拟泊松过程进行减薄。(a) 保留的点用实心圆点表示，其余的点用空心圆圈表示。(b) 十条竖直条带中保留点的数量，并在每条带的中心$x$处标出均值$20x$。
:::

::: check chk:ppp-mapping
1. 星星在$\mathbb{R}^3$中构成速率为$\lambda$的齐次泊松过程。求它们到原点距离的强度密度。
2. 设$N$是$[0, \infty)$上速率为$1$的齐次过程，以概率$e^{-x}$保留点$x$。保留点总数的分布是什么？
3. 将$\mathbb{R}$上一个齐次过程的点向下取整到整数。结果是否为$\mathbb{R}$上的泊松点过程？这些点是否互不相同？
:::
