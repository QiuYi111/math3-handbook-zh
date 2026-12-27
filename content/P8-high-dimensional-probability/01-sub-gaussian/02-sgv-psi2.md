---
title: 四种表达方式
---

轻尾可以用尾部本身、矩的增长、均值$\exp(X^2/s^2)$来描述，如果均值为0，则还可以用矩生成函数。尾部用于联合上界，矩衡量和的大小，矩生成函数将和转化为积。这四种方法本质上等价，仅相差我们写出的常数。

我们以第三条作为定义，因为它给出了一个范数。

::: definition def:sgv-psi2 (子高斯范数) {lean="none: Mathlib has no Orlicz norm"}
设$X$为一个实值随机变量。$X$的**子高斯范数**是
$$ \lVert X \rVert_{\psi_2} = \inf\Big\{ s > 0 : \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) \le 2 \Big\} , $$
若不存在这样的$s$，则取值为$\infty$。若$\lVert X \rVert_{\psi_2} < \infty$，则称$X$为次高斯的。
:::

索引代表函数$\psi_2(x) = e^{x^2} - 1$，因为条件说明了$\mathbb{E}\,\psi_2(|X|/s) \le 1$。数字2是约定俗成的。任何大于1的其他数值所对应的范数，最多仅相差一个常数因子。

当该下确界为正且有限时，它是可以取到的。令$K = \lVert X \rVert_{\psi_2}$，让$s$减小到$K$。则$\exp(X^2/s^2)$增大到$\exp(X^2/K^2)$，因此由单调收敛定理（@thm:mct-monotone）可得
$$ \mathbb{E}\exp\Big(\frac{X^2}{K^2}\Big) \le 2 . $$ {#eq:sgv-attained}
若 $\lVert X \rVert_{\psi_2} = 0$，则马尔可夫不等式给出 $\mathbb{P}(|X| \ge t) \le 2e^{-t^2/s^2}$ 对每一个 $s > 0$ 成立，因此 $X = 0$ 几乎必然成立。

我们对常数使用一条规则。若常数是小的具体数值，定理中会明确写出。否则，用$C$表示一个大的普适常数，用$c$表示一个小的普适常数。这样的常数可以在不同行之间变化，且它绝不依赖于变量的分布，也不依赖于变量的个数。若它依赖于某事物，文中会说明依赖的是什么。

::: theorem thm:sgv-equivalence (次高斯尾的四种刻画) {lean="none: Mathlib has no Orlicz norm"}
设$X$为一个随机变量。对于$K > 0$考虑下列陈述

1. $\mathbb{P}(|X| \ge t) \le 2e^{-t^2/K^2}$ 对所有 $t \ge 0$；
2. $\lVert X \rVert_{L^p} \le K\sqrt{p}$ 对所有实数 $p \ge 1$ 成立；
3. $\mathbb{E}\exp(X^2/K^2) \le 2$，即 $\lVert X \rVert_{\psi_2} \le K$；
4. $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$ 对所有 $\lambda \in \mathbb{R}$。

若前三个陈述中有一个在常数$K$下成立，则下一个陈述在$K$的常数倍下成立：（3）⇒（1），常数取$K$；（1）⇒（2），常数取$\sqrt{2}\,K$；（2）⇒（3），常数取$2\sqrt{e}\,K$。此外，（1）⇒（3），常数取$\sqrt{3}\,K$。若$\mathbb{E}[X] = 0$，则（3）⇒（4），常数取$K$。若（4）在常数$K$下成立，则$\mathbb{E}[X] = 0$，且（1）在常数$2K$下成立，（3）在常数$\frac{4}{\sqrt{3}}K$下成立。
:::

证明按（3）→（1）→（2）→（3）绕一圈，然后再把（4）与（3）联系起来。在从（3）到（4）的这一步中，不等式$e^x \le x + e^{x^2}$说明了为什么均值必须为0。

::: proof
(1) 推出 (3)。对$\exp(X^2/K^2)$应用马尔可夫不等式，得$\mathbb{P}(|X| \ge t) \le e^{-t^2/K^2}\,\mathbb{E}\exp(X^2/K^2) \le 2e^{-t^2/K^2}$。

(1) 推出 (2)。对尾部积分，如@exr:sgv-tails-moments所要求。结果为$\mathbb{E}|X|^p \le 2\,\Gamma(\frac{p}{2} + 1)\,K^p$，且在$p \ge 2$下至多为$(K\sqrt{p})^p$。对于$1 \le p < 2$，有$\lVert X \rVert_{L^p} \le \lVert X \rVert_{L^2} \le K\sqrt{2} \le K\sqrt{2p}$。

(2) 推出 (3)。令$s = 2\sqrt{e}\,K$。指数级数的各项非负，因此可以把级数与期望交换（@thm:mct-monotone）。对指数$2k$使用 (2)，并结合$k! \ge (k/e)^k$，
$$ \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) = 1 + \sum_{k \ge 1} \frac{\mathbb{E}[X^{2k}]}{k!\,s^{2k}} \le 1 + \sum_{k \ge 1} \Big(\frac{e}{k}\Big)^k \Big(\frac{2kK^2}{s^2}\Big)^k = 1 + \sum_{k \ge 1} \Big(\frac{2eK^2}{s^2}\Big)^k = 1 + \sum_{k \ge 1} 2^{-k} = 2 . $$

(1) 推出 (3)。设 $s > K$。由于 $e^{x^2/s^2} = 1 + \int_0^{|x|} \frac{2u}{s^2}\,e^{u^2/s^2}\,du$，由 Tonelli 定理（@thm:fub-tonelli）可得
$$ \mathbb{E}\exp\Big(\frac{X^2}{s^2}\Big) = 1 + \int_0^\infty \frac{2u}{s^2}\,e^{u^2/s^2}\,\mathbb{P}(|X| \ge u)\,du \le 1 + \int_0^\infty \frac{4u}{s^2}\,e^{-u^2(1/K^2 - 1/s^2)}\,du = 1 + \frac{2K^2}{s^2 - K^2} . $$
对于$s = \sqrt{3}\,K$右边等于2。

若$\mathbb{E}[X] = 0$，则 (3) 推出 (4)。我们首先证明对所有实数$x$，$e^x \le x + e^{x^2}$成立。当$|x| \le 1$时，由指数级数得$e^x - 1 - x \le x^2 \sum_{k \ge 2} \frac{1}{k!} \le x^2 \le e^{x^2} - 1$。当$x > 1$时，有$e^x \le e^{x^2}$。当$x < -1$时，有$x + e^{x^2} \ge x + 1 + x^2 > 1 > e^x$。

令$|\lambda| K \le 1$。函数$u \mapsto u^{\lambda^2K^2}$在$(0, \infty)$上是凹函数，因此由詹森不等式（@prop:lsp-jensen）可得
$$ \mathbb{E}[e^{\lambda X}] \le \lambda\,\mathbb{E}[X] + \mathbb{E}\big[e^{\lambda^2X^2}\big] = \mathbb{E}\Big[\big(e^{X^2/K^2}\big)^{\lambda^2K^2}\Big] \le 2^{\lambda^2K^2} \le e^{K^2\lambda^2} . $$
设 $|\lambda| K > 1$。则 $\lambda X = (\lambda K)(X/K) \le \frac{1}{2}\lambda^2K^2 + \frac{1}{2}X^2/K^2$。由詹森不等式再次得 $\mathbb{E}\exp(\frac{1}{2}X^2/K^2) \le \sqrt{2} \le e^{1/2} \le e^{\lambda^2K^2/2}$。综上，$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$。

(4) 给出的均值为 0。由于 $e^{|X|} \le e^X + e^{-X}$，变量 $X$ 是可积的。由 $1 + \lambda X \le e^{\lambda X}$ 得到 $1 + \lambda\,\mathbb{E}[X] \le e^{K^2\lambda^2}$。减去 1，除以 $\lambda$，并让 $\lambda$ 从右侧和左侧趋近于 0。这得到 $\mathbb{E}[X] \le 0$ 和 $\mathbb{E}[X] \ge 0$。

(4) 推出 (1)。由 Chernoff 界（@thm:chernoff-bound），对所有$\lambda \ge 0$，$\mathbb{P}(X \ge t) \le e^{K^2\lambda^2 - \lambda t}$成立。取最优的$\lambda = t/(2K^2)$，得$e^{-t^2/(4K^2)}$。对$-X$同样成立，将两个尾部相加即得 (1)，常数取$2K$。

(4) 推出 (3)。设$g$是一个标准高斯变量，与$X$独立；必要时可在更大的概率空间上构造。对固定的$x$，有$\mathbb{E}[e^{axg}] = e^{a^2x^2/2}$。因此，可以由 Tonelli 定理按两种顺序计算$\mathbb{E}[e^{aXg}]$：
$$ \mathbb{E}\big[e^{a^2X^2/2}\big] = \mathbb{E}\big[e^{aXg}\big] \le \mathbb{E}\big[e^{K^2a^2g^2}\big] = (1 - 2K^2a^2)^{-1/2} \qquad (2K^2a^2 < 1) . $$
这里$\mathbb{E}[e^{bg^2}] = \frac{1}{\sqrt{2\pi}}\int e^{-(1 - 2b)x^2/2}\,dx = (1 - 2b)^{-1/2}$，其中$b < \frac{1}{2}$。取$a^2 = 3/(8K^2)$。则右边为$(1/4)^{-1/2} = 2$，左边为$\mathbb{E}\exp(X^2/s^2)$，其中$s^2 = 2/a^2 = \frac{16}{3}K^2$。
:::

最后一步是精确的。对标准高斯变量$g$，(4) 在常数$K^2 = \frac{1}{2}$下成立，且由@ex:sgv-norms可得$\lVert g \rVert_{\psi_2} = \sqrt{8/3}$。

@fig:sgv-tails在对数尺度上比较三种尾部。次高斯尾位于一条开口向下的抛物线之下。指数尾是一条直线，而学生变量的尾部向上弯曲。

::: figure fig:sgv-tails {fig=p8-sgv-tails width=0.8}
三种分布在概率$\mathbb{P}(|X| \ge t)$的对数尺度上的曲线。右侧从下到上依次为：标准高斯变量；$|X|$为均值为1的指数随机变量（直线$e^{-t}$）；自由度为3的学生变量。虚线为$2e^{-3t^2/8}$，即高斯变量在$K = \sqrt{8/3}$时的界 (1)。
:::

::: pitfall pit:sgv-mgf-finite (矩生成函数有限还不够)
设$X$服从均值为1的泊松分布。则对每个$\lambda$，$\mathbb{E}[e^{\lambda X}] = \exp(e^\lambda - 1)$都有限。但$X$不是次高斯的。概率$\mathbb{P}(X = k) = e^{-1}/k!$至少为$e^{-1 - k\log k}$，而对每个$s$，$e^{k^2/s^2 - k\log k}$都趋于无穷。陈述 (4) 要求形如$e^{K^2\lambda^2}$的界，而这里$\log\mathbb{E}[e^{\lambda X}]$按$e^\lambda$的量级增长。
:::

::: check chk:sgv-psi2
1. 设$\mathbb{P}(|X| \ge t) \le 2e^{-5t^2}$对所有$t \ge 0$成立。估计$\lVert X \rVert_{\psi_2}$和$\mathbb{E}[X^4]$。
2. 陈述（4）对变量$X = 1$不成立。证明“（3）推出（4）”在哪一步出错？
:::
