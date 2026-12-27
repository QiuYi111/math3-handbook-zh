---
title: 为什么自助法有效
---

自助法将$F$替换为$F_n$，在统计量的抽样分布中。当抽样分布以适当意义连续依赖于$F$时，这种替换是安全的，因为$F_n$接近$F$。本节证明了均值的自助法是一致的：其抽样分布随着$n$的增长趋近于真实抽样分布。然后它展示了一个对于任意$n$自助法都失效的统计量。

## 平均数

设$H_n(x) = P\big( \sqrt n (\bar X_n - \mu) \le x \big)$为均值缩放误差的分布函数。其自助估计为
$$ \hat H_n(x) = P^*\big( \sqrt n (\bar X_n^* - \bar X_n) \le x \big) , $$
一个随机函数，因为它依赖于数据 $X_1, \dots, X_n$。我们证明两个函数之间的最大距离趋于 0。

::: theorem thm:boot-mean-consistent (均值的自助法是一致的) {lean="none: Mathlib has no theorem of Berry and Esseen"}
设$X_1, X_2, \dots$是独立同分布的随机变量，具有均值$\mu$、方差$\sigma^2 > 0$和$\rho = E|X_1 - \mu|^3 < \infty$。则几乎必然地，
$$ \sup_{x \in \mathbb{R}} \big| \hat H_n(x) - H_n(x) \big| \to 0 . $$
:::

证明将两个函数都与正态分布函数进行比较。它两次使用P1中的 Berry-Esseen 界：一次针对真实分布，一次针对给定数据下的分布$F_n$。我们需要一个关于尺度不同的正态分布的性质。

::: lemma lem:boot-normal-scale (具有相近尺度的正态分布规律)
对于$c > 0$，$\sup_u |\Phi(cu) - \Phi(u)| \le \dfrac{|c - 1|}{\min(1, c) \sqrt{2\pi e}}$。
:::

::: proof
固定$u \ne 0$。由中值定理，存在某个位于$u$和$cu$之间的$\xi$，使得$\Phi(cu) - \Phi(u) = (c - 1) u \, \varphi(\xi)$。由$k = \min(1, c)$得$|\xi| \ge k|u|$，因此$\varphi(\xi) \le \varphi(ku)$。函数$y \mapsto |y| \varphi(y)$在$y = \pm 1$处取得最大值$\varphi(1) = \frac{1}{\sqrt{2\pi e}}$。所以$|u| \varphi(ku) = \frac1k |ku| \varphi(ku) \le \frac{1}{k\sqrt{2\pi e}}$。
:::

::: lean lem:boot-normal-scale
:::

::: proof (定理的证明)
修正数据。在$P^*$下，$X_j^*$独立同分布于$F_n$，均值为$\bar X_n$，方差为$\hat\sigma_n^2$，三阶绝对中心矩为$\hat\rho_n = \frac1n \sum_i |X_i - \bar X_n|^3$。当$\hat\sigma_n > 0$时，该分布的伯利-埃森界（@prop:berry-esseen）给出
$$ \sup_y \Big| P^*\Big( \frac{\sqrt n (\bar X_n^* - \bar X_n)}{\hat\sigma_n} \le y \Big) - \Phi(y) \Big| \le \frac{C \hat\rho_n}{\hat\sigma_n^3 \sqrt n} . $$
放入$y = \frac{x}{\hat\sigma_n}$。当$x$遍历$\mathbb{R}$时，$y$也随之变化，如此$\sup_x |\hat H_n(x) - \Phi(\frac{x}{\hat\sigma_n})| \le \frac{C\hat\rho_n}{\hat\sigma_n^3 \sqrt n}$。同样地，真实规律的界限给出$\sup_x |H_n(x) - \Phi(\frac{x}{\sigma})| \le \frac{C\rho}{\sigma^3 \sqrt n}$。

现在让数据变化。由强大数定律（@thm:strong-law），$\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 \to \sigma^2$几乎必然成立。对于$\hat\rho_n$，我们在$\mathbb{R}^n$上使用范数$\|a\| = \big( \frac1n \sum_i |a_i|^3 \big)^{1/3}$的三角不等式，即闵可夫斯基不等式。取$a_i = X_i - \mu$以及各分量均为$\bar X_n - \mu$的常向量，可得
$$ \hat\rho_n^{1/3} \le \Big( \frac1n \sum_{i=1}^n |X_i - \mu|^3 \Big)^{1/3} + |\bar X_n - \mu| \to \rho^{1/3} + 0 $$
几乎必然，这再次由强大数定律得到。因此$\hat\rho_n$保持有界，$\hat\sigma_n$保持远离0，且$\frac{C\hat\rho_n}{\hat\sigma_n^3\sqrt n} \to 0$几乎必然成立。

最后将$u = \frac{x}{\sigma}$和$c = \frac{\sigma}{\hat\sigma_n}$代入@lem:boot-normal-scale。由于$c \to 1$几乎必然成立，故$\sup_x |\Phi(\frac{x}{\hat\sigma_n}) - \Phi(\frac{x}{\sigma})| \to 0$成立。由三角不等式，$\sup_x |\hat H_n(x) - H_n(x)|$至多是三个距离之和，且每个距离都几乎必然趋于0。
:::

证明给出的距离量级为$\frac{1}{\sqrt n}$，与正态近似的误差同阶。更细的分析表明，对偏态分布，学生化均值的自助法比正态近似效果更好，这与@fig:boot-coverage中bootstrap-t区间的覆盖率结果一致。我们不证明这一点。@fig:boot-consistency比较了指数分布样本下的这两个函数。

::: figure fig:boot-consistency {fig=p2-boot-consistency width=0.82}
均值为1的指数分布下$\sqrt n(\bar X_n - 1)$的真实分布函数（黑色），以及由一个样本得到的自助分布函数，其中$B = 4000$（蓝色），对应$n = 10$、50 和 250。最大垂直距离约为 0.065、0.038 和 0.010。
:::

## 最大值

设$X_1, \dots, X_n$在$(0, \theta)$上服从均匀分布。最大值$X_{(n)}$估计$\theta$，其误差$\theta - X_{(n)}$的量级为$\frac1n$（第3章）。误差的自助法副本是$X_{(n)} - X_{(n)}^*$，其中$X_{(n)}^*$是一个重采样中的最大值。

::: theorem thm:boot-max-fails (最大值的自助法失效) {lean="none: this library has only the chance that the resample keeps the maximum, not the comparison with the true law"}
设$X_1, \dots, X_n$独立同分布，服从$(0, \theta)$上的均匀分布。对每个取值互异的样本，
$$ P^*\big( X_{(n)}^* = X_{(n)} \big) = 1 - \Big( 1 - \frac1n \Big)^n \ge 1 - e^{-1} , $$
这个概率趋于$1 - e^{-1} \approx 0.632$。$n(\theta - X_{(n)})$的真实分布没有原子：对$0 \le t \le n\theta$，
$$ P\big( n(\theta - X_{(n)}) \le t \big) = 1 - \Big( 1 - \frac{t}{n\theta} \Big)^n \to 1 - e^{-t/\theta} . $$
因此对每个$n$，$n(X_{(n)} - X_{(n)}^*)$的自助分布函数与$n(\theta - X_{(n)})$的真实分布函数在点0处至少相差$1 - e^{-1}$。
:::

::: proof
重采样恰好遗漏最大数据值，当且仅当$n$个独立指标$J_j$没有一个指向它。每个指标遗漏它的概率为$1 - \frac1n$，因此$P^*(X_{(n)}^* < X_{(n)}) = (1 - \frac1n)^n$。由于$\ln(1 - u) \le -u$，我们得到$(1 - \frac1n)^n \le e^{-1}$，而由@lem:clt-exp-limit取$c_n = -1$可得极限$e^{-1}$。

对于真实分布，$n(\theta - X_{(n)}) > t$当且仅当所有$X_i < \theta - \frac tn$成立。其概率为$(1 - \frac{t}{n\theta})^n$，由@lem:clt-exp-limit取$c_n = -\frac t\theta$可得极限。在$t = 0$处，真实分布函数为0，而自助分布函数为$P^*(X_{(n)}^* = X_{(n)}) \ge 1 - e^{-1}$。
:::

@fig:boot-max展示了一个样本在0处的跳跃。

::: figure fig:boot-max {fig=p2-boot-max width=0.68}
对于一个均匀分布样本，取$n = 50$和$\theta = 1$：$n(X_{(n)} - X_{(n)}^*)$的自助分布函数（在0处有0.636的跳跃的阶梯函数）和$n(1 - X_{(n)})$的真实分布函数$1 - (1 - \frac tn)^n$。
:::

失效的原因很简单。泛函$T(F)$是$F$的支撑集右端点，它并不连续地依赖于$F$：很靠右的一小部分质量就能使它大幅改变。自助分布固定在最大数据值上。有两种补救方法。第6节改为从拟合的均匀分布中重采样，而不是从$F_n$中重采样。另一种补救方法是抽取大小$m$远小于$n$的重采样，我们不做讨论。其他依赖少数极端值的统计量也会出现同样的失效。

::: check chk:boot-consistency
1. 对于$n = 20$，一个重采样包含最大数据值的概率是多少？
2. 在证明@thm:boot-mean-consistent时，为什么$\hat\rho_n$不等于$\frac1n \sum_i |X_i - \mu|^3$？
3. @thm:boot-max-fails是否依赖于分布为均匀分布？它的第一部分需要什么？
:::
