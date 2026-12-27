---
title: 再现定理
---

高斯核的 RKHS 具有无限维。在其中拟合，对于$n$个数据点仍只需要$n$个数，因为函数中与数据正交的部分没有帮助。这就是**表示定理**。

## 定理

设$k$是$\mathcal{X}$上的正定核，其 RKHS 为$\mathcal{H} = \mathcal{H}_k$，并设$x_1, \dots, x_n \in \mathcal{X}$为数据点。拟合选择$f \in \mathcal{H}$来最小化
$$ J(f) = L\big(f(x_1), \dots, f(x_n)\big) + \Omega\big(\lVert f \rVert_{\mathcal{H}}\big) , $$ {#eq:krn-penalized}
其中损失 $L \colon \mathbb{R}^n \to \mathbb{R}$衡量模型对数据的拟合程度，数据可能包含标签或响应，而 $\Omega$是定义在 $[0, \infty)$上的非递减函数。

::: theorem thm:krn-representer (表示定理)
设$S$为$k(\cdot, x_1), \dots, k(\cdot, x_n)$在$\mathcal{H}$中的张成。

1. 对于每个$f \in \mathcal{H}$，存在$f_S \in S$，使得对所有$i$都有$f_S(x_i) = f(x_i)$，且$J(f_S) \le J(f)$。因此，如果$J$有极小值点，则它有一个形式为$f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$的极小值点。
2. 如果$\Omega$是严格递增的，则$J$的每一个极小值点位于$S$中。

当损失为$L(f(x_1) + \beta, \dots, f(x_n) + \beta)$、最小值是在对$f$和偏移量$\beta \in \mathbb{R}$取时，两部分也都成立。
:::

::: proof
子空间$S$维数有限，因此有一组正交归一基，每个$f \in \mathcal{H}$在$S$上都有正交投影$f_S$（@def:orthogonal-projection，@prop:orth-projection-formula）。差$f - f_S$与每个$k(\cdot, x_i)$正交，因此由再现性质得$f(x_i) - f_S(x_i) = \langle f - f_S, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$。损失项对$f$和$f_S$相同。由勾股定理（@prop:orth-pythagoras）得$\lVert f \rVert^2 = \lVert f_S \rVert^2 + \lVert f - f_S \rVert^2 \ge \lVert f_S \rVert^2$，所以$\Omega(\lVert f_S \rVert) \le \Omega(\lVert f \rVert)$。这证明了第1部分。若$f \notin S$，则$\lVert f - f_S \rVert > 0$且$\lVert f_S \rVert < \lVert f \rVert$。对于严格递增的$\Omega$，这给出$J(f_S) < J(f)$，所以$f$不是极小值点。偏移量$\beta$只出现在损失中，且论证对每个固定的$\beta$都成立。
:::

::: lean thm:krn-representer
:::

在$S$中，问题有$n$个未知数。对于$f = \sum_i \alpha_i k(\cdot, x_i)$，再现性质给出
$$ f(x_j) = \sum_i \alpha_i k(x_j, x_i) = (K \alpha)_j , \qquad \lVert f \rVert_{\mathcal{H}}^2 = \sum_{i, l} \alpha_i \alpha_l \, k(x_i, x_l) = \alpha^{\mathsf T} K \alpha , $$ {#eq:krn-finite}
其中$K$是数据的格拉姆矩阵。拟合只需要$K$，别的都不需要。

## 核岭回归

设数据为成对的$(x_i, y_i)$，其中$y_i \in \mathbb{R}$。**核岭回归**使用惩罚项$\lambda > 0$，最小化
$$ J(f) = \sum_{i = 1}^n \big(y_i - f(x_i)\big)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2 $$ {#eq:krn-ridge}
其中$f \in \mathcal{H}$。这里$\Omega(t) = \lambda t^2$是严格递增的。

::: proposition prop:krn-ridge (核岭回归的闭式解)
问题@eq:krn-ridge恰好有一个极小值点，即$\hat f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$，其中$\alpha = (K + \lambda I)^{-1} y$。它的拟合值为$K (K + \lambda I)^{-1} y$。
:::

::: proof
矩阵$K + \lambda I$是正定的，因为$K$是半正定的，所以它可逆。由@thm:krn-representer的第2部分，每个极小值点都在$S$中，且由@eq:krn-finite知，$S$上的目标函数是$J(\alpha) = \lVert y - K \alpha \rVert^2 + \lambda \alpha^{\mathsf T} K \alpha$。设$\alpha^* = (K + \lambda I)^{-1} y$和$r \in \mathbb{R}^n$。展开并利用$K (y - K \alpha^*) = \lambda K \alpha^*$，
$$ J(\alpha^* + r) = J(\alpha^*) - 2 r^{\mathsf T} K \big(y - (K + \lambda I) \alpha^*\big) + r^{\mathsf T} (K^2 + \lambda K) r = J(\alpha^*) + r^{\mathsf T} (K^2 + \lambda K) r \ge J(\alpha^*) . $$
所以$\hat f$是极小值点。若$r^{\mathsf T} (K^2 + \lambda K) r = 0$，则$\lVert K r \rVert^2 = 0$且$r^{\mathsf T} K r = 0$，所以由@eq:krn-finite，$\sum_i r_i k(\cdot, x_i)$的范数为0，函数不变。所以$\mathcal{H}$中的极小值点是唯一的。拟合值为$K \alpha^*$。
:::

::: lean prop:krn-ridge
:::

使用$\mathbb{R}^p$上的线性核，$K = X X^{\mathsf T}$且$\hat f(x) = x^{\mathsf T} X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} y$。由@exr:krn-ridge-linear的一个恒等式，它等于$x^{\mathsf T} (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y$，即岭回归的拟合，C3称之为Tikhonov正则化。第一种形式求解规模为$n$的方程组，第二种求解规模为$p$的方程组。

实际上，我们拟合偏差$y_i - \bar y$，并将$\bar y$加回，因此在数据远离之处，高斯拟合会趋近于均值而非0。

::: algorithm alg:krn-ridge (核岭回归)
Gram矩阵 $K$，响应值 $y$，惩罚项 $\lambda > 0$。
1. $m \leftarrow \bar y$
2. 令$L \leftarrow$为$K + \lambda I$的Cholesky因子，满足$K + \lambda I = L L^{\mathsf T}$
3. 解$L z = y - m \mathbf{1}$，然后解$L^{\mathsf T} \alpha = z$
4. 返回 $\alpha$ 和 $m$；在 $x$ 处的拟合值为 $m + \sum_i \alpha_i k(x, x_i)$
:::

包`kernel`中的函数`Ridge`按该算法计算。分解约需$n^3 / 3$次运算，矩阵需要$n^2$个数。这是精确核方法的主要开销，@sec:krn-random-features可以降低它。

## 马力与燃油经济性的关系

第二章拟合了 Auto MPG 中392辆有马力数据的汽车的每加仑英里数@quinlan1993。直线的残差平方和为9385.9，在75、93和125马力处设节点的三次回归样条的残差平方和为7096.9（@fig:linm-spline-fit）。@fig:krn-ridge用@alg:krn-ridge，以高斯核、惩罚项$\lambda = 1$和三个宽度（单位为马力）拟合同样的数据。均值为$\bar y = 23.446$。

::: figure fig:krn-ridge {fig=c5-krn-ridge width=0.95}
高斯核岭回归对392辆汽车的每加仑英里数与马力的拟合，其中$\lambda = 1$。宽度2：曲线紧跟数据并上下波动。宽度20（虚线）：曲线从46马力处的33.2降到206附近的12.5，再升到230处的15.9。宽度100：曲线平缓地从35.3降到187附近的12.9，最后止于14.4。
:::

| 宽度 $\sigma$ | 残差平方和 | 测试均方误差 |
| --- | --- | --- |
| 2 | 6013.3 | 23.82 |
| 20 | 7057.8 | 20.67 |
| 100 | 7568.3 | 22.23 |

残差平方和随着宽度变窄而减小。为了公平地比较不同宽度，我们以随机方式（种子为 20261101）将汽车数据分为 294 组用于拟合和 98 组用于测试，并在 294 组上重新拟合。测试误差在宽度为 20 时最小，此时的拟合效果类似于第二章中的样条函数。本卷第六章通过交叉验证选择此类参数。

样条本身是一种核方法。小金和瓦哈巴证明：在$[a, b]$上使$\sum_i (y_i - f(x_i))^2 + \lambda \int_a^b f''(t)^2 \, dt$最小的函数$f$，是以数据点@kimeldorf1971为节点的自然三次样条。惩罚项是这个再生核希尔伯特空间范数的平方，再加上一条不受惩罚的直线。这样的拟合叫作平滑样条。

::: check chk:krn-representer
1. 设 $n = 1$、$k(x_1, x_1) = 1$ 和 $y_1 = 3$。求当 $\lambda = 1$ 和 $\lambda = 2$ 时核岭回归的拟合 $\hat f(x_1)$。
2. 当$\Omega$为常数时，为什么@thm:krn-representer不能给出唯一的最小值点？
3. 对于高斯核，当$x$远离所有数据点时，拟合$m + \sum_i \alpha_i k(x, x_i)$趋于什么？
:::
