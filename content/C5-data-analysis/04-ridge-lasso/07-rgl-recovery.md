---
title: lasso 何时能找到真相
---

假设数据来自一个线性模型，其系数向量只有少数非零项。lasso 离它有多近？什么时候能找对非零项？本节证明拟合误差的一个上界，陈述两个更精细的结果，并在模拟数据上检验它们。

设$y = X\beta^* + \varepsilon$，其中$\beta^* \in \mathbb{R}^p$未知，$\varepsilon$是噪声。设$S$为$\beta^*$的支撑集，即其非零元素的位置集合，$k$是其大小。数$p$可能大于$n$。

## 慢速率

::: theorem thm:rgl-slow-rate (慢速率)
设$\hat\beta_\lambda$使@eq:rgl-lasso最小，并设$\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$。则
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le 3 \lambda \lVert \beta^* \rVert_1 . $$ {#eq:rgl-slow-rate}
:::

::: proof
设 $\Delta = \hat\beta_\lambda - \beta^*$。则 $y - X\hat\beta_\lambda = \varepsilon - X\Delta$。由于 $\hat\beta_\lambda$使 $F$最小，故有 $F(\hat\beta_\lambda) \le F(\beta^*)$：
$$ \frac{1}{2n} \lVert \varepsilon - X\Delta \rVert^2 + \lambda \lVert \hat\beta_\lambda \rVert_1 \le \frac{1}{2n} \lVert \varepsilon \rVert^2 + \lambda \lVert \beta^* \rVert_1 . $$
展开左边的平方并消去 $\lVert \varepsilon \rVert^2 / (2n)$。这得到基本不等式
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{1}{n} \varepsilon^{\mathsf T} X \Delta + \lambda \big( \lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \big) . $$ {#eq:rgl-basic}
由 Hölder 不等式及对$\lambda$的假设，
$$ \frac{1}{n} \lvert \varepsilon^{\mathsf T} X \Delta \rvert \le \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \lVert \Delta \rVert_1 \le \frac{\lambda}{2} \big( \lVert \hat\beta_\lambda \rVert_1 + \lVert \beta^* \rVert_1 \big) . $$
将此式代入@eq:rgl-basic。右边变为$\frac{3\lambda}{2} \lVert \beta^* \rVert_1 - \frac{\lambda}{2} \lVert \hat\beta_\lambda \rVert_1 \le \frac{3\lambda}{2} \lVert \beta^* \rVert_1$。乘以2。
:::

::: lean thm:rgl-slow-rate
:::

该定理对$X$没有要求。$\lambda$要多大才行？固定$X$，使每个$j$都满足$\lVert x_j \rVert^2 \le n$，并设$\varepsilon \sim N(0, \sigma^2 I)$。那么$x_j^{\mathsf T} \varepsilon / n$服从正态分布，均值为 0，方差至多为$\sigma^2/n$。用正态分布的矩母函数（@prop:mgf-normal）和 Chernoff 界（@thm:chernoff-bound）可得$P(\lvert x_j^{\mathsf T} \varepsilon / n \rvert \ge s) \le 2 e^{-ns^2/(2\sigma^2)}$。再对$p$列取并集界，得
$$ P\Big( \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \ge s \Big) \le 2p \, e^{-ns^2/(2\sigma^2)} . $$
取$s = \sigma \sqrt{2 \ln(2p/\delta)/n}$时，右边是$\delta$。因此$\lambda = 2s$以至少$1 - \delta$的概率满足@thm:rgl-slow-rate的条件。于是拟合误差至多为$3\lambda \lVert \beta^* \rVert_1$，量级为$\sigma \lVert \beta^* \rVert_1 \sqrt{\ln p / n}$。当$\lVert \beta^* \rVert_1 \sqrt{\ln p / n}$趋于 0 时它趋于 0，即使$p$比$n$大得多。

## 快速率

慢速率随$\lVert \beta^* \rVert_1$增长，按$n^{-1/2}$衰减。对$X$加一个条件，可以得到更快的速率。

::: definition def:rgl-restricted-eigenvalue (限制特征值条件)
设$S \subseteq \{1, \dots, p\}$和$\kappa > 0$。矩阵$X$在$S$上满足常数为$\kappa$的**受限特征值条件**，当
$$ \frac{1}{n} \lVert X\Delta \rVert^2 \ge \kappa \lVert \Delta \rVert^2 \quad \text{for all } \Delta \text{ with } \sum_{j \notin S} \lvert \Delta_j \rvert \le 3 \sum_{j \in S} \lvert \Delta_j \rvert . $$
:::

::: lean def:rgl-restricted-eigenvalue
:::

若$X^{\mathsf T} X / n$是正定的，其最小特征值就是这样的$\kappa$。当$p > n$时，$X$有零空间，且该条件只要求零空间避开围绕$S$坐标的一个锥体。

::: proposition prop:rgl-fast-rate (快速率)
设$X$在$\beta^*$的支撑集$S$上满足受限特征值条件，其规模为$k$，常数为$\kappa$。若$\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$，则
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le \frac{9 k \lambda^2}{\kappa} , \qquad \lVert \hat\beta_\lambda - \beta^* \rVert \le \frac{3 \sqrt{k} \, \lambda}{\kappa} . $$
:::

::: lean prop:rgl-fast-rate
:::

P. Bickel、Y. Ritov 和 A. Tsybakov 证明了这种形式的界@bickel2009。取$\lambda$的量级为$\sigma \sqrt{\ln p / n}$，则拟合误差的量级为$\sigma^2 k \ln p / n$。除一个因子$\ln p$外，这就是在已知$S$时，对$S$的$k$列做最小二乘法的误差。@exr:rgl-fast-rate由@eq:rgl-basic证明该命题。

## 找回支撑集

误差小并不等于找对了非零项。要做到这一点，$S$之外的列必须不能被$S$中的列很好地解释。

::: definition def:rgl-irrepresentable (不可表示条件)
设$X_S$的各列线性无关，且设$\gamma \in (0, 1]$。矩阵$X$在$S$上满足常数为$\gamma$的**不可表示条件**，当
$$ \max_{j \notin S} \big\lVert (X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j \big\rVert_1 \le 1 - \gamma . $$
:::

::: lean def:rgl-irrepresentable
:::

向量$(X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j$包含列$j$在列$S$上的最小二乘系数。条件要求每个向量的1范数均小于1。

::: theorem thm:rgl-support (支撑恢复) {lean="none: Mathlib has sub-Gaussian tails, but not the lasso, its optimality conditions or the primal-dual witness argument of the proof"}
设 $y = X\beta^* + \varepsilon$，对每个 $j$，有 $\varepsilon \sim N(0, \sigma^2 I)$ 和 $\lVert x_j \rVert^2 \le n$。设 $X_S^{\mathsf T} X_S / n$ 的最小特征值至少为 $c > 0$，且 $X$ 在 $S$ 上满足可表示条件，常数为 $\gamma$。设 $\lambda \ge (8\sigma/\gamma) \sqrt{\ln p / n}$。存在常数 $c_1, c_2 > 0$，使得以概率至少为 $1 - c_1 e^{-c_2 n \lambda^2}$，套索回归具有唯一最小化解，其支持集包含于 $S$，且
$$ \max_{j \in S} \lvert \hat\beta_{\lambda, j} - \beta^*_j \rvert \le \lambda \Big( \frac{4\sigma}{\sqrt{c}} + \big\lVert (X_S^{\mathsf T} X_S / n)^{-1} \big\rVert_\infty \Big) . $$
如果每一个$\lvert \beta^*_j \rvert$带有$j \in S$的情况都大于这个界限，那么$\hat\beta_\lambda$的支撑集是$S$，符号为$\beta^*$。
:::

Zhao 和 Yu 证明了不可表示条件几乎是lasso能够找到支持所必需的 [@zhao2006]。Wainwright 给出了上述形式，并证明，对于一个具有独立标准正态元素的矩阵 $X$，当 $n$ 超过约 $2k \ln(p - k)$ 时，lasso 能够找到支持，而当其小于该值时则无法找到支持 [@wainwright2009]。这里，矩阵的 $\lVert \cdot \rVert_\infty$ 是其最大行绝对值和。

## 一个模拟

@fig:rgl-recovery在模拟数据上检验这些结果，而不是在葡萄酒数据上。对$k = 5$和$k = 10$，在第$k$个坐标上取$p = 200$、$\sigma = 0.5$、$\beta^* = (1, -1, 1, -1, \dots)$，其余坐标取0；对$n = 20, 40, \dots, 300$中的每个取值，我们做100次试验。第$t$次试验（$t = 0, \dots, 99$，共$n$行）使用`examples/C5/cluster`的生成器SplitMix64，种子为$1000n + t$。它逐行抽取$X$，各元素是独立标准正态随机变量，然后再加上噪声。每个正态数由@ex:sim-polar-method的极坐标法生成，每对中只保留第一个数。lasso使用$\lambda = 2\sigma\sqrt{2 \ln p / n}$，坐标下降从0开始，直到容差$10^{-10}$。如果非零系数正好是前$k$个，则该次试验成功。

::: figure fig:rgl-recovery {fig=c5-rgl-recovery width=0.85}
模拟数据包含$p = 200$列：在100次试验中，lasso恰好找到真实支持集的比例，以行数$n$为横坐标，对应$k = 5$（实线）和$k = 10$（虚线）的真实系数。坐标轴上的刻度标记为$2k \ln(p - k)$、53和105。
:::

对于$k = 5$，在$n = 20$处值为0，在$n = 60$处为0.48，在$n = 100$处为0.94，从$n = 160$起值为1。对于$k = 10$，在$n = 60$之前均为0，在$n = 100$处为0.42，在$n = 200$处为0.99。每条曲线都接近瓦因赖特阈值处经过一半。对于$n < 200$，最小二乘法甚至无法唯一定义，然而lasso仍能从两百列中找出五列或十列真正的列。

我们的$\lambda$小于理论所要求的，因此在78%的试验中事件$\lambda \ge 2\lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$成立。在每次该事件成立的试验中，拟合误差最多为界$3\lambda k$的@thm:rgl-slow-rate倍，因为$\lVert \beta^* \rVert_1 = k$。这种缓慢的增长速率是一个安全的上界，而非精确的上界。

## 弹性网络及其更进一步

拉索有两个弱点。当两列几乎相等时，它倾向于保留其中一列而舍去另一列，且保留哪一列取决于数据中的微小变化。当$p > n$时，某些最小化问题至多有$n$个非零系数，因此拉索无法保留超过$n$列。H. 兰兰和T. 哈斯蒂在其中混合了岭惩罚项[@zou2005]。

::: definition def:rgl-elastic-net (弹性网络)
设$\lambda > 0$和$\alpha \in [0, 1]$。**弹性网**最小化
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \Big( \alpha \lVert b \rVert_1 + \frac{1 - \alpha}{2} \lVert b \rVert^2 \Big) . $$ {#eq:rgl-elastic-net}
:::

::: lean def:rgl-elastic-net
:::

用$\alpha = 1$时是拉索回归，用$\alpha = 0$时是带有权重$n\lambda$的套索回归。对于$\alpha < 1$，目标函数是严格凸的，因此最小化点唯一，且相同列得到相同的系数。@fig:rgl-elastic展示了其球形：它保留了1-范数球的角点（对应零值），而边则向外凸出，如同圆形球体。坐标下降法在@exr:rgl-elastic-update处需要一个修改。

::: figure fig:rgl-elastic {fig=c5-rgl-elastic width=0.55}
三个球经过点$(\pm 1, 0)$和$(0, \pm 1)$：1-范数球（实线）、带有$\alpha = \frac12$的弹性网络球（虚线）和圆形球（点划线）。弹性网络球在$(0.581, 0.581)$处穿过对角线。
:::

列可以成组出现，例如一个分类变量的指示列。组lasso则惩罚各组范数之和，并且整体保留或剔除每一组。本章未涉及lasso选择系数后的置信区间，也未涉及能减少软阈值偏误的非凸罚项。此外，本章也未讨论用于逻辑回归及其他广义线性模型的lasso，J. Friedman、T. Hastie 和 R. Tibshirani 采用相同的坐标下降法[@friedman2010]进行拟合。

::: check chk:rgl-recovery
1. 在@thm:rgl-slow-rate中，当$\beta^* = 0$成立时，界限变为多少？lasso 在此时起到什么作用？
2. 验证当$S$之外的列与$S$中的列正交时，不可表示条件成立于$\gamma = 1$。
3. 对于$p = 200$和$k = 10$，瓦因赖特阈值要求多少行？
:::
