---
title: 一致可积性
---

上一节测量了某水平面以上的质量$K$。对于一个可积变量，当$K$增大时，该质量趋于$0$。对于一族函数，我们要求它对所有成员以相同速率趋于$0$。

::: example ex:pexp-ui-three-families (三族变量的尾部均值)
取三族由$n \ge 1$索引的变量族：尖峰$n \, \mathbf{1}\{U < 1/n\}$、较小的尖峰$\sqrt{n} \, \mathbf{1}\{U < 1/n\}$，以及满足$\mathbb{P}(X_n > x) = x^{-a}$（$x \ge 1$）的帕累托变量，其中$a = 1 + 1/n$。对于$n = 1, 2, 4, \ldots, 1024$，程序用种子$10$、$11$和$12$抽取$X_n$的$200\,000$个值，并取这$n$个值中最大的尾部均值$\mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$。精确值列在方括号中。

| $K$ | 尖峰 | 较小的尖峰 | 帕累托 |
| --- | --- | --- | --- |
| $1$ | $1.019$ ($1$) | $0.706$ ($0.707$) | $16.210$ ($1025.0$) |
| $4$ | $1.019$ ($1$) | $0.176$ ($0.177$) | $14.819$ ($1023.6$) |
| $16$ | $1.019$ ($1$) | $0.045$ ($0.044$) | $13.443$ ($1022.2$) |
| $64$ | $1.019$ ($1$) | $0.000$ ($0$) | $12.072$ ($1020.8$) |

对于尖峰部分，尾部均值在$X_n$达到$1$，只要$n > K$成立，因此最大的那个值保持在$1$。对于较小的尖峰，其尾部均值在$1/\sqrt{n}$达到$\sqrt{n} > K$，且最大的那个值呈$1/K$下降。帕累托变量的均值为$a/(a - 1) = n + 1$，其在$K \ge 1$处的尾部均值为$(n + 1) K^{-1/n}$，对于$n = 1024$而言，该值接近$1025$。模拟只能观察到其一小部分，正如@pit:pexp-ui-simulation所解释的那样。
:::

## 定义与一个判别法

随机变量族$(X_i)_{i \in I}$是均匀可积的，如果下面这个条件成立：
$$ \lim_{K \to \infty} \, \sup_{i \in I} \, \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] = 0 . $$ {#eq:pexp-ui}
这是概率空间上 N6（@def:mct-uniformly-integrable）的定义。@ex:pexp-ui-three-families中的第一族不是均匀可积的，第二族是，第三族不是。@fig:pexp-ui画出最大的尾部均值关于$K$的曲线。

::: figure fig:pexp-ui {fig=p3-pexp-ui width=0.8}
最大的尾部均值$\sup_n \mathbb{E}[|X_n| \mathbf{1}\{|X_n| > K\}]$关于水平$K$的曲线。对于尖峰$n \, \mathbf{1}\{U < 1/n\}$，它保持在$1$。对于较小的尖峰$\sqrt{n} \, \mathbf{1}\{U < 1/n\}$，它按$1/K$下降。对于一个指数变量，它是$(K + 1) e^{-K}$。这些点是@ex:pexp-ui-three-families的模拟值。
:::

::: algorithm alg:pexp-ui-tail (经验尾均值)
输入：随机变量$X$的一个样本$x_1, \ldots, x_m$，以及水平$K \ge 0$。

1. 填入$s = 0$。
2. 对每个从$1$到$m$的$j$：如果$|x_j| > K$，就把$|x_j|$加到$s$上。
3. 返回 $s / m$，即 $\mathbb{E}[|X| \mathbf{1}\{|X| > K\}]$ 的估计值。

要检验一个随机变量族，对每个成员和每个水平都运行一遍，然后取所有成员中的最大值。
:::

```go file=examples/P3/integrability/integrability.go region=uitail
s := 0.0
for _, x := range xs {
    if a := math.Abs(x); a > k {
        s += a
    }
}
return s / float64(len(xs))
```

::: pitfall pit:pexp-ui-simulation (模拟无法看到重尾)
满足$n = 1024$的帕累托变量均值为$1025$，但均值的一半来自大于$2^{1024}$的值，约为$10^{308}$，其概率为$2^{-1025}$。实际大小的样本不可能包含这样的值，所以样本均值远小于真实均值。经验尾部均值只是一种检验，不是证明：均匀可积性来自一个界，如下面的命题所示。
:::

## 两种等价形式

定义@eq:pexp-ui使用了每个$X_i$的较大值。一个等价的形式改用小事件，通常更容易验证。

::: proposition prop:pexp-ui-forms (均匀可积性的两种形式)
随机变量族$(X_i)_{i \in I}$是均匀可积的，当且仅当以下两条都成立：

1. 它在$L^1$中有界：$\sup_i \mathbb{E}|X_i| < \infty$；
2. 它是一致绝对连续的：对于每一个$\varepsilon > 0$，存在$\delta > 0$，使得$\mathbb{P}(A) < \delta$蕴含$\mathbb{E}\big[|X_i| \mathbf{1}_A\big] < \varepsilon$，对每个$i$成立。
:::

::: proof
假设这个族是均匀可积的。对每个事件$A$、每个$i$和每个$K$，
$$ \mathbb{E}\big[|X_i| \mathbf{1}_A\big] \le K \, \mathbb{P}(A) + \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] . $$
取$A = \Omega$，并取一个$K$，使得尾部均值的上确界至多为$1$，就得到第1条。对于第2条，取$K$，使所有尾部均值都低于$\varepsilon / 2$，并令$\delta = \varepsilon / (2K)$。

反之，假设1和2成立，并设$C = \sup_i \mathbb{E}|X_i|$。固定$\varepsilon > 0$，从第2条中取$\delta$。由马尔可夫不等式，当$K > C / \delta$时，对每个$i$都有$\mathbb{P}(|X_i| > K) \le C / K < \delta$。对$A = \{|X_i| > K\}$应用第2条，就对每个$i$得到低于$\varepsilon$的尾部均值。
:::

只有第1条而缺少第2条是不够的：对每个$n$，尖峰都有$\mathbb{E}|X_n| = 1$。对这些尖峰，第2条不成立，因为$A = \{U < 1/n\}$的概率是$1/n$，且$\mathbb{E}[X_n \mathbf{1}_A] = 1$。

## 充分条件

::: proposition prop:pexp-bounded-lp-ui (均匀可积的充分条件)
1. 一个有限的可积随机变量族是均匀可积的。
2. 如果对每个$i$都有$|X_i| \le Y$，且$\mathbb{E}[Y] < \infty$，那么$(X_i)$是均匀可积的。
3. 若$\sup_i \mathbb{E}|X_i|^p < \infty$对某些$p > 1$成立，则$(X_i)$是均匀可积的。
:::

::: proof
对单个可积变量$Y$，当$K \to \infty$时，$Y \mathbf{1}\{Y > K\} \to 0$几乎必然成立，并且它被$Y$控制，所以由控制收敛定理得$\mathbb{E}[Y \mathbf{1}\{Y > K\}] \to 0$。取有限族中的最大值就得到第1条。对于第2条，$|X_i| \mathbf{1}\{|X_i| > K\} \le Y \mathbf{1}\{Y > K\}$，所以每个尾部均值至多是$Y$的尾部均值。对于第3条，在事件$\{|X_i| > K\}$上，有$|X_i| \le |X_i|^p / K^{p - 1}$，所以
$$ \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] \le \frac{\sup_j \mathbb{E}|X_j|^p}{K^{p - 1}} \to 0 . $$
:::

较小的尖峰满足$\mathbb{E}[X_n^2] = n \cdot \frac1n = 1$，所以第3条以$p = 2$适用，得到的界是$1/K$，即@fig:pexp-ui中的速率。尖峰只在$L^1$中有界，而$p = 1$不够。

## 德·拉·瓦尔·普桑准则

第3条把$|x|^p$换成一个比$|x|$增长更快的函数。每个这样的函数都适用，而均匀可积的族总存在这样一个函数。这就是**de la Vallée Poussin准则**。

::: theorem thm:pexp-vallee-poussin (de la Vallée Poussin 准则)
随机变量族$(X_i)_{i \in I}$是均匀可积的，当且仅当存在函数$G : [0, \infty) \to [0, \infty)$，满足当$x \to \infty$时$G(x)/x \to \infty$，并且
$$ \sup_{i \in I} \mathbb{E}\big[G(|X_i|)\big] < \infty . $$
函数$G$可以选为凸且非减的。
:::

::: proof
我们证明“如果”部分。“仅当”部分（取凸函数$G$）见@exr:pexp-vallee-poussin-converse。设$C = \sup_i \mathbb{E}[G(|X_i|)]$，并固定$M > 0$。选取$K$，使得对每个$x > K$都有$G(x) \ge M x$。在事件$\{|X_i| > K\}$上，有$|X_i| \le G(|X_i|)/M$，所以
$$ \mathbb{E}\big[|X_i| \mathbf{1}\{|X_i| > K\}\big] \le \frac{\mathbb{E}[G(|X_i|)]}{M} \le \frac{C}{M} $$
对每个$i$。由于$M$是任意的，尾部均值一致地趋于$0$。
:::

@fig:pexp-vallee-poussin展示了对两族尖峰的检验。对于$G(x) = x \log(1 + x)$，尖峰$n \, \mathbf{1}\{U < 1/n\}$给出$\mathbb{E}[G(X_n)] = \log(1 + n)$，它是无界的。该准则还说明：对这个族，不存在满足$G(x)/x \to \infty$的函数$G$能使其均值有界。较小的尖峰用$G(x) = x^2$就通过了检验。

::: figure fig:pexp-vallee-poussin {fig=p3-pexp-vallee-poussin width=1.0 panels=2}
de la Vallée Poussin 准则。(a) 测试函数$G(x) = x \log(1 + x)$和$G(x) = x^2$位于直线$y = x$上方，且$G(x)/x \to \infty$。(b) 均值$\mathbb{E}[G(X_n)]$关于$n$的曲线：尖峰$n \, \mathbf{1}\{U < 1/n\}$（取$G(x) = x \log(1 + x)$）的值为$\log(1 + n)$，它在增长；较小尖峰$\sqrt{n} \, \mathbf{1}\{U < 1/n\}$（取$G(x) = x^2$）的值为$1$。
:::

::: check chk:pexp-ui
1. 函数族$X_n = \log(n) \, \mathbf{1}\{U < 1/n\}$、$n \ge 2$是否一致可积？你用了哪个命题？
2. 设$X_n$服从正态分布，均值为$0$，方差为$\sigma_n^2 \le 4$。证明$(X_n)$是均匀可积的。
3. 对单个变量$X$，若$|X| \le 3$，求@prop:pexp-ui-forms第2条中的$\delta$。
:::
