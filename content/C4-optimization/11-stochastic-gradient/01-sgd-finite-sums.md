---
title: 有限和与随机梯度
---

大多数用数据拟合模型的问题都有相同的形式：要最小化的函数是数据上的平均值，每个样本对应一项。

## 有限和

::: definition def:sgd-finite-sum (有限和问题)
**有限和问题**是指下述最小化问题
$$ f(x) = \frac1n \sum_{i=1}^n f_i(x) $$ {#eq:sgd-finite-sum}
其中变量在$x \in \mathbb{R}^d$中取值，每一项$f_i \colon \mathbb{R}^d \to \mathbb{R}$都可微。我们用$x^*$表示一个极小点，并记$f^* = f(x^*)$。
:::

::: lean def:sgd-finite-sum
:::

$f$的梯度是各项梯度的平均值，即$\nabla f(x) = \frac1n \sum_i \nabla f_i(x)$。因此，计算一次$f$的梯度要算$n$项函数的梯度。本章中所有方法的计算量都以项函数的梯度个数来计。数据的一遍（*pass*）是$n$个项梯度，即计算一次$f$梯度的代价。

最小二乘是一个有限和问题。设$a_1, \dots, a_n \in \mathbb{R}^d$是矩阵$A$的各行，且$b \in \mathbb{R}^n$。那么
$$ f(x) = \frac{1}{2n} \lVert Ax - b \rVert^2 = \frac1n \sum_{i=1}^n \frac12 \big( \langle a_i, x \rangle - b_i \big)^2 , \qquad \nabla f_i(x) = \big( \langle a_i, x \rangle - b_i \big) a_i . $$
$f$的海森矩阵是$A^{\mathsf T} A / n$，所以$f$是 L-光滑的，且$L = \lambda_{\max}(A^{\mathsf T} A)/n$。项$f_i$的海森矩阵是$a_i a_i^{\mathsf T}$，它是 L-光滑的，常数为$\lVert a_i \rVert^2$。问题@fig:sgd-opening在$\mathbb{R}^{10}$中有$n = 1000$行，$L = 0.341$，$\mu = 0.0208$是海森矩阵的最小特征值。

一般情形是**经验风险最小化**。我们有样本$(a_i, y_i)$（$i = 1, \dots, n$）、参数为$x$的模型，以及损失$\ell(x; a, y) \ge 0$，它衡量模型在样本$(a, y)$上的误差。经验风险是平均损失$\frac1n \sum_i \ell(x; a_i, y_i)$，它是以$f_i(x) = \ell(x; a_i, y_i)$为各项的有限和。像$\frac{\lambda}{2} \lVert x \rVert^2$这样的正则项可以放进每一项中。

## 随机梯度

::: definition def:sgd-stochastic-gradient (随机梯度)
设$f$为有限和@eq:sgd-finite-sum，索引$i$在$\{1, \dots, n\}$上均匀分布，因此每个索引的概率为$1/n$。$f$在$x$处的**随机梯度**是随机变量$\nabla f_i(x)$。其在$x$处的方差为
$$ \sigma^2(x) = \frac1n \sum_{i=1}^n \lVert \nabla f_i(x) - \nabla f(x) \rVert^2 . $$ {#eq:sgd-variance}
:::

::: lean def:sgd-stochastic-gradient
:::

随机梯度的计算量是一个项函数的梯度。它是随机向量；我们用$\mathbb{E}$表示对随机指标（或稍后对一次运行中所有随机指标）取期望。

::: proposition prop:sgd-unbiased (随机梯度是无偏的)
对每个$x$，有$\mathbb{E}\, \nabla f_i(x) = \nabla f(x)$，并且
$$ \mathbb{E} \lVert \nabla f_i(x) - \nabla f(x) \rVert^2 = \sigma^2(x) = \frac1n \sum_{i=1}^n \lVert \nabla f_i(x) \rVert^2 - \lVert \nabla f(x) \rVert^2 . $$ {#eq:sgd-variance-shortcut}
:::

::: proof
每个指标的概率是$1/n$，所以$\mathbb{E}\, \nabla f_i(x) = \frac1n \sum_i \nabla f_i(x)$，而这等于$\nabla f(x)$。@eq:sgd-variance-shortcut的第一个等号就是定义@eq:sgd-variance。对于第二个等号，展开$\lVert \nabla f_i(x) - \nabla f(x) \rVert^2 = \lVert \nabla f_i(x) \rVert^2 - 2 \langle \nabla f_i(x), \nabla f(x) \rangle + \lVert \nabla f(x) \rVert^2$，再对$i$取平均。由第一部分，中间项的平均值是$-2 \lVert \nabla f(x) \rVert^2$。这就是@thm:rvr-shortcut中的捷径法则$\operatorname{Var} X = \mathbb{E} X^2 - (\mathbb{E} X)^2$，对每个分量应用后再相加。
:::

::: lean prop:sgd-unbiased
:::

所以随机梯度在平均意义上是正确的：它是$\nabla f(x)$的无偏估计。其误差由$\sigma^2(x)$衡量。在极小值点$\nabla f(x^*) = 0$处，且@eq:sgd-variance-shortcut等于$\sigma^2(x^*) = \frac1n \sum_i \lVert \nabla f_i(x^*) \rVert^2$。这仅在$\nabla f_i(x^*) = 0$对每一个$i$成立时为正，而这发生在最小二乘问题恰好精确拟合所有行数据时。

设$a_1, \dots, a_n$是一些数，并且在$\mathbb{R}$上$f_i(x) = \frac12 (x - a_i)^2$。那么$f(x) = \frac{1}{2n} \sum_i (x - a_i)^2$在均值$\bar a = \frac1n \sum_i a_i$处达到最小，且$\nabla f_i(x) - \nabla f(x) = \bar a - a_i$。所以对每个$x$，$\sigma^2(x) = \frac1n \sum_i (a_i - \bar a)^2$：随机梯度的方差就是这些数的方差$\sigma^2$，在所有点处都相同。我们称这个问题为*均值例子*。

::: check chk:sgd-finite-sums
考虑均值例子，数值为$0, 1, 5$。求$\bar a$和$\sigma^2$。在$x = 1$处列出三个随机梯度，并验证@prop:sgd-unbiased和@eq:sgd-variance-shortcut。在$x = \bar a$处，哪一项拉力最大？
:::

## 逻辑回归

设样本为$(a_i, y_i)$，其中$a_i \in \mathbb{R}^d$，标签为$y_i \in \{-1, 1\}$。线性模型预测标签$\operatorname{sign} \langle a, x \rangle$。逻辑回归为每个标签给出一个概率：标签$y$在$a$下的概率为$1/(1 + e^{-y \langle a, x \rangle})$。这就是 S24 中$y \langle a, x \rangle$处的逻辑函数（@def:twf-logistic）；由@prop:twf-logistic，两个标签的概率之和为$1$。量$m = y \langle a, x \rangle$是样本的间隔。当模型预测正确标签时它为正，模型越有把握时它越大。

::: definition def:sgd-logistic-loss (逻辑损失)
**逻辑损失**为$\ell(m) = \log(1 + e^{-m})$，其中$m$是间隔。带惩罚项$\lambda \ge 0$的逻辑回归最小化有限和
$$ f(x) = \frac1n \sum_{i=1}^n f_i(x) , \qquad f_i(x) = \log\big( 1 + e^{-y_i \langle a_i, x \rangle} \big) + \frac{\lambda}{2} \lVert x \rVert^2 . $$ {#eq:sgd-logistic}
:::

::: lean def:sgd-logistic-loss
:::

损失$\ell(m)$是正确标签的概率的负对数。因此，对于$\lambda = 0$，逻辑回归选择使观测标签最可能的参数。@fig:sgd-logistic将其与计数错误的损失以及支持向量机的合页损失$\max(0, 1 - m)$进行比较。计数错误的损失在可导处的导数为$0$，因此梯度方法无法使用它。逻辑损失是它的光滑凸上界，最多相差因子$1/\log 2$。

::: figure fig:sgd-logistic {fig=c4-sgd-logistic width=1}
三种损失随间隔$m = y \langle a, x \rangle$的变化。计数错误的损失在$m \le 0$时是$1$，在$m > 0$时是$0$。合页损失$\max(0, 1 - m)$是凸的，在$m = 1$处有一个角点。逻辑损失$\log(1 + e^{-m})$是凸且光滑的，在$m = 0$处等于$\log 2 = 0.693$，在该处的斜率是$-\frac12$。它位于$\max(0, -m)$之上，并且最多比它高$\log 2$。
:::

::: proposition prop:sgd-logistic-gradient (逻辑损失的梯度)
逻辑损失的导数为$\ell'(m) = -1/(1 + e^{m})$和$\ell''(m) = 1/\big((1 + e^m)(1 + e^{-m})\big)$，其中$0 < \ell''(m) \le \frac14$。@eq:sgd-logistic的各项在$m_i = y_i \langle a_i, x \rangle$时满足
$$ \nabla f_i(x) = -\frac{y_i}{1 + e^{m_i}} \, a_i + \lambda x , \qquad \nabla^2 f_i(x) = \ell''(m_i) \, a_i a_i^{\mathsf T} + \lambda I . $$ {#eq:sgd-logistic-gradient}
:::

::: proof
$\log(1 + e^{-m})$的导数是$-e^{-m}/(1 + e^{-m}) = -1/(1 + e^m)$。它的导数是$e^m/(1 + e^m)^2$，等于$1/\big((1 + e^m)(1 + e^{-m})\big)$。分母是$2 + e^m + e^{-m} \ge 4$，所以$0 < \ell''(m) \le \frac14$。由链式法则，$\ell(y_i \langle a_i, x \rangle)$的梯度是$\ell'(m_i) y_i a_i$，其Hessian矩阵为$\ell''(m_i) y_i^2 a_i a_i^{\mathsf T}$，其中$y_i^2 = 1$。惩罚项增加$\lambda x$和$\lambda I$。
:::

::: lean prop:sgd-logistic-gradient
:::

每一项的梯度是$a_i$的倍数，再加上惩罚项。大间隔的样本对$x$的影响很小。

::: proposition prop:sgd-logistic-convex (逻辑回归是凸且光滑的。) {lean="none: the smoothness constant of the sum needs the largest eigenvalue of a matrix, which is long to link to smoothness in Lean"}
@eq:sgd-logistic的每一项$f_i$都是凸的，且是L-光滑的，其光滑常数为$\lVert a_i \rVert^2/4 + \lambda$。和$f$是L-光滑的，其光滑常数为$L = \lambda_{\max}(A^{\mathsf T} A)/(4n) + \lambda$，其中$A$的各行为$a_i$。当$\lambda > 0$时，每个$f_i$和$f$都是强凸的，其强凸模为$\lambda$。
:::

::: proof
对单位向量$u$，$u^{\mathsf T} a_i a_i^{\mathsf T} u = \langle a_i, u \rangle^2 \le \lVert a_i \rVert^2$。因此由@eq:sgd-logistic-gradient可得$\lambda I \preceq \nabla^2 f_i(x) \preceq (\lVert a_i \rVert^2/4 + \lambda) I$。Hessian矩阵的平均值满足$\nabla^2 f(x) \preceq \frac{1}{4n} \sum_i a_i a_i^{\mathsf T} + \lambda I = \frac{1}{4n} A^{\mathsf T} A + \lambda I$。凸性可由@prop:cvxf-hessian-test推出，光滑性和强凸性可由@prop:cvxf-hessian-bounds推出。
:::

$\frac14$对$\ell''$的上界只在$m = 0$处取到，且当间隔很大时，$\ell''(m)$很小。因此强凸性来自惩罚项，而$\lambda$通常很小。@fig:sgd-svrg中的逻辑回归问题有$n = 1000$个样本，位于$\mathbb{R}^{10}$中，且$\lambda = 10^{-3}$。其常数为：$f$对应的$L = 0.0839$，各项对应的$L_{\max} = \max_i \lVert a_i \rVert^2/4 + \lambda = 0.552$，以及$\mu \ge \lambda = 10^{-3}$。

::: check chk:sgd-logistic
取一个样本，包含$a = (1, 2)$和$y = -1$，并令$\lambda = 0$。在$x = (1, 0)$处，通过@eq:sgd-logistic-gradient计算边际、损失和梯度。沿负梯度方向做一小步，是提高还是降低边际？
:::
