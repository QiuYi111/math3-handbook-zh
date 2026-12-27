---
title: 学生t分布
---

对于正态样本，$\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$服从标准正态分布。当$\sigma$未知时，自然的做法是将其替换为$S$。新的比值不服从正态分布：$S$是随机的，有时远小于$\sigma$，从而使比值变大。戈塞特在都柏林的吉尼斯啤酒厂研究样本数量为四到十个的数据时遇到了这个问题，并于1908年[@student1908]解决了它。本节推导他的分布规律。

## 定义与密度

::: definition def:sdist-t ($t$ 定律)
设$Z$和$V$相互独立，$Z \sim \mathcal{N}(0, 1)$且$V \sim \chi^2(k)$。下面这个量的分布
$$ T = \frac{Z}{\sqrt{V / k}} $$
是具有$k$个自由度的**t分布**，也称为学生$t$定律。我们记作$T \sim t(k)$。
:::

::: lean def:sdist-t
:::

分母$\sqrt{V/k}$具有均方$\mathbb{E}[\frac{V}{k}] = 1$，当$k$较大时，它接近于1。当$k$较小时，它通常较小，此时$T$较大。

::: proposition prop:sdist-t-density ($t$定律的密度) {lean="none: Mathlib has no Student law and no density of a quotient of independent variables; the proof is long"}
分布$t(k)$的密度为
$$ f_k(t) = \frac{\Gamma\big(\frac{k + 1}{2}\big)}{\sqrt{k\pi} \, \Gamma\big(\frac{k}{2}\big)} \Big(1 + \frac{t^2}{k}\Big)^{-(k+1)/2} , \qquad t \in \mathbb{R} . $$ {#eq:sdist-t-density}
:::

::: proof
数对$(Z, V)$在$\mathbb{R} \times (0, \infty)$上的联合密度为$\varphi(z) g_k(v)$，其中$g_k$是@eq:sdist-chi-squared-density的密度，由$\chi^2(k)$给出。作变量变换，令$t = \frac{z}{\sqrt{v/k}}$和$w = v$。逆映射$z = t\sqrt{w/k}$、$v = w$是$\mathbb{R} \times (0, \infty)$上的双射，雅可比行列式为$\sqrt{w/k}$。根据@thm:jd-change-of-variables，数对$(T, W)$的密度为$\varphi(t\sqrt{w/k}) \, g_k(w) \sqrt{w/k}$。对$w$积分：
$$ f_k(t) = \frac{1}{\sqrt{2\pi k} \, 2^{k/2} \, \Gamma(k/2)} \int_0^\infty w^{\frac{k+1}{2} - 1} \exp\Big(-\frac{w}{2}\Big(1 + \frac{t^2}{k}\Big)\Big) \, dw . $$
取$a = \frac{k+1}{2}$和$c = \frac12(1 + \frac{t^2}{k})$，伽马积分$\int_0^\infty w^{a-1}e^{-cw} \, dw = \Gamma(a)c^{-a}$给出$\Gamma(\frac{k+1}{2}) \, 2^{(k+1)/2} (1 + \frac{t^2}{k})^{-(k+1)/2}$。2的幂次化简后剩下$\frac{\sqrt 2}{\sqrt{2\pi k}} = \frac{1}{\sqrt{k\pi}}$，即@eq:sdist-t-density。
:::

密度关于0对称，呈钟形，但其尾部衰减如同$|t|^{-(k+1)}$，而非如同$e^{-t^2/2}$。因此，$\mathbb{E}[|T|^r]$仅在$r < k$时为有限值。对于$k > 2$，$Z$与$V$的独立性以及伽马分布的值$\mathbb{E}[\frac1V] = \frac{1}{k - 2}$给出
$$ \operatorname{Var}(T) = k \, \mathbb{E}[Z^2] \, \mathbb{E}\Big[\frac1V\Big] = \frac{k}{k - 2} . $$
当$k = 1$时，@eq:sdist-t-density中的常数为$\frac{\Gamma(1)}{\sqrt\pi \, \Gamma(1/2)} = \frac1\pi$，且$f_1(t) = \frac{1}{\pi(1 + t^2)}$：分布$t(1)$就是P1中的柯西分布（@def:cauchy-law），它没有均值。在另一端，$t(k)$趋近于$\mathcal{N}(0, 1)$。

::: corollary cor:sdist-t-limit ($t$律趋近于正态律)
设$T_k \sim t(k)$。则对每个实数$x$，当$k \to \infty$时，$\mathbb{P}(T_k \le x) \to \Phi(x)$。
:::

::: proof
给定$V = v$时，变量$Z$仍服从标准正态分布，因此由塔式法则（@thm:tower-rule）得$\mathbb{P}(T_k \le x) = \mathbb{E}[\Phi(x\sqrt{V/k})]$。固定$x$和$\varepsilon > 0$，取满足$|\Phi(x\sqrt u) - \Phi(x)| < \varepsilon$对$|u - 1| < \delta$成立的$\delta > 0$。对每个$u$，差值至多为1，所以由切比雪夫不等式（@thm:chebyshev-inequality）及$\operatorname{Var}(\frac Vk) = \frac2k$，
$$ |\mathbb{P}(T_k \le x) - \Phi(x)| \le \varepsilon + \mathbb{P}\Big(\Big|\frac Vk - 1\Big| \ge \delta\Big) \le \varepsilon + \frac{2}{k\delta^2} , $$
当$k$足够大时，这小于$2\varepsilon$。
:::

::: lean cor:sdist-t-limit
:::

@fig:sdist-t-densities比较了这些密度。在中间部分，当$k \ge 10$时各曲线很接近。在尾部，它们相差很多倍，正如右图的对数尺度所示。尾部$\mathbb{P}(T > 3)$在$k = 1$时为0.102，在$k = 3$时为0.0288，在$k = 10$时为0.0067，正态分布为0.00135。

::: figure fig:sdist-t-densities {fig=p2-sdist-t-densities width=1}
左图：$t(1)$、$t(3)$、$t(10)$和$\mathcal{N}(0, 1)$的密度。$t$分布的密度在0处较低，在尾部较高。右图：对数尺度下$0 \le x \le 6$上的上尾$\mathbb{P}(T > x)$。正态分布的尾部按$e^{-x^2/2}$衰减，$t(k)$的尾部按$x^{-k}$衰减。
:::

## 学生化均值

::: corollary cor:sdist-t-normal-sample (正态样本的学生化均值)
设$X_1, \ldots, X_n$是相互独立同分布的$\mathcal{N}(\mu, \sigma^2)$，其分布为$n \ge 2$。则
$$ \frac{\sqrt n \, (\overline{X} - \mu)}{S} \sim t(n - 1) . $$ {#eq:sdist-studentized}
:::

::: proof
令$Z = \frac{\sqrt n(\overline{X} - \mu)}{\sigma}$，$V = \frac{(n - 1)S^2}{\sigma^2}$。由@thm:sdist-normal-sample知，$Z \sim \mathcal{N}(0, 1)$且$V \sim \chi^2(n - 1)$；而且它们相互独立，因为$Z$是$\overline{X}$的函数，$V$是$S^2$的函数。所以$\frac{Z}{\sqrt{V/(n-1)}} \sim t(n - 1)$。在这个比值中，$\sigma$被约去：
$$ \frac{Z}{\sqrt{V/(n - 1)}} = \frac{\sqrt n(\overline{X} - \mu)/\sigma}{S/\sigma} = \frac{\sqrt n(\overline{X} - \mu)}{S} . $$
:::

::: lean cor:sdist-t-normal-sample
:::

@eq:sdist-studentized中的量称为**学生化均值**：均值的误差除以它的估计标准误$\frac{S}{\sqrt n}$。其分布不依赖于$\mu$或$\sigma$，因此它是第5章和第6章的枢轴量。设上分位点$t_{k,\alpha}$由$\mathbb{P}(T > t_{k,\alpha}) = \alpha$对$T \sim t(k)$定义，利用分布的对称性，
$$ \mathbb{P}\Big(\Big|\frac{\sqrt n(\overline{X} - \mu)}{S}\Big| \le t_{n-1,\alpha/2}\Big) = 1 - \alpha . $$
当$k = 1, 2, 5, 30, 100$时，$t_{k,0.025}$的值分别为12.706、4.303、2.571、2.042和1.984，且如@cor:sdist-t-limit所述，它们减小到$z_{0.025} = 1.960$。

::: example ex:sdist-sleep (学生睡眠数据)
前言讲述了戈塞特在1908年使用的数据。十名患者服用一种药物时比服用另一种药物平均多睡1.58小时，十个差值的标准差为$s = 1.23$小时。如果两种药物作用相同，这些差值就是来自$\mathcal{N}(0, \sigma^2)$的样本，由@cor:sdist-t-normal-sample知，学生化均值
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.23} = 4.06 $$
是一个$t(9)$的值。在$T \sim t(9)$下，$|T| \ge 4.06$的概率为0.0028，因此这种差异很难用偶然来解释。正态分布会给出$\mathbb{P}(|Z| \ge 4.06) \approx 0.00005$，小五十倍：只有十个数值时，正态分布夸大了证据。
:::

::: check chk:sdist-t
1. 设 $T \sim t(10)$。使用 $t_{10,0.025} = 2.228$ 求得 $\mathbb{P}(-2.228 \le T \le 2.228)$ 和 $\mathbb{P}(T < -2.228)$。
2. 兰兰测量了9个瓶子：$\overline{x} = 502.1$毫升和$s = 2.4$毫升。计算$\mu = 500$的学生化均值，并与$t_{8,0.025} = 2.306$比较。
3. $t(2)$为何没有方差，尽管它有均值？
:::
