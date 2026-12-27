---
title: 选择先验分布
---

后验分布取决于先验分布。两位分析员如果先验不同，即使使用同样的数据，也会得出不同的结论。本节讨论先验从哪里来，有些先验根本不是概率分布，以及一条不取决于参数写法的规则。

## 有信息的先验与平坦先验

有信息的先验总结了以往的知识：例如同一品种种子的早期试验、灌装机的规格，或者专家的意见。共轭先验让这件事很容易，因为它的参数就像以前的数据。小金的$\operatorname{Beta}(2, 2)$相当于4粒种子。如果以前200粒相似品种的种子发芽率接近0.6，那么先验$\operatorname{Beta}(60, 40)$就表达了这些数据；考虑到品种不同，权重折扣后相当于100粒种子。

当所知甚少时，平坦先验似乎很自然。对于$p \in [0, 1]$而言，这便是$\operatorname{Beta}(1, 1)$。对于取值范围无界的参数，例如正态分布的均值，平坦先验并非一种概率分布。

::: definition def:conj-improper (非正则先验)
**非正常先验**是一个函数$\pi(\theta) \ge 0$，满足$\int_\Theta \pi(\theta) \, d\theta = \infty$。如果$\int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta < \infty$，那么后验$\pi(\theta \mid x) \propto \pi(\theta) f(x \mid \theta)$是正常的概率分布，我们按@def:conj-posterior的方法使用它。
:::

::: lean def:conj-improper
:::

::: example ex:conj-flat-normal (正态均值的平坦先验)
在@thm:conj-normal-normal中，设$\pi(\mu) = 1$取$\mathbb{R}$上的值。后验密度与$\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$成正比，所以$\mu \mid x \sim \operatorname{N}(\bar x, \frac{\sigma^2}{n})$。这是定理在$\tau_0 \to \infty$时的极限情形。95%可信区间$\bar x \pm 1.96 \frac{\sigma}{\sqrt n}$就是$\sigma$已知时正态均值的置信区间。
:::

只有当后验是正常概率分布时，使用非正常先验才安全，而且每个模型和每组数据都要检查这一点。

::: pitfall pit:conj-improper-posterior (后验不正常的例子)
对于泊松计数，先验$\pi(\lambda) = \frac1\lambda$定义在$(0, \infty)$上，后验与$\lambda^{s-1}e^{-n\lambda}$成正比。当$s \ge 1$时，这就是$\operatorname{Gamma}(s, n)$；当$s = 0$时，若没有观察到任何事件，$\lambda^{-1}e^{-n\lambda}$在0处的积分发散，后验不存在。从这样的"后验"中抽样的程序照样会输出数字，但这些数字毫无意义。
:::

## 在哪个参数上平坦？

在$p$上平坦的先验，在对数几率$\eta = \ln\frac{p}{1-p}$上并不平坦。如果$p \sim \operatorname{Unif}(0, 1)$，那么$\eta$的密度为$\frac{e^\eta}{(1 + e^\eta)^2}$，它在0处有峰值（@exr:conj-flat-logit）。所以"平坦"不是我们知识的性质，而取决于我们选用的参数。杰弗里斯提出了一条规则，在任何参数下得到的结果都一样@jeffreys1946。

::: definition def:conj-jeffreys (杰弗里斯先验)
对于一个具有一个实参数且其Fisher信息为$I(\theta)$的@def:mle-fisher-information模型，**Jeffreys先验**是$\pi_J(\theta) \propto \sqrt{I(\theta)}$。
:::

::: lean def:conj-jeffreys
:::

::: proposition prop:conj-jeffreys-invariant (杰弗里斯先验的不变性)
设 $\phi = g(\theta)$ 与 $g$ 光滑且严格单调，满足 $g' \ne 0$。在参数 $\phi$ 上计算出的 Jeffreys 先验是当 $\theta$ 采用在 $\theta$ 中计算出的 Jeffreys 先验时的 $g(\theta)$ 的分布。
:::

::: proof
用$h = g^{-1}$写出$\theta = h(\phi)$。$\phi$中的对数似然为$\ell(h(\phi))$，因此其得分函数是$\ell'(h(\phi)) h'(\phi)$。信息是得分函数的方差，所以$I_\phi(\phi) = I_\theta(h(\phi)) h'(\phi)^2$，且
$$ \sqrt{I_\phi(\phi)} = \sqrt{I_\theta(h(\phi))} \, |h'(\phi)| . $$
右边是按变量替换公式，当$\theta$的密度为$\sqrt{I_\theta}$时$\phi = g(\theta)$的密度。两边都可能不是正常概率分布，该恒等式作为函数的恒等式成立。
:::

::: lean prop:conj-jeffreys-invariant
:::

::: example ex:conj-jeffreys-cases (三个杰弗里斯先验)
1. 伯努利分布。$I(p) = \frac{1}{p(1-p)}$，所以$\pi_J(p) \propto p^{-1/2}(1-p)^{-1/2}$，这是正常的概率分布$\operatorname{Beta}(\frac12, \frac12)$。经过$n$次试验，得到$k$次成功后，后验分布是$\operatorname{Beta}(k + \frac12, n - k + \frac12)$（@fig:conj-jeffreys）。
2. 正态分布的均值，标准差$\sigma$已知。$I(\mu) = \frac{1}{\sigma^2}$是常数，所以$\pi_J$就是@ex:conj-flat-normal中的平坦先验。
3. 正态分布的标准差，均值已知。$I(\sigma) = \frac{2}{\sigma^2}$，所以$\pi_J(\sigma) \propto \frac{1}{\sigma}$，这是对$\ln \sigma$平坦的非正常先验。
:::

::: figure fig:conj-jeffreys {fig=p2-conj-jeffreys width=0.8}
杰弗里斯先验$\operatorname{Beta}(\frac12, \frac12)$（实线）与均匀先验（虚线）的对比。杰弗里斯先验在0和1附近权重更大，因为在那些地方，少量试验就能告诉我们最多关于$p$的信息，费舍尔信息$\frac{1}{p(1-p)}$在那里最大。
:::

从杰弗里斯后验得到的等尾区间是二项比例的一个很好的频率派区间。对20次试验中成功14次，它是$[0.483, 0.864]$，接近均匀先验区间$[0.478, 0.854]$，且比@sec:conj-summaries的克洛珀-皮尔逊区间$[0.457, 0.881]$短。对于多个参数，杰弗里斯用了$\sqrt{\det I(\theta)}$。这条规则有其自身的问题，后续卷册会讨论参考先验。

## 对先验的敏感性

仔细的分析会换用好几个合理的先验，把计算重复一遍。如果结论一致，先验就无关紧要。如果结论不一致，说明数据太少，还不足以得出结论，报告应当如实说明。

::: example ex:conj-sensitivity (三个先验，两种样本量)
取先验$\operatorname{Beta}(1, 1)$、$\operatorname{Beta}(\frac12, \frac12)$和$\operatorname{Beta}(10, 10)$。在5次试验中成功4次时，后验均值分别为$0.714$、$0.750$和$0.560$，95%可信区间分别为$[0.36, 0.96]$、$[0.37, 0.98]$和$[0.37, 0.74]$。在100次试验中成功70次时，均值分别为$0.696$、$0.698$和$0.667$，区间分别为$[0.60, 0.78]$、$[0.61, 0.78]$和$[0.58, 0.75]$（@fig:conj-priors）。100次试验的数据压倒了先验，5次试验的数据则不能。
:::

::: figure fig:conj-priors {fig=p2-conj-priors width=0.8}
三种先验分布的后验结果：均匀分布（实线）、杰弗里斯先验（虚线）和$\operatorname{Beta}(10, 10)$（点线）。(a) 在5次试验中得到4次成功后，三条曲线有所不同。(b) 在100次试验中得到70次成功后，三条曲线几乎重合。
:::

::: check chk:conj-priors
1. 正态均值$\pi(\mu) = 1$的先验是正常先验吗？其后验分布是正常的吗？
2. 求指数模型中速率$\lambda$的杰弗里斯先验，其中$I(\lambda) = \frac{1}{\lambda^2}$。
:::
