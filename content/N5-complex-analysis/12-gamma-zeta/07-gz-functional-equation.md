---
title: 函数方程
---

黎曼在1859年的论文[@riemann1859]中将$\zeta$延拓到整个复平面。他给出了两个证明，本节采用第二个证明。该证明使用了雅可比theta函数和伽马积分，并给出了函数方程，将$\zeta(s)$与$\zeta(1 - s)$联系起来。

## θ函数

::: definition def:gz-theta (θ函数)
对于$t > 0$，**theta函数**是
$$ \theta(t) = \sum_{n = -\infty}^{\infty} e^{-\pi n^2 t} = 1 + 2 \sum_{n = 1}^{\infty} e^{-\pi n^2 t} . $$ {#eq:gz-theta}
:::

::: lean def:gz-theta
:::

级数收敛很快，且同一个级数在半平面$\operatorname{Re} t > 0$上定义了一个全纯函数$t$。雅可比将其写成变量$\tau = it$的形式，表示为$\sum e^{\pi i n^2 \tau}$，其中$\operatorname{Im} \tau > 0$。当$t \to \infty$时，有$\theta(t) \to 1$。当$t \to 0^+$时，它会增长，下个结果说明了增长方式。

::: proposition prop:gz-theta (theta 的变换)
对于每一个 $t > 0$，
$$ \theta\Big( \frac1t \Big) = \sqrt t \, \theta(t) . $$ {#eq:gz-theta-transform}
:::

::: lean prop:gz-theta
:::

证明使用了傅里叶分析中的泊松求和公式，由N8证明，并利用高斯函数$e^{-\pi x^2}$是其自身的傅里叶变换这一事实。第二个事实是一个围道积分，而@exr:gz-theta-proof给出了详细内容。@fig:gz-theta展示了该恒等式。

::: figure fig:gz-theta {fig=n5-gz-theta width=0.5}
θ函数$\theta(t)$对应$0.2 \le t \le 3$（实线），函数$\theta(1/t)$（深色），以及对应值$\sqrt t \, \theta(t)$的点，这些点位于第二条曲线上。两条曲线在$t = 1$处相交，此处$\theta(1) = \pi^{1/4}/\Gamma(\frac34) = 1.0864$。
:::

## 黎曼积分与函数方程

对于$\operatorname{Re} s > 0$和$n \ge 1$，在@eq:gz-euler-integral中作变量代换$u = \pi n^2 t$得到
$$ \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \frac{1}{n^s} = \int_0^\infty e^{-\pi n^2 t} \, t^{s/2 - 1} \, dt . $$
设 $\psi(t) = \sum_{n \ge 1} e^{-\pi n^2 t} = \frac12 (\theta(t) - 1)$。对于 $\operatorname{Re} s > 1$，我们将这些恒等式在 $n$上求和。模的积分之和为有限值，因此可以交换求和与积分的顺序，且
$$ \Lambda(s) = \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \, \zeta(s) = \int_0^\infty \psi(t) \, t^{s/2 - 1} \, dt . $$ {#eq:gz-riemann-integral}
函数$\Lambda$是完全ζ函数。@eq:gz-theta-transform给出$\psi(1/t) = \sqrt t \, \psi(t) + \frac12 (\sqrt t - 1)$。在积分区间$(0, 1)$上作代换$t = 1/u$，然后使用该关系。含有$\frac12 (\sqrt u - 1)$的项积分后得到$\frac{1}{s - 1} - \frac1s$，因此
$$ \Lambda(s) = \frac{1}{s - 1} - \frac{1}{s} + \int_1^\infty \psi(t) \big( t^{s/2} + t^{(1 - s)/2} \big) \frac{dt}{t} . $$ {#eq:gz-lambda}
对于$t \ge 1$，$0 < \psi(t) \le \sum_{n \ge 1} e^{-\pi n t} \le 2 e^{-\pi t}$。因此最后一个积分对每一个$s$都收敛，且在紧集上一致收敛，是$s$的整函数，如同@prop:gz-gamma-holomorphic的证明所示。

::: theorem thm:gz-functional-equation (函数方程)
函数$\Lambda$可延拓为在$\mathbb C$上的亚纯函数，仅在$0$和$1$处有简单极点，留数分别为$-1$和$1$，且
$$ \Lambda(s) = \Lambda(1 - s) . $$ {#eq:gz-functional-equation}
zeta 函数可延拓为在 $\mathbb C$ 上的亚纯函数，其唯一的极点是位于 $1$ 的一阶极点。对每一个 $s \ne 0, 1$，
$$ \zeta(1 - s) = 2 \, (2\pi)^{-s} \cos\Big( \frac{\pi s}{2} \Big) \, \Gamma(s) \, \zeta(s) . $$ {#eq:gz-asymmetric}
:::

::: proof
@eq:gz-lambda右边在$\mathbb C$上是亚纯函数，具有所述极点。当$s$被$1 - s$替代时，其值不变。它与$\Lambda$在$\operatorname{Re} s > 1$上一致，因此根据@thm:cif-identity中的恒等定理，在连通集$\mathbb C \setminus \{0, 1\}$上，它是$\Lambda$的唯一解析延拓。

接下来，$1/\Gamma$由@cor:gz-gamma-no-zeros可知是整函数，因此$\zeta(s) = \pi^{s/2} \Lambda(s) / \Gamma(\frac s2)$在$\mathbb C$上是亚纯函数。在$s = 0$处，$\Lambda$的单极点与$\Gamma(\frac s2)$的单极点相遇，因此$\zeta$在此处是全纯的。它的唯一极点位于$1$。

对于@eq:gz-asymmetric，将@eq:gz-functional-equation写成$\zeta(1 - s) = \pi^{1/2 - s} \, \Gamma(\frac s2) \, \zeta(s) / \Gamma(\frac{1 - s}{2})$。在$z = \frac{1 - s}{2}$处应用反射公式@eq:gz-reflection，得到$1/\Gamma(\frac{1 - s}{2}) = \Gamma(\frac{1 + s}{2}) \cos(\frac{\pi s}{2}) / \pi$。然后在$z = \frac s2$处应用@thm:gz-duplication，得到$\Gamma(\frac s2) \Gamma(\frac{s + 1}{2}) = 2^{1 - s} \sqrt\pi \, \Gamma(s)$，各因子合并后得到@eq:gz-asymmetric。
:::

::: lean thm:gz-functional-equation
:::

## 在整数处的值

在$s = 0$处，$\Lambda(s) \sim -\frac1s$且$\Gamma(\frac s2) \sim \frac2s$，因此$\zeta(0) = -\frac12$。在$s = -2k$处（其中$k \ge 1$），函数$1/\Gamma(\frac s2)$有一个简单零点，而$\Lambda(-2k) = \Lambda(1 + 2k)$有限且非零。所以$\zeta$在$-2, -4, -6$以及所有负偶整数处都有简单零点。这些是平凡零点。@fig:gz-zeta-real展示了它们。

::: figure fig:gz-zeta-real {fig=n5-gz-zeta-real width=0.82}
(a) 实轴上的ζ函数，从$-10$到$10$，在$-3$和$4$处断开，极点在$1$，且$\zeta(0) = -\frac12$和$\zeta(2) = \frac{\pi^2}{6} = 1.645$。(b) 值$100 \, \zeta(x)$，其中$-10 \le x \le 0$，平凡零点在$-2, -4, -6, -8$和$-10$。相邻两个平凡零点之间的极值很小：$0.0092$在$-2.72$附近，$-0.0040$在$-4.94$附近，$0.0042$在$-7.08$附近，$-0.0079$在$-9.17$附近。
:::

在偶数整数$2k \ge 2$处，由@prop:laur-bernoulli的伯努利数给出这些值。对于$|z| < 1$，将@eq:res-cot-series中的每一项展开为几何级数：
$$ \pi \cot \pi z = \frac1z - 2 \sum_{k = 1}^{\infty} \zeta(2k) \, z^{2k - 1} . $$
与@eq:laur-cot在$\pi z$处的系数进行比较。这给出
$$ \zeta(2k) = (-1)^{k + 1} \, \frac{2^{2k - 1} \pi^{2k}}{(2k)!} \, B_{2k} , $$ {#eq:gz-zeta-even}
所以$\zeta(2) = \frac{\pi^2}{6}$、$\zeta(4) = \frac{\pi^4}{90}$和$\zeta(6) = \frac{\pi^6}{945}$。

::: proposition prop:gz-zeta-bernoulli (负整数处的ζ值)
对每一个整数 $n \ge 0$，满足 $B_1 = -\frac12$，
$$ \zeta(-n) = (-1)^n \, \frac{B_{n + 1}}{n + 1} . $$
:::

::: proof
对于$n = 0$，两边都是$-\frac12$。对于偶数$n \ge 2$，两边都是$0$，因为$B_{n + 1} = 0$由@prop:laur-bernoulli得出。对于奇数$n = 2k - 1$，将$s = 2k$代入@eq:gz-asymmetric。由于$\cos \pi k = (-1)^k$和$\Gamma(2k) = (2k - 1)!$，@eq:gz-zeta-even得到$\zeta(1 - 2k) = -\frac{B_{2k}}{2k}$。
:::

::: lean prop:gz-zeta-bernoulli
:::

## 其他零点位于何处

对于$\operatorname{Re} s > 1$，由@thm:gz-euler-product得$\zeta(s) \ne 0$。对于$\operatorname{Re} s < 0$，$\Lambda(s) = \Lambda(1 - s) \ne 0$，因为$\Gamma$和$\zeta$在$\frac{1 - s}{2}$和$1 - s$处都没有零点。所以$\zeta$在$\operatorname{Re} s < 0$内的零点只有平凡零点。其余所有零点都位于临界带$0 \le \operatorname{Re} s \le 1$内。它们是$\Lambda$的零点，且满足$\Lambda(s) = \Lambda(1 - s)$和$\Lambda(\bar s) = \overline{\Lambda(s)}$。因此，临界带内的零点关于实轴对称，也关于临界线$\operatorname{Re} s = \frac12$对称。

::: check chk:gz-functional-equation
1. 使用@eq:gz-zeta-even和$B_8 = -\frac{1}{30}$计算$\zeta(8)$。
2. 使用@prop:gz-zeta-bernoulli计算$\zeta(-7)$。
3. 为什么当实数$t$取实数时，$\Lambda(\frac12 + it)$是实数？
:::
