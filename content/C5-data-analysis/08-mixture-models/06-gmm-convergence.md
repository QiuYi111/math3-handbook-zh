---
title: 收敛与组件数量
---

## EM 收敛的情形

吴慈芬发现，在什么条件下电磁理论的极限是$\ell$[@wu1983]的临界点。

::: theorem thm:gmm-wu (吴收敛定理) {lean="none: Mathlib has no EM algorithm and no theory of the limit points of the iterates of a point-to-set map, the Zangwill theorem of the proof"}
设参数在开集$\Theta \subseteq \mathbb{R}^d$上变化，$f(x, z; \theta)$在$\theta$上对$z$可微，且$Q(\theta \mid \theta')$关于两个自变量连续。假设对每一个$\theta' \in \Theta$，M步在$\Theta$内存在$Q(\cdot \mid \theta')$的最大值点，且集合$\{\theta \in \Theta : \ell(\theta) \ge \ell(\theta_0)\}$是紧集。则EM序列$\theta_0, \theta_1, \dots$的每一个极限点$\theta^*$都是$\ell$的临界点，且$\ell(\theta_t)$单调递增趋于$\ell(\theta^*)$。
:::

@exr:gmm-wu给出了证明。一个临界点可以是局部最大值，也可以是鞍点，甚至在路径恰好落在其上时是局部最小值。该定理并未说明序列 $\theta_t$ 收敛。吴还证明了当极限值为 $\ell$ 的临界点构成一个点，或构成一个离散集合且满足 $\lVert \theta_{t+1} - \theta_t \rVert \to 0$ 时，该序列收敛。

对于高斯混合模型，紧集不存在，根据@thm:gmm-unbounded的第1部分：一个序列可以趋近于一个尖峰，此时$\Sigma_j$变得奇异。下界保证了$\ell$有界，但定理中的集合仍可能不紧，例如当权重趋于0时。有了下界，参数集也不再是开集，因此满足下界的极限点未必是$\ell$的临界点。因此我们要检查每次拟合，并由@alg:gmm-bic剔除那些被下界保住的拟合。

## EM方法收敛有多快？

在接近极限 $\theta^*$ 时，EM 映射 $\theta_t \mapsto \theta_{t+1}$ 的行为类似于其线性部分：
$$ \theta_{t+1} - \theta^* \approx J (\theta_t - \theta^*) , $$
其中$J$是映射在$\theta^*$处的导数。Dempster、Laird 和 Rubin 表明，当观测信息矩阵$-\nabla^2 \ell(\theta^*)$正定时，$J$的特征值位于$[0, 1)$内，并衡量潜变量所隐藏的信息份额[@dempster1977]。每一步的误差约缩小为原来的最大特征值倍。因此 EM 的收敛阶为 1，当各成分重叠时（@fig:gmm-convergence），其收敛速度较差。

::: figure fig:gmm-convergence {fig=c5-gmm-convergence width=0.85}
模拟数据：来自 $\mathcal{N}(0, 1)$ 和 $\mathcal{N}(\Delta, 1)$ 各 200 个点，随机种子为 20261221。以对数尺度展示 $\ell^* - \ell(\theta_t)$ 与 EM 方法的 $t$ 步长（以 $k = 2$ 为起点），初始权重为 $\frac12$，均值为 $\bar x \pm s$，以及两个方差 $s^2$。对于 $\Delta = 4$，差距每步缩小约 0.55，26 步后低于 $10^{-6}$。对于 $\Delta = 1.5$，差距每步缩小约 0.9986，需 2288 步。
:::

用$\Delta = 4$时，拟合接近真实情况。用$\Delta = 1.5$时，两个波峰合并，拟合远离真实情况。EM 收敛慢，常常意味着似然很平坦。

## 多次重启

@thm:gmm-wu允许任何临界点，因此我们从 20 个 k-means++ 起点运行 EM，并保留$\ell$最大的一个。对于等待时间，20 次运行都达到$-1157.54$；但对于二维的老忠实喷泉数据，有 7 次运行停在局部最大值（@fig:gmm-responsibilities）。最佳运行是我们找到的最佳局部最大值，并非已证明的全局最大值。

## 选择成分个数

较大的$k$永远不会降低最大似然值，因此似然值无法选择$k$。第六章研究对参数进行惩罚的准则，例如Schwarz[@schwarz1978]提出的贝叶斯信息准则。
$$ \mathrm{BIC} = -2 \ell(\hat\theta) + d \log n , $$ {#eq:gmm-bic}
其中 $\hat\theta$ 是拟合结果，$d$ 是自由参数的个数，@eq:gmm-params 和 $n$ 分别是数据点的个数。数值越小越好。每个额外的参数必须使 $\ell$ 增加超过 $\frac12 \log n$，才能算作值得。

::: algorithm alg:gmm-bic (选择 BIC 的 $k$)
1. 这些点，最大的$k_{\max}$，运行的次数$R$
2. 对于$k = 1, \dots, k_{\max}$：
3. | 从 k-means++ 的$R$个起点运行@alg:gmm-em
4. | 剔除被下界拦住的每次运行：某个$\Sigma_j$在$\varepsilon$处有特征值，或某个$\pi_j < (p + 1)/n$
5. | 让$\ell_k$为其他运行的最大最终对数似然值
6. | $\mathrm{BIC}_k \leftarrow -2 \ell_k + d_k \log n$，其中 $d_k$ 来自 @eq:gmm-params
7. 返回$\mathrm{BIC}_k$最小的$k$
:::

第4步移除@thm:gmm-unbounded的尖峰，即点数少于$p + 1$的成分。函数`Fit`执行此操作：

```go file=examples/C5/mixture/mixture.go region=gmm-fit
var best Model
bl := math.Inf(-1)
for range runs {
    m, trace, _ := EM(X, Start(r, X, k), iters, floor, tol)
    if Held(m, len(X), floor) {
        continue // a spike: discard the run
    }
    if ll := trace[len(trace)-1]; ll > bl {
        best, bl = m, ll
    }
}
```

| $k$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 老忠实喷泉，$\ell_k$ | $-1191.28$ | $-1046.39$ | $-1015.68$ | $-993.76$ | $-984.45$ |
| 老忠实喷泉，BIC | 2409.56 | 2152.16 | 2123.12 | 2111.68 | 2125.44 |
| 企鹅，$\ell_k$ | $-1516.15$ | $-1206.79$ | $-1146.43$ | $-1121.63$ | $-1102.37$ |
| 企鹅，BIC | 3113.99 | 2582.79 | 2549.60 | 2587.50 | 2636.51 |

在@fig:gmm-bic中，BIC 为企鹅选出$k = 3$，即物种数。在$k = 5$时，20 次运行中有 4 次终止于尖峰，$\ell$最高达到$-1081.30$，第 4 步将它们剔除。对于被下界保住的拟合，BIC 没有意义。每当$\varepsilon$缩小为原来的 1/10，$\Sigma_j$每有一个特征值在地板处，$\ell$就增加约$\frac{N_j}{2} \log 10$，其中$N_j$是尖峰的软计数。因此，下界足够小时，这样的拟合会胜出。

::: figure fig:gmm-bic {fig=c5-gmm-bic width=0.95}
BIC 关于成分个数$k$的图，每个拟合取 20 次运行中未被下界剔除的最好结果。左图：老忠实喷泉的 221 次实测喷发，最小值 2111.68 出现在$k = 4$。右图：342 只标准化后的企鹅数据，最小值 2549.60 出现在$k = 3$。
:::

对于老忠实喷泉，BIC 选出$k = 4$，其中$k = 3$也接近，这些成分描述了密度，但它们并不是物理意义上的喷发类型。

::: check chk:gmm-convergence
1. 为什么当$k$增大时，最大似然值不会下降？
2. 用$n = 221$，额外一个参数会使$\ell$增加多少才能降低BIC？
3. EM 需要在数据集上进行 2000 步。这说明了哪些成分？
:::
