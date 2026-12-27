---
title: 已知变量的范数
---

对给定的分布，函数$s \mapsto \mathbb{E}\exp(X^2/s^2)$递减，而范数就是该函数降到水平2时的位置。

::: example ex:sgv-norms (四种范数)
1. 设$\varepsilon_1$为取随机符号的变量，即$\varepsilon_1 = \pm 1$，各以概率$\frac{1}{2}$取得。则$\varepsilon_1^2 = 1$，且$e^{1/s^2} = 2$给出$\lVert \varepsilon_1 \rVert_{\psi_2} = 1/\sqrt{\log 2} \approx 1.2011$。
2. 设$g$为标准高斯变量。由@thm:sgv-equivalence的证明中的积分可知，$\mathbb{E}\exp(g^2/s^2) = (1 - 2/s^2)^{-1/2}$成立于$s^2 > 2$。当$1 - 2/s^2 = \frac{1}{4}$时，其值为2，因此$\lVert g \rVert_{\psi_2} = \sqrt{8/3} \approx 1.6330$成立。均值为0、方差为$\sigma^2$的高斯变量具有范数$\sigma\sqrt{8/3}$。
3. 设$X$在$a$和$-a$处取值的概率均为$q$，其余情况取值为0，对$a > 0$和$0 < q \le \frac{1}{2}$成立。则$1 - 2q + 2q\,e^{a^2/s^2} = 2$给出
$$ \lVert X \rVert_{\psi_2} = \frac{a}{\sqrt{\log(1 + \frac{1}{2q})}} . $$ {#eq:sgv-three-points}
4. 设$X$在$[-1, 1]$上服从均匀分布。方程$\int_0^1 e^{x^2/s^2}\,dx = 2$没有闭式解。@sec:sgv-computing中的程序给出$0.7727$（另见@exr:sgv-uniform）。
:::

考察第三种分布在$q$很小时的情形。其标准差为$a\sqrt{2q}$，远小于它的范数：当$a = 1$且$q = 0.05$时，这两个数分别为$0.316$和$0.646$。范数能“看到”罕见的大值，而方差几乎看不到它们。当$a = 1/\sqrt{2q}$时，对每个$q$，方差都为1，但范数在$q \to 0$时趋于无穷。因此，一个常数依赖于范数的定理，需要的条件不止方差的界。@fig:sgv-psi2展示了第一、第二和第四种分布。

::: figure fig:sgv-psi2 {fig=p8-sgv-psi2 width=0.8}
函数$s \mapsto \mathbb{E}\exp(X^2/s^2)$分别对应$[-1, 1]$上的均匀分布（左曲线）、随机符号（中曲线）和标准高斯变量（右曲线）。每条曲线都在子高斯范数处经过水平线 2（虚线）：$0.773$、$1.201$和$1.633$。高斯曲线在$s = \sqrt{2}$处趋于无穷。
:::

## 它是一个范数

::: proposition prop:sgv-norm (子高斯范数的规则) {lean="none: Mathlib has no Orlicz norm"}
1. 如果把几乎必然相等的变量视为同一个，那么概率空间上的子高斯变量构成一个向量空间，$\lVert \cdot \rVert_{\psi_2}$是其上的范数。如果$|X| \le |Y|$几乎必然成立，则$\lVert X \rVert_{\psi_2} \le \lVert Y \rVert_{\psi_2}$。
2. 如果$|X| \le M$几乎必然成立，则$\lVert X \rVert_{\psi_2} \le M/\sqrt{\log 2}$。
3. $\mathbb{E}[X^2] \le \lVert X \rVert_{\psi_2}^2$.
4. $\lVert X - \mathbb{E}[X] \rVert_{\psi_2} \le 2\lVert X \rVert_{\psi_2}$.
:::

::: proof
1. 我们已知，只有$X = 0$的范数为 0。规则$\lVert aX \rVert_{\psi_2} = |a|\,\lVert X \rVert_{\psi_2}$和单调性由定义直接得到。为证三角不等式，设$a = \lVert X \rVert_{\psi_2}$和$b = \lVert Y \rVert_{\psi_2}$。如果其中一个是$\infty$，或者其中一个为 0 且其变量几乎必然为 0，则无需证明。现在设两者均为正且有限。函数$x \mapsto e^{x^2}$是凸函数，并且在$x \ge 0$上递增。所以
$$ \exp\Big(\frac{(X + Y)^2}{(a + b)^2}\Big) \le \exp\Big(\Big(\frac{a}{a + b}\cdot\frac{|X|}{a} + \frac{b}{a + b}\cdot\frac{|Y|}{b}\Big)^2\Big) \le \frac{a}{a + b}\,e^{X^2/a^2} + \frac{b}{a + b}\,e^{Y^2/b^2} . $$
由@eq:sgv-attained，右边的均值至多为 2，因此$\lVert X + Y \rVert_{\psi_2} \le a + b$。
2. 当$s = M/\sqrt{\log 2}$时，有$\exp(X^2/s^2) \le e^{\log 2} = 2$。
3. 当$K = \lVert X \rVert_{\psi_2} > 0$时，不等式$1 + x \le e^x$给出$1 + \mathbb{E}[X^2]/K^2 \le \mathbb{E}\exp(X^2/K^2) \le 2$。
4. 设$K = \lVert X \rVert_{\psi_2} > 0$，$m = \mathbb{E}[X]$。对凸函数$x \mapsto e^{x^2/K^2}$使用詹森不等式，得到$e^{m^2/K^2} \le 2$。因此常数变量$m$的范数至多为$K$，再由三角不等式得到$\lVert X - m \rVert_{\psi_2} \le 2K$。
:::

由第四部分，减去均值，代价是乘以因子 2。这一步称为中心化。没有中心化，界限$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$不成立；正如硬币的例子@fig:sgv-centring所示。变量$1 + \varepsilon_1$取值为 0 和 2，均值为 1，范数为$K = 2/\sqrt{\log 3} \approx 1.908$。在$\lambda = 0$附近，其矩生成函数为$1 + \lambda + O(\lambda^2)$，而$e^{K^2\lambda^2}$仅为$1 + O(\lambda^2)$。

::: figure fig:sgv-centring {fig=p8-sgv-centring width=1.0 panels=2}
中心化。（a）对随机符号，$\mathbb{E}[e^{\lambda\varepsilon_1}] = \cosh\lambda$（实线）位于$e^{\lambda^2/2}$（虚线）之下，且远低于$e^{K^2\lambda^2}$；其中$K^2 = 1/\log 2$（点线）。（b）变量$1 + \varepsilon_1$的均值为 1，范数为$K = 1.908$。函数$\frac{1}{2}(1 + e^{2\lambda})$（实线）在 0 到标记点$\lambda = 0.3175$之间位于$e^{K^2\lambda^2}$（点线）之上。
:::

::: check chk:sgv-examples
1. 求$\lVert X \rVert_{\psi_2}$：一是对$X$，取其值为 1 和 0，两者概率各为$\frac{1}{2}$；二是对$X - \frac{1}{2}$。
2. 估计一个均值为 3、方差为 4 的高斯变量的范数上界。
:::
