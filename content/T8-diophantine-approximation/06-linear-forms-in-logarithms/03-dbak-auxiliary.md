---
title: 贝克辅助函数
---

一元格尔丰德函数处理两个对数。对于$n$个对数，用什么来代替它？贝克在1966年的回答是一个$n - 1$元函数，只在主对角线上使用。我们首先证明@thm:dbak-homogeneous，其中不出现数$1$。含$1$的情形将在@sec:dbak-proof中处理。

## 假设与常数

设$\log\alpha_1, \dots, \log\alpha_n$在$\mathbb{Q}$上线性无关，并假设某个系数不全为零的代数线性组合等于$0$。没有$\log\alpha_i$是$0$，所以$n \geq 2$。我们把$\alpha_i$重新编号，使最后一个系数不为零，再除以它。于是得到代数数$\beta_1, \dots, \beta_{n-1}$，满足
$$ \beta_1\log\alpha_1 + \dots + \beta_{n-1}\log\alpha_{n-1} = \log\alpha_n . $$ {#eq:dbak-relation}
设$K \subset \mathbb{C}$是包含所有$\alpha_i$和$\beta_r$的数域，设$d$为其次数，设$D \geq 1$为整数，使得所有$D\alpha_i$和$D\beta_r$都是代数整数。

证明中有一个参数$N$，它是一大整数。贝克称之为$h$，但这里$h$是高度。在本节及接下来两节中，$c$表示一个数$c \geq 1$，它只依赖于$n$、$K$和$D$，以及$\alpha_i$、$\beta_r$和对数。它从不依赖$N$或任何指标。它的值可以随公式而变。对*大*的$N$成立的命题，对所有大于该数的$N$都成立。

证明分为四个步骤。

1. *辅助函数。* 西格尔引理给出$\Phi \neq 0$，它是一个指数和，其整数系数不太大。$\Phi$的许多阶导数在点$(l, \dots, l)$处为零，其中$1 \leq l \leq N$。
2. *小。* 由最大模原理，具有许多零点的函数在零点附近小，在更多点$(l, \dots, l)$处也小。
3. *零。* 函数在这些点的值除一个已知因子外是代数数。刘维尔不等式说明这些值是$0$，否则就不会这么小。所以它们是$0$。步骤2和步骤3重复多次。
4. *非零。* 最后，零点的个数多于系数的个数。一个不为$0$的行列式表明所有系数都是$0$，矛盾。

## 函数

设$L = \lfloor N^{2 - 1/(4n)}\rfloor$。指标$\lambda = (\lambda_1, \dots, \lambda_n)$遍历满足$0 \leq \lambda_i \leq L$的$(L + 1)^n$个整数向量。对向量$\lambda \in \mathbb{Z}^n$，定义
$$ \ell(\lambda) = \sum_{i=1}^n\lambda_i\log\alpha_i, \qquad \gamma_r(\lambda) = \lambda_r + \lambda_n\beta_r \quad (1 \leq r \leq n - 1) . $$ {#eq:dbak-gamma}
由@eq:dbak-relation可知$\ell(\lambda) = \sum_{r=1}^{n-1}\gamma_r(\lambda)\log\alpha_r$。取整数$p(\lambda)$，并定义
$$ \Phi(z_1, \dots, z_{n-1}) = \sum_\lambda p(\lambda)\exp\Bigl(\sum_{r=1}^{n-1}\gamma_r(\lambda)z_r\log\alpha_r\Bigr) . $$ {#eq:dbak-phi}
在对角线$z_1 = \dots = z_{n-1} = z$上，指数为$\ell(\lambda)z$。因此，在整数$z = l$处，其值为$\sum_\lambda p(\lambda)\alpha_1^{\lambda_1l}\cdots\alpha_n^{\lambda_nl}$，属于$K$。于是，这个关系使$n - 1$个变量产生所有$n$个数的幂。当$n = 2$时，这正是格尔丰德证明中的函数。

导数呢？对整数向量$m = (m_1, \dots, m_{n-1})$（满足$m_r \geq 0$），令$\lvert m\rvert = m_1 + \dots + m_{n-1}$，且$\gamma(\lambda)^m = \gamma_1(\lambda)^{m_1}\cdots\gamma_{n-1}(\lambda)^{m_{n-1}}$。每个偏导数$\partial/\partial z_r$把一项乘以$\gamma_r(\lambda)\log\alpha_r$。因此我们定义一元函数
$$ \varphi_m(z) = \sum_\lambda p(\lambda)\gamma(\lambda)^me^{\ell(\lambda)z} , $$ {#eq:dbak-phi-m}
并在对角线上
$$ \frac{\partial^{\lvert m\rvert}\Phi}{\partial z_1^{m_1}\cdots\partial z_{n-1}^{m_{n-1}}}(z, \dots, z) = (\log\alpha_1)^{m_1}\cdots(\log\alpha_{n-1})^{m_{n-1}}\,\varphi_m(z) . $$ {#eq:dbak-derivatives}
$\varphi_m$中约去了对数的幂，数$\varphi_m(l)$是证明中的代数数。由@eq:dbak-phi-m和$\ell = \sum\gamma_r\log\alpha_r$还得到
$$ \varphi_m' = \sum_{r=1}^{n-1}\log\alpha_r \cdot \varphi_{m + e_r} , $$ {#eq:dbak-phi-prime}
其中$e_r$是第$r$个单位向量。

::: lemma lem:dbak-values (值的大小与算术性质) {lean="none: a step of the proof on paper"}
设$N$很大，对所有$\lambda$有$\lvert p(\lambda)\rvert \leq e^{N^3}$，且$\lvert m\rvert \leq N^2$。

1. 对所有$z \in \mathbb{C}$，有$\lvert\varphi_m(z)\rvert \leq \exp\bigl(c(N^3 + L\lvert z\rvert)\bigr)$。
2. 对于整数$l \geq 0$，数$\varphi_m(l)$属于$K$，且$D^{\lvert m\rvert + nLl}\varphi_m(l)$是代数整数。
3. 对于一个整数$l \geq 0$，要么$\varphi_m(l) = 0$，要么$\lvert\varphi_m(l)\rvert \geq \exp\bigl(-c(N^3 + Ll)\bigr)$。
:::

::: proof
（1）有$(L + 1)^n \leq e^{N^3}$项。我们有$\lvert\gamma_r(\lambda)\rvert \leq cL$，所以$\lvert\gamma(\lambda)^m\rvert \leq (cL)^{N^2} \leq e^{cN^3}$，且$\lvert e^{\ell(\lambda)z}\rvert \leq e^{cL\lvert z\rvert}$。

（2）这里$e^{\ell(\lambda)l} = \alpha_1^{\lambda_1l}\cdots\alpha_n^{\lambda_nl}$。这是$\lambda_1l + \dots + \lambda_nl \leq nLl$个因子$\alpha_i$的乘积。数$\gamma(\lambda)^m$是$\lvert m\rvert$个因子的乘积，而$D\gamma_r(\lambda)$是代数整数。

（3）第1部分的估计对$\varphi_m(l)$的每个共轭也成立：把$\alpha_i$和$\beta_r$替换为它们在$K$的某个嵌入下的像，这些像受$c$控制。因此$\varphi_m(l)$的所有共轭的绝对值至多为$\exp(c(N^3 + Ll))$。结合第2部分和@lem:dgsc-liouville，非零值满足$\lvert\varphi_m(l)\rvert \geq (D^{N^2 + nLl})^{-d}\exp(-c(N^3 + Ll))$，且第一个因子具有同样的形式。
:::

::: proposition prop:dbak-auxiliary (辅助函数) {lean="none: a step of the proof on paper"}
当$N$充分大时，存在不全为零的整数$p(\lambda)$，满足$\lvert p(\lambda)\rvert \leq e^{N^3}$，使得
$$ \varphi_m(l) = 0 \qquad\text{for } \lvert m\rvert \leq N^2 \text{ and } 1 \leq l \leq N . $$ {#eq:dbak-first-zeros}
具有这些系数的函数$\Phi$不是零函数。它所有阶数不超过$N^2$的导数在点$(l, \dots, l)$处都为零，其中$1 \leq l \leq N$。
:::

::: proof
*计数。* 满足$\lvert m\rvert \leq N^2$的向量$m$至多有$(N^2 + 1)^{n-1} \leq 2^{n-1}N^{2n-2}$个。所以@eq:dbak-first-zeros至多有$M = 2^{n-1}N^{2n-1}$个方程。未知数的个数是$(L + 1)^n > N^{2n - 1/4}$。只要$N^{3/4} \geq 2^nd$，它就至少为$2dM$。

*系数。* 把关于$(m, l)$的方程乘以$D^{\lvert m\rvert + nLl}$。由@lem:dbak-values的第2部分，其系数成为$K$中的代数整数。一个系数的所有共轭的绝对值至多为$A = \exp\bigl(c(N^2\log N + LN)\bigr)$，因为因子$\gamma_r$和$\alpha_i$及其共轭的绝对值至多为$cL$和$c$。由$LN \leq N^{3 - 1/(4n)}$，当$N$充分大时有$A \leq \exp(cN^{3 - 1/(4n)})$。

*西格尔引理。* 由@cor:dgsc-siegel-number-field存在不全为零的整数解。其指数为$dM/((L + 1)^n - dM) \leq 1$。所以$\lvert p(\lambda)\rvert \leq c(L + 1)^nA \leq \exp(cN^{3 - 1/(4n)})$。当$N$充分大时，这至多为$e^{N^3}$。

不同的$\lambda$给出不同的指数向量$(\gamma_1(\lambda), \dots, \gamma_{n-1}(\lambda))$，这一点由@lem:dbak-exponents保证。对不同的向量$a$，函数$\exp(\sum a_rz_r)$线性无关。事实上，在直线$z_r = s_rz$上，只要$s$选得合适，数$\sum a_rs_r$互不相同；不同指数的单变量指数函数线性无关。命题的最后一句是@eq:dbak-derivatives。
:::

::: lemma lem:dbak-exponents (不同的向量给出不同的指数) {lean="none: a step of the proof on paper"}
设$\tau \in \mathbb{Z}^n$，且对$1 \leq r \leq n - 1$有$\gamma_r(\tau) = 0$。则$\tau = 0$。
:::

::: proof
该假设给出$\ell(\tau) = \sum_r\gamma_r(\tau)\log\alpha_r = 0$。这是数$\log\alpha_i$之间系数为整数$\tau_i$的关系，所以所有$\tau_i$都是$0$。取$\tau = \lambda - \lambda'$，得到关于指数的结论。
:::

这是首次使用关于$\mathbb{Q}$的独立性的地方。

::: example ex:dbak-counting (两个和三个对数时的计数)
对$n = 2$，有$L \approx N^{15/8}$。未知数约$N^{15/4}$个，关于$K$的方程至多$2N^3$个。对$n = 3$，有$L \approx N^{23/12}$，未知数约$N^{23/4}$个，方程至多$4N^5$个。两种情况下，未知数的个数都多出因子$N^{3/4}$，至多相差一个常数。更大的$L$会给出更多未知数，但@lem:dbak-values中的$L\lvert z\rvert$项在下一节中会对我们不利。
:::

::: check chk:dbak-auxiliary
1. 把$\Phi$写成如下情形：$n = 3$，$L = 1$，系数除$p(1, 0, 1) = 1$和$p(0, 1, 0) = -1$外都是$0$。
2. 对第1题中的函数，计算$\varphi_m(l)$在$m = (1, 0)$处的值。它属于哪个域？
3. 在证明@prop:dbak-auxiliary时，为什么要求有$2dM$个未知数，而不只是要求多于$M$个？
:::
