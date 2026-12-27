---
title: 切尔诺夫界与霍夫丁不等式
---

抛一枚公平硬币100次，出现60次或更多正面的概率是多少？切比雪夫不等式给出上界$\frac{25}{100} = 0.25$，因为$|S_{100} - 50| \ge 10$和$\operatorname{Var}(S_{100}) = 25$。精确值为$0.028$。对于1000次抛掷且出现600次或更多正面的情况，切比雪夫给出上界$0.025$，精确值约为$1.4 \cdot 10^{-10}$。该上界较弱，且随着$n$的增大而变差：它衰减如同$\frac1n$，而真实概率呈指数下降。本节将给出具有正确指数性质的界限。

## 切尔诺夫方法

把马尔可夫不等式用于$X$得到的界较弱，用于$(X - \mu)^2$得到切比雪夫界，用于更高次幂则能对大偏差给出更好的界。最佳选择是指数函数。对每个$t > 0$，映射$x \mapsto e^{tx}$都是递增的，所以$\{X \ge a\} = \{e^{tX} \ge e^{ta}\}$。

::: theorem thm:chernoff-bound (切尔诺夫界)
设$X$是随机变量，$a \in \mathbb{R}$，其矩生成函数（@def:mgf）为$M(t) = \mathbb{E}[e^{tX}]$。对每个满足$M(t) < \infty$的$t \ge 0$，
$$ \mathbb{P}(X \ge a) \le e^{-ta} M(t) , \qquad \text{so} \qquad \mathbb{P}(X \ge a) \le \inf_{t \ge 0} e^{-ta} M(t) . $$
设$S_n$为$n$个相互独立同分布的$X$的和。则
$$ \mathbb{P}(S_n \ge na) \le \Big( \inf_{t \ge 0} e^{-ta} M(t) \Big)^n . $$
:::

::: proof
当$t = 0$时，该界为$1$。当$t > 0$时，对变量$e^{tX} > 0$和数$e^{ta}$应用马尔可夫不等式（@thm:markov-inequality）：
$$ \mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta}) \le \frac{\mathbb{E}[e^{tX}]}{e^{ta}} = e^{-ta} M(t) . $$
左边与$t$无关，所以它不超过$t$的下确界。对于和，$S_n$的矩生成函数是$M(t)^n$（@thm:mgf-sum-independent）。所以对每个$t \ge 0$都有$\mathbb{P}(S_n \ge na) \le e^{-tna} M(t)^n = (e^{-ta} M(t))^n$，再把下确界移到幂内。
:::

::: lean thm:chernoff-bound
:::

$S_n$的界具有形式$e^{-n I(a)}$，其中$I(a) = -\ln \inf_{t \ge 0} e^{-ta} M(t)$。当$a > \mathbb{E}[X]$且$M$在0附近有限时，可以证明$I(a) > 0$，因此该界随$n$指数衰减。

::: example ex:lln-chernoff-coin (切诺夫界用于硬币抛掷)
设$X$是伯努利变量，满足$\mathbb{P}(X = 1) = p$，所以$M(t) = 1 - p + p e^t$。再设$p < a < 1$。我们求$g(t) = -ta + \ln(1 - p + pe^t)$的最小值。导数
$$ g'(t) = -a + \frac{pe^t}{1 - p + pe^t} $$
等于 0 当 $pe^t (1 - a) = a(1 - p)$，在 $e^t = \frac{a(1-p)}{p(1-a)}$时，大于 1 因为 $a > p$。那里 $1 - p + pe^t = \frac{1-p}{1-a}$，和
$$ e^{-ta} M(t) = \Big(\frac{p}{a}\Big)^{a} \Big(\frac{1-p}{1-a}\Big)^{1-a} = e^{-D(a \,\|\, p)}, \qquad D(a \,\|\, p) = a \ln \frac{a}{p} + (1 - a) \ln \frac{1-a}{1-p} . $$
所以$n$次试验中的成功次数$S_n$满足$\mathbb{P}(S_n \ge na) \le e^{-n D(a \,\|\, p)}$。对于公平硬币和$a = 0.6$，$D(0.6 \,\|\, 0.5) = 0.6 \ln 1.2 + 0.4 \ln 0.8 \approx 0.0201$。所以$\mathbb{P}(S_{100} \ge 60) \le e^{-2.01} \approx 0.13$，且$\mathbb{P}(S_{1000} \ge 600) \le e^{-20.1} \approx 1.8 \cdot 10^{-9}$。
:::

$D(a \,\|\, p)$称为正面概率为$a$的硬币相对于概率为$p$的硬币的相对熵。它还会在统计学和信息论中出现。@fig:lln-chernoff比较了该界与精确概率。在对数尺度上，精确概率与切尔诺夫界几乎是两条平行线：它们以相同的指数速率下降，界只差一个随$\sqrt n$增长的因子。

::: figure fig:lln-chernoff {fig=p1-chebyshev-vs-chernoff width=1}
抛掷公平硬币$n$次的概率$\mathbb{P}(S_n \ge 0.6\,n)$，以对数尺度表示，随$n$从10到1000的变化。精确值（带重音点的曲线）、切尔诺夫界$e^{-n D(0.6 \| 0.5)}$（实线）、霍夫丁界$e^{-0.02\,n}$（虚线）以及切比雪夫界$\frac{25}{n}$（灰色）。前三条曲线以几乎相同的指数速率下降，且两界几乎重合。切比雪夫界按$\frac1n$的速率下降。
:::

## 霍夫丁不等式

切比雪夫界需要矩生成函数，而下确界往往难以计算。对于有界的变量，存在一个对所有分布都成立的简单界。它基于一个关于单个有界变量的引理。

::: lemma lem:lln-hoeffding-lemma (Hoeffding 的引理)
设随机变量$X$服从$a \le X \le b$和$\mathbb{E}[X] = 0$。则对每个$t \in \mathbb{R}$，
$$ \mathbb{E}[e^{tX}] \le e^{t^2 (b - a)^2 / 8} . $$
:::

::: proof
若$a = b$，则$X = 0$且两边均为1。设$a < b$。由于$\mathbb{E}[X] = 0$，故有$a \le 0 \le b$。函数$x \mapsto e^{tx}$是凸函数，因此在$[a, b]$上位于其弦之下：
$$ e^{tx} \le \frac{b - x}{b - a} e^{ta} + \frac{x - a}{b - a} e^{tb} \qquad (a \le x \le b) . $$
把$x = X$代入并取期望。利用$\mathbb{E}[X] = 0$和$p = \frac{-a}{b - a} \in [0, 1]$，可得
$$ \mathbb{E}[e^{tX}] \le (1 - p) e^{ta} + p e^{tb} = e^{ta} (1 - p + p e^{t(b - a)}) . $$
设 $h = t(b - a)$。则 $ta = -ph$，右边为 $e^{L(h)}$，其中包含 $L(h) = -ph + \ln(1 - p + pe^h)$。我们有 $L(0) = 0$ 和
$$ L'(h) = -p + q(h), \qquad L''(h) = q(h)\big(1 - q(h)\big), \qquad \text{where } q(h) = \frac{pe^h}{1 - p + pe^h} \in [0, 1] . $$
所以 $L'(0) = 0$，且 $L''(h) \le \frac14$，因为 $q(1 - q) \le \frac14$ 对每个 $q \in [0, 1]$ 成立。由带有拉格朗日余项的泰勒定理（@thm:taylor-lagrange），有 $L(h) = L(0) + L'(0) h + \frac12 L''(\xi) h^2 \le \frac{h^2}{8}$，其中 $\xi$ 是 0 和 $h$ 之间的某个数。因此 $\mathbb{E}[e^{tX}] \le e^{h^2/8} = e^{t^2 (b-a)^2/8}$。
:::

::: lean lem:lln-hoeffding-lemma
:::

::: theorem thm:hoeffding (霍夫丁不等式)
设$X_1, \ldots, X_n$为相互独立的随机变量，其分布为$a_i \le X_i \le b_i$，且设$S_n = X_1 + \cdots + X_n$。则对每个$s > 0$，
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le \exp\Big( -\frac{2 s^2}{\sum_{i=1}^n (b_i - a_i)^2} \Big) , $$
同样的上界也适用于$\mathbb{P}(S_n - \mathbb{E}[S_n] \le -s)$。特别地，若$X_i$是独立同分布的，取值于$[a, b]$，且均值为$\mu$，则对每个$\varepsilon > 0$，
$$ \mathbb{P}\big(|\overline{X}_n - \mu| \ge \varepsilon\big) \le 2 \exp\Big( -\frac{2 n \varepsilon^2}{(b - a)^2} \Big) . $$
:::

::: proof
设 $Y_i = X_i - \mathbb{E}[X_i]$。则 $\mathbb{E}[Y_i] = 0$，且 $Y_i$位于长度为 $b_i - a_i$的区间内。$Y_i$相互独立，因此由 @thm:expectation-product-independent和 @lem:lln-hoeffding-lemma可知，对 $t > 0$成立，
$$ \mathbb{E}\big[e^{t(S_n - \mathbb{E}[S_n])}\big] = \prod_{i=1}^n \mathbb{E}[e^{tY_i}] \le \exp\Big( \frac{t^2}{8} \sum_{i=1}^n (b_i - a_i)^2 \Big) . $$
如同证明@thm:chernoff-bound一样，写$c = \sum_i (b_i - a_i)^2$。
$$ \mathbb{P}\big(S_n - \mathbb{E}[S_n] \ge s\big) \le e^{-ts} \, e^{t^2 c / 8} . $$
指数$-ts + \frac{t^2 c}{8}$在$t = \frac{4s}{c}$处最小，其值为$-\frac{2s^2}{c}$。对于下尾部分，将此方法应用于变量$-X_i$。对于均值，取$s = n\varepsilon$和$c = n(b-a)^2$，并加上两尾的界限。
:::

::: lean thm:hoeffding
:::

对于一枚公平硬币，$a = 0$、$b = 1$和$\varepsilon = 0.1$得到$\mathbb{P}(S_n \ge 0.6\,n) \le e^{-0.02\,n}$。这是@fig:lln-chernoff的虚线，略高于切尔诺夫界，具有相同类型的衰减。

## 均值的误差棒

霍夫丁不等式可以改写为一条误差棒。设$X_i$是取值于$[a, b]$的独立同分布随机变量。令@thm:hoeffding的右侧等于风险$\delta$，再解出$\varepsilon$：
$$ \varepsilon_n = (b - a) \sqrt{\frac{\ln(2/\delta)}{2n}} . $$
然后 $\mathbb{P}(|\overline{X}_n - \mu| < \varepsilon_n) \ge 1 - \delta$。区间 $(\overline{X}_n - \varepsilon_n, \overline{X}_n + \varepsilon_n)$由数据计算得出，以至少 $1 - \delta$的概率包含未知均值 $\mu$。这是一个置信区间，该概念将在第11章和P2统计学中进一步阐述。@fig:lln-hoeffding-band展示了某一次运行中的此类区间。

::: figure fig:lln-hoeffding-band {fig=p1-hoeffding-band width=1}
成功概率为$0.3$的$n$次试验中的一次运行，$n$最大到2000。带重音点的曲线是成功比例$\overline{X}_n$。彩色带是由霍夫丁不等式（取$\delta = 0.05$）得到的$\overline{X}_n \pm \varepsilon_n$。灰色虚线是取相同风险的切比雪夫不等式给出的更宽的带。水平线是真实均值$0.3$。
:::

比较相同风险下的两个界。取$\sigma^2 \le \frac{(b-a)^2}{4}$时，切比雪夫不等式给出的半宽为$\frac{b-a}{2\sqrt{n\delta}}$。当$\delta = 0.05$时，因子$\frac{b-a}{\sqrt n}$在切比雪夫界中为$2.24$，在霍夫丁界中为$1.36$。当$\delta = 0.001$时，切比雪夫界中为$15.8$，霍夫丁界中为$1.95$。风险很小时，霍夫丁界的代价很小，因为风险是通过$\sqrt{\ln(2/\delta)}$起作用的，而不是通过$\frac{1}{\sqrt\delta}$。

::: example ex:lln-poll-hoeffding (再来看民意调查)
对于@ex:lln-poll中的民意调查，每个回答都落在$[0, 1]$中。取$\varepsilon = 0.03$和$\delta = 0.05$时，霍夫丁不等式要求
$$ 2 e^{-2n \cdot 0.03^2} \le 0.05 , \qquad n \ge \frac{\ln 40}{2 \cdot 0.0009} \approx 2049.4 , $$
所以2050人就足够了，而切比雪夫方法需要5556人。第11章的中心极限定理将其降低到约1068人。
:::

::: pitfall pit:lln-fixed-n (一个区间，一个 n)
“区间以至少$1 - \delta$的概率包含$\mu$”这一保证，只对事先固定的一个$n$成立。如果你在每个$n$都观察区间，并且在第一个令你满意的$n$处停下来，这个保证就失效了。在多次$n$中，区间在某个时刻漏掉$\mu$的概率远大于$\delta$。还要检查条件：霍夫丁不等式需要有界变量且界已知，切尔诺夫界需要矩生成函数有限。
:::

::: check chk:lln-exponential-bounds
1. 用霍夫丁不等式来估计抛一枚公平硬币1000次得到不超过450次正面的概率。
2. 为什么@thm:chernoff-bound的证明需要$t \ge 0$？用相同的论证取$t < 0$时，能得到什么？
3. 一个蒙特卡洛程序对$[0, 1]$中的$n$个值取平均。要使误差棒为$\pm 0.001$、风险为$10^{-6}$，由霍夫丁不等式，$n$必须多大？
:::
