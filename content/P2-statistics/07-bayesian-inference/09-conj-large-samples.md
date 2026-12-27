---
title: 大样本与贝叶斯因子
---

在@ex:conj-sensitivity中，三个先验在100次试验后得到了几乎相同的后验分布。本节证明后验分布会收敛到真实值，展示其呈现的正态形态，然后转向两个模型的比较。

## 后验分布的集中

::: proposition prop:conj-concentration (贝塔—二项模型中的集中性)
设$X_1, X_2, \dots$为独立的伯努利（$p_0$）试验，设$K_n = X_1 + \dots + X_n$，先验为$\operatorname{Beta}(a, b)$。对每一个$\varepsilon > 0$，以概率1，
$$ P(|p - p_0| > \varepsilon \mid K_n) \to 0 \quad \text{as } n \to \infty . $$
:::

::: proof
后验分布为 $\operatorname{Beta}(a + K_n, b + n - K_n)$。设 $m_n$ 和 $v_n$ 分别为其均值和方差。将切比雪夫不等式（@thm:chebyshev-inequality）应用于后验分布，可得
$$ P(|p - p_0| > \varepsilon \mid K_n) \le \frac{E((p - p_0)^2 \mid K_n)}{\varepsilon^2} = \frac{v_n + (m_n - p_0)^2}{\varepsilon^2} . $$
参数为$\operatorname{Beta}(c, d)$的贝塔分布，其方差为$\frac{c}{c+d}\frac{d}{c+d}\frac{1}{c+d+1} \le \frac{1}{4(c + d + 1)}$，所以$v_n \le \frac{1}{4(a + b + n + 1)} \to 0$。由@prop:conj-posterior-mean-weights，$m_n = w_n \frac{K_n}{n} + (1 - w_n)\frac{a}{a+b}$且$w_n \to 1$。由强大数定律（@thm:strong-law），$\frac{K_n}{n} \to p_0$以概率1成立，因此$m_n \to p_0$。所以这个上界趋于0。
:::

::: lean prop:conj-concentration
:::

同样的结论适用于一大类模型和先验分布，只要先验在真实值的每一个邻域内都赋予正概率质量。@pit:conj-zero-prior说明了为何需要这一条件。

## 正态形态

后验分布不仅集中，而且变为正态分布。对于均匀先验，后验$\operatorname{Beta}(K_n + 1, n - K_n + 1)$的均值为$\frac{K_n + 1}{n + 2}$，方差接近$\frac{\hat p(1 - \hat p)}{n}$，其中$\hat p = \frac{K_n}{n}$。这即是$\frac{1}{n I(\hat p)}$，其费舍尔信息为$I(p) = \frac{1}{p(1-p)}$。因此，后验分布接近$\operatorname{N}(\hat p, \frac{1}{n I(\hat p)})$（@fig:conj-bvm）。这是大样本下最大似然估计所遵循的规律（@thm:mle-asymptotic-normal），其中$\hat p$与$p$的角色互换。

::: figure fig:conj-bvm {fig=p2-conj-bvm width=0.8}
来自均匀先验的$p$的后验分布（实线）和正态分布$\operatorname{N}(\hat p, \frac{\hat p(1-\hat p)}{n})$（虚线）。(a) 20次试验中成功6次：后验分布$\operatorname{Beta}(7, 15)$向右偏斜。(b) 200次试验中成功60次：两条曲线几乎重合。
:::

伯恩斯坦—冯·米塞斯定理使这一点精确化。对于参数为有限维的光滑模型，若先验在真值处有连续正密度，则在概率趋于1的意义下，后验分布与$\operatorname{N}(\hat\theta_n, \frac{1}{n I(\theta_0)})$在总变差上接近。P7给出了证明。一个推论是：在大样本下，可信区间接近第5章的瓦尔德区间，因而其覆盖率几乎达到声称的水平。

## 贝叶斯因子

要比较两个模型$M_0$和$M_1$，它们各自有自己的先验，对同一数据分别计算每个模型下数据的边际密度@eq:conj-marginal。

::: definition def:conj-bayes-factor (贝叶斯因子)
设$m_0(x)$和$m_1(x)$分别为模型$M_0$和$M_1$下数据的边际密度。模型$M_0$相对于模型$M_1$的**贝叶斯因子**为$B_{01}(x) = \frac{m_0(x)}{m_1(x)}$。
:::

::: lean def:conj-bayes-factor
:::

如果模型具有先验概率 $P(M_0)$ 和 $P(M_1)$，贝叶斯法则给出
$$ \frac{P(M_0 \mid x)}{P(M_1 \mid x)} = B_{01}(x) \cdot \frac{P(M_0)}{P(M_1)} : $$
后验几率是先验几率乘以贝叶斯因子。所以$B_{01}$衡量数据把几率改变了多少，与先验几率无关。点假设$\theta = \theta_0$是模型$M_0$，其先验质量全部集中在$\theta_0$上，所以$m_0(x) = f(x \mid \theta_0)$。用@sec:hyt-logic的语言说，$M_0$是零假设，$B_{01}$衡量支持它的证据，而检验只衡量反对它的证据。

::: example ex:conj-bayes-factor-seeds (速率是二分之一吗？)
对Minh的20次试验中萌发14次，比较$M_0: p = \frac12$与$M_1: p \sim \operatorname{Unif}(0, 1)$。于是$m_0 = \binom{20}{14} 2^{-20}$，$m_1 = \int_0^1 \binom{20}{14} p^{14}(1-p)^6 \, dp = \frac{1}{21}$。所以$B_{01} = 21 \binom{20}{14} 2^{-20} = 0.78$。即使先验几率相等，$P(M_0 \mid x) = \frac{0.78}{1.78} = 0.44$。数据支持$M_1$，但支持很弱。
:::

## 林德利悖论

贝叶斯因子与p值可能产生显著分歧。林德利于1957年描述了这一现象[@lindley1957]。

::: example ex:conj-lindley (多次试验，效应很小)
在$n = 10\,000$次试验中有$k = 5100$次成功。统计量$z = \frac{k - n/2}{\sqrt{n}/2} = 2.0$给出双边p值$0.046$，所以5%水平的检验拒绝$p = \frac12$。在$M_1$下用均匀先验，按@ex:conj-bayes-factor-seeds计算可得
$$ B_{01} = (n + 1)\binom{n}{k}2^{-n} = 10.8 . $$
数据支持$p = \frac12$，因子为10.8。
:::

这个悖论有一个简单的根源。在$M_1$条件下，均匀先验把概率质量分散到$[0, 1]$上，其中大部分质量落在$0.3$或$0.8$这类被数据排除的值上。点$\frac12$比这个平均值更好地预测了数据。由斯特林公式，对固定的$z$，有$B_{01} \approx \sqrt{\frac{2n}{\pi}} e^{-z^2/2}$。因此，对固定的 p 值，$B_{01}$按$\sqrt n$的速度增长，而样本足够大时，任何固定的 p 值都支持$M_0$。

::: pitfall pit:conj-bayes-factor-prior (贝叶斯因子依赖于先验)
具有平坦先验的后验分布往往接近似然函数，先验影响很小。贝叶斯因子则不同：$m_1(x)$是似然函数关于先验的平均值，先验越宽，该值越低。在$M_1$下使用非正常先验会使$B_{01}$依赖于一个任意常数，因此不能这样用。
:::

::: check chk:conj-large-samples
1. 在证明@prop:conj-concentration时，哪个事实需要强大数定律，哪个只需代数？
2. 在$M_1$的@ex:conj-bayes-factor-seeds中，为何对每一个$k$都有$m_1(x) = \frac{1}{21}$？
:::
