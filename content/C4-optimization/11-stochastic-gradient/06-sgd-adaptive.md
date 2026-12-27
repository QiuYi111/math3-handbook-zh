---
title: 自适应步长与动量
---

SGD 对所有坐标使用同一个步长。当各坐标尺度不同时，对最陡的坐标安全的步长，对最平的坐标来说太短，正如第 6 章中梯度下降的情形。本节的方法为每个坐标设置自己的步长，由目前看到过的梯度计算得到。

## AdaGrad（自适应梯度算法）

::: definition def:sgd-adagrad (AdaGrad算法)
设$g_0, g_1, \dots$为一次运行中的随机梯度，其分量为$g_{k,j}$。方法 **AdaGrad** 取步长$\eta > 0$和小常数$\epsilon > 0$，按下列方式更新每个坐标$j$：
$$ x_{k+1,j} = x_{k,j} - \frac{\eta}{\sqrt{G_{k,j}} + \epsilon}\, g_{k,j} , \qquad G_{k,j} = \sum_{s=0}^{k} g_{s,j}^2 . $$ {#eq:sgd-adagrad}
:::

::: lean def:sgd-adagrad
:::

::: algorithm alg:sgd-adagrad (AdaGrad（自适应梯度算法）) {lean="none: the routine uses random gradients and floating point numbers, so its output has no exact value to prove"}
输入：随机梯度规则、起点$x_0$、步长$\eta$、小常数$\epsilon$，以及步数上限$K$。
1. 对$j = 1, \dots, d$，设$G_{-1,j} = 0$
2. 对于$k = 0, \dots, K - 1$：
3. | 计算$x_k$处的随机梯度$g_k$
4. | 对$j = 1, \dots, d$，设$G_{k,j} = G_{k-1,j} + g_{k,j}^2$和$x_{k+1,j} = x_{k,j} - \eta\, g_{k,j} / (\sqrt{G_{k,j}} + \epsilon)$
5. 返回 $x_K$
:::

函数`AdaGrad`在`examples/C4/stochastic/`中遵循以下步骤。

坐标$j$的步长约为$\eta / \sqrt{G_{k,j}}$。梯度大的坐标步长短，梯度小的坐标步长长。如果对所有$s$，分量$g_{s,j}$大小大致相同，那么$G_{k,j}$按$k$增长，步长按$1/\sqrt{k}$减小，接近@thm:sgd-convex-rate的步长的$1/\sqrt{K}$阶。很少非零的坐标（如文本模型中的罕见词）能保持较长的步长。

［@duchi2011］中的界对在线学习成立，在线学习中函数每一步都可能改变。我们把它表述为固定凸函数的情形。该界使用的是方法的投影版本。每步之后，它把迭代点移动到集合$X$中离它最近的点的位置，距离按平方$\sum_j \sqrt{G_{k,j}}\, z_j^2$定义的加权范数度量，而不是欧氏范数。在盒状集合上，这就是逐个坐标的截断。

::: theorem thm:sgd-adagrad-rate (AdaGrad 的收敛速率) {lean="none: Mathlib has no convergence rates for adaptive methods"}
设$f$为凸函数，$X$为包含极小点$x^*$的闭凸集，且$D_\infty$在$x, y \in X$中界定$\lVert x - y \rVert_\infty$。取$\eta = D_\infty / \sqrt{2}$，运行$T$步 AdaGrad（在上述加权范数下投影到$X$），使用无偏随机梯度，并令$\bar x_T$为$x_0, \dots, x_{T-1}$的平均值。则
$$ \mathbb{E} f(\bar x_T) - f^* \le \frac{\sqrt{2}\, D_\infty}{T}\, \mathbb{E} \sum_{j=1}^d \Big( \sum_{k=0}^{T-1} g_{k,j}^2 \Big)^{1/2} . $$ {#eq:sgd-adagrad-rate}
:::

若都有$\lVert g_k \rVert^2 \le G^2$，则柯西–施瓦茨不等式把该和界定在$\sqrt{d T}\, G$以内，速率为$O(1/\sqrt{T})$，与 SGD 相同。当梯度的大多数分量为零时，这个界可以小得多。步长$\eta$使用$D_\infty$，但不需要梯度的界。

$G_{k,j}$只会增大，所以 AdaGrad 的步长只会减小。对于非凸函数，比如神经网络的损失，这会使方法过早停止。RMSProp 由 T. Tieleman 和 G. Hinton 在 2012 年的一次课程讲座中提出，它把该和换成带指数权重的平均$v_{k,j} = \beta v_{k-1,j} + (1 - \beta) g_{k,j}^2$，从而遗忘旧的梯度。

## 亚当

::: definition def:sgd-adam (亚当)
设$\alpha > 0$、$0 \le \beta_1 < 1$、$0 \le \beta_2 < 1$和$\epsilon > 0$。方法 **Adam** 从$m_0 = v_0 = 0$开始，在第$k = 1, 2, \dots$步，于$x_{k-1}$处得到随机梯度$g_k$，对每个坐标$j$设
$$ m_{k,j} = \beta_1 m_{k-1,j} + (1 - \beta_1) g_{k,j} , \qquad v_{k,j} = \beta_2 v_{k-1,j} + (1 - \beta_2) g_{k,j}^2 , $$ {#eq:sgd-adam-moments}
$$ x_{k,j} = x_{k-1,j} - \alpha\, \frac{m_{k,j} / (1 - \beta_1^k)}{\sqrt{v_{k,j} / (1 - \beta_2^k)} + \epsilon} . $$ {#eq:sgd-adam-step}
:::

::: lean def:sgd-adam
:::

大多数程序使用 [@kingma2015] 中的取值$\beta_1 = 0.9$、$\beta_2 = 0.999$和$\epsilon = 10^{-8}$。$m_k$是过去梯度的指数加权平均，因此提供动量。$v_k$是 RMSProp 的平方的加权平均。除数$1 - \beta_1^k$和$1 - \beta_2^k$修正从零开始的偏差：若所有$g_k$都等于$g$，则$m_k = (1 - \beta_1^k) g$，所以修正后的平均是$g$。

::: algorithm alg:sgd-adam (亚当) {lean="none: the routine uses random gradients and floating point numbers, so its output has no exact value to prove"}
输入：随机梯度规则、起点$x_0$、步长$\alpha$、权重$\beta_1$和$\beta_2$、小常数$\epsilon$，以及步数上限$K$。
1. 设$m = 0$和$v = 0$
2. 对于$k = 1, \dots, K$：
3. | 计算$x_{k-1}$处的随机梯度$g$
4. | 逐分量设$m = \beta_1 m + (1 - \beta_1) g$和$v = \beta_2 v + (1 - \beta_2) g^2$
5. | 设$\hat m = m / (1 - \beta_1^k)$和$\hat v = v / (1 - \beta_2^k)$
6. | 逐分量设$x_k = x_{k-1} - \alpha\, \hat m / (\sqrt{\hat v} + \epsilon)$
7. 返回 $x_K$
:::

函数`Adam`在`examples/C4/stochastic/`中从$0$开始计数步数，所以其修正使用$k + 1$次幂。

@fig:sgd-adaptive比较了三种方法在两个变量的最小二乘问题上的表现，其中数据第二列的尺度比第一列小二十倍。Hessian 的特征值为$0.000819$和$0.344$，条件数约为$420$。步长为$0.5$的 SGD 大约要$1000$步才开始沿平坦方向移动。AdaGrad 给平坦的坐标更长的步长，$1000$步后离极小点近了约$600$倍。Adam 开始时也很快。它的步长$\alpha$不减小，所以之后差距会升到一个下限，与固定步长的 SGD 相同。

::: figure fig:sgd-adaptive {fig=c4-sgd-adaptive width=1}
平均间隔$f(x_k) - f^*$以$x_0 = 0$为起点，在$50$上讨论最小二乘法：数据有$n = 1000$行，位于$\mathbb{R}^2$，列尺度为$1$和$0.05$，条件数为$420$，坐标以对数尺度呈现。步长为$0.5$的SGD在$1000$步后处于$2.0 \cdot 10^{-2}$，并在$k = 10^4$附近达到其下限$4.4 \cdot 10^{-5}$。参数为$\eta = 0.5$的AdaGrad在$1000$步后处于$3.2 \cdot 10^{-5}$。参数为$\alpha = 0.05$、$\beta_1 = 0.9$和$\beta_2 = 0.999$的Adam在$1000$步后处于$6.7 \cdot 10^{-5}$，然后上升到$k = 20000$处的$3.3 \cdot 10^{-4}$。
:::

## 已知什么

Adam在固定权重下对所有凸问题都没有这种界限。S. Reddi、S. Kale 和 S. Kumar 给出了一个使其失效的一元凸问题 [@reddi2018]。该集合为$X = [-1, 1]$。当$t$比$3$的某个倍数多出$1$时，第$t$步的损失为$Cx$，否则为$-x$，其中$C > 2$。三步的损失之和为$(C - 2)x$，因此最佳点是$x = -1$。取$\beta_1 = 0$和$\beta_2 = 1/(1 + C^2)$时，缩放会把罕见的大梯度$C$除以一个同量级的量。于是每一步对$x$的移动也是同量级，每三步中向右的两步会胜出。即使步长递减为$\alpha/\sqrt{t}$，Adam 仍会到达$x = 1$，即$X$中的最差点。同一批作者提出了 AMSGrad，它除以目前为止最大的$v$，因此步长只能减小。

实际应用中，这些方法用于非凸问题，而本章的定理不适用于这类问题。在这些场景中，带默认权重的 Adam 和带重量的 SGD 是两种常见选择。之后给出@def:nest-heavy-ball中重球法的随机形式，其迭代为
$$ x_{k+1} = x_k - \alpha g_k + \beta (x_k - x_{k-1}) , $$ {#eq:sgd-heavy-ball}
其中$g_k$是在$x_k$处的随机梯度。有噪声时，动量通常不能保持@thm:nest-heavy-ball-quadratic所保证的加速。在噪声占主导的阶段，该方法大致像步长为$\alpha / (1 - \beta)$的 SGD，因为恒定梯度在极限下使$x$每步移动$\alpha g / (1 - \beta)$。步长和权重通过试验调整，通常会在若干轮后减小步长，如@sec:sgd-minibatch[@bottou2018]。

::: check chk:sgd-adaptive
取$\epsilon = 0$。证明：对满足$g_{0,j} \neq 0$的每个坐标，AdaGrad 的第一步将其移动$-\eta\, \operatorname{sign}(g_{0,j})$，而 Adam 的第一步将其移动$-\alpha\, \operatorname{sign}(g_{1,j})$，无论梯度的规模如何。
:::
