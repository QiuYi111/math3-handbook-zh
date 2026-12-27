---
title: 2的幂接近3的幂
---

$2^{19} = 524288$接近$3^{12} = 531441$。商是$0.98654\ldots$。商$2^{84}/3^{53} = 0.99791\ldots$更接近$1$，而$2^{1054}/3^{665} = 0.999956\ldots$又更接近。这种商永远不会等于$1$，因为$2$的任何正指数幂都不是$3$的幂。它能离$1$多近呢？

取对数。对于正整数$a$和$b$，$\Lambda = a\log2 - b\log3$可以小到什么程度？当$2^a/3^b - 1 = e^\Lambda - 1$和$\Lambda$接近$0$时，二者几乎相等。

::: example ex:dbak-five-pairs (五对)
对于这些数对，$\Lambda$很小。

| $(a, b)$ | $\Lambda = a\log2 - b\log3$ | $b\,\lvert\Lambda\rvert$ |
| --- | --- | --- |
| $(8, 5)$ | $0.05211\ldots$ | $0.26$ |
| $(19, 12)$ | $-0.01355\ldots$ | $0.16$ |
| $(84, 53)$ | $-0.002088\ldots$ | $0.11$ |
| $(485, 306)$ | $0.001022\ldots$ | $0.31$ |
| $(1054, 665)$ | $-0.00004365\ldots$ | $0.029$ |

这些分数$a/b$是有理数$\log3/\log2 = 1.58496\ldots$的渐近分数（连分数收敛项）。对每一个渐近分数，都有$\lvert b\frac{\log3}{\log2} - a\rvert < \frac1b$（@thm:cfr-error），所以$\lvert\Lambda\rvert < \frac{\log2}{b}$。这样的渐近分数有无穷多个，因为$\log3/\log2$是无理数。
:::

## 两个下界

一个初等下界仅利用$2^a - 3^b$是不等于$0$的整数这一事实。由$\lvert2^a - 3^b\rvert \geq 1$可得$\lvert e^\Lambda - 1\rvert \geq 3^{-b}$，进而得到$\lvert\Lambda\rvert > \frac12 3^{-b}$（@exr:dbak-trivial）。这个界限较弱：在@fig:dbak-small-values中，该下界立刻远离各点。形式为$b^{-C}$的界限是一条直线，它跟随这些点走势。

::: figure fig:dbak-small-values {fig=t8-dbak-small-values width=0.9}
在对数坐标轴上，画出$1 \leq b \leq 1000$对应的$\lvert a\log2 - b\log3\rvert$的值；对每个$b$，取最佳的$a$。曲线是$\frac12 3^{-b}$，直线是$b^{-2}$。较大的点是最佳数对，例如$(1054, 665)$。在这个范围内，所有满足$b \geq 3$的点都在直线之上。本章的定理说，存在一条直线$b^{-C}$，对所有$b \geq 2$都成立。
:::

::: definition def:dbak-linear-form (对数的线性形式)
设$\alpha_1, \dots, \alpha_n$为非零代数数。对每个$i$，选取一个复数$\log\alpha_i$满足$e^{\log\alpha_i} = \alpha_i$，并保持它不变。**对数线性形式**是一个数
$$ \Lambda = \beta_0 + \beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n $$ {#eq:dbak-linear-form}
其中$\beta_0, \dots, \beta_n$为代数数。
:::

在本章中，字母$\Lambda$始终表示这样的一个数。在其他章节中，它表示格。各个值$\log\alpha_i$属于给定的数据，因为$\log1$也可能取$2\pi i$。当$\beta_0 = 0$，且$\beta_i = b_i$为整数时，有$e^\Lambda = \alpha_1^{b_1}\cdots\alpha_n^{b_n}$。

## 两个定理

什么时候$\Lambda$等于零？存在系数为有理数的关系，例如$\log4 - 2\log2 = 0$。系数为代数数也不会带来新情况。

::: theorem thm:dbak-homogeneous (贝克) {lean="none: not in the pinned Mathlib"}
设$\alpha_1, \dots, \alpha_n$为非零代数数，且其对数固定。假定$\log\alpha_1, \dots, \log\alpha_n$在$\mathbb{Q}$上线性无关。则$n + 1$个数$1, \log\alpha_1, \dots, \log\alpha_n$在代数数域$\overline{\mathbb{Q}}$上线性无关。
:::

这是**贝克定理**。贝克于1966年和1967年的系列论文中证明了它[@baker1966; @baker1967; @baker1967b]。特别地，对于代数$\beta_i$且并非全为零的情况，成立$\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n \neq 0$。对于$n = 2$，这即是格尔丰德与施耐德定理的@cor:dgsc-quotient形式。对于$n = 1$，该定理说明$\log\alpha$是超越数，前提是它不是$0$，这就是林德曼的结果（@cor:dlwt-functions）。证明内容见第6.3至6.5节。

::: example ex:dbak-three-logs (三个对数与数字 1)
数$\log2$、$\log3$和$\log5$在$\mathbb{Q}$上线性无关。系数为有理数的关系乘以分母后，成为$2^a3^b5^c = 1$的整数关系；由唯一分解可得$a = b = c = 0$。由@thm:dbak-homogeneous可知下面的数
$$ \sqrt2\log2 + \sqrt3\log3 + \sqrt[3]{5}\log5 = 5.63521\ldots $$
不是代数数。第五章的方法无法处理这个数，因为它包含三个对数。
:::

第二个定理说明了系数为整数的非零形式距离$0$有多远。这里给出该定理的陈述，第6.6节将给出其常数。

::: theorem thm:dbak-quantitative (定量形式，表述如下) {lean="none: not in the pinned Mathlib"}
设$\alpha_1, \dots, \alpha_n$为非零代数数，且其对数固定。存在一个可计算数$C > 0$，它仅依赖于$\alpha_i$以及这些对数，具有如下性质：设$b_1, \dots, b_n$为整数，满足$\lvert b_i\rvert \leq B$，其中$B \geq 2$，且设$\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$。若$\Lambda \neq 0$，则
$$ \lvert\Lambda\rvert > B^{-C} . $$ {#eq:dbak-quantitative}
:::

这个界是$B$的幂，而上面第一个界在$B$上是指数级的。除了$C$的取值以外，这种形式是最好的，@ex:dbak-five-pairs中的渐近分数说明了这一点。证明见[@bakerwustholz1993]；@rem:dbak-first-bound给出的是较弱的界。

::: pitfall pit:dbak-branch (数独立，对数相关)
条件针对的是对数，而不是数$\alpha_i$。取$\alpha_1 = 2$和$\alpha_2 = -2$，其中$\log\alpha_1 = \log2$，$\log\alpha_2 = \log2 + i\pi$。这里$\alpha_1^2 = \alpha_2^2$，但这两个对数在$\mathbb{Q}$上线性无关：一个关系的虚部给出$0$作为$\log\alpha_2$的系数。
:::

::: check chk:dbak-opening
1. 对于$(a, b) = (3, 2)$，计算$\Lambda$。$2^3/3^2$在$1$的左边还是右边？
2. $\log2 + \sqrt2\log3$是代数数吗？你用了哪些$\beta_i$？
3. 给出一个非零代数数 $\alpha$ 和两个在 $\mathbb{Q}$ 上线性无关的 $\log\alpha$ 的值。
:::
