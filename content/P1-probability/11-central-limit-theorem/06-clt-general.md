---
title: 一般定理
---

矩生成函数证明适用于骰子、硬币、指数分布和泊松分布的随机变量，以及每个有界随机变量。它不适用于方差有限但尾部较重的分布，例如@pit:clt-mgf-exists中的帕累托分布。该定理对这些分布也成立。本节陈述该定理，说明证明中的改动，并介绍两种推广：具有不同分布的项，以及方差无限的项。

## 方差有限即可

::: theorem thm:clt (中心极限定理)
设$X_1, X_2, \ldots$为独立同分布的随机变量，其均值为$\mu$，方差为$\sigma^2$，其中$0 < \sigma^2 < \infty$。设$S_n = X_1 + \cdots + X_n$。则
$$ \frac{S_n - n\mu}{\sigma\sqrt n} \xrightarrow{d} Z , $$
其中$Z$为标准正态分布。分布函数在$\mathbb{R}$上的收敛是均匀的。
:::

::: lean thm:clt
:::

证明就是@thm:clt-mgf的证明，用特征函数
$$ \psi_Y(t) = \mathbb{E}\big[e^{itY}\big] = \mathbb{E}[\cos tY] + i \, \mathbb{E}[\sin tY] $$
代替矩生成函数。四个步骤的改动如下。

1. 对每个分布和每个实数$t$，函数$\psi_Y$都存在，因为$|e^{itY}| = 1$。不需要对尾部作任何条件。
2. 对于独立的$Y_i$，和的特征函数是乘积，理由与矩生成函数相同。
3. 若$\mathbb{E}[Y] = 0$且$\mathbb{E}[Y^2] = 1$，则$\psi_Y(s) = 1 - \frac{s^2}{2} + o(s^2)$。证明用到界$|e^{ix} - 1 - ix + \frac{x^2}{2}| \le \min(\frac{|x|^3}{6}, x^2)$和控制收敛定理，并且只需要二阶矩。
4. 标准正态分布具有 $\psi_Z(t) = e^{-t^2/2}$。莱维连续性定理指出，对每个实数 $t$，$\psi_{Z_n}(t) \to \psi_Z(t)$意味着 $Z_n \xrightarrow{d} Z$。

@lem:clt-exp-limit对复数$c_n$也成立，证明相同，步骤3给出$\psi_{Z_n}(t) = \psi_Y(\frac{t}{\sqrt n})^n \to e^{-t^2/2}$。复数期望的分析和勒维定理的证明见P3卷。比林斯利的书对两者都有介绍[@billingsley1995]。

完整证明见 Lean 库 Mathlib。那里的定理是`ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`，条件相同：独立、同分布，且有有限的二阶矩。其证明沿上述四步进行，用特征函数和列维连续性定理。该命题只除以$\sqrt n$，所以极限服从正态分布，方差为$\sigma^2$；@prop:clt-affine把它化为@thm:clt。@exr:clt-lean用到它，注释中给出了相关名称。

## 为何是正态分布

极限与$X_1$的分布无关。一个简短的论证表明：只要极限存在，它必为正态分布。设$Z_n$为$X_1, \ldots, X_n$的标准化和，$Z_n'$为$X_{n+1}, \ldots, X_{2n}$的标准化和。二者相互独立且同分布，并且
$$ Z_{2n} = \frac{Z_n + Z_n'}{\sqrt 2} . $$
若$Z_n$依分布收敛于$W$，则两边分别趋于$W$和$\frac{W + W'}{\sqrt2}$，其中$W'$是$W$的独立副本。所以极限具有这样的性质：$W$和$\frac{W + W'}{\sqrt 2}$同分布。标准正态分布具有这个性质：由@thm:mgf-sum-independent和@prop:mgf-normal，$\frac{W + W'}{\sqrt2}$的矩生成函数是$(e^{t^2/4})^2 = e^{t^2/2}$。在均值为0、方差为1的分布中，它是唯一具有这个性质的分布，@exr:clt-fixed-point对存在矩生成函数的分布证明了这一点。所以正态分布是“相加两个副本再缩放”这一操作唯一的不动点，而中心极限定理说，这个操作使每个方差有限的分布都移向它。

## 具有不同分布的项

测量误差、收入或植物高度的和，很少每一项都服从同一种分布。只要没有哪一项占和的大部分，定理仍成立。设$X_1, X_2, \ldots$相互独立，均值为$\mu_k$，方差有限为$\sigma_k^2$，且
$$ s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2 = \operatorname{Var}(S_n) . $$
1922年，林德伯格证明了下面的定理[@lindeberg1922]。假设对每个$\varepsilon > 0$，
$$ \frac{1}{s_n^2} \sum_{k=1}^n \mathbb{E}\big[(X_k - \mu_k)^2 \, \mathbf{1}\{|X_k - \mu_k| > \varepsilon s_n\}\big] \to 0 . $$ {#eq:clt-lindeberg}
则$\frac{S_n - \mathbb{E}[S_n]}{s_n} \xrightarrow{d} Z$。该条件说明：与$s_n$相比很大的项，只承担方差中很小的一部分。对独立同分布的变量，该条件成立，因为和是$\frac{1}{\sigma^2}\mathbb{E}[(X_1 - \mu)^2; |X_1 - \mu| > \varepsilon\sigma\sqrt n]$，它趋于0。如果所有$|X_k - \mu_k|$都不超过常数$C$且$s_n \to \infty$，那么只要$\varepsilon s_n > C$，每个指示量就是0，条件成立。李雅普诺夫1901年的条件更容易验证，并且能推出林德伯格条件：对某个$\delta > 0$，
$$ \frac{1}{s_n^{2+\delta}} \sum_{k=1}^n \mathbb{E}\big[|X_k - \mu_k|^{2+\delta}\big] \to 0 . $$
@exr:clt-lindeberg证明了这个蕴含关系。

::: example ex:clt-records (随机顺序的记录)
把数字$1, \ldots, n$随机排列。若第$k$位的数大于它前面的所有数，就称它为记录。设$I_k$为该事件的指示变量。前$k$个数中的最大值等可能地出现在这$k$个位置中的任何一个，所以$\mathbb{P}(I_k = 1) = \frac1k$。$I_k$相互独立。记录数$R_n = I_1 + \cdots + I_n$满足
$$ \mathbb{E}[R_n] = \sum_{k=1}^n \frac1k \approx \ln n + 0.58 , \qquad s_n^2 = \sum_{k=1}^n \frac1k\Big(1 - \frac1k\Big) \approx \ln n - 1.07 . $$
$I_k$的分布各不相同，但它们有界且$s_n \to \infty$。由林德伯格定理，$\frac{R_n - \ln n}{\sqrt{\ln n}}$近似服从标准正态分布。由@prop:clt-affine，可以把$\mathbb{E}[R_n]$和$s_n$换成$\ln n$和$\sqrt{\ln n}$，因为差值有界。对$n = 10^6$，均值为$14.4$，标准差为$3.6$：一百万个随机数中只有很少几个记录。
:::

## 方差无限

@thm:clt的条件接近必要条件。若方差无限，标准化就不存在，和的性状也会不同。

::: pitfall pit:clt-infinite-variance (重尾会破坏该定理)
设$X_1, X_2, \ldots$独立同分布，服从标准柯西分布（@def:cauchy-law），密度为$\frac{1}{\pi(1 + x^2)}$。它没有均值。其特征函数为$e^{-|t|}$，所以平均$\overline{X}_n$的特征函数为$(e^{-|t|/n})^n = e^{-|t|}$。于是对每个$n$，$\overline{X}_n$都服从标准柯西分布。一百万个柯西变量的平均值，分散程度和一个变量一样。用$\sqrt n$做任何中心化和缩放，都不会使$S_n$趋于正态。对于在$[1, \infty)$上、密度为$\alpha x^{-\alpha-1}$的帕累托分布，且$1 < \alpha < 2$，均值有限但方差无限。此时$S_n - n\mu$按$n^{1/\alpha}$的量级增长，比$\sqrt n$快，极限是一个偏斜的重尾分布。在城市规模或保险索赔金额这类重尾数据中，正态近似可能错得很厉害。
:::

$\frac{S_n - b_n}{a_n}$对独立同分布项的可能极限是稳定分布。正态分布是稳定指数为2的稳定分布；柯西分布的稳定指数为1。保罗·莱维和亚历山大·辛钦在20世纪30年代描述了全部稳定分布，P3卷会再次讲到它们。

::: check chk:clt-general
1. @thm:clt是否适用于在$[1, \infty)$上、密度为$3x^{-4}$的帕累托分布？@thm:clt-mgf是否适用？
2. 设$X_k$相互独立，服从$X_k = \pm k$，概率为$\frac12$。计算$s_n^2$，并用$\delta = 1$检验李雅普诺夫条件。
3. 设$X_1$服从均值为0、方差为1的正态分布，且对$k \ge 2$有$X_k = 0$。林德伯格条件成立吗？$\frac{S_n}{s_n}$是否服从正态分布？
:::
