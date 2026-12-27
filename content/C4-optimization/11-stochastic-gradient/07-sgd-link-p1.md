---
title: 链接：随机梯度下降与P1的期望
---

本章把均值写成对索引序列的有限和。本节用 P1 的语言重述其论证。后续各章不依赖本节。

## 条件均值与大数定律 {#sec:sgd-link-expectation link=P1}

*最后一个索引。* 迭代$x_k$是索引$i_0, \dots, i_{k-1}$的函数，而索引$i_k$与它们独立。因此，给定$x_k$时，随机梯度的条件期望（@def:conditional-expectation）就是完整梯度：
$$ \mathbb{E} \big[ \nabla f_{i_k}(x_k) \,\big|\, i_0, \dots, i_{k-1} \big] = \nabla f(x_k) . $$ {#eq:sgd-conditional}
@eq:sgd-last-index中对最后一个索引的求和就是这个条件均值，随后对其他索引求平均用到塔式法则（@thm:tower-rule）：条件均值的均值就是均值。每个速率证明都用到这两步。

*均值示例与大数定律。* 取步长$1/(k + 1)$时，均值示例中的迭代$x_k$是$k$个独立随机变量$a_{i_0}, \dots, a_{i_{k-1}}$的样本均值。每个变量的均值为$\bar a$，方差为$\sigma^2$（@def:variance）。@prop:sgd-mean-example中的公式$\sigma^2/k$是和的方差公式（@thm:variance-of-sum），用于独立项，此时协方差为$0$。于是由切比雪夫不等式（@thm:chebyshev-inequality）可得
$$ \mathbb{P} \big( \lvert x_k - \bar a \rvert \ge t \big) \le \frac{\sigma^2}{k t^2} \qquad \text{for each } t > 0 , $$
这就是本例中弱大数定律（@thm:weak-law）的证明。强大数定律（@thm:strong-law）说得更多：以概率$1$有$x_k \to \bar a$。因此，取步长$1/(k + 1)$时，SGD 在均值示例上对几乎每次运行都收敛，而不只是在均值意义下收敛。恒定步长在这种意义下不收敛：由@eq:sgd-mean-floor，平均误差趋于$F > 0$，迭代不断移动。

*小批量与抽样。* 小批量梯度@eq:sgd-minibatch是$b$个随机梯度的样本均值。有放回抽样时，这些梯度独立，@eq:sgd-minibatch-variance的方差$\sigma^2/b$仍是和的方差公式。无放回抽样时，它们相关，每对的协方差为负的$-\sigma^2/(n - 1)$。@eq:sgd-minibatch-without中的因子$(n - b)/(n - 1)$是抽样理论中有限总体的校正。用 P2 的话说，这些梯度是$\nabla f(x)$的方差不同的无偏估计量。

*几乎必然收敛。* 对一般凸函数$f$，@sec:sgd-rates的界在均值意义下成立。几乎必然形式需要鞅，P3 将讨论。令$E_k = \lVert x_k - x^* \rVert^2$。假设@eq:sgd-bounded的条件形式$\mathbb{E} [ \lVert g_k \rVert^2 \mid i_0, \dots, i_{k-1} ] \le G^2$成立。那么，把均值换成条件均值后，@eq:sgd-one-step的证明给出
$$ \mathbb{E} \big[ E_{k+1} \,\big|\, i_0, \dots, i_{k-1} \big] \le E_k - 2\alpha_k \big( f(x_k) - f^* \big) + \alpha_k^2 G^2 . $$
这样的序列称为几乎超鞅。H. Robbins 和 D. Siegmund（1971）的定理说：若$\sum \alpha_k^2 < \infty$，则以概率$1$，量$E_k$有极限，且$\sum_k \alpha_k (f(x_k) - f^*) < \infty$成立。取$\sum \alpha_k = \infty$时，这迫使$f(x_k) - f^*$的下极限为$0$。这就是@def:sgd-robbins-monro中的两 Robbins–Monro 条件；再进一步，可以证明以概率$1$，$x_k$收敛到极小值点。
