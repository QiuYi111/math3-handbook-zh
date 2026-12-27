---
title: 显式界
---

@thm:dbak-quantitative给出一个常数$C$。为了解方程，我们需要知道它的值。有三个定理在日常中被使用。我们不加证明地陈述它们。两个一般定理的形式相同：
$$ \log\lvert\Lambda\rvert > -C(n, d) \cdot h_1 \cdots h_n \cdot \log B . $$ {#eq:dbak-shape}
这里$d$是域的次数，$h_i$是$\alpha_i$的修正高度，$B$界定了整数系数。高度以因子形式出现，系数仅通过$\log B$体现，因此未知的指数可以被界定。

::: theorem thm:dbak-baker-wustholz (巴克尔–乌斯霍尔茨定理的陈述) {lean="none: not in the pinned Mathlib"}
设$\alpha_1, \dots, \alpha_n$为不同于$0$和$1$的代数数，且具有固定的对数，设$d$为$\mathbb{Q}(\alpha_1, \dots, \alpha_n)$的次数。设$b_1, \dots, b_n$为满足$\lvert b_i\rvert \leq B$的整数，其中$B \geq 3$。若$\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$不等于$0$，则
$$ \log\lvert\Lambda\rvert > -18(n+1)!\,n^{n+1}(32d)^{n+2}\log(2nd) \cdot h'(\alpha_1)\cdots h'(\alpha_n) \cdot \log B , $$ {#eq:dbak-baker-wustholz}
其中 $h'(\alpha) = \max\bigl(h(\alpha), \frac1d\lvert\log\alpha\rvert, \frac1d\bigr)$。
:::

这是1993年的**巴克-乌斯霍尔兹定理**[@bakerwustholz1993]，稍作简化。式$h'$中的数$\log\alpha$是固定对数。

::: theorem thm:dbak-matveev (马特维耶夫定理的陈述) {lean="none: not in the pinned Mathlib"}
设 $K \subset \mathbb{R}$ 是次数为 $d$ 的实代数数域，且 $\alpha_1, \dots, \alpha_n \in K$ 为正。设 $b_1, \dots, b_n$ 是不全为 $0$ 的整数，满足 $\lvert b_i\rvert \leq B$，并令 $\Gamma = \alpha_1^{b_1}\cdots\alpha_n^{b_n} - 1$。取实数 $A_i \geq \max\bigl(d\,h(\alpha_i), \lvert\log\alpha_i\rvert, 0.16\bigr)$，其中的对数为实对数。若 $\Gamma \neq 0$，则
$$ \log\lvert\Gamma\rvert > -1.4 \cdot 30^{n+3} \cdot n^{4.5} \cdot d^2(1 + \log d)(1 + \log B) \cdot A_1 \cdots A_n . $$ {#eq:dbak-matveev}
:::

**马特维耶夫定理**出自2000年 [@matveev2000]。上述形式是布热亚德、米尼奥特和西克塞克从他的论文中引申出的推论，用于他们关于斐波那契数的研究 [@bugeaudmignottesiksek2006，定理9.4]。数$A_i$含有因子$d$，而$h'$不含。当$\Gamma$接近$0$时，数$\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$满足$e^\Lambda = 1 + \Gamma$。因此$\Gamma$与$\Lambda$的界只相差一个接近$1$的因子。对于复域，有类似的界，但常数更大。

对于两个对数，使用第五章的插值行列式可得到一种不同的方法，常数小得多。代价是出现$\log B$的平方。

::: theorem thm:dbak-two-logs (洛朗、米尼奥特和涅斯捷连科的陈述) {lean="none: not in the pinned Mathlib"}
设$\alpha_1, \alpha_2$为正的代数数，且乘法无关，并设$d = [\mathbb{Q}(\alpha_1, \alpha_2) : \mathbb{Q}]$。对$i = 1, 2$设$a_i \geq \max\bigl(h(\alpha_i), \frac1d\lvert\log\alpha_i\rvert, \frac1d\bigr)$，并令$b_1, b_2$为正整数，$b' = \frac{b_1}{d\,a_2} + \frac{b_2}{d\,a_1}$和$\Lambda = b_2\log\alpha_2 - b_1\log\alpha_1$。则
$$ \log\lvert\Lambda\rvert \geq -24.34\,d^4\Bigl(\max\bigl(\log b' + 0.14, \tfrac{21}d, \tfrac12\bigr)\Bigr)^2a_1a_2 . $$ {#eq:dbak-two-logs}
:::

这是论文@laurentmignottenesterenko1995的推论2。乘法无关意味着：对不全为$0$的整数，有$\alpha_1^{b_1} \neq \alpha_2^{b_2}$，因此$\Lambda \neq 0$自动成立。

::: example ex:dbak-three-constants (再次考察2和3的幂)
设$\Lambda = a\log2 - b\log3$，其中$B = \max(a, b)$，且为正整数。这里$n = 2$和$d = 1$。高度为$\log2$和$\log3$。在@eq:dbak-baker-wustholz和@eq:dbak-two-logs中，第一个必须改为$1$。我们得到
$$ \begin{aligned} \log\lvert\Lambda\rvert &> -1.38 \cdot 10^9 \cdot \log B &&\text{(Baker and Wüstholz)}, \\ \log\lvert\Gamma\rvert &> -5.87 \cdot 10^8 \cdot (1 + \log B) &&\text{(Matveev)}, \\ \log\lvert\Lambda\rvert &\geq -26.8\max(\log b' + 0.14, 21)^2 &&\text{(two logarithms)} . \end{aligned} $$
第三个界对实践中出现的所有$B$都更好。它们与真值相差多远？对$(1054, 665)$，第三个界是$\lvert\Lambda\rvert \geq e^{-11793}$，而真值为$e^{-10.04}$。在那里第一个界@sec:dbak-opening为$e^{-731}$，所以反而更好。对每个$b$取最佳的$a$时，从$b = 10734$起就变差了。
:::

这些定理对小数值没有用处。它们用一个明确的巨大数界定方程的解，必须通过计算找出该数以下的解。下一节将做这件事。关于这些常数的历史，见@bakerwustholz2007和@bugeaud2018。于有类似类型的$p$-进定理@yu2007。

::: pitfall pit:dbak-hypotheses (使用界之前)
分别证明$\Lambda \neq 0$或$\Gamma \neq 0$。取$d$为包含*所有*$\alpha_i$的域的次数，取$B$为*每个*指数的界。
:::

::: check chk:dbak-explicit
1. 在@thm:dbak-matveev中设$n$和$d$固定。若把$B$换成$B^2$，$\log\lvert\Gamma\rvert$的界变为原来的多少倍？
2. 哪一个$A_i$属于$\alpha = 1.1$在$K = \mathbb{Q}$中？
3. 为什么@thm:dbak-two-logs不能与$\alpha_1 = 2$和$\alpha_2 = 8$一起使用？
:::
