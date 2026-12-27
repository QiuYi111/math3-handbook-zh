---
title: 用矩生成函数的证明
---

现在我们可以对每个具有 mgf 的分布律证明中心极限定理。证明很短，因为工作都在连续性定理和泰勒定理中。其思路如下。在 0 附近，均值为 0、方差为 1 的变量的每个 mgf 都形如$1 + \frac{t^2}{2}$。$1 + \frac{t^2}{2n}$的$n$次幂趋于$e^{t^2/2}$，即标准正态分布的 mgf。该分布律的其他所有特征在极限中消失。

::: theorem thm:clt-mgf (中心极限定理，矩生成函数形式)
设$X_1, X_2, \ldots$独立同分布，均值为$\mu$，方差为$\sigma^2 > 0$，并设对某个$t_0 > 0$，当$|t| < t_0$时$M_{X_1}(t)$有限。令$Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$。则$Z_n \xrightarrow{d} Z$，其中$Z$为标准正态随机变量，且
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \to 0 . $$
:::

::: proof
设$Y_i = \frac{X_i - \mu}{\sigma}$。$Y_i$独立同分布，满足$\mathbb{E}[Y_i] = 0$和$\mathbb{E}[Y_i^2] = 1$，且$Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$。它们的矩生成函数$M_Y(s) = e^{-s\mu/\sigma} M_{X_1}(\frac{s}{\sigma})$在$|s| < s_0 = \sigma t_0$时为有限。

第 1 步：0 附近的矩生成函数。由@thm:mgf-moments可知，$M_Y$在$(-s_0, s_0)$上有各阶导数，且$M_Y(0) = 1$，$M_Y'(0) = \mathbb{E}[Y] = 0$，$M_Y''(0) = \mathbb{E}[Y^2] = 1$。用带佩亚诺余项的泰勒定理（@thm:taylor-peano），展开到二阶，得到
$$ M_Y(s) = 1 + \frac{s^2}{2} + \rho(s) s^2 , \qquad \rho(s) \to 0 \text{ as } s \to 0 . $$ {#eq:clt-mgf-taylor}

步骤2：$Z_n$的矩生成函数。$Y_i$相互独立，因此由@thm:mgf-sum-independent，
$$ M_{Z_n}(t) = \mathbb{E}\big[e^{(t/\sqrt n)(Y_1 + \cdots + Y_n)}\big] = M_Y\Big(\frac{t}{\sqrt n}\Big)^n \quad \text{for } |t| < s_0 . $$

第 3 步：取极限。固定$t$，并取$|t| < s_0$。在$s = \frac{t}{\sqrt n}$处应用@eq:clt-mgf-taylor，得到
$$ M_Y\Big(\frac{t}{\sqrt n}\Big) = 1 + \frac{c_n}{n} , \qquad c_n = \frac{t^2}{2} + t^2 \rho\Big(\frac{t}{\sqrt n}\Big) . $$
由于$\frac{t}{\sqrt n} \to 0$，我们有$c_n \to \frac{t^2}{2}$。由@lem:clt-exp-limit，得$M_{Z_n}(t) \to e^{t^2/2}$。

第4步：结论。由@prop:mgf-normal可知，$e^{t^2/2}$是标准正态分布的矩生成函数。连续性定理（@thm:mgf-continuity）给出$Z_n \xrightarrow{d} Z$。极限$\Phi$是连续的，所以在每个$x$处都收敛。由波利亚定理（@prop:clt-polya），收敛是一致的。
:::

::: lean thm:clt-mgf
:::

该证明只用了$M_Y'(0) = 0$和$M_Y''(0) = 1$，所以只用了均值和方差。这就是为什么对所有分布，极限都相同。矩生成函数存在是一个技术性条件，@sec:clt-general可以去掉这个条件。

## 观察极限

@fig:clt-mgf-taylor展示了两种分布的第三步。对于公平的符号$Y = \pm 1$，矩生成函数是$M_Y(s) = \cosh s$，且$\ln M_{Z_n}(t) = n \ln\cosh\frac{t}{\sqrt n}$。对于均值为1的指数分布变量，$Y = X - 1$的矩生成函数在$s < 1$时为$\frac{e^{-s}}{1 - s}$，在$t < \sqrt n$时为$\ln M_{Z_n}(t) = -t\sqrt n - n\ln\big(1 - \frac{t}{\sqrt n}\big)$。

::: figure fig:clt-mgf-taylor {fig=p1-mgf-taylor width=1}
$Z_n$的矩生成函数的对数，以及极限$\frac{t^2}{2}$（虚线）。(a) 公平符号，$n = 1, 4, 16$；在$t = 2$处，三条曲线的值分别为$1.325$、$1.735$和$1.922$，极限值为2。(b) 均值为1的指数分布变量，$n = 4, 16, 64$；在$t = 1.5$处，三条曲线的值分别为$2.545$、$1.520$和$1.289$，极限值为$1.125$。图(b)的曲线在$t = \sqrt n$处结束，此时矩生成函数变为无穷大。
:::

(a)的曲线在极限之下，(b)的曲线在极限之上。展开式的下一项能解释这两种情况。把$M_Y$的对数再展开一阶。当$\mathbb{E}[Y^3] = \gamma$时，
$$ \ln M_Y(s) = \frac{s^2}{2} + \frac{\gamma s^3}{6} + O(s^4) , \qquad \ln M_{Z_n}(t) = n \ln M_Y\Big(\frac{t}{\sqrt n}\Big) = \frac{t^2}{2} + \frac{\gamma t^3}{6\sqrt n} + O\Big(\frac{t^4}{n}\Big) . $$
对于符号分布，$\gamma = 0$，第一项修正是$-\frac{t^4}{12n}$，是$\frac1n$阶。对于指数分布，$\gamma = 2$，修正项$\frac{t^3}{3\sqrt n}$是$\frac{1}{\sqrt n}$阶。在$t = 1.5$和$n = 64$时，它等于$0.14$，图中的差为$0.16$。@sec:clt-statement的偏度$\frac{\gamma}{\sqrt n}$再次出现，作为展开式的第二项。

::: example ex:clt-mgf-uniform (均匀变量的和)
设$U$在$[-1, 1]$上服从均匀分布，均值为0，方差为$\frac13$。则$Y = \sqrt3 \, U$的方差为1，其矩生成函数为
$$ M_Y(s) = \frac{\sinh(\sqrt3 s)}{\sqrt3 s} = 1 + \frac{s^2}{2} + \frac{3s^4}{40} + \cdots . $$
所以$\ln M_{Z_n}(t) = n\ln M_Y(\frac{t}{\sqrt n}) = \frac{t^2}{2} - \frac{t^4}{20 n} + \cdots$，因为$\ln(1 + y) = y - \frac{y^2}{2} + \cdots$和$\frac{3}{40} - \frac{1}{8} = -\frac{1}{20}$。该分布是对称的，所以误差是$\frac1n$阶。12个在$[0, 1]$上的均匀随机变量之和减去6，均值为0，方差为1。早期的计算机程序用它生成正态随机变量，第13章给出了更好的方法。
:::

::: check chk:clt-mgf-proof
1. 证明中在哪里使用了$X_i$相互独立？在哪里使用了它们具有相同的分布？
2. 设$Y = \pm 1$，概率为$\frac12$。利用$\cosh$的级数，直接证明$\cosh(\frac{t}{\sqrt n})^n \to e^{t^2/2}$。
3. 在第3步中，为什么必须是$\rho(s) \to 0$有界，而不仅仅是$\rho$有界？
:::
