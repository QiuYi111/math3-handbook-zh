---
title: 维塔利定理和谢夫引理
---

均匀可积性正是把依概率收敛转化为期望收敛的精确条件。

::: example ex:pexp-coin-mean (平均出现正面的比率)
设$\bar X_n$为公平硬币抛掷$n$次时正面的比例。P1的弱定律说，$\bar X_n \to \frac12$依概率成立。这些变量都被$1$控制，所以这个族是均匀可积的。按二项分布求和，平均距离$\mathbb{E}|\bar X_n - \frac12|$为

| $n$ | $\mathbb{E}\lvert \bar X_n - \frac12\rvert$ | 界$\frac{1}{2\sqrt{n}}$ | $\sqrt{n} \, \mathbb{E}\lvert \bar X_n - \frac12\rvert$ |
| --- | --- | --- | --- |
| $10$ | $0.1230$ | $0.1581$ | $0.3891$ |
| $100$ | $0.0398$ | $0.0500$ | $0.3979$ |
| $1000$ | $0.0126$ | $0.0158$ | $0.3988$ |

这个界限来自李雅普诺夫不等式，$\mathbb{E}|\bar X_n - \frac12| \le \sqrt{\operatorname{Var}(\bar X_n)} = \frac{1}{2\sqrt{n}}$。最后一列趋近于$\frac12 \sqrt{2/\pi} \approx 0.3989$，即标准正态分布$Z$的$\frac12 |Z|$的均值。这是第7章中心极限定理的作用。
:::

## 维塔利定理

N6 证明了有限测度空间上的维塔利定理（@thm:mct-vitali）。这里给出随机变量的形式，用依概率收敛来表述。当$\mathbb{E}|X_n - X| \to 0$时，我们记$X_n \to X$在$L^1$中；@sec:pexp-modes一般地定义了这种收敛方式。

::: theorem thm:pexp-vitali (维塔利收敛定理)
设$X_1, X_2, \ldots$为可积随机变量，且$X_n \to X$依概率成立。那么以下两条陈述等价：

1. 随机变量族$(X_n)$是均匀可积的；
2. $X$是可积的且$\mathbb{E}|X_n - X| \to 0$。

如果它们成立，那么$\mathbb{E}[X_n] \to \mathbb{E}[X]$。
:::

::: proof
我们证明了1蕴含2。其逆命题是@exr:pexp-vitali-converse。

首先，$X$是可积的。根据N6中的里斯定理（@prop:lsp-riesz-subsequence），一个子列$X_{n_k}$几乎处处收敛于$X$。由Fatou引理可知，$\mathbb{E}|X| \le \liminf_k \mathbb{E}|X_{n_k}| \le \sup_n \mathbb{E}|X_n|$，且由@prop:pexp-ui-forms知其为有限值。

接下来，固定$\varepsilon > 0$。族$(X_n)$和单个变量$X$都是一致可积的。因此，由@prop:pexp-ui-forms的第2部分可知，存在$\delta > 0$，使得对每个$n$和每个满足$\mathbb{P}(A) < \delta$的事件$A$，都有$\mathbb{E}[|X_n| \mathbf{1}_A] < \varepsilon$和$\mathbb{E}[|X| \mathbf{1}_A] < \varepsilon$。令$A_n = \{|X_n - X| > \varepsilon\}$，则
$$ \mathbb{E}|X_n - X| \le \varepsilon + \mathbb{E}\big[|X_n - X| \mathbf{1}_{A_n}\big] \le \varepsilon + \mathbb{E}\big[|X_n| \mathbf{1}_{A_n}\big] + \mathbb{E}\big[|X| \mathbf{1}_{A_n}\big] . $$
由于$X_n \to X$依概率成立，对每个足够大的$n$，都有$\mathbb{P}(A_n) < \delta$，于是右边小于$3\varepsilon$。最后，$|\mathbb{E}[X_n] - \mathbb{E}[X]| \le \mathbb{E}|X_n - X|$。
:::

由@prop:pexp-bounded-lp-ui的第2部分可知，Vitali定理包含控制收敛定理，而且它只需要依概率收敛。对于尖峰，$X_n \to 0$几乎必然成立，且$\mathbb{E}|X_n - 0| = 1$成立，所以正如@ex:pexp-ui-three-families所表明的，该族不是一致可积的。对于较小的尖峰，$\mathbb{E}|X_n| = 1/\sqrt{n} \to 0$成立，与定理的预言一致。

::: pitfall pit:pexp-vitali-means (收敛并不意味着一致可积)
$\mathbb{E}[X_n] \to \mathbb{E}[X]$比命题2弱。令$X_n = n \, \mathbf{1}\{U < 1/n\} - n \, \mathbf{1}\{U > 1 - 1/n\}$。则对每个$n$，$\mathbb{E}[X_n] = 0$，且$X_n \to 0$几乎必然成立，但$\mathbb{E}|X_n| = 2$：两个符号相反的尖峰在均值中相互抵消。对于非负变量，由下面的Scheffé引理，这种情况不会发生。
:::

## Scheffé的引理

对于非负变量，均值的收敛已经足够。同样的论证也适用于密度，此时它给出分布收敛的强形式。这两种形式都称为**Scheffé引理**。

::: proposition prop:pexp-scheffe (Scheffé引理)
1. 设$X_n \ge 0$，且$X_n \to X$几乎必然成立，$\mathbb{E}[X_n] \to \mathbb{E}[X] < \infty$。则$\mathbb{E}|X_n - X| \to 0$。
2. 设$\mu$是空间$S$上的测度，设$f_n$和$f$是关于$\mu$的概率密度，且$f_n \to f$$\mu$-几乎处处成立。则$\int |f_n - f| \, d\mu \to 0$，并且分布$P_n = f_n \mu$和$P = f \mu$满足
$$ \sup_{A} |P_n(A) - P(A)| = \frac12 \int |f_n - f| \, d\mu \to 0 . $$ {#eq:pexp-total-variation}
:::

::: proof
1. 由于 $|x| = 2x^+ - x$，我们有 $|X - X_n| = 2(X - X_n)^+ - (X - X_n)$。变量 $(X - X_n)^+$几乎必然地趋近于 $0$，且介于 $0$与 $X$之间，该区间是可积的。由控制收敛定理得 $\mathbb{E}[(X - X_n)^+] \to 0$。另外，由假设可知 $\mathbb{E}[X - X_n] \to 0$。因此 $\mathbb{E}|X - X_n| \to 0$。

2. 由$\int f_n \, d\mu = \int f \, d\mu = 1$可知，第一个结论就是测度空间$(S, \mu)$上的第1部分；其证明没有用到$\mu(S) = 1$，只用到$f$可积。对事件$A$，$P_n(A) - P(A) = \int_A (f_n - f) \, d\mu$。当$A = \{f_n > f\}$时，这个值最大，为$\int (f_n - f)^+ \, d\mu$。由$\int (f_n - f) \, d\mu = 0$，正部与负部的积分相等，各为$\frac12 \int |f_n - f| \, d\mu$。对$P(A) - P_n(A)$也有同样的上界。
:::

@eq:pexp-total-variation左边是$P_n$与$P$的总变差距离，如同P1第12章所述。它同时控制每一个事件的概率，因此比中心极限定理所提供的分布收敛要强得多。

::: example ex:pexp-scheffe-normal (两个正态分布)
均值为$\frac1n$、方差为$1$的正态分布的密度，在每一点都趋于标准正态密度。距离$\int |f_n - f| \, dx$为$2\big(2\Phi(\frac{1}{2n}) - 1\big)$，其中$\Phi$是标准正态分布函数。程序用这个公式计算它，也用中点法在$[-12, 12]$上划分$200\,000$个小区间计算；两者一致到$10^{-6}$。

| $n$ | $1$ | $2$ | $4$ | $8$ | $16$ |
| --- | --- | --- | --- | --- | --- |
| $\int \lvert f_n - f\rvert$ | $0.765850$ | $0.394825$ | $0.198953$ | $0.099671$ | $0.049860$ |

$n$较大时，距离约为$\frac{0.8}{n}$，因为$2\Phi'(0) \cdot 2 \cdot \frac{1}{2n} = \frac{2}{\sqrt{2\pi}} \cdot \frac1n \approx \frac{0.798}{n}$。
:::

::: example ex:pexp-scheffe-uniform (更长区间上的均匀分布)
设$f_n$是$[0, 1 + \frac1n]$上的均匀密度，$f$是$[0, 1]$上的均匀密度。则对每一点$x \neq 1$，$f_n \to f$成立。在$[0, 1]$上，$f - f_n = 1 - \frac{n}{n + 1} = \frac{1}{n + 1}$；在$(1, 1 + \frac1n]$上，$f_n - f = \frac{n}{n + 1}$。所以$\int |f_n - f| = \frac{1}{n + 1} + \frac1n \cdot \frac{n}{n + 1} = \frac{2}{n + 1}$，而事件$A = [0, 1]$满足$P(A) - P_n(A) = \frac{1}{n + 1}$，为距离的一半。
:::

::: check chk:pexp-vitali
1. 设$X_n = \bar X_n^2$为在$n$次公平抛掷中正面的比例$\bar X_n$。$\mathbb{E}[X_n]$收敛吗？若收敛，收敛到哪个值？
2. 设$X_n \ge 0$一致可积，且$X_n \to 0$依概率成立。证明$\mathbb{E}[X_n] \to 0$。
3. 在@ex:pexp-scheffe-uniform中，求$n = 9$的总变差距离。
:::
