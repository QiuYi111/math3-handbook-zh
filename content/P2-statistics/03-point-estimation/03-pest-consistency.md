---
title: 相合性
---

从小样本算出的估计值可能远离真实值，无论这个估计量多好。但数据越多，应该越有帮助。如果兰兰不断添加观测值，估计值应当逐渐稳定在真实值附近，而且无论真实值是多少都是如此。@fig:pest-consistency展示了方差估计量$\hat\sigma_n^2$在方差为1的指数数据上的三条运行路径。随着$n$增大，这些路径在宽度与$\frac{1}{\sqrt n}$成正比的漏斗内逐渐向1收拢。

::: figure fig:pest-consistency {fig=p2-pest-consistency width=0.75}
$\hat\sigma_n^2$的三条路径，方差的计算除以$n$，其中$n = 2, \dots, 1000$，数据来自比率为1的独立指数观测值，因此$\sigma^2 = 1$。灰色曲线$1 \pm 2\sqrt{8/n}$从$n = 50$出发，表示大约两个标准误差，因为对这类分布有$\operatorname{Var} \hat\sigma_n^2 \approx \frac{8}{n}$。
:::

## 相合估计量

估计量现在是一个序列$T_n = t_n(X_1, \dots, X_n)$，对应每一个样本容量。我们在模型的每一类分布下，使用概率收敛性P1（@def:convergence-in-probability）。

::: definition def:pest-consistent (相合估计量)
一个关于$T_n$的$g(\theta)$的估计量序列是$g(\theta)$的**一致估计量**，或称一致的，当且仅当对每一个$\theta \in \Theta$和每一个$\varepsilon > 0$，
$$ \lim_{n \to \infty} P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) = 0 . $$
如果对每个$\theta$，$T_n \to g(\theta)$在$P_\theta$下几乎必然成立（@def:almost-sure-convergence），则它是**强相合的**。
:::

::: lean def:pest-consistent
:::

强相合蕴含相合（@prop:as-implies-probability）。在本书中，没有限定词时，“相合”指第一种。该条件必须对每个$\theta$成立，和无偏性一样，因为我们不知道哪个$\theta$是真的。相合是一个很弱的要求：它对给定$n$下误差的大小什么也没说。

## 从均方误差看相合性

第一种方法用切比雪夫的思想：均方误差小，误差就大不到哪里去。

::: proposition prop:pest-mse-consistent (均方误差与相合性)
如果对每个$\theta \in \Theta$，当$n \to \infty$时有$\operatorname{MSE}_{T_n}(\theta) \to 0$，那么$T_n$对$g(\theta)$是相合的。对每个$\theta$，这个条件成立当且仅当$T_n$的偏差和方差都趋于0。
:::

::: proof
固定$\theta$和$\varepsilon > 0$。对$(T_n - g(\theta))^2$应用马尔可夫不等式（@thm:markov-inequality），得到
$$ P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) \le P_\theta \big( (T_n - g(\theta))^2 \ge \varepsilon^2 \big) \le \frac{\operatorname{MSE}_{T_n}(\theta)}{\varepsilon^2} \to 0 . $$
由@thm:pest-bias-variance可知，均方误差是两个非负项$\operatorname{Var}_\theta T_n \ge 0$和$b_{T_n}(\theta)^2 \ge 0$之和，而两个非负项之和趋于0，当且仅当这两项都趋于0。
:::

::: lean prop:pest-mse-consistent
:::

::: example ex:pest-mse-consistent-cases
1. 如果$X_i$的方差为$\sigma^2 < \infty$，那么$\bar X_n$无偏，方差为$\frac{\sigma^2}{n} \to 0$，因此它是均值的相合估计量。这就是有限方差分布的弱大数定律（@thm:weak-law）。
2. 对于正态样本，$S_n^2$的均方误差为$\frac{2\sigma^4}{n-1}$，$\hat\sigma_n^2$的均方误差为$\frac{2n-1}{n^2}\sigma^4$（@prop:pest-s2-mse）。两者都趋于0，因此两个估计量都是相合的。
3. 在均匀模型中，$M_n$的偏差为$-\frac{\theta}{n+1}$，方差为$\frac{n\theta^2}{(n+1)^2(n+2)}$，因此它对$\theta$是相合的，尽管对每个$n$都是有偏的。
:::

第三种情况说明，有偏估计量也可以是相合的。偏差只需在极限中消失。这样的估计量称为渐近无偏的。

## 从大数定律看相合性

第二种方法不需要方差。由强大数定律（@thm:strong-law），如果$E_\theta |X_1|^k < \infty$，那么第$k$阶样本矩收敛：
$$ \hat m_k = \frac1n \sum_{i=1}^n X_i^k \to E_\theta X_1^k \quad \text{almost surely.} $$
所以每个样本矩都是对应分布矩的强相合估计量。大多数估计量是若干个样本矩的函数，下面的引理把相合性传递到这类函数上。

::: lemma lem:pest-continuous-map (连续映射保持相合性)
设$U_n$和$V_n$是随机变量，且$U_n \to a$、$V_n \to b$依概率成立，其中$a$和$b$是数。如果$h$是定义在$\mathbb{R}^2$上的函数，并在$(a, b)$处连续，那么$h(U_n, V_n) \to h(a, b)$依概率成立。同样结论对几乎必然收敛也成立，对任意有限个序列也成立。
:::

::: proof
设$\varepsilon > 0$。由连续性，存在$\delta > 0$，使得当$|u - a| < \delta$且$|v - b| < \delta$时，有$|h(u, v) - h(a, b)| \le \varepsilon$。因此事件$\{|h(U_n, V_n) - h(a, b)| > \varepsilon\}$包含在$\{|U_n - a| \ge \delta\} \cup \{|V_n - b| \ge \delta\}$中，且
$$ \mathbb{P} \big( |h(U_n, V_n) - h(a, b)| > \varepsilon \big) \le \mathbb{P}(|U_n - a| \ge \delta) + \mathbb{P}(|V_n - b| \ge \delta) \to 0 . $$
对于几乎必然收敛，固定一个结果$\omega$，满足$U_n(\omega) \to a$和$V_n(\omega) \to b$。则由连续性有$h(U_n(\omega), V_n(\omega)) \to h(a, b)$，而这样的结果的概率为1。更多的序列只需在并集中多写几项。
:::

::: lean lem:pest-continuous-map
:::

::: example ex:pest-variance-consistent
设$X_1, X_2, \dots$是来自任意有限方差$\sigma^2$的分布的样本。则$\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 = \hat m_2 - \hat m_1^2$。这里$\hat m_2 \to \sigma^2 + \mu^2$和$\hat m_1 \to \mu$几乎必然成立，$h(u, v) = u - v^2$连续，所以$\hat\sigma_n^2 \to \sigma^2$几乎必然成立。于是$S_n^2 = \frac{n}{n-1} \hat\sigma_n^2 \to \sigma^2$也成立，由于平方根连续，$S_n = \sqrt{S_n^2} \to \sigma$也成立。这个证明只需要$E X_1^2 < \infty$。对于比率为1的指数分布，四阶中心矩为9，而$\operatorname{Var} \hat\sigma_n^2$约为$\frac{9 - 1}{n} = \frac{8}{n}$，也就是@fig:pest-consistency中漏斗的宽度。
:::

## 一致性需要可识别性

假设$\theta \ne \theta'$具有相同的分布，$P_\theta = P_{\theta'}$，且$g(\theta) \ne g(\theta')$成立。那么，对$g$没有任何一致的估计量。事实上，令$\varepsilon = \frac13 |g(\theta) - g(\theta')|$。事件$A_n = \{|T_n - g(\theta)| \le \varepsilon\}$与$B_n = \{|T_n - g(\theta')| \le \varepsilon\}$互斥，且在$P_\theta$下与在$P_{\theta'}$下的概率相同。由一致性可得$P_\theta(A_n) \to 1$和$P_{\theta'}(B_n) = P_\theta(B_n) \to 1$，所以$P_\theta(A_n \cup B_n) \to 2$，这是不可能的。在汤姆的混合模型（@ex:pest-mixture-labels）中，没有估计量能在整个$(0, 1) \times \mathbb{R}^2$上一致地估计$\lambda$。

::: pitfall pit:pest-fisher-consistency (一致性的两种含义)
费舍尔于1922年首次提出该词，但其含义不同。他要求从整个总体计算出的统计量等于参数@fisher1922，p. 309。这是对应用于概率分布本身的规则所提出的条件，现称为费舍尔一致性。P2采用了本节中的定义。对于样本矩的函数，二者由@lem:pest-continuous-map一致。一般情况下二者为不同的条件，因此需检查文本具体指哪一种。
:::

::: check chk:pest-consistency
1. 第一个观测值$X_1$是均值$\mu$的一致估计量吗？为什么是或为什么不是？
2. 设$X_1, X_2, \dots$服从伯努利分布，参数为$p$。证明$\bar X_n (1 - \bar X_n)$是$p(1 - p)$的一致估计量。
3. 证明当方差有限时，$\frac{n}{n+3}\bar X_n + \frac{5}{n}$对$\mu$是一致的。
:::
