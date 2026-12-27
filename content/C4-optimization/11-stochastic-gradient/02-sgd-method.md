---
title: 随机梯度下降
---

梯度下降沿$-\nabla f(x_k)$迈步。随机方法沿随机抽取的一项的梯度迈步，每次计算量要少$n$倍，而且平均而言方向是对的。

## 方法

::: definition def:sgd-method (随机梯度下降)
设$f$是有限和@eq:sgd-finite-sum。**随机梯度下降**，简称SGD，从$x_0$出发，步长$\alpha_0, \alpha_1, \dots > 0$事先固定。在每一步$k = 0, 1, 2, \dots$，它从$\{1, \dots, n\}$中均匀地抽取索引$i_k$，且与前几步的索引相互独立，并令
$$ x_{k+1} = x_k - \alpha_k \nabla f_{i_k}(x_k) . $$ {#eq:sgd-step}
:::

::: lean def:sgd-method
:::

::: algorithm alg:sgd-basic (随机梯度下降) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
输入：各项$f_1, \dots, f_n$及计算$\nabla f_i$的规则，起点$x_0$，步长$\alpha_k$，步数$K$，以及随机索引的来源。
1. 设 $x = x_0$
2. 对于$k = 0, 1, \dots, K - 1$：
3. | 从 $\{1, \dots, n\}$ 中均匀抽取 $i$
4. | 集合 $x = x - \alpha_k \nabla f_i(x)$
5. 返回 $x$
:::

函数`SGD`在`examples/C4/stochastic/`中的循环体

```go file=examples/C4/stochastic/stochastic.go region=sgd
i := r.Intn(p.N()) // one term, chosen uniformly and independently of the past
p.GradI(i, x, g)   // the stochastic gradient g = ∇f_i(x_k)
a := step(k)
for j := range x {
    x[j] -= a * g[j]
}
```

迭代向量$x_k$是一个随机向量：它依赖于索引$i_0, \dots, i_{k-1}$，除此之外不再依赖其他因素。我们研究期望误差$\mathbb{E} \lVert x_k - x^* \rVert^2$和期望差距$\mathbb{E} f(x_k) - f^*$，即所有运行的平均值。

这些均值也都是有限和。前$k + 1$个索引组成序列$(i_0, \dots, i_k)$，共有$n^{k+1}$种可能取值，每种的概率都是$n^{-k-1}$，而$\mathbb{E}$就是对这些序列求平均。要计算含$x_k$和$i_k$的表达式的均值，可以先对最后一个索引$i_k$求和。当$i_0, \dots, i_{k-1}$固定时，点$x_k$也固定，于是由@prop:sgd-unbiased，$\nabla f_{i_k}(x_k)$对$i_k$的均值是$\nabla f(x_k)$。再对其余索引求平均，就得到
$$ \mathbb{E}\, \nabla f_{i_k}(x_k) = \mathbb{E}\, \nabla f(x_k) , \qquad \mathbb{E} \langle \nabla f_{i_k}(x_k), v_k \rangle = \mathbb{E} \langle \nabla f(x_k), v_k \rangle $$ {#eq:sgd-last-index}
对每个只依赖$i_0, \dots, i_{k-1}$的向量$v_k$都成立。用P1的语言说，这就是条件期望；本章末尾的链接部分会说明这一联系。

## 均值示例

在@sec:sgd-finite-sums的平均值示例中，一切都可以算出来。SGD的一步将$x_k$移向数字$a_{i_k}$：
$$ x_{k+1} = (1 - \alpha_k) x_k + \alpha_k a_{i_k} . $$

::: proposition prop:sgd-mean-example (对 n 个数的平均值使用随机梯度下降法) {lean="none: the claim is about expected values over random index sequences, which needs probability that is long to set up in Lean"}
在$x_0$中的均值例子上运行SGD，并令$e_0 = (x_0 - \bar a)^2$。

1. 取步长$\alpha_k = 1/(k + 1)$，则当$k \ge 1$时，迭代值$x_k$是迄今所抽数字的均值$\frac1k (a_{i_0} + \dots + a_{i_{k-1}})$，且$\mathbb{E} (x_k - \bar a)^2 = \sigma^2/k$。
2. 取常步长$0 < \alpha < 2$，对每个$k \ge 0$，
$$ \mathbb{E} (x_k - \bar a)^2 = (1 - \alpha)^{2k} e_0 + F \big( 1 - (1 - \alpha)^{2k} \big) , \qquad F = \frac{\alpha \sigma^2}{2 - \alpha} . $$ {#eq:sgd-mean-floor}
:::

::: proof
证明第1部分。第一步取$\alpha_0 = 1$，无论$x_0$是什么，都得到$x_1 = a_{i_0}$。如果$x_k$是$k$个数的均值，那么$x_{k+1} = \frac{k}{k+1} x_k + \frac{1}{k+1} a_{i_k}$是$k + 1$个数的均值。数$a_{i_0}, a_{i_1}, \dots$相互独立，每个的均值是$\bar a$，方差是$\sigma^2$。独立随机变量之和的方差等于它们方差之和（@thm:rvr-independent），而因子$1/k$使方差除以$k^2$（@prop:rvr-var-linear）。因此，$k$个这样的数的均值的方差是$k \sigma^2/k^2 = \sigma^2/k$。

证明第2部分。设$d_k = x_k - \bar a$和$z_k = a_{i_k} - \bar a$。则$d_{k+1} = (1 - \alpha) d_k + \alpha z_k$，并且
$$ d_{k+1}^2 = (1 - \alpha)^2 d_k^2 + 2 \alpha (1 - \alpha) d_k z_k + \alpha^2 z_k^2 . $$
先对最后一个索引$i_k$求均值。$z_k$的均值是$0$，平方均值是$\sigma^2$，且$d_k$与$i_k$无关。所以$\mathbb{E}\, d_k z_k = 0$和$\mathbb{E}\, d_{k+1}^2 = (1 - \alpha)^2 \mathbb{E}\, d_k^2 + \alpha^2 \sigma^2$。$F$是这个递推的不动点，因为$(1 - (1 - \alpha)^2) F = \alpha (2 - \alpha) F = \alpha^2 \sigma^2$。所以$\mathbb{E}\, d_{k+1}^2 - F = (1 - \alpha)^2 (\mathbb{E}\, d_k^2 - F)$，由归纳法得@eq:sgd-mean-floor。
:::

@fig:sgd-mean展示了在从$[-1, 1]$上的均匀分布中抽取的$1000$个样本上做的两次运行。取$\alpha_k = 1/(k + 1)$时，第一步跳到第一个抽到的数，之后跟着滑动平均走。取$\alpha = 0.1$时，运行在约$30$步后忘掉$x_0$，然后在$\bar a$附近随机移动，标准差接近$\sqrt{F} = 0.132$。

::: figure fig:sgd-mean {fig=c4-sgd-mean width=1}
对$1000$个数的均值运行SGD，取$\bar a = -0.0362$和$\sigma^2 = 0.329$，从$x_0 = 3$出发，两次运行使用相同的随机索引。取步长$\alpha_k = 1/(k + 1)$时，$x_k$是前$k$个所抽数字的均值，且$x_{100} = -0.0211$。取常步长$\alpha = 0.1$时，运行在$\bar a$附近移动，并不稳定下来。虚线标出$\bar a \pm \sqrt{F}$，其中噪声下限$F = 0.0173$由@eq:sgd-mean-floor给出。
:::

## 两个阶段

公式@eq:sgd-mean-floor有两部分。部分$(1 - \alpha)^{2k} e_0$是梯度下降法以步长$\alpha$进行时的行为：$f$具有$L = \mu = 1$，每一次精确步骤都将$x - \bar a$乘以$1 - \alpha$。部分$F$是噪声带来的代价。它是一个下限：误差趋向于$F$，而不是$0$。因此，采用恒定步长的运行过程分为两个阶段。在第一阶段，误差以梯度下降的线性速率下降；在第二阶段，它会稳定在$F$附近。

步长决定这两个阶段。下限$F = \alpha \sigma^2/(2 - \alpha)$约为$\alpha \sigma^2/2$，与$\alpha$成正比。第一阶段在$(1 - \alpha)^{2k} e_0 = F$时结束，约经过$\log(e_0/F)/(2\alpha)$步。@fig:sgd-two-phases展示了三种步长的情形。步长缩小为十分之一，下限也降为十分之一，但达到下限所需时间超过十倍，因为$\log(e_0/F)$也增大了（@exr:sgd-floor）。

::: figure fig:sgd-two-phases {fig=c4-sgd-two-phases width=1}
在@fig:sgd-mean的均值示例中从$e_0 = 9.22$出发的SGD，其均方误差$\mathbb{E}(x_k - \bar a)^2$随$k$的变化，均采用对数坐标。实线是常步长$\alpha = 0.1$、$0.01$和$0.001$时由公式@eq:sgd-mean-floor给出的值，圆点是$1000$次运行的均值。每条曲线先像梯度下降那样下降，然后停在其下限$F$（点线）处。虚线是取步长$1/(k + 1)$时的误差$\sigma^2/k$，它比常步长稍早达到各下限。
:::

步长$1/(k + 1)$比任何常步长都好。它的误差$\sigma^2/k$趋于$0$，在第$k$步时约为常步长$\alpha = 1/k$的下限$\alpha \sigma^2/2$的两倍。随$k$递减的步长会依次经过所有常步长的下限。

步长能以多快的速度减小？Robbins和Monro在1951年针对噪声中观测的函数求根问题回答了这个问题[@robbins1951]。

::: definition def:sgd-robbins-monro (Robbins-Monro条件)
步长$\alpha_k > 0$满足**Robbins-Monro条件**，如果
$$ \sum_{k=0}^\infty \alpha_k = \infty \quad \text{and} \quad \sum_{k=0}^\infty \alpha_k^2 < \infty . $$ {#eq:sgd-robbins-monro}
:::

::: lean def:sgd-robbins-monro
:::

第一个条件让迭代点能移动任意远，从而忘掉起点：在均值示例中，$\prod_k (1 - \alpha_k)^2 \to 0$。第二个条件使总噪声有限：在第$k$步，这些步长给误差加上$\alpha_k^2 \sigma^2$。Robbins和Monro证明，在满足@eq:sgd-robbins-monro且函数有界的条件下，他们的方法均方收敛。在均值示例中，这可从@prop:sgd-mean-example的证明中的递推式推出，而@exr:sgd-robbins-monro-paper就要求这一点。

::: check chk:sgd-method
以数字$0, 1, 5$、起始值$x_0 = 10$和索引$3, 1, 3$为例，这些索引绘制出数字$5, 0, 5$。用步骤$\alpha_k = 1/(k + 1)$和常数步长$\alpha = \frac12$计算$x_1, x_2, x_3$。哪一个运行更接近$\bar a = 2$？对$\alpha = \frac12$计算向下取整$F$。
:::
