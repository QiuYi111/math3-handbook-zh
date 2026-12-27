---
title: 充分性
---

兰兰抛一枚硬币5次，记录下序列 0, 1, 0, 0, 1，其中1表示正面。结果的顺序能否告诉她关于$p$的任何信息？还是正面的次数就足够了？这个序列的概率是$p^2(1 - p)^3$。包含两个正面的$\binom52 = 10$个序列每个概率相同，@fig:pest-sufficiency列出了它们全部。因此，在已知有两个正面的条件下，10个序列各自的条件概率为
$$ \frac{p^2 (1 - p)^3}{10 \, p^2 (1 - p)^3} = \frac{1}{10} , $$
无论$p$是什么。一旦兰兰知道了次数，顺序就只是服从已知分布的纯随机现象，不能携带关于$p$的信息。

::: figure fig:pest-sufficiency {fig=p2-pest-sufficiency width=0.75}
十组五次伯努利试验且总和为2的序列。填满的正方形表示1。每组序列的概率为$p^2(1 - p)^3$，因此在给定总和的条件下，这十组序列对每一个$p$而言都是等可能的。
:::

## 充分统计量

::: definition def:pest-sufficient (充分统计量)
设$\{P_\theta : \theta \in \Theta\}$是数据$X$的模型。如果在给定$T$的条件下，$X$的条件分布对所有的$\theta$都相同，就称统计量$T = t(X)$是$\theta$的**充分统计量**。对于离散模型，这意味着
$$ P_\theta(X = x \mid T = s) \quad \text{does not depend on } \theta , $$
对所有$x$和所有$s$满足$P_\theta(T = s) > 0$。一般而言，这意味着对每个事件$B$，存在一个函数$q_B$，满足$P_\theta(X \in B \mid T) = q_B(T)$，对每一个$\theta$（@def:conditional-expectation）。
:::

::: lean def:pest-sufficient
:::

这是定义的一种理解方式。假设明赫只保留值$T = s$，并丢弃其他数据。因为$X$在给定$T = s$的条件分布不依赖于$\theta$，所以他可以利用计算机从该分布中生成一个新的数据集$X'$，而无需知道$\theta$。那么$X'$与$X$具有相同的联合分布，对每一个$\theta$而言。
$$ P_\theta(X' = x) = \sum_s P_\theta(T = s) \, P(X = x \mid T = s) = P_\theta(X = x) . $$
由$X$计算出的任何估计量，改用$X'$来计算，分布也相同。所以，关于$\theta$的推断没有损失任何有价值的信息。@sec:pest-rao-blackwell把这一性质变成改进估计量的方法。

完整数据$X$总是充分的，可取$T = X$。人们关心的是能精简数据的统计量，例如用一个总和代替$n$个值。如果$T$是充分的，且对另一个统计量$T'$有$T = \phi(T')$，那么$T'$也是充分的。特别地，充分统计量的一一对应函数仍是充分的：$\bar X_n$与$\sum_i X_i$一样好。

::: example ex:pest-poisson-sufficient
设$X_1, \dots, X_n$相互独立，都服从分布$\operatorname{Poisson}(\lambda)$，且$T = X_1 + \dots + X_n$。由@thm:jd-poisson-sum，$T$服从分布$\operatorname{Poisson}(n\lambda)$。对于$x_1 + \dots + x_n = s$，
$$ P_\lambda(X = x \mid T = s) = \frac{\prod_i e^{-\lambda} \lambda^{x_i} / x_i!}{e^{-n\lambda} (n\lambda)^s / s!} = \frac{s!}{x_1! \cdots x_n!} \Big( \frac1n \Big)^s . $$
这与$\lambda$无关，因此$T$是充分的。已知总数后，各个计数在$n$个观测值上的分布，就像把$s$个球随机放入$n$个盒子。
:::

## 因式分解定理

计算条件分布需要付出努力。下一个定理通过观察联合概率质量函数或联合密度函数，直接找出充分统计量。

::: theorem thm:pest-factorization (因式分解定理) {lean="none: this library has it only for a finite sample space, not for a countable one or for densities"}
设模型在可数样本空间上具有概率质量函数$f(x; \theta)$。统计量$T = t(X)$对$\theta$充分，当且仅当存在函数$g$和$h$，使得
$$ f(x; \theta) = g\big(t(x); \theta\big) \, h(x) \qquad \text{for all } x \text{ and all } \theta . $$
对于在$\mathbb{R}^n$上具有密度$f(x; \theta)$的模型，结论相同，条件是对几乎所有的$x$成立。
:::

::: proof
我们证明离散情形。假设$f$可以分解。固定$s$和$\theta$，满足$P_\theta(T = s) > 0$。对于满足$t(x) \ne s$的$x$，条件概率为0。对于满足$t(x) = s$的$x$，
$$ P_\theta(X = x \mid T = s) = \frac{f(x; \theta)}{\sum_{y : t(y) = s} f(y; \theta)} = \frac{g(s; \theta) h(x)}{g(s; \theta) \sum_{y : t(y) = s} h(y)} = \frac{h(x)}{\sum_{y : t(y) = s} h(y)} , $$
这与$\theta$无关。所以$T$是充分的。

反之，假设$T$充分，令$q(x) = P_\theta(X = x \mid T = t(x))$，对所有满足$P_\theta(T = t(x)) > 0$的$\theta$都相同。取$g(s; \theta) = P_\theta(T = s)$和$h(x) = q(x)$，其中当$P_\theta(T = t(x)) = 0$时，对所有$\theta$都有$h(x) = 0$。若$P_\theta(T = t(x)) > 0$，则
$$ f(x; \theta) = P_\theta(X = x, \ T = t(x)) = P_\theta(T = t(x)) \, q(x) = g(t(x); \theta) \, h(x) . $$
如果$P_\theta(T = t(x)) = 0$，则$f(x; \theta) = 0$和$g(t(x); \theta) = 0$，因此两边都为0。
:::

对于密度情形，证明需要用到以概率为0的事件为条件的条件分布，这里不予给出。利用因式分解，可以直接从联合密度的公式中读出充分统计量。

::: example ex:pest-factorization-cases
将样本的联合质量或密度函数写成乘积形式，并收集包含$\theta$的因子。

1. 伯努利分布：$\prod_i p^{x_i} (1 - p)^{1 - x_i} = p^s (1 - p)^{n - s}$，其中$s = \sum_i x_i$。所以$T = \sum_i X_i$是充分的，可取$h = 1$。
2. 正态分布，两个参数未知：
$$ \prod_i \frac{1}{\sqrt{2\pi}\sigma} e^{-(x_i - \mu)^2/(2\sigma^2)} = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\sum_i x_i^2 - 2\mu \sum_i x_i + n\mu^2}{2\sigma^2} \Big) . $$
这仅通过$(\sum_i x_i, \sum_i x_i^2)$依赖于数据，因此是充分的。数对$(\bar X_n, S_n^2)$是它的单射函数，因此也充分。
3. 在$(0, \theta)$上的均匀分布：$\prod_i \theta^{-1} 1\{0 < x_i < \theta\} = \theta^{-n} \, 1\{\max_i x_i < \theta\} \cdot 1\{\min_i x_i > 0\}$。前两个因子只通过最大值依赖$x$，因此$M_n$是充分的。事件$\{\max_i x_i < \theta\}$的指示变量表示：$\theta$必须大于每个观测值。
4. 指数分布：$\prod_i \lambda e^{-\lambda x_i} = \lambda^n e^{-\lambda \sum_i x_i}$，其中$x_i > 0$，所以$\sum_i X_i$是充分的。
:::

第三种情形解释了@prop:pest-uniform-max的结果。估计量$2\bar X_n$用了总和，而总和在均匀模型中不是充分统计量，因此误差更大。由最大值得到的估计量则用到了充分统计量。

::: check chk:pest-sufficiency
1. 设$X_1, X_2$为参数为$p$的伯努利随机变量。证明$X_1$单独并不充分：找出$P_p(X = (1, 0) \mid X_1 = 1)$。
2. 利用因式分解定理，求几何分布模型$P_p(X = k) = (1 - p)^{k-1}p$的一个充分统计量。
3. 对于均值$\mu$已知的正态样本，求$\sigma^2$的一个一维充分统计量。
:::
