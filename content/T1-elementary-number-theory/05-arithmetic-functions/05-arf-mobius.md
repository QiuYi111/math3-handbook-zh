---
title: 莫比乌斯反演
---

常数函数$\mathbf{1}$满足$\mathbf{1}(1) = 1$，所以它有狄利克雷逆。这个逆就是莫比乌斯函数。仅凭这一个事实，就能把关于因数的求和反过来。

::: proposition prop:arf-mobius-sum (所有因数上的μ之和)
对于每一个 $n \geq 1$，
$$
\sum_{d \mid n} \mu(d) = \begin{cases} 1 & \text{if } n = 1, \\ 0 & \text{if } n > 1. \end{cases}
$$
换句话说，$\mu * \mathbf{1} = \varepsilon$。
:::

::: proof
两边都是乘性函数，左边由@thm:arf-multiplicative-sum乘得。在素数幂$p^a$处（$a \geq 1$），左边等于$\mu(1) + \mu(p) = 1 - 1 = 0$，因为当$j \geq 2$时$\mu(p^j) = 0$。这与$\varepsilon(p^a) = 0$一致。
:::

对于直接观察，设$n > 1$有$r \geq 1$个不同的质因数。$n$的无平方因子约数是这些质因数的子集的乘积，其中$\binom{r}{j}$个这样的约数有$j$个因数。因此，总和为$\sum_j (-1)^j \binom{r}{j} = (1 - 1)^r = 0$。

::: theorem thm:arf-mobius-inversion (莫比乌斯反演)
设$f$和$g$为数论函数。则
$$
g(n) = \sum_{d \mid n} f(d) \ \text{ for all } n \quad \text{if and only if} \quad f(n) = \sum_{d \mid n} \mu(d) \, g(n/d) \ \text{ for all } n .
$$
:::

::: proof
左边的说法是$g = f * \mathbf{1}$，右边的说法是$f = g * \mu$。如果$g = f * \mathbf{1}$，则由@prop:arf-convolution-rules和@prop:arf-mobius-sum得$g * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f$。如果$f = g * \mu$，同理可得$f * \mathbf{1} = g * (\mu * \mathbf{1}) = g$。
:::

这个等价关系就是**莫比乌斯反演公式**。1832年，莫比乌斯在一篇关于级数反演的论文中提出了这个公式[@mobius1832]。只要一个量$g(n)$是较简单的量$f(d)$在$n$的所有因数$d$上的和，这个公式就能反推出$f$。@fig:arf-mobius给出了公式中用到的$\mu$的值。

::: figure fig:arf-mobius {fig=t1-arf-mobius width=0.95}
$n \leq 100$上的莫比乌斯函数：当$\mu(n) = 1$时向上画蓝色记号（31次），当$\mu(n) = -1$时向下画青色记号（30次），当$\mu(n) = 0$时画灰色圆点（39次）。橙线是累加和$M(n) = \mu(1) + \dots + \mu(n)$，它在这里始终介于$-4$和2之间。
:::

累加和$M(x) = \sum_{n \leq x} \mu(n)$称为梅滕斯函数。在图中它一直很小。$M(x)/x$趋于0这一命题，已知与素数定理等价，第十章陈述了素数定理。

::: proposition prop:arf-phi-mobius (用反演求欧拉函数)
对于每一个 $n \geq 1$，
$$
\varphi(n) = \sum_{d \mid n} \mu(d) \, \frac{n}{d} = n \prod_{p \mid n} \Big( 1 - \frac{1}{p} \Big) .
$$
:::

::: proof
由@thm:ord-sum-phi得$\mathrm{id} = \varphi * \mathbf{1}$，所以由@thm:arf-mobius-inversion得$\varphi = \mathrm{id} * \mu$。这就是要求的和。只有无平方因子的因数起作用，而它们就是$n$的素因数的子集的乘积。因此，这个和等于$n$乘以乘积$\prod_{p \mid n} (1 - 1/p)$的展开式。
:::

::: example ex:arf-mangoldt-inversion (用反演求冯·曼戈尔特函数)
设$n = p_1^{a_1} \cdots p_r^{a_r}$。满足$\Lambda(d) \neq 0$的因数$d$只有幂$p_i^j$（其中$1 \leq j \leq a_i$），每个都贡献$\log p_i$。所以
$$
\sum_{d \mid n} \Lambda(d) = \sum_{i=1}^{r} a_i \log p_i = \log n .
$$
由反演得$\Lambda(n) = \sum_{d \mid n} \mu(d) \log(n/d) = -\sum_{d \mid n} \mu(d) \log d$，其中最后一步用到了当$n > 1$时的$\sum_{d \mid n} \mu(d) \log n = 0$。第十章从这个恒等式出发。
:::

## 项链与不可约多项式

F1通过数珠串（@fig:necklaces）证明了费马小定理。莫比乌斯反演可以完成任意长度的这种计数。固定$a$种颜色。若串$s = (c_0, \dots, c_{n-1})$的$n$个旋转全都不同，就称它是本原的。

::: proposition prop:arf-irreducible-count (本原串与项链)
设$P_a(n)$为用$a$种颜色组成的长为$n$的本原串的个数。则
$$
\sum_{d \mid n} P_a(d) = a^n, \qquad P_a(n) = \sum_{d \mid n} \mu(d) \, a^{n/d} ,
$$
且$n$整除$P_a(n)$。商$P_a(n)/n$就是本原项链的个数，即本原串在旋转下分成的等价类个数。
:::

::: proof
设$s$是长为$n$的串。如果旋转$k$位后$s$保持不变（$0 < k \leq n$），就称$k$是$s$的一个周期。两个周期相加后模$n$，结果仍是周期或0。设$d$为最小周期。任取一个周期$k$除以$d$，余数仍是周期或0；它又小于$d$，所以只能是0。因此所有周期都是$d$的倍数；又因为$n$是一个周期，所以$d \mid n$。

所以$s$是块$(c_0, \dots, c_{d-1})$重复$n/d$次，而这个块是长度为$d$的原始字符串。反过来，每个长度为$d \mid n$的原始块重复后，得到的字符串的最小周期是$d$。按最小周期对所有$a^n$个字符串进行排序，得到第一个公式，而@thm:arf-mobius-inversion给出第二个公式。一个原始字符串的所有旋转都是原始的且互不相同，因此原始字符串被分成恰好$n$类。
:::

当$n = p$为素数时，公式给出$P_a(p) = a^p - a$，而$p \mid a^p - a$正是费马小定理。当$a = 2$、且$n = 1, \dots, 8$时，本原项链的个数依次为$2, 1, 2, 3, 6, 9, 18, 30$。例如，当$n = 4$时得到$(16 - 4)/4 = 3$：即$0001$、$0011$和$0111$所在的等价类。

相同的数字也适用于多项式。设$N_p(n)$为模素数$p$的次数为$n$的首一不可约多项式的个数。有限域中的一个定理（在A5中证明）指出，$x^{p^n} - x$是所有模$p$的、次数整除$n$的首一不可约多项式的乘积。比较次数可得$\sum_{d \mid n} d \, N_p(d) = p^n$，并由莫比乌斯反演得到
$$
N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) \, p^{n/d} = \frac{P_p(n)}{n} .
$$
所以，模$p$的$n$次不可约多项式的个数，与用$p$种颜色组成的长为$n$的本原项链的个数相同。模2时，4次不可约多项式有3个：$x^4 + x + 1$、$x^4 + x^3 + 1$和$x^4 + x^3 + x^2 + x + 1$。程序包`arith`的测试列出模2、3、5的所有低次首一多项式，去掉乘积，再把个数与公式比较。

## 乘积形式

莫比乌斯反演有一个乘法版本。如果$F$和$G$都取正值，那么对所有$n$有$G(n) = \prod_{d \mid n} F(d)$，当且仅当对所有$n$有$F(n) = \prod_{d \mid n} G(n/d)^{\mu(d)}$。取对数，并对$\log F$和$\log G$应用@thm:arf-mobius-inversion。第十章研究分圆多项式$\Phi_n(x)$，它由$x^n - 1 = \prod_{d \mid n} \Phi_d(x)$定义。乘积形式给出
$$
\Phi_n(x) = \prod_{d \mid n} \big( x^{n/d} - 1 \big)^{\mu(d)}, \qquad \text{so} \quad \Phi_6(x) = \frac{(x^6 - 1)(x - 1)}{(x^3 - 1)(x^2 - 1)} = x^2 - x + 1 .
$$

::: check chk:arf-mobius
1. 计算 $\sum_{d \mid 60} \mu(d)$ 和 $\sum_{d \mid 60} \mu(d) \, 60/d$。
2. 用@prop:arf-irreducible-count计算用2种颜色组成的长为6的本原项链的个数，并列出它们。
3. 计算模5的2次首一不可约多项式的个数，以及模3的3次首一不可约多项式的个数。
:::
