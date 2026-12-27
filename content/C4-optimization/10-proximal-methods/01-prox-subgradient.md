---
title: 亚梯度法
---

设$f \colon \mathbb{R}^n \to \mathbb{R}$为凸函数，处处有界，可能不可导。在每一点$x$处，它有一个子梯度$g \in \partial f(x)$（@thm:cvxf-subgradient-exists），即一个满足$f(y) \ge f(x) + \langle g, y - x \rangle$对所有$y$（@def:cvxf-subgradient）成立的向量。最简单的方法是将梯度替换为子梯度。

## 方法

**亚梯度法**从$x_0$开始，在第$k = 1, 2, \dots$步选择一个亚梯度$g_{k-1} \in \partial f(x_{k-1})$和一个步长$\alpha_k > 0$，并设
$$ x_k = x_{k-1} - \alpha_k g_{k-1} . $$ {#eq:prox-subgradient-step}
兰兰在1960年代为大规模规划问题提出了这一方法[@shor1985]。

::: algorithm alg:prox-subgradient (亚梯度法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$ 和一个在每个点返回子梯度的规则，一个起始点 $x_0$，常数 $R$ 和 $G$，以及步数计数 $n$。
1. 设定$x = x_0$和$f_{\mathrm{best}} = f(x_0)$
2. 对于$k = 1, 2, \dots, n$：
3. | 选择 $g \in \partial f(x)$；如果 $g = 0$：返回 $x$
4. | 集合 $x = x - \frac{R}{G \sqrt{k}} \, g$
5. | 集合 $f_{\mathrm{best}} = \min(f_{\mathrm{best}}, f(x))$
6. 返回 $f_{\mathrm{best}}$ 及其取得的点
:::

这种方法不是下降法。设$f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$，取点$(1, 0)$。根据@prop:cvxf-subdifferential-rules的规则，$\partial f(1, 0)$是向量$(1, s)$的线段，且$\lvert s \rvert \le 2$属于该线段，$g = (1, 2)$是其中之一。沿$-g$方向得到$f(1 - t, -2t) = 1 + 3t$，对$0 \le t \le 1$成立，因此在此方向上的每一步都会上升。所以该方法无法使用线搜索。它预先设定步长$\alpha_k$，并保留迄今为止找到的最佳值。

该方法减少的是到极小值点的距离。设$x^*$为极小值点，$f^* = f(x^*)$。则
$$ \lVert x_k - x^* \rVert^2 = \lVert x_{k-1} - x^* \rVert^2 - 2 \alpha_k \langle g_{k-1}, x_{k-1} - x^* \rangle + \alpha_k^2 \lVert g_{k-1} \rVert^2 , $$
在$x_{k-1}$处的次梯度不等式结合$y = x^*$得到$\langle g_{k-1}, x_{k-1} - x^* \rangle \ge f(x_{k-1}) - f^*$。因此
$$ \lVert x_k - x^* \rVert^2 \le \lVert x_{k-1} - x^* \rVert^2 - 2 \alpha_k \big( f(x_{k-1}) - f^* \big) + \alpha_k^2 \lVert g_{k-1} \rVert^2 . $$ {#eq:prox-subgradient-one-step}
当$\alpha_k$足够小时，中间项占上风，步长朝每一个极小点移动。

## 速率

::: theorem thm:prox-subgradient-rate (亚梯度法的收敛速度) {lean="none: Mathlib has no convergence rates for the subgradient method"}
设$f$在$\mathbb{R}^n$上是凸函数，且存在最小值点$x^*$，设$\lVert x_0 - x^* \rVert \le R$，并对方法所使用的每个次梯度设$\lVert g_{k-1} \rVert \le G$。则对每个$k \ge 1$
$$ \min_{0 \le j \le k} f(x_j) - f^* \le \frac{R^2 + G^2 \sum_{j=1}^k \alpha_j^2}{2 \sum_{j=1}^k \alpha_j} . $$ {#eq:prox-subgradient-rate}
以固定步长$\alpha_j = R/(G \sqrt{k})$对$j = 1, \dots, k$进行处理时，其上界为$RG/\sqrt{k}$。借助$\alpha_j = R/(G \sqrt{j})$，其上界最多为$RG (2 + \ln k)/(2 \sqrt{k})$。
:::

证明的步骤分为两步，@exr:prox-subgradient-rate-proof要求提供细节。

1. 将 @eq:prox-subgradient-one-step 求和，沿步骤 $1, \dots, k$ 进行。距离项相互抵消，且 $\lVert x_k - x^* \rVert^2 \ge 0$ 得到 $2 \sum_j \alpha_j (f(x_{j-1}) - f^*) \le R^2 + G^2 \sum_j \alpha_j^2$。
2. 以最佳间隙界定$f(x_{j-1}) - f^*$，并除以$2 \sum_j \alpha_j$。对于两步规则，界定$\sum_j 1/j \le 1 + \ln k$和$\sum_j 1/\sqrt{j} \ge \sqrt{k}$。

固定步长需预先知道$k$。步骤$R/(G\sqrt{j})$不需要，且会损失一个因子$\ln k$。对于固定步长$\alpha$永远成立，其界趋于$G^2 \alpha / 2$而非$0$。

一个空隙$\varepsilon$约需$(RG/\varepsilon)^2$步，每增加一位数字就多出一百倍的步骤。在L-光滑函数上进行梯度下降需要$LR^2/(2\varepsilon)$步（@thm:gdes-convex-rate），而Nesterov方法则需要$\sqrt{L/\varepsilon} R$步量级。子梯度法在其所处理的类中无法更优。对每个$k$，令$x_k$位于$x_0 + \operatorname{span}(g_0, \dots, g_{k-1})$内，如@def:nest-first-order-model模型所示。那么对于每个$k < n$，存在一个定义在$\mathbb{R}^n$上的凸函数$f$，其最小值点距离$x_0$为$R$，且在球$\lVert x - x_0 \rVert \le 2R$上所有子梯度的范数至多为$G$，使得
$$ \min_{0 \le j \le k} f(x_j) - f^* \ge \frac{RG}{2 (2 + \sqrt{k + 1})} . $$
该函数是$k + 1$坐标加上一个二次项[@nesterov2018, 第3.2.1节]。因此，速率$1/\sqrt{k}$在此类函数中是最优的，最多只差一个常数因子，而更快的方法必须每步使用多个子梯度。本章的近端方法利用了$f$的结构。

## 一段连续的相同数字序列

@fig:prox-subgradient运行@alg:prox-subgradient在$f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$上，从$x_0 = (2, 1)$开始，子梯度为$(\operatorname{sign} x, 2 \operatorname{sign} y)$和$\operatorname{sign} 0 = 0$。最优解是$x^* = 0$，因此$R = \lVert x_0 \rVert = \sqrt5$，且子梯度的范数至多为$G = \sqrt5$。迭代步长为$\alpha_k = R/(G\sqrt{k}) = 1/\sqrt{k}$。函数`Subgradient`在`examples/C4/proximal/`中的循环体为：

```go file=examples/C4/proximal/proximal.go region=subgradient
g := sub(x)
a := R / (G * math.Sqrt(float64(k+1))) // the step does not depend on f(x_k)
for i := range x {
    x[i] -= a * g[i]
}
```

它的循环从$k = 0$开始，所以$k + 1$是@alg:prox-subgradient的步数。

::: figure fig:prox-subgradient {fig=c4-prox-subgradient width=1}
兰兰在$f(x, y) = \lvert x \rvert + 2 \lvert y \rvert$上使用$(2, 1)$的步骤$\alpha_k = 1/\sqrt{k}$进行子梯度法。（a）水平集$f = 1, 2, 3, 4$和迭代点$x_0, \dots, x_{24}$。迭代点跨越轴$y = 0$，该处$f$出现折点，并趋近于最小值点$0$。（b）值$f(x_k)$（点状）、迄今最优值（实线）和上界@eq:prox-subgradient-rate（虚线），以对数尺度表示$k$。前$1000$步中，值在$499$处上升。最优值在$k = 10$处为$0.332$，在$k = 100$处为$0.0313$，在$k = 1000$处为$1.6 \cdot 10^{-5}$，此时上界为$0.343$。
:::

第一步使用$g_0 = (1, 2)$和$\alpha_1 = 1$得到$x_1 = (1, -1)$，并有$f(x_1) = 3$。这个界限在这里很松，因为它必须对函数类中的最坏情况成立。

::: check chk:prox-subgradient
在@fig:prox-subgradient的计算过程中，求出$x_2$和$x_3$，并计算$f(x_2)$与$f(x_3)$的值。在前三个步骤中，哪一个步骤使$f$上升？$\lVert x_k - x^* \rVert^2$在每个步骤中都会下降吗？比较$f(x_{k-1}) - f^*$与$\alpha_k G^2/2$，即@eq:prox-subgradient-one-step为确保下降所需的大小。
:::
