---
title: 矩法
---

目前为止的估计量都来自好的猜测。现在我们想要一个适用于任何只有少数参数的模型的方法。最古老的通用方法是匹配矩。一个含有$k$个参数的模型能把它预测的数据的前$k$阶矩表示为参数的函数。样本给出前$k$阶样本矩。把这两组数设为相等，再解出参数。

卡尔·皮尔逊于1894年提出了这种方法[@pearson1894]。他通过匹配五个矩，把两个正态分布的混合模型拟合到螃蟹的测量数据上，如@ex:pest-mixture-labels，但这里两个方差都是未知的[@amendola2016]。如今，同样的想法能在许多模型中给出快速的估计，并为更好的方法提供初始值。

## 方法

设$X_1, \dots, X_n$是来自参数属于$\theta \in \Theta \subseteq \mathbb{R}^k$的模型的样本，并假设$E_\theta |X_1|^k < \infty$。记
$$ \mu_j(\theta) = E_\theta X_1^j \quad \text{and} \quad \hat m_j = \frac1n \sum_{i=1}^n X_i^j , \qquad j = 1, \dots, k , $$
分别为模型的矩和样本矩。映射$\mu(\theta) = (\mu_1(\theta), \dots, \mu_k(\theta))$是模型的矩映射。

::: definition def:pest-method-of-moments (矩法)
假设矩映射$\mu$在$\Theta$上是一对一的，其像为$U \subseteq \mathbb{R}^k$。当向量$\hat m = (\hat m_1, \dots, \hat m_k)$位于$U$内时，**矩法**估计量是满足$\mu(\hat\theta) = \hat m$的唯一$\hat\theta \in \Theta$，即$\hat\theta = \mu^{-1}(\hat m)$。当$\hat m$不在$U$内时，估计量取$\Theta$中的某个固定值。
:::

::: lean def:pest-method-of-moments
:::

我们也可以匹配平均值和中心矩，例如方差，代替$\mu_2, \dots, \mu_k$。这些量包含相同的信息，因为$E X^2 = \operatorname{Var} X + (E X)^2$，以此类推，答案一致。匹配$\operatorname{Var}_\theta X$的样本方差是$\hat\sigma_n^2 = \hat m_2 - \hat m_1^2$，其除数为$n$。

::: example ex:pest-moments-simple
1. 指数模型。$E_\lambda X = \frac1\lambda$（@prop:cl-exponential-moments），所以$\frac{1}{\hat\lambda} = \bar X_n$和$\hat\lambda = \frac{1}{\bar X_n}$。
2. 正态模型。匹配均值和方差得到$\hat\mu = \bar X_n$和$\hat\sigma^2 = \hat\sigma_n^2$。该方法给出有偏除数$n$，而@prop:pest-s2-mse无论如何都倾向于此。
3. 在$(0, \theta)$上使用均匀模型，得到$E_\theta X = \frac\theta2$，因此$\hat\theta = 2\bar X_n$。其均方误差为$\frac{\theta^2}{3n}$（@prop:pest-uniform-max），远大于$\frac{n+1}{n} M_n$的误差$\frac{\theta^2}{n(n+2)}$。
4. 编号模型。一个数的平均值是$\frac{N+1}{2}$，所以$\hat N = 2\bar X - 1$，是@sec:pest-estimators的第二个估计量。
:::

::: example ex:pest-gamma-moments
兰兰用伽马分布来建模他城镇湿天每日降雨量（单位：毫米），其形状参数为$\alpha$，速率参数为$\beta$（@def:gamma-law）。由@thm:gamma-mean-variance，
$$ E X = \frac{\alpha}{\beta} , \qquad \operatorname{Var} X = \frac{\alpha}{\beta^2} . $$
将第一个方程除以第二个方程得到$\beta = \frac{E X}{\operatorname{Var} X}$，然后得到$\alpha = \beta \, E X = \frac{(E X)^2}{\operatorname{Var} X}$。因此，矩法给出
$$ \hat\alpha = \frac{\bar X_n^2}{\hat\sigma_n^2} , \qquad \hat\beta = \frac{\bar X_n}{\hat\sigma_n^2} . $$
如果60个潮湿天的平均值为2.4毫米且$\hat\sigma_n^2 = 1.8$，那么$\hat\alpha = \frac{5.76}{1.8} = 3.2$和$\hat\beta = \frac{2.4}{1.8} \approx 1.33$每毫米。@fig:pest-moments展示了从$(\alpha, \beta)$到均值和方差及其逆过程，该方法使用了这一过程。
:::

::: figure fig:pest-moments {fig=p2-pest-moments width=1}
伽马模型的矩映射。（a）参数平面上常形$\alpha$和常速率$\beta$的网格线。（b）其在均值$m = \alpha/\beta$与方差$v = \alpha/\beta^2$平面上的像：常$\alpha$的线映射为抛物线$v = m^2/\alpha$，常$\beta$的线映射为直线$v = m/\beta$。标记点$(2, 1)$映射为$(2, 2)$。矩法将网格逆向读取，从$(m, v)$到$(\alpha, \beta) = (m^2/v, m/v)$。
:::

## 矩法的一致性

矩法在较弱条件下是一致的。样本矩由大数定律收敛，且矩映射的逆也保持收敛。

::: theorem thm:pest-moments-consistent (矩法是一致的)
假设对每个$\theta$都有$E_\theta |X_1|^k < \infty$；矩映射$\mu$是从$\Theta$到开集$U \subseteq \mathbb{R}^k$的一一映射，且其逆映射$\mu^{-1} : U \to \Theta$连续。那么矩法估计量$\hat\theta_n$是$\theta$的强一致估计量。
:::

::: proof
固定$\theta \in \Theta$，设$\hat m^{(n)}$是$X_1, \dots, X_n$的前$k$阶样本矩组成的向量。由于对$j \le k$有$E_\theta |X_1|^j < \infty$，强大数律（@thm:strong-law）给出：对每个$j$，几乎必然有$\hat m_j^{(n)} \to \mu_j(\theta)$。所以存在一个概率为$P_\theta(A) = 1$的事件$A$，在它上面$\hat m^{(n)} \to \mu(\theta)$成立。

固定$A$中的一个结果。点$\mu(\theta)$位于开集$U$内，所以某个以它为中心的球包含于$U$中，且对所有充分大的$n$，$\hat m^{(n)}$都落在这个球内。对这些$n$，由@def:pest-method-of-moments知估计量为$\hat\theta_n = \mu^{-1}(\hat m^{(n)})$。由于$\mu^{-1}$在$\mu(\theta)$处连续，我们得到$\hat\theta_n \to \mu^{-1}(\mu(\theta)) = \theta$，与@lem:pest-continuous-map的证明类似。这在$A$上成立，所以几乎必然有$\hat\theta_n \to \theta$。
:::

::: lean thm:pest-moments-consistent
:::

对于伽马模型，用均值和方差表示的矩映射是$(\alpha, \beta) \mapsto (\frac\alpha\beta, \frac{\alpha}{\beta^2})$，从$(0, \infty)^2$满射到$(0, \infty)^2$，其逆映射$(m, v) \mapsto (\frac{m^2}{v}, \frac mv)$连续。用原始矩表示时，像集是开集$U = \{(m_1, m_2) : m_1 > 0, \ m_2 > m_1^2\}$。因此$\hat\alpha$和$\hat\beta$都是强一致的。只有所有$X_i$都相等时，来自连续分布的样本才会落在$U$之外，而这发生的概率为0。

该定理没有说明误差的大小。在均匀模型中，$2\bar X_n$和$\frac{n+1}{n} M_n$都是一致的，但前者的误差量级为$\frac{1}{\sqrt n}$，后者为$\frac1n$。

::: pitfall pit:pest-moments-outside (矩估计可能与数据矛盾)
在$(0, \theta)$上的均匀模型中，安娜观察到 0.2、0.3 和 2.0。矩法给出$\hat\theta = 2\bar X_3 = 2 \cdot \frac{2.5}{3} \approx 1.67$。但有一个观测值是 2.0，因此$\theta \ge 2$必然成立。该估计在模型下是不可能的。该方法匹配平均值，却忽略了分布的支持范围。务必检查估计值是否可能是参数的实际取值，并与数据一致。
:::

该方法还要求矩映射是一对一的。对于汤姆的混合模型$\Theta = (0, 1) \times \mathbb{R}^2$，该映射不是一对一的，因为标签可以互换。

::: check chk:pest-moments
1. 在几何模型$P_p(X = k) = (1 - p)^{k-1} p$，$k = 1, 2, \dots$中求$p$的矩估计量，其中$E_p X = \frac1p$。
2. 在参数$\beta = 1$的贝塔模型中，密度在$(0, 1)$上为$\alpha x^{\alpha - 1}$，且$E X = \frac{\alpha}{\alpha + 1}$。求$\hat\alpha$。
3. 降雨数据的均值为 3 毫米且 $\hat\sigma_n^2 = 4.5$。求伽马估计值 $\hat\alpha$ 和 $\hat\beta$。
:::
