---
title: 期望最大化算法（EM算法）
---

EM算法适用于任何含有潜变量的模型，因此我们给出一般表述。用$x$表示所有观测数据，用$z$表示所有潜变量，它们的取值属于有限集合$\mathcal{Z}$。模型给出联合密度$f(x, z; \theta)$，并假设$f(x, z; \theta) > 0$对所有$z$和所有$\theta$成立。对于混合模型，当所有权重$\pi_j$都为正时，该式成立，我们取这样的权重。数据的密度为
$$ f(x; \theta) = \sum_{z \in \mathcal{Z}} f(x, z; \theta) , $$
对数似然为 $\ell(\theta) = \log f(x; \theta)$。在数据给定的条件下，$z$的条件分布为 $f(z \mid x; \theta) = f(x, z; \theta) / f(x; \theta)$。

## 完全数据似然

::: definition def:gmm-complete-likelihood (完全数据似然)
**完全数据似然**是$f(x, z; \theta)$，即如果能观测到$z$就可以使用的似然，它的对数$\ell_c(\theta; z) = \log f(x, z; \theta)$称为完全数据对数似然。
:::

::: lean def:gmm-complete-likelihood
:::

对于来自高斯混合模型的样本$x_1, \dots, x_n$，$z = (z_1, \dots, z_n)$记录了标签，因此$\mathcal{Z}$有$k^n$个元素。各对$(x_i, z_i)$相互独立，所以
$$ \ell_c(\theta; z) = \sum_{i=1}^{n} \sum_{j=1}^{k} [z_i = j] \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) , $$ {#eq:gmm-complete}
其中$[z_i = j]$在$z_i = j$成立时为1，否则为0。它分解为关于权重的一个问题和关于每个成分的一个问题，前者就是@sec:gmm-opening中的第一个简单问题。给定$x$时，$z$的条件分布是各点对应的因子之积，每个因子为$P(z_i = j \mid x_i) = \gamma_{ij}$，来自@def:gmm-responsibility。

## 期望与最大化

我们看不到$z$，因此用给定数据时它的条件期望来代替$\ell_c$；该期望用当前猜测$\theta'$来计算。

::: definition def:gmm-em (期望最大化算法（EM算法）)
对于两个参数$\theta$和$\theta'$，设
$$ Q(\theta \mid \theta') = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta') \, \log f(x, z; \theta) . $$ {#eq:gmm-q}
**EM算法**从$\theta_0$开始，对$t = 0, 1, 2, \dots$重复两个步骤。E步计算函数$Q(\cdot \mid \theta_t)$。M步把$\theta_{t+1}$设为$Q(\theta \mid \theta_t)$在$\theta$上的最大值点。广义EM算法只要求$Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$。
:::

::: lean def:gmm-em
:::

对于高斯混合模型，$[z_i = j]$的条件期望为$\gamma_{ij}$，因此@eq:gmm-complete给出
$$ Q(\theta \mid \theta') = \sum_{i=1}^{n} \sum_{j=1}^{k} \gamma_{ij}(\theta') \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) . $$ {#eq:gmm-q-mixture}
因此，E步计算$nk$个责任值$\gamma_{ij}(\theta_t)$，M步拟合每个成分时，把点$i$计为$\gamma_{ij}$个。

## 每一步都不会降低似然

::: theorem thm:gmm-em-ascent (EM不会降低似然。)
设$\theta_{t+1}$满足$Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$。则
$$ \ell(\theta_{t+1}) - \ell(\theta_t) \ge Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \ge 0 . $$
第一个不等式中的等号成立需要 $f(\cdot \mid x; \theta_{t+1}) = f(\cdot \mid x; \theta_t)$。
:::

::: proof
对任意$\theta$和$z$，$\log f(x, z; \theta) = \ell(\theta) + \log f(z \mid x; \theta)$。两边乘以$f(z \mid x; \theta_t)$，再对$z$求和。权重之和为1，所以
$$ Q(\theta \mid \theta_t) = \ell(\theta) + H(\theta \mid \theta_t) , \qquad H(\theta \mid \theta_t) = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta_t) \log f(z \mid x; \theta) . $$
从$\theta = \theta_{t+1}$处的式子中减去$\theta = \theta_t$处的恒等式：
$$ \ell(\theta_{t+1}) - \ell(\theta_t) = \big( Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \big) + \big( H(\theta_t \mid \theta_t) - H(\theta_{t+1} \mid \theta_t) \big) . $$
最后一个括号是$\sum_z f(z \mid x; \theta_t) \log \frac{f(z \mid x; \theta_t)}{f(z \mid x; \theta_{t+1})}$，即@def:mle-kl的Kullback-Leibler散度$D\big( f(\cdot \mid x; \theta_t) \,\|\, f(\cdot \mid x; \theta_{t+1}) \big)$。吉布斯不等式（@thm:mle-gibbs）说明它不小于0，当且仅当两个条件分布相等时取等号。
:::

::: lean thm:gmm-em-ascent
:::

所以$\ell(\theta_t)$不会减少；当$\ell$有上界时，它会收敛，例如在@thm:gmm-unbounded的下界之下时。

## 证据下界

设$q$是定义在$\mathcal{Z}$上的任意质量函数，且对所有$z$满足$q(z) > 0$。

::: definition def:gmm-elbo (证据下界)
**证据下界**，或称**ELBO**，为 $q$ 和 $\theta$
$$ F(q, \theta) = \sum_{z \in \mathcal{Z}} q(z) \log \frac{f(x, z; \theta)}{q(z)} . $$ {#eq:gmm-elbo}
:::

::: lean def:gmm-elbo
:::

在贝叶斯统计中，$f(x; \theta)$是模型的证据。

::: proposition prop:gmm-elbo (ELBO 是一个下界)
对每一个$q$和$\theta$，$F(q, \theta) \le \ell(\theta)$，当且仅当$q = f(\cdot \mid x; \theta)$时取等。
:::

::: proof
对每一个 $z$, $f(x, z; \theta) = f(x; \theta) f(z \mid x; \theta)$, 所以
$$ \log \frac{f(x, z; \theta)}{q(z)} = \ell(\theta) - \log \frac{q(z)}{f(z \mid x; \theta)} . $$
两边乘以$q(z)$，再对$z$求和。$q(z)$之和为1，所以得到$\ell(\theta) - F(q, \theta) = D\big( q \,\|\, f(\cdot \mid x; \theta) \big)$，即@def:mle-kl。吉布斯不等式（@thm:mle-gibbs）说明它不小于0，当且仅当$q = f(\cdot \mid x; \theta)$时取等号，因为对所有$z$都有$q(z) > 0$。
:::

::: lean prop:gmm-elbo
:::

@exr:gmm-elbo-kl利用詹森不等式给出了不等式的第二种证明。

::: proposition prop:gmm-coordinate-ascent (EM 是对 ELBO 的坐标上升法。)
1. 对于固定的$\theta$，$F(q, \theta)$在$q$上的最大值为$\ell(\theta)$，在$q = f(\cdot \mid x; \theta)$处取得。
2. 对于$q_t = f(\cdot \mid x; \theta_t)$，$F(q_t, \theta) = Q(\theta \mid \theta_t) + c_t$，其中$c_t$与$\theta$无关。
3. 因此，E步在$\theta = \theta_t$的条件下把$F$关于$q$最大化；M步在$q = q_t$的条件下把$F$关于$\theta$最大化；并且$\ell(\theta_{t+1}) \ge F(q_t, \theta_{t+1}) \ge F(q_t, \theta_t) = \ell(\theta_t)$。
:::

::: proof
第一部分是@prop:gmm-elbo。对于第二部分，把@eq:gmm-elbo中的对数拆开：
$$ F(q_t, \theta) = \sum_z q_t(z) \log f(x, z; \theta) - \sum_z q_t(z) \log q_t(z) , $$
第一个和是$Q(\theta \mid \theta_t)$，由@eq:gmm-q可得。在第3部分中，第一个不等式是@prop:gmm-elbo；第二个不等式成立，因为$\theta_{t+1}$使$Q(\cdot \mid \theta_t)$最大化，从而由第2部分得$F(q_t, \cdot)$；等号来自第1部分。
:::

::: lean prop:gmm-coordinate-ascent
:::

这是在$F$（@fig:gmm-elbo）上的坐标上升法，包含两个部分$q$和$\theta$，这是Neal和Hinton[@neal1998]的观点。第三部分是对@thm:gmm-em-ascent的第二个证明。

::: figure fig:gmm-elbo {fig=c5-gmm-elbo width=0.85}
兰兰在$k = 2$处等待，从$\frac12$处开始，均值为84和50，两个方差均为192.30。实线是$\ell$关于第二个均值$\mu_2$的函数，其他参数固定。虚线是$F(q_0, \theta)$沿同一条线变化，初始时$q_0$承担权重。它位于$\ell$之下，并在$\mu_2 = 50$处与之相切，此时$\ell = -1268.08$成立。其最高点在$\mu_2 = 58.81$，此时$\ell = -1232.45$成立。
:::

::: check chk:gmm-em
1. 对于含有$n = 299$和$k = 2$的混合模型，$\mathcal{Z}$有多少个元素？E步要计算多少个责任值？
2. P2中的哪一个不等式证明了@thm:gmm-em-ascent？
3. 如果 $q$ 是 $z$ 在给定 $x$ 和 $\theta_t$ 时的条件分布，那么 $F(q, \theta_t)$ 是什么？
:::
