---
title: 统计模型
---

明想知道一个小湖里有多少条鱼。他没法直接数清，但可以捕一些鱼。他捕了$M = 50$条鱼，给每条鱼贴上标签，然后放回湖里。一周后，他又捕了$n = 40$条鱼，其中$k = 8$条带有标签。带标签的鱼占湖里鱼的比例是$\frac{50}{N}$，其中$N$是鱼的未知总数。第二次捕捞中，带标签的鱼所占的比例是$\frac{8}{40}$。如果这两个比例相等，那么$N = \frac{40 \cdot 50}{8} = 250$。

这个推理背后藏着一个模型。它假设第二次捕捞是湖里的一个随机样本，因此每一组40条鱼被抽到的机会相同。那么，捕捞到的带标签鱼的数量$K$服从超几何分布（@def:hypergeometric）：
$$ P_N(K = k) = \frac{\binom{M}{k} \binom{N - M}{n - k}}{\binom{N}{n}} , \qquad E_N K = \frac{nM}{N} $$
由@prop:dl-hypergeometric-mean-variance可知。这个分布依赖未知的$N$，而数据能告诉我们一些关于$N$的信息，因为$N$的不同取值会让$k = 8$更可能或更不可能。猜测值$\hat N = \frac{nM}{k}$是方程$E_N K = k$的解。@fig:pest-capture展示了问题的两个方面：一个$N$取值下的$K$分布，以及每个$N$对应的观测到$k = 8$的概率。

::: figure fig:pest-capture {fig=p2-pest-capture width=1}
模型中有$M = 50$条带标签的鱼，第二次捕捞$n = 40$条鱼。（a）当$N = 250$时，捕捞到的带标签鱼数量$K$的超几何分布，其均值为8。（b）观测到的计数$P_N(K = 8)$的概率，作为$N$的函数。它在$N = 249$和$N = 250$处最大，两处相等；当$N$较大时，它缓慢下降。
:::

## 模型与参数

鱼的问题具有本书所有问题的共同形式。数据是随机对象的一个取值。我们不知道这个对象的分布，但假设它属于一个已知的分布族。

::: definition def:pest-model (统计模型)
设$X$是取值于集合$\mathcal{X}$（样本空间）的随机对象。$X$的一个**统计模型**是$\mathcal{X}$上的一族分布$\{P_\theta : \theta \in \Theta\}$。指标$\theta$称为参数，集合$\Theta$称为参数空间。若对某个$k$，$\Theta$是$\mathbb{R}^k$的子集，则称该模型为参数模型。我们假设$X$服从分布$P_\theta$，其中$\theta$取真实值，但真实值未知。
:::

::: lean def:pest-model
:::

当$X$服从分布$P_\theta$时，我们用$P_\theta(X \in B)$表示概率，用$E_\theta$和$\operatorname{Var}_\theta$表示均值和方差。下标提醒我们，这些数都是$\theta$的函数。

::: example ex:pest-models-list
这些模型在本章中多次出现。

1. 正态模型。$X = (X_1, \dots, X_n)$，其中$X_i$相互独立，服从分布$\mathcal{N}(\mu, \sigma^2)$（@def:normal-law）。参数为$\theta = (\mu, \sigma^2)$，且$\Theta = \mathbb{R} \times (0, \infty)$。
2. 伯努利模型。$X_i$相互独立，服从分布$\operatorname{Bernoulli}(p)$（@def:bernoulli），且$\Theta = [0, 1]$。安娜的硬币就是这个模型，其中$n = 10$。
3. 泊松模型和指数模型。$X_i$相互独立，服从分布$\operatorname{Poisson}(\lambda)$（@def:poisson），或服从速率为$\lambda$的指数分布（@def:exponential-law）。两种情况下都有$\Theta = (0, \infty)$。
4. 均匀模型。$X_i$相互独立，且在$(0, \theta)$（@def:uniform-law）上服从均匀分布，$\Theta = (0, \infty)$。
5. 编号模型。工厂给其机器编号$1, 2, \dots, N$。我们随机不放回地观察到$n$个编号。参数是$N$，且$\Theta = \{n, n + 1, \dots\}$。
6. 捕获模型。数据是计数$K$，其分布如上所述的超几何分布。$M$和$n$已知，参数为$N \ge \max(M, n)$。
:::

在前四个模型中，数据是独立同分布样本（@def:desc-iid-sample）：即具有共同分布的独立随机变量$X_1, \dots, X_n$。本章大部分内容都针对这类样本。当单个观测值的共同分布具有密度函数或概率质量函数$f(x; \theta)$时，样本$X = (X_1, \dots, X_n)$的联合密度函数或联合概率质量函数为
$$ f(x_1, \dots, x_n; \theta) = \prod_{i=1}^n f(x_i; \theta) , $$
因为观测值是相互独立的。在编号与捕获模型中，观测值并不相互独立，因为每条鱼或每台机器只能出现一次。

我们常常希望得到一个依赖于$\theta$的数，而不是$\theta$本身。在正态模型中，我们可能希望得到标准差$\sigma$，或概率$P_\theta(X_1 > 0) = \Phi(\mu/\sigma)$。一般情况下，我们希望得到$g(\theta)$，其中$g$是已知函数。

## 可识别模型

一个模型可能有两个参数值对应同一个分布。这时，再多的数据也无法区分它们。

::: definition def:pest-identifiable (可识别模型)
模型$\{P_\theta : \theta \in \Theta\}$是**可识别的**，如果映射$\theta \mapsto P_\theta$是一对一的：若$\theta \ne \theta'$，则$P_\theta \ne P_{\theta'}$，因此存在某个事件$B$，使得$P_\theta(X \in B) \ne P_{\theta'}(X \in B)$。
:::

::: lean def:pest-identifiable
:::

@ex:pest-models-list中的六个模型都是可识别的。对于正态模型，分布$\mathcal{N}(\mu, \sigma^2)$的均值为$\mu$，方差为$\sigma^2$，因此两个不同的参数对给出两个矩不同的分布。对于捕获模型，$K$的均值$\frac{nM}{N}$随$N$变化。

::: example ex:pest-mixture-labels
汤姆测量两种鱼的长度。比例为$\lambda$的鱼属于第一种，长度为$\mathcal{N}(\mu, 1)$，其余的鱼长度为$\mathcal{N}(\nu, 1)$。一个长度的密度为
$$ f(x; \lambda, \mu, \nu) = \lambda \varphi(x - \mu) + (1 - \lambda) \varphi(x - \nu) , $$
其中$\varphi$是标准正态密度。参数$(\lambda, \mu, \nu)$和参数$(1 - \lambda, \nu, \mu)$给出相同的密度：我们只是交换了两种鱼的名称。因此，参数空间为$\Theta = (0, 1) \times \mathbb{R}^2$的模型是不可识别的。我们可以用更小的参数空间来修正它，例如加上条件$\mu < \nu$。在该条件下，模型是可识别的，但证明需要不止均值和方差。@sec:pest-moments中有一个该模型的早期拟合。
:::

若$P_\theta = P_{\theta'}$，则在$\theta$和$\theta'$下，每个统计量都具有相同的分布，因此没有任何估计量能区分它们（@sec:pest-consistency）。

## 再看捕获模型

我们回到鱼的问题。对于哪一个$N$，观察到的计数$k$最可能？比较$N$和$N - 1$处的概率。二项式系数给出
$$ \frac{P_N(K = k)}{P_{N-1}(K = k)} = \frac{\binom{N-M}{n-k}}{\binom{N-1-M}{n-k}} \cdot \frac{\binom{N-1}{n}}{\binom{N}{n}} = \frac{(N - M)(N - n)}{N (N - M - n + k)} . $$
各项$N^2$、$-NM$和$-Nn$抵消后，比值至少为1，当且仅当$N \le \frac{nM}{k}$。因此，概率在$\frac{nM}{k}$的整数部分处最大。利用明的数值$\frac{nM}{k} = 250$和@fig:pest-capture，（b）图显示249和250两处打平。


两个不同的思路——“使均值匹配”和“使数据最可能”——在这里得出了相同的答案。第四章将一般性地探讨第二个思路。本章提出一个不同的问题：一旦我们有了这样的规则，例如$\hat N = \frac{nM}{K}$，它有多好？

::: pitfall pit:pest-model-assumption (模型可能出错)
关于估计量的每一个结论都只在模型成立时成立。在捕鱼问题中，标记过的鱼可能学会避开渔网，鱼可能在两次捕捞之间死亡或出生，或者第二次捕捞可能只来自一个海湾。这时$K$不再服从超几何分布，即使捕捞量很大，$\frac{nM}{K}$也可能离$N$很远。本章中的任何公式都无法发现这些错误。要结合对问题的了解和（可能的）数据来检验模型。
:::

::: check chk:pest-models
1. 写出20次抛硬币中正面次数的统计模型。$\mathcal{X}$、$\theta$和$\Theta$是什么？
2. 模型$\{\mathcal{N}(\theta^2, 1) : \theta \in \mathbb{R}\}$是否可识别？模型$\theta \in [0, \infty)$呢？
3. 在$M = 30$、$n = 20$和$k = 7$的捕获模型中，求使$k$最可能的$N$的值。
:::
