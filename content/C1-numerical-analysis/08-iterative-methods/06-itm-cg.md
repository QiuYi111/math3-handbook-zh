---
title: 共轭梯度法
---

在$n$维中，共轭梯度法在精确算术下最多需要$n$步。Hestenes 和 Stiefel 于 1952 年将该方法作为直接法提出[@hestenes1952]。对大型稀疏系统来说，重要的是误差往往远早于第$n$步就已经很小。

## 方法

A2 卷介绍了共轭梯度法（@eq:nla-cg）。它从$x_0 = 0$、$r_0 = p_0 = b$出发，沿方向$p_k$前进，这些方向是 A-正交的：对$j \ne k$，有$p_j^{\mathsf T} A p_k = 0$。每一步都是沿$p_k$进行的线搜索@eq:itm-line-search，新方向是新残差加上旧方向的某个倍数。在 Go 中，对于以函数形式给出的算子$A$：

```go file=examples/C1/iterative/iterative.go region=cg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rr / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr
    for i := range p {
        p[i] = r[i] + beta*p[i] // the next direction, A-orthogonal to the earlier ones
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr)/nb)
}
```

每一步需要一次与$A$的乘法、两个内积和三次形如$y \leftarrow y + \alpha x$的更新。对于模型问题，这大约是$6n + 4n + 6n = 16n$次浮点运算，是 SOR 一步成本的两倍，并且该方法要存储四个向量。

A2 卷中的主要事实是@thm:nla-cg-optimal：$x_k$是 Krylov 子空间$\mathcal{K}_k(A, b) = \operatorname{span}\{b, Ab, \dots, A^{k - 1} b\}$中 A-范数误差最小的点。$\mathcal{K}_k$中的点都具有形式$q(A) b$，其中$q$是次数小于$k$的多项式，其误差为
$$ x^{*} - q(A) b = x^{*} - q(A) A x^{*} = p(A) x^{*} , \qquad p(t) = 1 - t q(t) . $$
这样产生的多项式$p$恰好是次数不超过$k$且满足$p(0) = 1$的多项式。称这个集合为$\mathcal{P}_k$。

::: proposition prop:itm-cg-polynomial (共轭梯度法与多项式) {lean="none: the proof needs the optimality of conjugate gradients in the Krylov space, and it is long"}
设$A$为对称正定矩阵，其特征值为$\lambda_1, \dots, \lambda_n$，$e_k = x^{*} - x_k$为共轭梯度法的误差，满足$e_0 = x^{*}$。则
$$ \lVert e_k \rVert_A = \min_{p \in \mathcal{P}_k} \lVert p(A) e_0 \rVert_A \le \Bigl( \min_{p \in \mathcal{P}_k} \max_{i} \lvert p(\lambda_i) \rvert \Bigr) \lVert e_0 \rVert_A . $$ {#eq:itm-cg-minmax}
:::

::: proof
由上文对误差的描述，有等式@thm:nla-cg-optimal。为证不等式，将$e_0 = \sum_i c_i q_i$用正交归一的特征向量表示。于是$p(A) e_0 = \sum_i c_i p(\lambda_i) q_i$，并且
$$ \lVert p(A) e_0 \rVert_A^{2} = \sum_i \lambda_i c_i^{2} p(\lambda_i)^{2} \le \max_i p(\lambda_i)^{2} \sum_i \lambda_i c_i^{2} = \max_i p(\lambda_i)^{2} \, \lVert e_0 \rVert_A^{2} . $$
:::

所以，共轭梯度法与满足$p(0) = 1$、且在特征值上取值最小的最佳多项式一样好。第一个结论是有限终止。

::: corollary cor:itm-cg-distinct (少数不同的特征值) {lean="none: the proof needs the polynomial bound of conjugate gradients, which this library has not stated yet"}
若$A$仅有$d$个不同的特征值$\mu_1, \dots, \mu_d$，则共轭梯度法在精确算术下给出$x_d = x^{*}$。
:::

::: proof
多项式$p(t) = \prod_{j = 1}^{d} (1 - t/\mu_j)$的次数为$d$，满足$p(0) = 1$，且对所有$j$都有$p(\mu_j) = 0$。由@eq:itm-cg-minmax可知，$\lVert e_d \rVert_A = 0$。
:::

例：单位矩阵加一个秩为$r$的矩阵，即$A = I + B$，其中$B$是对称半正定矩阵，秩为$r$，则它至多有$r + 1$个不同的特征值。无论$n$是多少，共轭梯度法都能在至多$r + 1$步内解出这样的系统。

反例：共轭梯度法不适用于非正定的对称矩阵。对于$A = \operatorname{diag}(1, -1)$和$b = (1, 1)$，第一步要求分母$p_0^{\mathsf T} A p_0 = 1 - 1 = 0$不为零，而这里它为零，方法就会中断。对这类系统，人们使用 MINRES 等方法，这些方法改为最小化残差[@saad2003]。

## 切比雪夫界

如果只知道最小和最大特征值，那么@eq:itm-cg-minmax中的最佳选择是平移的切比雪夫多项式，即第 4 章中在区间上取值最小的多项式。

::: theorem thm:itm-cg-chebyshev (共轭梯度法误差界) {lean="none: the proof needs the polynomial bound of conjugate gradients and the size of the Chebyshev polynomials outside the interval, and it is long"}
设$A$为对称正定矩阵，其条件数为$\kappa = \lambda_n/\lambda_1 > 1$。则
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert e_0 \rVert_A . $$ {#eq:itm-cg-bound}
:::

::: proof
设$T_k$为次数为$k$的切比雪夫多项式（@def:bap-chebyshev-t）。映射$t \mapsto s(t) = (\lambda_n + \lambda_1 - 2t)/(\lambda_n - \lambda_1)$把$[\lambda_1, \lambda_n]$映到$[-1, 1]$，并把$0$映到
$$ \sigma = \frac{\lambda_n + \lambda_1}{\lambda_n - \lambda_1} = \frac{\kappa + 1}{\kappa - 1} > 1 . $$
所以$p(t) = T_k(s(t)) / T_k(\sigma)$属于$\mathcal{P}_k$，且对所有$i$都有$\lvert p(\lambda_i) \rvert \le 1/T_k(\sigma)$，因为$\lvert T_k \rvert \le 1$在$[-1, 1]$上成立。由@eq:bap-chebyshev-outside得$T_k(\sigma) \ge \frac{1}{2} (\sigma + \sqrt{\sigma^{2} - 1})^{k}$。接下来
$$ \sigma^{2} - 1 = \frac{4\kappa}{(\kappa - 1)^{2}} , \qquad \sigma + \sqrt{\sigma^{2} - 1} = \frac{\kappa + 1 + 2\sqrt{\kappa}}{\kappa - 1} = \frac{(\sqrt{\kappa} + 1)^{2}}{(\sqrt{\kappa} + 1)(\sqrt{\kappa} - 1)} = \frac{\sqrt{\kappa} + 1}{\sqrt{\kappa} - 1} . $$
所以$\max_i \lvert p(\lambda_i) \rvert \le 2 \bigl( (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \bigr)^{k}$，由@eq:itm-cg-minmax即得该界。
:::

与最速下降法比较。最速下降法每步的因子是$(\kappa - 1)/(\kappa + 1) \approx 1 - 2/\kappa$，这里是$(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \approx 1 - 2/\sqrt{\kappa}$。要把 A-范数误差缩减为原来的$\varepsilon$，该界需要大约
$$ k \approx \frac{\sqrt{\kappa}}{2} \ln \frac{2}{\varepsilon} $$ {#eq:itm-cg-steps}
步。对于$\kappa = 10^{4}$和$\varepsilon = 10^{-8}$，这约为 960 步，而最速下降法约为$10^{5}$步。

对于模型问题，$\kappa \approx 4/(\pi^{2} h^{2})$，因此$\sqrt{\kappa} \approx 2/(\pi h)$和$k \approx \ln(2/\varepsilon) / (\pi h)$。步数按$h^{-1}$增长，与取最优$\omega$的 SOR 相同，但无需参数。对于$m = 16, 32, 64, 128$，Go 代码需要 28、59、119 和 239 步把残差减小到原来的$10^{8}$。当$h$减半时，步数翻倍，与界所述一致，但实际步数约为该界的三分之一。

该界仅使用了$\lambda_1$和$\lambda_n$，且是$[\lambda_1, \lambda_n]$中所有谱的最坏情况。@fig:itm-cg-bound展示了两个具有$\kappa = 1{,}000$的谱。当特征值聚集在区间两端，如同切比雪夫点时，误差接近该界；当它们均匀分布时，误差先符合该界，随后下降得更快。实际上，该方法已剔除了极值特征值，其余特征值的条件数更小。这称为[超线性收敛]{.idx}。

::: figure fig:itm-cg-bound {fig=c1-itm-cg-bound width=0.85}
共轭梯度法对两个 500 阶对角矩阵的相对 A-范数误差，其中$\kappa = 1{,}000$、$b$为全 1 向量，与界@eq:itm-cg-bound（虚线）比较。当特征值像切比雪夫点一样聚集在$[1, 1{,}000]$的两端（强调色）时，误差始终接近该界。当特征值均匀分布（黑色）时，误差比该界早 30 多步达到$10^{-8}$。
:::

## 聚类与离群点

多项式观点给出的信息多于该界。假设大多数特征值落在小区间$[a, b]$内，少数较大的特征值$\mu_1, \dots, \mu_r$落在区间外。取一个在离群特征值处为零、在$[a, b]$上是切比雪夫多项式的多项式：
$$ p(t) = \prod_{j = 1}^{r} \Bigl( 1 - \frac{t}{\mu_j} \Bigr) \cdot \frac{T_{k - r}(s(t))}{T_{k - r}(s(0))} , $$
其中$s$把$[a, b]$映到$[-1, 1]$。在$[a, b]$上，第一个因子的绝对值至多为 1，因为$0 < t < \mu_j$。所以经过$r$步后，该界的行为就像条件数为$b/a$时一样（@exr:itm-cg-cluster）。每个离群特征值只多花少数几步。@fig:itm-clusters展示了这一点。两个矩阵都有$\kappa = 100$。当谱分布在$[1, 100]$上时，共轭梯度法需要约 80 步达到 8 位精度。当 390 个特征值位于$[1, 1.2]$中，另有十个离群特征值最大到 100 时，所需步数不到 20。

::: figure fig:itm-clusters {fig=c1-itm-clusters width=0.85}
对两个 400 阶对角矩阵使用共轭梯度法，其中$\kappa = 100$。黑色：特征值均匀分布在$[1, 100]$上。强调色：390 个特征值在$[1, 1.2]$内，10 个离群特征值在 5 到 100 之间。聚集的矩阵约需十步处理离群特征值，之后收敛得就像$\kappa$为 1.2 一样。
:::

这正是下一节要讲的内容。如果我们能改变系统，使其特征值聚集起来，共轭梯度法就会变快。

::: pitfall pit:itm-cg-rounding
在浮点运算中，残差经过若干步后失去正交性，方法不会在第$n$步终止。对于$\kappa$较大、大特征值分离良好的矩阵，实际计算的算法所需步数可能远多于精确算法，因为它会多次找到同一个离群特征值。细致的分析表明，实际计算的算法就像是在一个更大的矩阵上运行精确算法，该矩阵的特征值聚成极小的簇，围绕$A$的各个特征值 [@greenbaum1997; @meurantstrakos2006]。所以界@eq:itm-cg-bound实际上仍成立，只是有延迟，但@cor:itm-cg-distinct不再成立。
:::

::: pitfall pit:itm-cg-stopping
理论所控制的 A-范数误差，在运行过程中无法得到。程序会在$\lVert r_k \rVert_2 / \lVert b \rVert_2$很小时停止。由于$\lVert e_k \rVert_2 \le \lVert A^{-1} \rVert_2 \lVert r_k \rVert_2$，残差较小时，相对误差仍可能大至其$\kappa$倍。在某些步骤中，残差可能上升，而 A-范数误差却在下降。
:::

::: check chk:itm-cg
1. 一个对称正定矩阵的特征值为 1, 1, 2, 2, 2 和 5。在精确算术中，共轭梯度法需要多少步才能收敛？
2. 使用@eq:itm-cg-steps来估算$\kappa = 100$和$\varepsilon = 10^{-6}$的步骤。
3. 为何对于具有$\kappa = 10^{12}$但仅有三个不同特征值的矩阵，界限@eq:itm-cg-bound无用？
:::
