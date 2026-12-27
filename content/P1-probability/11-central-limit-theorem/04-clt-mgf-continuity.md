---
title: 矩生成函数与极限
---

棣莫弗和拉普拉斯的证明使用了精确的二项概率。对于一般随机变量的和，$S_n$的分布律是$n$个分布律的卷积，而且没有现成的公式。第 9 章介绍了一个工具，可以把独立随机变量的和变成乘积：矩生成函数$M_X(t) = \mathbb{E}[e^{tX}]$（@def:mgf）；当$X$和$Y$独立时有$M_{X+Y} = M_X M_Y$（@thm:mgf-sum-independent）。$n$个相同因子的乘积是一个幂，而幂的极限我们可以计算。还缺一个定理，把矩生成函数的收敛转化为依分布收敛。

## 连续性定理

::: theorem thm:mgf-continuity (矩生成函数的连续性定理)
设$Z, Z_1, Z_2, \ldots$为随机变量，设$t_0 > 0$。假设$M_Z(t)$及每一个$M_{Z_n}(t)$在$|t| < t_0$处有限，且
$$ M_{Z_n}(t) \to M_Z(t) \quad \text{for each } t \in (-t_0, t_0) . $$
则$Z_n \xrightarrow{d} Z$。
:::

::: lean thm:mgf-continuity
:::

证明需要分布函数的一个紧性定理，即赫利选择定理，它属于第 P3 卷的内容。柯蒂斯于 1942 年给出了这个定理[@curtiss1942]，比林斯利的书中有完整证明[@billingsley1995]。下面说明它的两个思路。

1. 没有质量逃逸。固定$0 < s < t_0$。对$e^{sZ_n}$和$e^{-sZ_n}$应用马尔可夫不等式，得到
$$ \mathbb{P}(|Z_n| \ge a) \le e^{-sa} \big(M_{Z_n}(s) + M_{Z_n}(-s)\big) . $$
括号收敛，因此在$n$处有界。于是对于大的$a$，$\mathbb{P}(|Z_n| \ge a)$很小，且在$n$上一致成立。
2. 每个极限都相同。赫利定理表明，对$Z_n$的任一子列，都存在一个进一步子列，依分布收敛到某个随机变量$W$。第 1 步说明$W$是正常随机变量，在$\pm\infty$处没有质量，且在 0 附近有$M_W = M_Z$。由矩生成函数的唯一性定理（@thm:mgf-uniqueness），$W$具有$Z$的分布。如果一个数列的每个子列都有一个进一步子列收敛到$L$，那么这个数列本身收敛到$L$。把这一结论用到$F_{Z_n}(x)$上，其中$x$是$F_Z$的每个连续点。

该定理也成立于使用特征函数$\mathbb{E}[e^{itX}]$而非矩生成函数的情形，此时无需有限性条件。这个版本称为莱维连续性定理，@sec:clt-general中使用了它。

## 幂的极限

$n$个独立同分布随机变量之和的矩生成函数是一个$n$次幂。它的极限来自@prop:elem-exp-limit的一个小推广。

::: lemma lem:clt-exp-limit (底数变化时的幂)
设$c_n$为实数，且$c_n \to c$成立。则$\big(1 + \frac{c_n}{n}\big)^n \to e^c$。
:::

::: proof
对于较大的 $n$，有 $|c_n| < \frac n2$，因此 $1 + \frac{c_n}{n} > \frac12$成立，对数得以定义。对于 $|y| \le \frac12$，函数 $\ln(1 + y)$的泰勒展开给出 $|\ln(1 + y) - y| \le y^2$。结合 $y = \frac{c_n}{n}$，
$$ \Big| n \ln\Big(1 + \frac{c_n}{n}\Big) - c_n \Big| \le \frac{c_n^2}{n} \to 0 , $$
因为$c_n$有界。所以$n \ln(1 + \frac{c_n}{n}) \to c$，且指数函数是连续的。
:::

::: lean lem:clt-exp-limit
:::

由级数$\ln(1 + y) - y = -\frac{y^2}{2} + \frac{y^3}{3} - \cdots$可得关于$|\ln(1 + y) - y| \le y^2$在$|y| \le \frac12$时的界。除第一项外，各项的绝对值至多为$\frac{y^2}{2}(|y| + |y|^2 + \cdots) \le \frac{y^2}{2}$。

## 两个例子

::: example ex:clt-poisson-normal (一个具有大均值的泊松变量)
设$X_\lambda$服从泊松分布，其均值为$\lambda$（@def:poisson），且设$Z_\lambda = \frac{X_\lambda - \lambda}{\sqrt\lambda}$。$X_\lambda$的矩生成函数为$\exp(\lambda(e^t - 1))$，所以
$$ \ln M_{Z_\lambda}(t) = -t\sqrt\lambda + \lambda\big(e^{t/\sqrt\lambda} - 1\big) = -t\sqrt\lambda + \lambda\Big(\frac{t}{\sqrt\lambda} + \frac{t^2}{2\lambda} + \frac{t^3}{6\lambda^{3/2}} + \cdots\Big) = \frac{t^2}{2} + \frac{t^3}{6\sqrt\lambda} + \cdots . $$
当$\lambda \to \infty$时，右边趋于$\frac{t^2}{2}$，即标准正态分布的矩生成函数的对数（@prop:mgf-normal）。由连续性定理得$Z_\lambda \xrightarrow{d} Z$。因此，均值较大的泊松计数近似服从正态分布。这一点也可由中心极限定理推出，因为均值为$n$的泊松变量是$n$个均值为 1 的独立泊松变量之和。
:::

::: example ex:clt-binomial-poisson (泊松极限再次出现)
用同样的方法可以得到二项分布的泊松极限（@thm:poisson-limit）。设$S_n$服从参数为$n$和$\frac{\lambda}{n}$的二项分布。它的矩生成函数为
$$ M_{S_n}(t) = \Big(1 + \frac{\lambda(e^t - 1)}{n}\Big)^n \to \exp\big(\lambda(e^t - 1)\big) $$
由@lem:clt-exp-limit得，其中常数$c_n = \lambda(e^t - 1)$。它的极限是均值为$\lambda$的泊松分布的矩生成函数，因此$S_n$依分布收敛到该分布。这里极限是离散的。这里的缩放与中心极限定理不同：$p$随$n$变化，且$S_n$没有得到标准化。
:::

::: pitfall pit:clt-mgf-exists (并非每个分布都有矩生成函数)
连续性定理要求矩生成函数在 0 附近有限。许多分布没有这样的矩生成函数。柯西分布（@def:cauchy-law）对每个$t \ne 0$都有$\mathbb{E}[e^{tX}] = \infty$；密度为$3x^{-4}$（$x \ge 1$）的帕累托分布也是如此，尽管后者的方差有限。对这类分布，下一节的证明不适用。特征函数总是存在的，因为$|e^{itX}| = 1$，而它消除了这个问题。
:::

::: check chk:clt-mgf-continuity
1. 设$Z_n$在$[-\frac1n, \frac1n]$上服从均匀分布。计算$M_{Z_n}(t)$及其极限。连续性定理说明了什么？
2. 使用@lem:clt-exp-limit求$\lim_{n \to \infty} \big(1 - \frac{2}{n} + \frac{1}{n^2}\big)^n$。
3. 为什么密度为$3x^{-4}$（定义在$[1, \infty)$上）的帕累托分布方差有限，却没有矩生成函数？
:::
